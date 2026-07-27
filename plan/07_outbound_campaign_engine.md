# 07 — Outbound Campaign Engine (AI Telecaller)

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/07_outbound_campaign_engine.md` exactly. Create files with the
> EXACT contents shown. Run every Verify, compare with Expected, max 2 fix attempts,
> then STOP and report. Tenant rule: every query through `requireWorkspace()`. Never
> spend real telephony money in tests — use the DRY_RUN path exactly as described. End
> with the FINAL REPORT.
> ---

---

## Goal

Upload a CSV of contacts → create a campaign (pick agent + list + pacing) → **Start** →
a background worker dials contacts through Dograh/Vobiz with per-minute pacing, calling
windows, retry logic, and DNC skipping → live per-contact status on the campaign page →
campaign auto-completes.

**Safety design (do not change):** the worker supports `CAMPAIGN_DRY_RUN=true` (default
in `.env.example` for dev) which simulates dial results instead of calling Dograh. ALL
tests in this guide run in dry-run. Real dialing is one env flip, done by the operator
in production (guide 12).

**Time estimate:** 4 hours. **Prerequisites:** guides 01–06 green, Redis container up.

---

## Architecture (context — do not code from this section)

Two BullMQ queues on Redis:
- `campaign-scheduler` — one repeatable job per RUNNING campaign (every 30s): finds
  contacts that are due (PENDING, or RETRY_SCHEDULED with `nextAttemptAt <= now`),
  respects calling window + pacing, enqueues `dial` jobs.
- `campaign-dialer` — one job per contact attempt: marks DIALING, calls Dograh (or
  simulates in dry-run), records result, schedules retry or completes.

**Why our own engine when Dograh has a campaigns API?** Dograh campaigns dial a CSV
for one org. We need per-tenant pacing, DNC enforcement at dial time, retry policies,
live per-contact state in OUR dashboard, and per-call wallet billing — none of which
Dograh's engine knows about. So our worker owns campaign state and places individual
calls through Dograh's exact trigger contract:
`POST /api/v1/public/agent/workflow/{workflow_uuid}` with
`{ phone_number, initial_context }` → `{ status, workflow_run_id }` (verified against
Dograh's OpenAPI spec in guide 04).

Campaign state machine: DRAFT → SCHEDULED (optional) → RUNNING ⇄ PAUSED → COMPLETED /
CANCELLED. The worker only processes RUNNING campaigns. Campaign completes when no
PENDING/RETRY_SCHEDULED contacts remain.

---

## Step 1: Queue infrastructure

**File `src/lib/queue.ts`** (full content):

```ts
import { Queue, Worker, type Job } from "bullmq";
import IORedis from "ioredis";

const REDIS_URL = process.env.REDIS_URL ?? "redis://localhost:6379";

export function createRedisConnection() {
  return new IORedis(REDIS_URL, { maxRetriesPerRequest: null });
}

export const QUEUES = {
  scheduler: "campaign-scheduler",
  dialer: "campaign-dialer",
} as const;

export type SchedulerJobData = { campaignId: string };
export type DialJobData = {
  campaignId: string;
  campaignContactId: string;
  workspaceId: string;
};

let schedulerQueue: Queue<SchedulerJobData> | null = null;
let dialerQueue: Queue<DialJobData> | null = null;

export function getSchedulerQueue() {
  if (!schedulerQueue) {
    schedulerQueue = new Queue<SchedulerJobData>(QUEUES.scheduler, {
      connection: createRedisConnection(),
    });
  }
  return schedulerQueue;
}

export function getDialerQueue() {
  if (!dialerQueue) {
    dialerQueue = new Queue<DialJobData>(QUEUES.dialer, {
      connection: createRedisConnection(),
      defaultJobOptions: {
        attempts: 2, // job-level retry (infra failures), NOT contact retries
        backoff: { type: "exponential", delay: 5000 },
        removeOnComplete: 1000,
        removeOnFail: 5000,
      },
    });
  }
  return dialerQueue;
}

/** Start a 30s repeatable scheduler tick for a campaign. Idempotent. */
export async function ensureCampaignScheduler(campaignId: string) {
  await getSchedulerQueue().add(
    `tick-${campaignId}`,
    { campaignId },
    {
      repeat: { every: 30_000 },
      jobId: `scheduler-${campaignId}`, // dedupe key
      removeOnComplete: true,
      removeOnFail: 100,
    }
  );
}

export async function stopCampaignScheduler(campaignId: string) {
  const q = getSchedulerQueue();
  const repeatable = await q.getRepeatableJobs();
  for (const job of repeatable) {
    if (job.name === `tick-${campaignId}`) {
      await q.removeRepeatableByKey(job.key);
    }
  }
}

export { Worker, type Job };
```

Add to `.env` and `.env.example`:
```
# true = simulate dials (no Dograh, no cost). false = real calls.
CAMPAIGN_DRY_RUN=true
```
(`src/lib/queue.ts` does not read it — the worker does, Step 4.)

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 2: Contacts — CSV upload + list management

**File `src/server/actions/contacts.ts`** (full content):

```ts
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import Papa from "papaparse";
import { db } from "@/lib/db";
import { requireRole } from "@/lib/auth";
import { audit } from "@/lib/audit";

export type ActionResult = { ok: boolean; error?: string; imported?: number; skipped?: number; listId?: string };

const phoneRegex = /^\+[1-9]\d{7,14}$/;

/** Normalize common Indian formats to E.164: 9876543210 → +919876543210 */
export function normalizePhone(raw: string): string | null {
  const digits = raw.replace(/[^\d+]/g, "");
  if (phoneRegex.test(digits)) return digits;
  const onlyDigits = digits.replace(/\D/g, "");
  if (/^[6-9]\d{9}$/.test(onlyDigits)) return `+91${onlyDigits}`;
  if (/^91[6-9]\d{9}$/.test(onlyDigits)) return `+${onlyDigits}`;
  return null;
}

export async function importContactsAction(input: {
  listName: string;
  csvText: string;
}): Promise<ActionResult> {
  try {
    const ctx = await requireRole("MANAGER");
    const listName = z.string().min(2).max(80).parse(input.listName);

    const parsed = Papa.parse<Record<string, string>>(input.csvText, {
      header: true,
      skipEmptyLines: true,
      transformHeader: (h) => h.trim().toLowerCase(),
    });
    if (parsed.data.length === 0) return { ok: false, error: "CSV has no data rows." };
    if (parsed.data.length > 10_000) return { ok: false, error: "Max 10,000 rows per upload." };

    const list = await db.contactList.create({
      data: { workspaceId: ctx.workspaceId, name: listName },
    });

    let imported = 0;
    let skipped = 0;
    for (const row of parsed.data) {
      const phone = normalizePhone(row.phone ?? row.mobile ?? row.number ?? "");
      if (!phone) { skipped++; continue; }
      const name = (row.name ?? "").trim() || null;
      const attributes: Record<string, string> = {};
      for (const [k, v] of Object.entries(row)) {
        if (!["phone", "mobile", "number", "name"].includes(k) && v) attributes[k] = v;
      }
      // Dedupe on (workspaceId, phone): existing contact is updated, not duplicated.
      await db.contact.upsert({
        where: { workspaceId_phone: { workspaceId: ctx.workspaceId, phone } },
        update: { name: name ?? undefined, listId: list.id, attributes },
        create: { workspaceId: ctx.workspaceId, listId: list.id, phone, name, attributes },
      });
      imported++;
    }

    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "contacts.import", entity: "ContactList", entityId: list.id,
      metadata: { imported, skipped, listName },
    });
    revalidatePath("/contacts");
    return { ok: true, imported, skipped, listId: list.id };
  } catch (e) {
    console.error(e);
    return { ok: false, error: "Import failed. Check the CSV format." };
  }
}

export async function toggleDncAction(contactId: string, dnc: boolean): Promise<ActionResult> {
  try {
    const ctx = await requireRole("MANAGER");
    const updated = await db.contact.updateMany({
      where: { id: contactId, workspaceId: ctx.workspaceId },
      data: { dnc },
    });
    if (updated.count === 0) return { ok: false, error: "Contact not found." };
    revalidatePath("/contacts");
    return { ok: true };
  } catch (e) {
    console.error(e);
    return { ok: false, error: "Something went wrong." };
  }
}
```

**File `src/app/(app)/contacts/page.tsx`** (full content):

```tsx
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { CsvUploader } from "./csv-uploader";
import { toggleDncAction } from "@/server/actions/contacts";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default async function ContactsPage({
  searchParams,
}: {
  searchParams: { list?: string };
}) {
  let ctx;
  try {
    ctx = await requireWorkspace();
  } catch {
    redirect("/login");
  }
  const [lists, contacts] = await Promise.all([
    db.contactList.findMany({
      where: { workspaceId: ctx.workspaceId },
      include: { _count: { select: { contacts: true } } },
      orderBy: { createdAt: "desc" },
    }),
    db.contact.findMany({
      where: {
        workspaceId: ctx.workspaceId,
        ...(searchParams.list ? { listId: searchParams.list } : {}),
      },
      orderBy: { createdAt: "desc" },
      take: 200,
    }),
  ]);

  async function toggleDnc(formData: FormData) {
    "use server";
    await toggleDncAction(String(formData.get("id")), formData.get("dnc") === "true");
  }

  return (
    <div className="space-y-8">
      <h1 className="text-2xl font-bold">Contacts</h1>

      <CsvUploader />

      <section>
        <h2 className="mb-3 text-lg font-semibold">Lists</h2>
        <div className="flex flex-wrap gap-2">
          {lists.map((l) => (
            <a key={l.id} href={`/contacts?list=${l.id}`}
              className="rounded-full border px-3 py-1 text-sm hover:border-primary">
              {l.name} ({l._count.contacts})
            </a>
          ))}
          {lists.length === 0 && <p className="text-sm text-muted-foreground">No lists yet — upload a CSV.</p>}
        </div>
      </section>

      <Card>
        <CardHeader><CardTitle>{contacts.length} contacts (latest 200)</CardTitle></CardHeader>
        <CardContent className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="p-2">Phone</th><th className="p-2">Name</th>
                <th className="p-2">Attributes</th><th className="p-2">DNC</th><th className="p-2"></th>
              </tr>
            </thead>
            <tbody>
              {contacts.map((c) => (
                <tr key={c.id} className="border-b last:border-0">
                  <td className="p-2 font-mono">{c.phone}</td>
                  <td className="p-2">{c.name ?? "—"}</td>
                  <td className="p-2 text-muted-foreground">
                    {c.attributes ? Object.entries(c.attributes as Record<string, string>).map(([k, v]) => `${k}: ${v}`).join(", ") : "—"}
                  </td>
                  <td className="p-2">{c.dnc ? <span className="text-red-400">DNC</span> : "—"}</td>
                  <td className="p-2">
                    <form action={toggleDnc}>
                      <input type="hidden" name="id" value={c.id} />
                      <input type="hidden" name="dnc" value={String(!c.dnc)} />
                      <Button size="sm" variant="ghost">{c.dnc ? "Allow calls" : "Mark DNC"}</Button>
                    </form>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </CardContent>
      </Card>
    </div>
  );
}
```

**File `src/app/(app)/contacts/csv-uploader.tsx`** (client component, full content):

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { importContactsAction } from "@/server/actions/contacts";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export function CsvUploader() {
  const router = useRouter();
  const [busy, setBusy] = useState(false);
  const [result, setResult] = useState<string | null>(null);
  const [error, setError] = useState<string | null>(null);

  async function onSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    setBusy(true); setError(null); setResult(null);
    const form = e.currentTarget;
    const data = new FormData(form);
    const file = data.get("csv") as File | null;
    const listName = String(data.get("listName") ?? "");
    if (!file || file.size === 0) { setBusy(false); return setError("Choose a CSV file."); }
    if (file.size > 2 * 1024 * 1024) { setBusy(false); return setError("Max 2 MB CSV."); }
    const csvText = await file.text();
    const res = await importContactsAction({ listName, csvText });
    setBusy(false);
    if (!res.ok) return setError(res.error ?? "Import failed.");
    setResult(`Imported ${res.imported} contacts (${res.skipped} skipped — bad phone format).`);
    form.reset();
    router.refresh();
  }

  return (
    <Card>
      <CardHeader><CardTitle>Upload CSV</CardTitle></CardHeader>
      <CardContent>
        <p className="mb-3 text-sm text-muted-foreground">
          Required column: <code>phone</code> (or <code>mobile</code>). Optional:{" "}
          <code>name</code> + any extra columns (they become call personalization
          variables). Indian 10-digit mobiles are auto-converted to +91.
        </p>
        <form onSubmit={onSubmit} className="flex flex-wrap items-center gap-2">
          <Input name="listName" placeholder="List name (e.g. July leads)" className="w-56" required />
          <input name="csv" type="file" accept=".csv,text/csv" required className="text-sm" />
          <Button type="submit" disabled={busy}>{busy ? "Importing…" : "Import"}</Button>
        </form>
        {error && <p className="mt-2 text-sm text-red-400">{error}</p>}
        {result && <p className="mt-2 text-sm text-green-400">{result}</p>}
      </CardContent>
    </Card>
  );
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

**CSV import test (Hermes, with dev server):**
```bash
cat > /tmp/test-contacts.csv <<'EOF'
phone,name,city,loan_amount
9876543210,Ravi Kumar,Pune,45000
+919812345671,Sunita Sharma,Jaipur,
bad-row,,,
08023456789,Landline Person,Bengaluru,12000
EOF
```
Browser test (operator): login → `/contacts` → upload this file as list "Test July" →
**Expected:** green message `Imported 3 contacts (1 skipped — bad phone format).`
- `9876543210` becomes `+919876543210`; the landline `080...` is skipped as invalid
  (3 imported includes only valid mobiles — if 2 import and 2 skip, the landline
  regex rejected it, also acceptable; report actual numbers).
- The list chip "Test July (3)" appears; attributes column shows city/loan_amount.

**If it fails:** dev log `tail -n 30 /tmp/next-dev.log`; common issue: `papaparse`
import — confirm version 5.4.1 installed (guide 01 Step 8).

---

## Step 3: Campaign CRUD + control actions

**File `src/server/actions/campaigns.ts`** (full content):

```ts
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";
import { requireRole } from "@/lib/auth";
import { audit } from "@/lib/audit";
import { ensureCampaignScheduler, stopCampaignScheduler } from "@/lib/queue";

export type ActionResult = { ok: boolean; error?: string; id?: string };

const campaignSchema = z.object({
  name: z.string().min(2).max(80),
  agentId: z.string().min(1),
  listId: z.string().min(1),
  callsPerMinute: z.coerce.number().int().min(1).max(60),
  maxAttempts: z.coerce.number().int().min(1).max(5),
  retryDelayMin: z.coerce.number().int().min(5).max(1440),
  callingWindowStart: z.string().regex(/^\d{2}:\d{2}$/),
  callingWindowEnd: z.string().regex(/^\d{2}:\d{2}$/),
});

export async function createCampaignAction(input: unknown): Promise<ActionResult> {
  try {
    const ctx = await requireRole("MANAGER");
    const parsed = campaignSchema.safeParse(input);
    if (!parsed.success) return { ok: false, error: "Check the campaign fields." };
    const d = parsed.data;

    // Both agent and list must belong to this workspace; agent must be PUBLISHED.
    const [agent, list] = await Promise.all([
      db.agent.findFirst({ where: { id: d.agentId, workspaceId: ctx.workspaceId, status: "PUBLISHED" } }),
      db.contactList.findFirst({ where: { id: d.listId, workspaceId: ctx.workspaceId } }),
    ]);
    if (!agent) return { ok: false, error: "Pick a PUBLISHED agent (publish it on the Agents page first)." };
    if (!list) return { ok: false, error: "Contact list not found." };

    const campaign = await db.$transaction(async (tx) => {
      const campaign = await tx.campaign.create({
        data: { ...d, workspaceId: ctx.workspaceId, status: "DRAFT" },
      });
      // Snapshot list members into CampaignContact rows (skip DNC at snapshot time).
      const contacts = await tx.contact.findMany({
        where: { workspaceId: ctx.workspaceId, listId: d.listId },
        select: { id: true, dnc: true },
      });
      await tx.campaignContact.createMany({
        data: contacts.map((c) => ({
          campaignId: campaign.id,
          contactId: c.id,
          status: c.dnc ? "SKIPPED_DNC" as const : "PENDING" as const,
        })),
      });
      return campaign;
    });

    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "campaign.create", entity: "Campaign", entityId: campaign.id,
      metadata: { name: campaign.name },
    });
    revalidatePath("/campaigns");
    return { ok: true, id: campaign.id };
  } catch (e) {
    console.error(e);
    return { ok: false, error: "Could not create campaign." };
  }
}

async function setStatus(campaignId: string, from: string[], to: "RUNNING" | "PAUSED" | "CANCELLED", action: string) {
  const ctx = await requireRole("MANAGER");
  const updated = await db.campaign.updateMany({
    where: { id: campaignId, workspaceId: ctx.workspaceId, status: { in: from as never[] } },
    data: {
      status: to,
      ...(to === "RUNNING" ? { startedAt: new Date() } : {}),
      ...(to === "CANCELLED" ? { finishedAt: new Date() } : {}),
    },
  });
  if (updated.count === 0) return { ok: false, error: `Campaign cannot be ${action} from its current state.` };

  if (to === "RUNNING") await ensureCampaignScheduler(campaignId);
  else await stopCampaignScheduler(campaignId);

  await audit({
    workspaceId: ctx.workspaceId, userId: ctx.user.id,
    action: `campaign.${action}`, entity: "Campaign", entityId: campaignId,
  });
  revalidatePath("/campaigns");
  revalidatePath(`/campaigns/${campaignId}`);
  return { ok: true };
}

export async function startCampaignAction(id: string): Promise<ActionResult> {
  try { return await setStatus(id, ["DRAFT", "PAUSED", "SCHEDULED"], "RUNNING", "start"); }
  catch (e) { console.error(e); return { ok: false, error: "Something went wrong." }; }
}

export async function pauseCampaignAction(id: string): Promise<ActionResult> {
  try { return await setStatus(id, ["RUNNING"], "PAUSED", "pause"); }
  catch (e) { console.error(e); return { ok: false, error: "Something went wrong." }; }
}

export async function cancelCampaignAction(id: string): Promise<ActionResult> {
  try { return await setStatus(id, ["DRAFT", "RUNNING", "PAUSED", "SCHEDULED"], "CANCELLED", "cancel"); }
  catch (e) { console.error(e); return { ok: false, error: "Something went wrong." }; }
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 4: The worker (campaign dialer process)

**File `src/worker/index.ts`** (full content):

```ts
/**
 * Campaign worker. Run with: npm run worker
 * Processes: scheduler ticks (pick due contacts) + dial jobs (place one call).
 * CAMPAIGN_DRY_RUN=true simulates dial outcomes — no Dograh, no cost.
 */
import { Worker, type Job } from "bullmq";
import { PrismaClient, type Campaign, type CampaignContact, type Contact } from "@prisma/client";
import { createRedisConnection, QUEUES, getDialerQueue, stopCampaignScheduler } from "../lib/queue";
import type { SchedulerJobData, DialJobData } from "../lib/queue";
import { dograhTriggerCall } from "../lib/dograh";

const db = new PrismaClient();
const DRY_RUN = process.env.CAMPAIGN_DRY_RUN !== "false"; // default true — safe
const log = (...a: unknown[]) => console.log(new Date().toISOString(), ...a);

function withinCallingWindow(c: Campaign): boolean {
  const now = new Date();
  const hhmm = `${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}`;
  return hhmm >= c.callingWindowStart && hhmm <= c.callingWindowEnd;
}

/** Simulated outcome distribution for dry-run: 70% completed, 20% no-answer, 10% busy. */
function simulateResult(): "completed" | "no-answer" | "busy" {
  const r = Math.random();
  if (r < 0.7) return "completed";
  if (r < 0.9) return "no-answer";
  return "busy";
}

async function schedulerTick(job: Job<SchedulerJobData>) {
  const { campaignId } = job.data;
  const campaign = await db.campaign.findUnique({ where: { id: campaignId } });
  if (!campaign || campaign.status !== "RUNNING") {
    await stopCampaignScheduler(campaignId);
    return;
  }
  if (!withinCallingWindow(campaign)) {
    log(`[scheduler] ${campaign.name}: outside calling window, idle`);
    return;
  }

  // Pacing: how many dials per 30s tick.
  const batchSize = Math.max(1, Math.floor(campaign.callsPerMinute / 2));
  const now = new Date();

  const due = await db.campaignContact.findMany({
    where: {
      campaignId,
      OR: [
        { status: "PENDING" },
        { status: "RETRY_SCHEDULED", nextAttemptAt: { lte: now } },
      ],
    },
    take: batchSize,
    orderBy: { updatedAt: "asc" },
  });

  if (due.length === 0) {
    // Nothing left to dial → complete the campaign.
    const remaining = await db.campaignContact.count({
      where: { campaignId, status: { in: ["PENDING", "RETRY_SCHEDULED", "DIALING"] } },
    });
    if (remaining === 0) {
      await db.campaign.update({
        where: { id: campaignId },
        data: { status: "COMPLETED", finishedAt: new Date() },
      });
      await stopCampaignScheduler(campaignId);
      log(`[scheduler] ${campaign.name}: COMPLETED`);
    }
    return;
  }

  for (const cc of due) {
    // Claim the row atomically-ish: only enqueue if we flipped it to DIALING.
    const claimed = await db.campaignContact.updateMany({
      where: { id: cc.id, status: cc.status }, // optimistic: status unchanged since read
      data: { status: "DIALING" },
    });
    if (claimed.count === 1) {
      await getDialerQueue().add(`dial-${cc.id}-${Date.now()}`, {
        campaignId,
        campaignContactId: cc.id,
        workspaceId: campaign.workspaceId,
      });
    }
  }
  log(`[scheduler] ${campaign.name}: enqueued ${due.length} dial(s)`);
}

async function dialJob(job: Job<DialJobData>) {
  const { campaignContactId } = job.data;
  const cc = await db.campaignContact.findUnique({
    where: { id: campaignContactId },
    include: { contact: true, campaign: { include: { agent: true } } },
  });
  if (!cc) return;
  const { campaign, contact } = cc;

  // Re-check DNC at dial time (contact may have been marked after snapshot).
  if (contact.dnc) {
    await db.campaignContact.update({ where: { id: cc.id }, data: { status: "SKIPPED_DNC" } });
    log(`[dial] ${contact.phone}: DNC skip`);
    return;
  }

  let result: "completed" | "no-answer" | "busy";
  if (DRY_RUN) {
    result = simulateResult();
  } else {
    try {
      if (!campaign.agent.dograhWorkflowUuid || !campaign.agent.dograhWorkflowId) {
        throw new Error("agent not published (missing Dograh ids)");
      }
      // Exact Dograh contract: POST /api/v1/public/agent/workflow/{workflow_uuid}
      // body { phone_number, initial_context } → { status, workflow_run_id }.
      const run = await dograhTriggerCall(campaign.agent.dograhWorkflowUuid, {
        phoneNumber: contact.phone,
        initialContext: {
          name: contact.name ?? "",
          ...(contact.attributes as Record<string, string> | null ?? {}),
        },
      });
      // Create our CDR row immediately; the workflow's webhook node syncs results.
      // dograhCallId = "<numeric workflow_id>:<workflow_run_id>" so we can later
      // fetch the run via GET /api/v1/workflow/{id}/runs/{run_id}.
      await db.call.create({
        data: {
          workspaceId: campaign.workspaceId,
          dograhCallId: `${campaign.agent.dograhWorkflowId}:${run.workflow_run_id}`,
          direction: "OUTBOUND",
          status: "RINGING",
          fromNumber: "campaign",
          toNumber: contact.phone,
          agentId: campaign.agentId,
          campaignId: campaign.id,
        },
      });
      result = "completed"; // call placed; final outcome arrives via webhook
    } catch (e) {
      console.error("[dial] dograh error", e);
      result = "busy"; // treat infra failure as retryable
    }
  }

  const attempts = cc.attempts + 1;
  const finalNoRetry = attempts >= campaign.maxAttempts;
  const success = result === "completed";

  await db.campaignContact.update({
    where: { id: cc.id },
    data: {
      attempts,
      lastResult: result,
      status: success
        ? "COMPLETED"
        : finalNoRetry
          ? "FAILED"
          : "RETRY_SCHEDULED",
      nextAttemptAt:
        !success && !finalNoRetry
          ? new Date(Date.now() + campaign.retryDelayMin * 60_000)
          : null,
    },
  });
  log(`[dial] ${contact.phone}: ${result} (attempt ${attempts}/${campaign.maxAttempts})`);
}

async function main() {
  log(`worker starting (DRY_RUN=${DRY_RUN})`);
  const connection = createRedisConnection();

  new Worker<SchedulerJobData>(QUEUES.scheduler, schedulerTick, { connection, concurrency: 5 });
  new Worker<DialJobData>(QUEUES.dialer, dialJob, { connection, concurrency: 10 });

  log("worker ready — waiting for campaigns");
}

main().catch((e) => {
  console.error(e);
  process.exit(1);
});
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.
**If it fails:** `import type { ... }` issues — copy the file again exactly.

---

## Step 5: Campaign pages (list, new, detail with live status)

**File `src/app/(app)/campaigns/page.tsx`:**
```tsx
import Link from "next/link";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

const STATUS_STYLE: Record<string, string> = {
  DRAFT: "bg-yellow-500/10 text-yellow-400",
  SCHEDULED: "bg-blue-500/10 text-blue-400",
  RUNNING: "bg-green-500/10 text-green-400 animate-pulse",
  PAUSED: "bg-orange-500/10 text-orange-400",
  COMPLETED: "bg-muted text-muted-foreground",
  CANCELLED: "bg-red-500/10 text-red-400",
};

export default async function CampaignsPage() {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }
  const campaigns = await db.campaign.findMany({
    where: { workspaceId: ctx.workspaceId },
    include: {
      agent: { select: { name: true } },
      list: { select: { name: true } },
      _count: { select: { contacts: true } },
    },
    orderBy: { createdAt: "desc" },
  });

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Campaigns</h1>
        <Button asChild><Link href="/campaigns/new">New campaign</Link></Button>
      </div>
      {campaigns.length === 0 && (
        <p className="text-muted-foreground">No campaigns yet. Upload contacts, publish an agent, then launch.</p>
      )}
      <div className="grid gap-4 sm:grid-cols-2">
        {campaigns.map((c) => (
          <Link key={c.id} href={`/campaigns/${c.id}`}>
            <Card className="transition-colors hover:border-primary/50">
              <CardHeader>
                <div className="flex items-center justify-between">
                  <CardTitle className="text-base">{c.name}</CardTitle>
                  <span className={`rounded-full px-2 py-0.5 text-xs ${STATUS_STYLE[c.status]}`}>{c.status}</span>
                </div>
              </CardHeader>
              <CardContent className="text-sm text-muted-foreground">
                <p>Agent: {c.agent.name} · List: {c.list.name}</p>
                <p>{c._count.contacts} contacts · {c.callsPerMinute} calls/min</p>
              </CardContent>
            </Card>
          </Link>
        ))}
      </div>
    </div>
  );
}
```

**File `src/app/(app)/campaigns/new/page.tsx`:**
```tsx
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { createCampaignAction } from "@/server/actions/campaigns";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default async function NewCampaignPage() {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }
  const [agents, lists] = await Promise.all([
    db.agent.findMany({ where: { workspaceId: ctx.workspaceId, status: "PUBLISHED" }, select: { id: true, name: true } }),
    db.contactList.findMany({ where: { workspaceId: ctx.workspaceId }, include: { _count: { select: { contacts: true } } } }),
  ]);

  async function create(formData: FormData) {
    "use server";
    const res = await createCampaignAction({
      name: formData.get("name"),
      agentId: formData.get("agentId"),
      listId: formData.get("listId"),
      callsPerMinute: formData.get("callsPerMinute"),
      maxAttempts: formData.get("maxAttempts"),
      retryDelayMin: formData.get("retryDelayMin"),
      callingWindowStart: formData.get("callingWindowStart"),
      callingWindowEnd: formData.get("callingWindowEnd"),
    });
    if (res.ok && res.id) redirect(`/campaigns/${res.id}`);
  }

  return (
    <div className="max-w-xl space-y-6">
      <h1 className="text-2xl font-bold">New campaign</h1>
      {agents.length === 0 && (
        <p className="text-yellow-400">You need a PUBLISHED agent first (Agents → Publish).</p>
      )}
      <Card>
        <CardHeader><CardTitle>Configuration</CardTitle></CardHeader>
        <CardContent>
          <form action={create} className="space-y-4">
            <Input name="name" placeholder="Campaign name" required />
            <label className="block space-y-1">
              <span className="text-sm text-muted-foreground">Agent</span>
              <select name="agentId" required className="h-9 w-full rounded-md border border-border bg-card px-3 text-sm">
                {agents.map((a) => <option key={a.id} value={a.id}>{a.name}</option>)}
              </select>
            </label>
            <label className="block space-y-1">
              <span className="text-sm text-muted-foreground">Contact list</span>
              <select name="listId" required className="h-9 w-full rounded-md border border-border bg-card px-3 text-sm">
                {lists.map((l) => <option key={l.id} value={l.id}>{l.name} ({l._count.contacts})</option>)}
              </select>
            </label>
            <div className="grid grid-cols-2 gap-4">
              <label className="block space-y-1">
                <span className="text-sm text-muted-foreground">Calls/minute</span>
                <Input name="callsPerMinute" type="number" defaultValue={10} min={1} max={60} />
              </label>
              <label className="block space-y-1">
                <span className="text-sm text-muted-foreground">Max attempts</span>
                <Input name="maxAttempts" type="number" defaultValue={2} min={1} max={5} />
              </label>
              <label className="block space-y-1">
                <span className="text-sm text-muted-foreground">Retry delay (min)</span>
                <Input name="retryDelayMin" type="number" defaultValue={60} min={5} />
              </label>
              <div className="grid grid-cols-2 gap-2">
                <label className="block space-y-1">
                  <span className="text-sm text-muted-foreground">Window start</span>
                  <Input name="callingWindowStart" defaultValue="09:00" pattern="\d{2}:\d{2}" />
                </label>
                <label className="block space-y-1">
                  <span className="text-sm text-muted-foreground">Window end</span>
                  <Input name="callingWindowEnd" defaultValue="19:00" pattern="\d{2}:\d{2}" />
                </label>
              </div>
            </div>
            <Button type="submit">Create campaign</Button>
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

**File `src/app/(app)/campaigns/[id]/page.tsx`:**
```tsx
import { notFound, redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { startCampaignAction, pauseCampaignAction, cancelCampaignAction } from "@/server/actions/campaigns";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export const dynamic = "force-dynamic"; // always fresh status

export default async function CampaignDetailPage({ params }: { params: { id: string } }) {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }
  const campaign = await db.campaign.findFirst({
    where: { id: params.id, workspaceId: ctx.workspaceId },
    include: { agent: { select: { name: true } }, list: { select: { name: true } } },
  });
  if (!campaign) notFound();

  const stats = await db.campaignContact.groupBy({
    by: ["status"],
    where: { campaignId: campaign.id },
    _count: true,
  });
  const count = (s: string) => stats.find((x) => x.status === s)?._count ?? 0;
  const total = stats.reduce((a, x) => a + x._count, 0);
  const done = count("COMPLETED") + count("FAILED") + count("SKIPPED_DNC");
  const progress = total === 0 ? 0 : Math.round((done / total) * 100);

  const recent = await db.campaignContact.findMany({
    where: { campaignId: campaign.id },
    include: { contact: { select: { phone: true, name: true } } },
    orderBy: { updatedAt: "desc" },
    take: 25,
  });

  async function start() { "use server"; await startCampaignAction(campaign!.id); }
  async function pause() { "use server"; await pauseCampaignAction(campaign!.id); }
  async function cancel() { "use server"; await cancelCampaignAction(campaign!.id); }

  return (
    <div className="space-y-6">
      <div className="flex flex-wrap items-center gap-4">
        <h1 className="text-2xl font-bold">{campaign.name}</h1>
        <span className="rounded-full border px-3 py-1 text-sm">{campaign.status}</span>
        <div className="ml-auto flex gap-2">
          {["DRAFT", "PAUSED"].includes(campaign.status) && (
            <form action={start}><Button>▶ Start</Button></form>
          )}
          {campaign.status === "RUNNING" && (
            <form action={pause}><Button variant="outline">⏸ Pause</Button></form>
          )}
          {!["COMPLETED", "CANCELLED"].includes(campaign.status) && (
            <form action={cancel}><Button variant="destructive">Cancel</Button></form>
          )}
        </div>
      </div>

      <Card>
        <CardContent className="p-4">
          <div className="mb-2 flex justify-between text-sm text-muted-foreground">
            <span>Agent: {campaign.agent.name} · List: {campaign.list.name} · {campaign.callsPerMinute}/min · window {campaign.callingWindowStart}–{campaign.callingWindowEnd}</span>
            <span>{progress}%</span>
          </div>
          <div className="h-2 w-full rounded bg-muted">
            <div className="h-2 rounded bg-primary transition-all" style={{ width: `${progress}%` }} />
          </div>
          <div className="mt-3 grid grid-cols-3 gap-2 text-center text-sm sm:grid-cols-6">
            <div><p className="text-lg font-bold">{total}</p><p className="text-muted-foreground">total</p></div>
            <div><p className="text-lg font-bold text-yellow-400">{count("PENDING")}</p><p className="text-muted-foreground">pending</p></div>
            <div><p className="text-lg font-bold text-blue-400">{count("DIALING")}</p><p className="text-muted-foreground">dialing</p></div>
            <div><p className="text-lg font-bold text-green-400">{count("COMPLETED")}</p><p className="text-muted-foreground">completed</p></div>
            <div><p className="text-lg font-bold text-orange-400">{count("RETRY_SCHEDULED")}</p><p className="text-muted-foreground">retry</p></div>
            <div><p className="text-lg font-bold text-red-400">{count("FAILED") + count("SKIPPED_DNC")}</p><p className="text-muted-foreground">failed/dnc</p></div>
          </div>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Recent activity (refresh page to update)</CardTitle></CardHeader>
        <CardContent className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="p-2">Phone</th><th className="p-2">Name</th>
                <th className="p-2">Status</th><th className="p-2">Attempts</th><th className="p-2">Last result</th>
              </tr>
            </thead>
            <tbody>
              {recent.map((r) => (
                <tr key={r.id} className="border-b last:border-0">
                  <td className="p-2 font-mono">{r.contact.phone}</td>
                  <td className="p-2">{r.contact.name ?? "—"}</td>
                  <td className="p-2">{r.status}</td>
                  <td className="p-2">{r.attempts}</td>
                  <td className="p-2 text-muted-foreground">{r.lastResult ?? "—"}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </CardContent>
      </Card>
    </div>
  );
}
```

**Verify:**
```bash
npm run typecheck && npm run build
```
**Expected:** exit 0 both; routes `/campaigns`, `/campaigns/new`, `/campaigns/[id]`.

---

## Step 6: FULL dry-run campaign test (Hermes runs this end-to-end)

```bash
cd /root/vaani-ai
grep CAMPAIGN_DRY_RUN .env   # must be true (or unset → default true)

# seed a campaign-ready state: published agent + list with 5 contacts
docker exec vaani-db psql -U vaani -d vaani -c \
 "UPDATE \"Agent\" SET status='PUBLISHED', \"dograhWorkflowId\"='12', \"dograhWorkflowUuid\"='uuid-sim-1' WHERE \"workspaceId\"=(SELECT id FROM \"Workspace\" WHERE slug='demo-clinic');"

cat > /tmp/campaign-test.csv <<'EOF'
phone,name,city
9876500001,Asha,Delhi
9876500002,Bala,Mumbai
9876500003,Charan,Chennai
9876500004,Divya,Kolkata
9876500005,Eshan,Pune
EOF
```

**Operator (browser):** login → `/contacts` → import `campaign-test.csv` as list
"Dry-run test" → `/campaigns/new` → name "Dry-run blaster", pick the published agent
and "Dry-run test" list, calls/min **60**, max attempts **2**, retry delay **5**,
window **00:00–23:59** → Create.

**Hermes — start worker + campaign:**
```bash
cd /root/vaani-ai
(npm run dev > /tmp/next-dev.log 2>&1 &)
(npm run worker > /tmp/worker.log 2>&1 &)
sleep 12
```
**Operator (browser):** open the campaign → click **▶ Start**.

**Hermes — watch the machine work (over ~2 minutes):**
```bash
sleep 60
tail -n 20 /tmp/worker.log
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT status, count(*) FROM \"CampaignContact\" GROUP BY status ORDER BY 1;"
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT status, \"startedAt\" IS NOT NULL AS started FROM \"Campaign\" WHERE name='Dry-run blaster';"
```
**Expected:**
- worker log shows `enqueued N dial(s)` and per-contact `…: completed|no-answer|busy (attempt x/2)` lines.
- After ~60–90s: CampaignContact rows mostly COMPLETED, some RETRY_SCHEDULED (retries
  fire after 5 min — the campaign will COMPLETE after those run; you may also wait
  ~6 min and re-check to see retries fire and status become COMPLETED).
- Campaign status: RUNNING (then COMPLETED once retries drain).

**Verify UI (operator):** campaign page shows progress bar moving and the stats grid
changing on refresh; status pill pulses green while RUNNING.

**Pause test (operator):** while RUNNING click **⏸ Pause** → Hermes:
```bash
sleep 40 && tail -n 5 /tmp/worker.log
```
**Expected:** no new `enqueued` lines for this campaign after the pause (scheduler
self-removes). Then **▶ Start** again to resume.

**Cleanup:**
```bash
pkill -f "tsx src/worker" || true; pkill -f "next dev" || true
docker exec vaani-db psql -U vaani -d vaani -c \
 "DELETE FROM \"CampaignContact\" WHERE \"campaignId\" IN (SELECT id FROM \"Campaign\" WHERE name='Dry-run blaster');
  DELETE FROM \"Campaign\" WHERE name='Dry-run blaster';
  DELETE FROM \"Contact\" WHERE phone IN ('+919876500001','+919876500002','+919876500003','+919876500004','+919876500005');
  DELETE FROM \"ContactList\" WHERE name='Dry-run test';"
```

**If it fails:**
- worker log shows `ECONNREFUSED 6379` → `docker compose up -d redis`.
- nothing enqueued → campaign not RUNNING (check status), or outside calling window
  (the test uses 00:00–23:59 to avoid this), or scheduler not started (start action
  logs an audit row `campaign.start` — check AuditLog).

---

## Step 7: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 07: outbound engine — contacts CSV, campaigns, BullMQ worker with pacing/retries/DNC"
```

---

## Acceptance Checklist

- [ ] CSV import: E.164 normalization, invalid rows skipped, extra columns → attributes
- [ ] Campaign create snapshots contacts; DNC contacts snapshotted as SKIPPED_DNC
- [ ] Start → worker dials in dry-run with pacing; retries scheduled; auto-COMPLETED
- [ ] Pause stops new dials; resume works; cancel finishes the campaign
- [ ] Campaign page shows live progress + stats + recent activity
- [ ] DRY_RUN never touched Dograh (no dograh errors in worker log during dry-run)
- [ ] `npm run typecheck` + `npm run build` exit 0
- [ ] Git commit `phase 07: ...` exists

## FINAL REPORT format

```
STEP 1..7: PASS/FAIL — <one line of evidence each>
DRY-RUN RESULTS: completed=x retry=y failed=z dnc=w
ACCEPTANCE: n/8 checked
NOTES: <deviations>
```
