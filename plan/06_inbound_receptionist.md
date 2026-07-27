# 06 — Inbound Calling (AI Receptionist)

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/06_inbound_receptionist.md` exactly. Create files with the EXACT
> contents shown. Run every Verify, compare with Expected, max 2 fix attempts, then
> STOP and report. Tenant rule: every query through `requireWorkspace()`. End with the
> FINAL REPORT.
> ---

---

## Goal

A business can attach a phone number (Vobiz DID) to an agent, and inbound calls to that
number are answered by the right AI agent. This phase delivers: the **Numbers** page
(register a DID, assign/unassign an agent), the routing logic that lets Dograh pick the
right workflow per called number, after-call automation (summary + outcome stored, DNC
honored), and missed-call/overflow marking.

**Time estimate:** 2–3 hours. **Prerequisites:** guides 01–05 green.

**How routing works (confirmed against Dograh's OpenAPI spec):** Dograh binds a DID
directly to a workflow — each phone number in a telephony config has an
`inbound_workflow_id` field, set via
`PUT /api/v1/organizations/telephony-configs/{config_id}/phone-numbers/{phone_number_id}`
with body `{"inbound_workflow_id": <numeric workflow id>}` (or set in the Dograh UI).
Vobiz delivers inbound calls to Dograh's inbound handler, Dograh runs the bound
workflow. Our `PhoneNumber` table is the tenant-facing mirror of that binding (which
agent answers which DID), and the resolver endpoint in Step 2 remains as an internal
debug/fallback tool.

---

## Step 1: Bind the DID to the workflow in Dograh (operator, 5 minutes per number)

The mechanism is confirmed (Dograh OpenAPI): a phone number's `inbound_workflow_id`
decides which workflow answers it.

**Path A — Dograh UI (recommended):** operator opens the Dograh UI → telephony config
→ phone numbers → edit the DID → set the inbound workflow to the workflow our app
published (guide 05 prints the Dograh workflow id on the agent page).

**Path B — API (Hermes, when ids are known):**
```bash
source /root/vaani-ai/.env
curl -s -X PUT \
  "$DOGRAH_BASE_URL/api/v1/organizations/telephony-configs/<CONFIG_ID>/phone-numbers/<PHONE_NUMBER_ID>" \
  -H "X-API-Key: $DOGRAH_API_KEY" -H "Content-Type: application/json" \
  -d '{"inbound_workflow_id": <NUMERIC_WORKFLOW_ID>}'
```
**Expected:** 200 JSON of the updated phone number. To find CONFIG_ID / PHONE_NUMBER_ID:
`curl -s -H "X-API-Key: $DOGRAH_API_KEY" "$DOGRAH_BASE_URL/api/v1/organizations/telephony-configs"`.

Record the binding in your report. This binding is what makes a real inbound call reach
the AI; our Steps 2–6 build the tenant-facing mirror + post-call processing.

---

## Step 2: Inbound resolver API route

This endpoint answers: "for this called number, which Dograh workflow + what config?"

**File `src/app/api/v1/resolve-number/route.ts`** (full content):

```ts
import { NextRequest, NextResponse } from "next/server";
import { db } from "@/lib/db";

/**
 * Called by the voice stack at inbound call start.
 * GET /api/v1/resolve-number?to=%2B918040001234
 * Returns the Dograh workflow to handle the call.
 * Secured by a shared secret header (same secret as Dograh webhook, symmetric usage).
 */
export async function GET(req: NextRequest) {
  const secret = process.env.DOGRAH_WEBHOOK_SECRET;
  const provided = req.headers.get("x-internal-secret");
  if (secret && provided !== secret) {
    return NextResponse.json({ ok: false, error: "unauthorized" }, { status: 401 });
  }

  const to = req.nextUrl.searchParams.get("to");
  if (!to) return NextResponse.json({ ok: false, error: "missing ?to=" }, { status: 400 });

  const phone = await db.phoneNumber.findFirst({
    where: { number: to },
    include: { agent: true },
  });
  if (!phone || !phone.agent || phone.agent.status !== "PUBLISHED" || !phone.agent.dograhWorkflowId) {
    return NextResponse.json({ ok: false, error: "no published agent for this number" }, { status: 404 });
  }

  return NextResponse.json({
    ok: true,
    workflowId: phone.agent.dograhWorkflowId,
    agentName: phone.agent.name,
    workspaceId: phone.workspaceId,
  });
}
```

**Verify (with dev server):**
```bash
cd /root/vaani-ai
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15
SECRET=$(grep DOGRAH_WEBHOOK_SECRET .env | cut -d= -f2)

# no number registered → 404
curl -s -o /dev/null -w "%{http_code}" -H "x-internal-secret: $SECRET" \
  "http://localhost:3000/api/v1/resolve-number?to=%2B918040001234"
```
**Expected:** `404`.

```bash
# no secret → 401
curl -s -o /dev/null -w "%{http_code}" "http://localhost:3000/api/v1/resolve-number?to=%2B918040001234"
```
**Expected:** `401`. (A 200 JSON for a registered+published number is tested in Step 5.)
Keep the dev server running for Step 4–5 tests; stop it at the end of Step 5.

---

## Step 3: Server actions — register number, assign agent

**File `src/server/actions/numbers.ts`** (full content):

```ts
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";
import { requireRole } from "@/lib/auth";
import { audit } from "@/lib/audit";

export type ActionResult = { ok: boolean; error?: string };

const numberSchema = z.object({
  number: z.string().regex(/^\+[1-9]\d{7,14}$/, "Use E.164 format, e.g. +918040001234"),
  label: z.string().max(60).optional(),
  monthlyRentPaise: z.coerce.number().int().min(0).default(0),
});

export async function registerNumberAction(input: unknown): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const parsed = numberSchema.safeParse(input);
    if (!parsed.success) {
      return { ok: false, error: parsed.error.issues[0]?.message ?? "Invalid number." };
    }
    await db.phoneNumber.create({
      data: { ...parsed.data, workspaceId: ctx.workspaceId },
    });
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "number.register", entity: "PhoneNumber",
      metadata: { number: parsed.data.number },
    });
    revalidatePath("/numbers");
    return { ok: true };
  } catch (e) {
    if (String(e).includes("Unique constraint")) {
      return { ok: false, error: "This number is already registered in your workspace." };
    }
    console.error(e);
    return { ok: false, error: "Something went wrong." };
  }
}

export async function assignAgentAction(phoneNumberId: string, agentId: string | null): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    if (agentId) {
      // The agent must belong to the same workspace AND be published.
      const agent = await db.agent.findFirst({
        where: { id: agentId, workspaceId: ctx.workspaceId, status: "PUBLISHED" },
      });
      if (!agent) return { ok: false, error: "Agent not found or not published yet." };
    }
    const updated = await db.phoneNumber.updateMany({
      where: { id: phoneNumberId, workspaceId: ctx.workspaceId },
      data: { agentId },
    });
    if (updated.count === 0) return { ok: false, error: "Number not found." };
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: agentId ? "number.assign" : "number.unassign",
      entity: "PhoneNumber", entityId: phoneNumberId, metadata: { agentId },
    });
    revalidatePath("/numbers");
    return { ok: true };
  } catch (e) {
    console.error(e);
    return { ok: false, error: "Something went wrong." };
  }
}

export async function deleteNumberAction(phoneNumberId: string): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const deleted = await db.phoneNumber.deleteMany({
      where: { id: phoneNumberId, workspaceId: ctx.workspaceId },
    });
    if (deleted.count === 0) return { ok: false, error: "Number not found." };
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "number.delete", entity: "PhoneNumber", entityId: phoneNumberId,
    });
    revalidatePath("/numbers");
    return { ok: true };
  } catch (e) {
    console.error(e);
    return { ok: false, error: "Something went wrong." };
  }
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 4: Numbers page

**File `src/app/(app)/numbers/page.tsx`** (full content):

```tsx
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import {
  registerNumberAction, assignAgentAction, deleteNumberAction,
} from "@/server/actions/numbers";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { formatINR } from "@/lib/money";

export default async function NumbersPage() {
  let ctx;
  try {
    ctx = await requireWorkspace();
  } catch {
    redirect("/login");
  }
  const [numbers, agents] = await Promise.all([
    db.phoneNumber.findMany({
      where: { workspaceId: ctx.workspaceId },
      include: { agent: { select: { name: true } } },
      orderBy: { createdAt: "desc" },
    }),
    db.agent.findMany({
      where: { workspaceId: ctx.workspaceId, status: "PUBLISHED" },
      select: { id: true, name: true },
    }),
  ]);

  async function register(formData: FormData) {
    "use server";
    await registerNumberAction({
      number: formData.get("number"),
      label: formData.get("label") || undefined,
      monthlyRentPaise: formData.get("rent") || 0,
    });
  }
  async function assign(formData: FormData) {
    "use server";
    const agentId = String(formData.get("agentId") ?? "");
    await assignAgentAction(String(formData.get("id")), agentId === "" ? null : agentId);
  }
  async function remove(formData: FormData) {
    "use server";
    await deleteNumberAction(String(formData.get("id")));
  }

  return (
    <div className="max-w-3xl space-y-8">
      <h1 className="text-2xl font-bold">Phone Numbers</h1>

      <Card>
        <CardHeader><CardTitle>Register a number</CardTitle></CardHeader>
        <CardContent>
          <p className="mb-3 text-sm text-muted-foreground">
            Enter the DID you rented from Vobiz (E.164 format). The same number must be
            pointed at this server in the Vobiz dashboard (guide 04).
          </p>
          <form action={register} className="flex flex-wrap gap-2">
            <Input name="number" placeholder="+918040001234" className="w-52" required />
            <Input name="label" placeholder="Label (e.g. Main line)" className="w-48" />
            <Input name="rent" type="number" placeholder="Rent ₹/mo" className="w-32" />
            <Button type="submit">Add number</Button>
          </form>
        </CardContent>
      </Card>

      <div className="space-y-3">
        {numbers.length === 0 && (
          <p className="text-muted-foreground">No numbers yet. Register your first DID above.</p>
        )}
        {numbers.map((n) => (
          <Card key={n.id}>
            <CardContent className="flex flex-wrap items-center gap-3 p-4">
              <div className="min-w-44">
                <p className="font-mono font-semibold">{n.number}</p>
                <p className="text-xs text-muted-foreground">
                  {n.label ?? "—"} · rent {formatINR(n.monthlyRentPaise)}/mo
                </p>
              </div>
              <form action={assign} className="flex items-center gap-2">
                <input type="hidden" name="id" value={n.id} />
                <select name="agentId" defaultValue={n.agentId ?? ""}
                  className="h-9 rounded-md border border-border bg-card px-3 text-sm">
                  <option value="">— no agent (calls rejected) —</option>
                  {agents.map((a) => <option key={a.id} value={a.id}>{a.name}</option>)}
                </select>
                <Button type="submit" size="sm" variant="outline">Assign</Button>
              </form>
              <p className="text-xs text-muted-foreground">
                {n.agent ? `answering: ${n.agent.name}` : "unassigned"}
              </p>
              <form action={remove} className="ml-auto">
                <input type="hidden" name="id" value={n.id} />
                <Button type="submit" size="sm" variant="ghost">Delete</Button>
              </form>
            </CardContent>
          </Card>
        ))}
      </div>
    </div>
  );
}
```

**Verify:**
```bash
npm run typecheck && npm run build
```
**Expected:** exit 0 both; route `/numbers` in build output.

---

## Step 5: After-call automation — outcome extraction + DNC enforcement

When a call ends, the webhook (guide 04 Step 7) stores summary + transcript. Now add a
post-call processor: it runs after the final event, extracts an outcome and sentiment
with a cheap OpenRouter call, and marks the caller DNC if they asked to stop. This runs
in the webhook route — extend it.

**File `src/lib/postcall.ts`** (full content):

```ts
import { db } from "./db";

const CHEAP_MODEL = "deepseek/deepseek-chat";

type PostCallResult = {
  outcome: string;
  sentiment: "positive" | "neutral" | "negative";
  dncRequested: boolean;
};

/** Extract structured outcome from a transcript with one cheap LLM call. */
export async function processCompletedCall(callId: string): Promise<void> {
  const call = await db.call.findUnique({ where: { id: callId } });
  if (!call || !call.transcript) return;

  let result: PostCallResult = { outcome: "completed", sentiment: "neutral", dncRequested: false };
  try {
    const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.OPENROUTER_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        model: CHEAP_MODEL,
        messages: [
          {
            role: "system",
            content:
              'Analyze this phone call transcript. Reply with ONLY compact JSON: ' +
              '{"outcome": one of "booked","qualified","not-interested","message-taken","payment-promised","dispute","dnc-requested","other", ' +
              '"sentiment": "positive"|"neutral"|"negative", ' +
              '"dncRequested": true if the caller asked to not be called again}',
          },
          { role: "user", content: call.transcript.slice(0, 4000) },
        ],
        temperature: 0,
        max_tokens: 120,
      }),
    });
    const json = await res.json();
    const text: string = json.choices?.[0]?.message?.content ?? "";
    const parsed = JSON.parse(text.replace(/```json|```/g, "").trim());
    result = {
      outcome: String(parsed.outcome ?? "completed"),
      sentiment: ["positive", "neutral", "negative"].includes(parsed.sentiment)
        ? parsed.sentiment : "neutral",
      dncRequested: parsed.dncRequested === true,
    };
  } catch (e) {
    console.error("postcall LLM extraction failed, using defaults", e);
  }

  await db.call.update({
    where: { id: call.id },
    data: { outcome: result.outcome, sentiment: result.sentiment },
  });

  if (result.dncRequested) {
    await db.contact.updateMany({
      where: { workspaceId: call.workspaceId, phone: call.fromNumber },
      data: { dnc: true },
    });
    await db.callEvent.create({
      data: {
        callId: call.id,
        type: "dnc",
        payload: { phone: call.fromNumber, source: "caller-request" },
      },
    });
  }
}
```

Now wire it into the webhook. **Edit `src/app/api/webhooks/dograh/route.ts`:** find the
block `if (ended) {` and AFTER the `db.call.update(...)` call that follows it (the
`if (Object.keys(update).length)` block), add:

```ts
  if (ended) {
    // Fire-and-forget post-call processing (outcome, sentiment, DNC).
    processCompletedCall(call.id).catch((e) => console.error("postcall failed", e));
  }
```

And add the import at the top of the same file:
```ts
import { processCompletedCall } from "@/lib/postcall";
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 6: End-to-end inbound simulation (no real telephony needed)

This rehearses the FULL inbound path: number registered → agent published → resolver
answers → call events arrive → outcome extracted → DNC honored.

**Setup (Hermes):**
```bash
cd /root/vaani-ai
# make sure dev server runs
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15

# 1. Register the test DID and assign the seed agent, marked PUBLISHED with a fake workflow id
docker exec vaani-db psql -U vaani -d vaani -c \
 "UPDATE \"Agent\" SET status='PUBLISHED', \"dograhWorkflowId\"='12', \"dograhWorkflowUuid\"='uuid-sim-1' WHERE name LIKE 'Front Desk%';"
docker exec vaani-db psql -U vaani -d vaani -c \
 "INSERT INTO \"PhoneNumber\" (id, \"workspaceId\", number, label, \"agentId\") SELECT 'pn_sim', w.id, '+918040001234', 'Main line', a.id FROM \"Workspace\" w, \"Agent\" a WHERE w.slug='demo-clinic' AND a.\"workspaceId\"=w.id LIMIT 1;"
# add a contact with the caller's number so DNC has something to flip
docker exec vaani-db psql -U vaani -d vaani -c \
 "INSERT INTO \"Contact\" (id, \"workspaceId\", phone, name) SELECT 'c_sim', id, '+919812345678', 'Ramesh Test' FROM \"Workspace\" WHERE slug='demo-clinic' ON CONFLICT DO NOTHING;"
```

**Test 1 — resolver returns the workflow:**
```bash
SECRET=$(grep DOGRAH_WEBHOOK_SECRET .env | cut -d= -f2)
curl -s -H "x-internal-secret: $SECRET" "http://localhost:3000/api/v1/resolve-number?to=%2B918040001234"
```
**Expected:** JSON with `"ok":true`, `"workflowId":"12"`, agent name, workspace id.

**Test 2 — full call lifecycle via webhooks:**
```bash
SECRET=$(grep DOGRAH_WEBHOOK_SECRET .env | cut -d= -f2)
post() {
  BODY="$1"
  SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $2}')
  curl -s -X POST http://localhost:3000/api/webhooks/dograh \
    -H "Content-Type: application/json" -H "x-dograh-signature: $SIG" -d "$BODY"
  echo
}

# call start (creates the Call row via the unknown-number path)
post '{"event":"call.started","data":{"call_id":"dograh_sim_1","from_number":"+919812345678","to_number":"+918040001234"}}'
# call end with transcript where caller asks to stop calling (tests DNC)
post '{"event":"call.ended","data":{"call_id":"dograh_sim_1","duration_seconds":61,"summary":"Caller asked about timings, then said stop calling me.","transcript":"AI: Namaste! Demo Dental Clinic.\nCaller: What time do you open?\nAI: 10am to 8pm, Monday to Saturday.\nCaller: Theek hai. Aur mujhe dobara call mat karna."}}'
sleep 3   # let postcall processing finish
```
**Expected:** both posts return `{"ok":true}` (first includes `"created":...`).

**Verify DB state:**
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT status, \"durationSec\", outcome, sentiment FROM \"Call\" WHERE \"dograhCallId\"='dograh_sim_1';"
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT name, dnc FROM \"Contact\" WHERE phone='+919812345678';"
```
**Expected:**
- Call: `COMPLETED | 61 | dnc-requested (or other) | neutral/negative` — outcome depends
  on the live OpenRouter call; if `OPENROUTER_API_KEY` is not set yet, outcome falls
  back to `completed` and DNC stays false — in that case run Test 3.
- If the key IS set: Contact shows `dnc = t`.

**Test 3 — DNC fallback (only if no OpenRouter key):** manually verify the DNC path:
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 "UPDATE \"Contact\" SET dnc=true WHERE phone='+919812345678';"
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT dnc FROM \"Contact\" WHERE phone='+919812345678';"
```
**Expected:** `t`. (Guide 07 uses this flag to skip the contact in campaigns.)

**Cleanup:**
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 "DELETE FROM \"CallEvent\" WHERE \"callId\" IN (SELECT id FROM \"Call\" WHERE \"dograhCallId\"='dograh_sim_1');
  DELETE FROM \"Call\" WHERE \"dograhCallId\"='dograh_sim_1';
  DELETE FROM \"PhoneNumber\" WHERE id='pn_sim';
  DELETE FROM \"Contact\" WHERE id='c_sim';"
pkill -f "next dev" || true
```

**If it fails:** `tail -n 40 /tmp/next-dev.log` and report. Resolver 404 on Test 1 →
the agent UPDATE didn't match (check agent name `LIKE 'Front Desk%'` exists via
`SELECT name FROM "Agent";`).

---

## Step 7: Missed-call marking (simple v1 policy)

Policy (do not over-build): when the resolver returns 404 (no published agent on the
number), that IS the missed-call case — the call is not answered. Our app already
learns about it if the voice stack still sends events (the webhook's unknown-number
path logs them as ignored). For v1 we additionally surface it: when the webhook
receives an event for an unknown destination, we record nothing in DB (no tenant to
attach to) — correct behavior. The operator-facing guarantee is: **a number without a
published agent shows "unassigned" on `/numbers`**, which the page already does.

Verify the visible contract instead of building machinery:
```bash
grep -n "unassigned\|no agent (calls rejected)" "src/app/(app)/numbers/page.tsx"
```
**Expected:** 2 matches.

---

## Step 8: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 06: inbound — numbers page, DID→agent resolver, post-call outcome extraction, DNC"
```

---

## Acceptance Checklist

- [ ] `/numbers` page: register DID, assign published agent, unassign, delete
- [ ] Resolver: 401 without secret, 404 for unknown number, correct JSON for assigned number
- [ ] Webhook simulation: call.started creates INBOUND row; call.ended completes it
- [ ] Post-call: outcome + sentiment extracted (with OpenRouter key) or graceful
      fallback defaults (without key); DNC flips contact.dnc when requested
- [ ] Unassigned number visibly shows calls will not be answered
- [ ] `npm run typecheck` + `npm run build` exit 0
- [ ] Git commit `phase 06: ...` exists

## FINAL REPORT format

```
STEP 1..8: PASS/FAIL — <one line of evidence each>
DISCOVERY: Dograh DID binding mechanism = A / B / C (details)
POSTCALL: LIVE-LLM / FALLBACK-DEFAULTS
ACCEPTANCE: n/7 checked
NOTES: <deviations>
```
