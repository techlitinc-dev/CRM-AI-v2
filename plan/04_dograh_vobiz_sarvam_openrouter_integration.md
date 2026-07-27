# 04 — Voice Stack: Dograh + Vobiz + Sarvam + OpenRouter

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/04_dograh_vobiz_sarvam_openrouter_integration.md` exactly.
> The Dograh API contracts in this file were extracted from Dograh's official OpenAPI
> spec (see `/root/vaani-ai/plan/dograh_api_docs.txt`) — they are EXACT, not guesses.
> You may still verify them against the live instance where a step says VERIFY, and if
> the live instance genuinely differs, change ONLY the PATH constants in
> `src/lib/dograh.ts` and report the deviation. Never print full secret keys in your
> report (mask all but the last 4 chars). End with the FINAL REPORT.
> ---

---

## Goal

Self-hosted Dograh running on the VPS, connected to Sarvam.ai (STT/TTS), OpenRouter
(LLM), and Vobiz (telephony). A typed API client (`src/lib/dograh.ts`) with the REAL
Dograh endpoints. A webhook receiver that turns post-call data into `Call`/`CallEvent`
rows. **Final proof: a real phone call answered by the AI and visible in our database.**

**Time estimate:** 3–5 hours (plus human waiting time for Vobiz KYC).
**Prerequisites:** guides 01–03 green. Human operator has: Vobiz account + 1 DID,
Sarvam API key, OpenRouter API key with ~$10 credit.

---

## The Dograh API contract (authoritative — extracted from the official OpenAPI spec)

Everything this project uses, with exact shapes:

| Purpose | Method & Path | Auth |
|---|---|---|
| Health | `GET /api/v1/health` | none |
| Create workflow | `POST /api/v1/workflow/create/definition` | `X-API-Key` header |
| Update workflow | `PUT /api/v1/workflow/{workflow_id}` | `X-API-Key` |
| Publish workflow | `POST /api/v1/workflow/{workflow_id}/publish` | `X-API-Key` |
| Fetch workflow | `GET /api/v1/workflow/fetch/{workflow_id}` | `X-API-Key` |
| **Trigger outbound call** | `POST /api/v1/public/agent/workflow/{workflow_uuid}` | `X-API-Key` (required) |
| Get run (transcript/recording/cost) | `GET /api/v1/workflow/{workflow_id}/runs/{run_id}` | `X-API-Key` |
| Usage runs (paginated) | `GET /api/v1/organizations/usage/runs` | `X-API-Key` |
| Create telephony config | `POST /api/v1/organizations/telephony-configs` | `X-API-Key` |
| Bind DID to workflow | `PUT /api/v1/organizations/telephony-configs/{config_id}/phone-numbers/{phone_number_id}` | `X-API-Key` |
| Create API key | `POST /api/v1/user/api-keys` | user session (do it in the Dograh UI) |

**Key field contracts:**
- Create/update workflow body: `{ "name": string, "workflow_definition": { "nodes": [...], "edges": [...] } }`.
  Response: `{ "id": <integer>, "name": ..., "status": ..., "workflow_uuid": <string|null>, ... }`.
  NOTE: two different identifiers — numeric `id` (update/publish/fetch/runs paths) and
  `workflow_uuid` (public call-trigger path). We store BOTH (Step 6 migration).
- `workflow_definition` node types: `startCall`, `agentNode`, `endCall`, `webhook`,
  `globalNode`, `qa`, `trigger`. Node data requires `name` + `prompt`. Edges:
  `{ id, source, target, data: { label, condition, transition_speech? } }`.
  Exactly one `startCall` (or `trigger`) entry node. `webhook` node data:
  `{ enabled, http_method, endpoint_url, custom_headers: [{key,value}], payload_template }`.
- Trigger call body: `{ "phone_number": "+91...", "initial_context": {...} }` →
  response `{ "status": string, "workflow_run_id": <integer>, "workflow_run_name": string }`.
- Run response fields: `is_completed`, `call_type` (`inbound|outbound`),
  `transcript_url`, `recording_url`, `recording_public_url`, `transcript_public_url`,
  `cost_info` (object), `usage_info` (object), `gathered_context` (object).
- Vobiz telephony config body:
  `{ "name": "...", "is_default_outbound": true, "config": { "provider": "vobiz", "auth_id": "...", "auth_token": "...", "application_id": "..."?, "from_numbers": ["+91..."] } }`.
- Phone-number bind body: `{ "inbound_workflow_id": <integer> }`
  (or `"clear_inbound_workflow": true` to unbind).

---

## Step 0 (HUMAN OPERATOR — Hermes cannot do this)

1. **Sarvam.ai:** `https://www.sarvam.ai/` → API keys → create key → into
   `/root/vaani-ai/.env` as `SARVAM_API_KEY=...`.
2. **OpenRouter:** `https://openrouter.ai/` → Keys → create key + $10 credit →
   `OPENROUTER_API_KEY=...`.
3. **Vobiz:** `https://www.vobiz.ai/` → KYC → rent ONE test DID → note the DID (E.164),
   and from the Vobiz dashboard: **Auth ID, Auth Token, Application ID**.
4. Hermes verifies the two API keys:
```bash
curl -s https://api.sarvam.ai/v1/models -H "api-subscription-key: $SARVAM_API_KEY" | head -c 300
curl -s https://openrouter.ai/api/v1/models -H "Authorization: Bearer $OPENROUTER_API_KEY" | head -c 200
```
**Expected:** JSON responses, not 401/403.

---

## Step 1: Install Dograh (self-hosted)

```bash
cd /root
git clone https://github.com/Dograh-hq/dograh.git dograh || git clone https://github.com/dograh-hq/dograh.git dograh
cd /root/dograh
ls
```
If both fail: `curl -s "https://api.github.com/search/repositories?q=dograh+voice" | grep '"full_name"' | head -5`,
clone the official one, report the URL.

Read the repo's README/docker docs and start it (Dograh deploys via Docker Compose):
```bash
cd /root/dograh
head -n 120 README.md
ls docker-compose*.yml .env.example 2>/dev/null
cp .env.example .env   # then edit per README — see Step 2 for provider keys
docker compose up -d
```

**Verify:**
```bash
docker ps --format "table {{.Names}}\t{{.Status}}" | grep -i dograh
```
**Expected:** dograh container(s) `Up`.
**If it fails:** `docker compose logs --tail 50` — report failing service + log lines.
Do NOT modify Dograh source.

---

## Step 2: Provider keys + health check

Edit `/root/dograh/.env` per the repo's documented variable names for Sarvam and
OpenRouter (find them: `grep -ri -E "sarvam|openrouter" .env.example README.md docs/ 2>/dev/null | head`),
then `docker compose down && docker compose up -d`.

Find Dograh's API port (`docker compose ps`, commonly 8000) and verify health:
```bash
curl -s http://localhost:<PORT>/api/v1/health
```
**Expected:** HTTP 200 JSON (e.g. `{"status":"ok"}`-shaped).
Set `DOGRAH_BASE_URL=http://localhost:<PORT>` in `/root/vaani-ai/.env`. Record it.

---

## Step 3: Create a Dograh API key (operator, via Dograh UI)

The API-key endpoint needs a user session, so: the operator opens the Dograh web UI
(SSH tunnel: `ssh -L <ui-port>:localhost:<ui-port> root@<VPS_IP>`), signs up/logs in,
goes to Settings/API Keys, creates a key named `vaani-saas`, and pastes it into
`/root/vaani-ai/.env` as `DOGRAH_API_KEY=...`.

**Hermes verifies the key:**
```bash
source /root/vaani-ai/.env
curl -s -o /dev/null -w "%{http_code}" -H "X-API-Key: $DOGRAH_API_KEY" "$DOGRAH_BASE_URL/api/v1/workflow/fetch"
```
**Expected:** `200` (or a JSON list of workflows — empty is fine). `401/403` → wrong
key; ask the operator.

---

## Step 4: Configure Vobiz telephony

Two paths — **Path A (UI, recommended for v1)**: operator adds the Vobiz provider in
the Dograh UI telephony settings with Auth ID / Auth Token / Application ID, and adds
the DID as a phone number. **Path B (API)** — Hermes may do it with the exact contract:

```bash
source /root/vaani-ai/.env
curl -s -X POST "$DOGRAH_BASE_URL/api/v1/organizations/telephony-configs" \
  -H "X-API-Key: $DOGRAH_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "name": "Vobiz main",
    "is_default_outbound": true,
    "config": {
      "provider": "vobiz",
      "auth_id": "<VOBIZ_AUTH_ID>",
      "auth_token": "<VOBIZ_AUTH_TOKEN>",
      "application_id": "<VOBIZ_APPLICATION_ID>",
      "from_numbers": ["<DID_E164>"]
    }
  }'
```
**Expected:** JSON with the created config (note its `id`). Then the DID is bound to a
workflow later (guide 06) via
`PUT /api/v1/organizations/telephony-configs/{config_id}/phone-numbers/{phone_number_id}`
with `{"inbound_workflow_id": <id>}`.

The operator must ALSO point the DID's inbound destination in the Vobiz dashboard at
Dograh's inbound handler: `https://<voice-domain>/api/v1/telephony/inbound/run`
(confirm the exact inbound URL pattern Dograh expects for Vobiz in
`/root/dograh` docs or `integrations/telephony` docs — `grep -ri vobiz /root/dograh/docs 2>/dev/null | head`).
This needs a public HTTPS URL → finalized in guide 12 Step 6.

**Verify:** no 401/403 above; `docker compose logs --tail 100 | grep -i -E "vobiz|telephony" | tail` shows no auth errors.

---

## Step 5: The Dograh API client + workflow-definition builder

**File `src/lib/dograh.ts`** (full content — contracts from the table at top):

```ts
/**
 * Typed client for the self-hosted Dograh instance.
 * Endpoint contracts verified against Dograh's official OpenAPI spec
 * (plan/dograh_api_docs.txt). If the live instance differs, change ONLY PATHS.
 */

const BASE = process.env.DOGRAH_BASE_URL ?? "http://localhost:8000";
const KEY = process.env.DOGRAH_API_KEY ?? "";

const PATHS = {
  health: "/api/v1/health",
  createWorkflow: "/api/v1/workflow/create/definition",
  workflow: (id: number) => `/api/v1/workflow/${id}`,
  publishWorkflow: (id: number) => `/api/v1/workflow/${id}/publish`,
  fetchWorkflow: (id: number) => `/api/v1/workflow/fetch/${id}`,
  run: (workflowId: number, runId: number) => `/api/v1/workflow/${workflowId}/runs/${runId}`,
  usageRuns: "/api/v1/organizations/usage/runs",
  triggerByUuid: (uuid: string) => `/api/v1/public/agent/workflow/${uuid}`,
};

export class DograhError extends Error {
  constructor(public status: number, message: string) {
    super(`Dograh ${status}: ${message}`);
  }
}

async function request<T>(method: string, path: string, body?: unknown): Promise<T> {
  const res = await fetch(`${BASE}${path}`, {
    method,
    headers: {
      "Content-Type": "application/json",
      ...(KEY ? { "X-API-Key": KEY } : {}),
    },
    body: body ? JSON.stringify(body) : undefined,
    cache: "no-store",
  });
  if (!res.ok) {
    const text = await res.text().catch(() => "");
    throw new DograhError(res.status, text.slice(0, 500));
  }
  return (await res.json()) as T;
}

// ---------- Types (exact Dograh shapes) ----------

export type DograhWorkflow = {
  id: number;
  name: string;
  status: string;
  workflow_uuid: string | null;
  [k: string]: unknown;
};

export type DograhTriggerResponse = {
  status: string;
  workflow_run_id: number;
  workflow_run_name: string;
};

export type DograhRun = {
  id: number;
  workflow_id: number;
  is_completed: boolean;
  call_type: "inbound" | "outbound";
  transcript_url: string | null;
  recording_url: string | null;
  recording_public_url: string | null;
  transcript_public_url: string | null;
  cost_info: Record<string, unknown> | null;
  usage_info: Record<string, unknown> | null;
  gathered_context: Record<string, unknown> | null;
  [k: string]: unknown;
};

// ---------- Workflow definition builder ----------

export type AgentSpec = {
  name: string;
  greeting: string;
  systemPrompt: string;
  maxCallSeconds: number;
};

/**
 * Build a Dograh workflow_definition for one of our agents:
 * startCall → agentNode (the conversation) → webhook (post-call sync to us) → endCall.
 * The webhook node POSTs run results to our /api/webhooks/dograh endpoint with a
 * static shared-secret header (our receiver accepts it — see webhooks/dograh/route.ts).
 */
export function buildWorkflowDefinition(spec: AgentSpec) {
  const appUrl = (process.env.APP_URL ?? "http://localhost:3000").replace(/\/$/, "");
  const secret = process.env.DOGRAH_WEBHOOK_SECRET ?? "";
  return {
    nodes: [
      {
        id: "start-1",
        type: "startCall",
        position: { x: 0, y: 0 },
        data: {
          name: "Start",
          prompt: `Greet the caller with exactly this greeting, then listen: "${spec.greeting}"`,
          allow_interrupt: false,
        },
      },
      {
        id: "agent-1",
        type: "agentNode",
        position: { x: 300, y: 0 },
        data: {
          name: spec.name,
          prompt: spec.systemPrompt,
          allow_interrupt: true,
          extraction_enabled: true,
          extraction_variables: [
            { name: "call_summary", type: "string", prompt: "Summarize the call in 2-3 sentences: what the caller wanted and what was agreed." },
            { name: "outcome", type: "string", prompt: "One-word outcome: booked, qualified, not-interested, message-taken, payment-promised, dispute, dnc-requested, or other." },
            { name: "callback_requested", type: "boolean", prompt: "Did the caller ask for a human or a callback?" },
          ],
        },
      },
      {
        id: "webhook-1",
        type: "webhook",
        position: { x: 600, y: 0 },
        data: {
          name: "Sync to Vaani",
          enabled: true,
          http_method: "POST",
          endpoint_url: `${appUrl}/api/webhooks/dograh`,
          custom_headers: [{ key: "x-webhook-secret", value: secret }],
          payload_template: {
            event: "call.ended",
            data: {
              run_id: "{{run_id}}",
              workflow_id: "{{workflow_id}}",
              from_number: "{{from_number}}",
              to_number: "{{to_number}}",
              duration_seconds: "{{call_duration_seconds}}",
              summary: "{{call_summary}}",
              outcome: "{{outcome}}",
              transcript_url: "{{transcript_url}}",
              recording_url: "{{recording_public_url}}",
            },
          },
        },
      },
      {
        id: "end-1",
        type: "endCall",
        position: { x: 900, y: 0 },
        data: {
          name: "End",
          prompt: "Thank the caller warmly and say goodbye in their language.",
        },
      },
    ],
    edges: [
      {
        id: "edge-1",
        source: "start-1",
        target: "agent-1",
        data: { label: "Greeting done", condition: "The greeting has been delivered" },
      },
      {
        id: "edge-2",
        source: "agent-1",
        target: "webhook-1",
        data: {
          label: "Conversation complete",
          condition: "The caller's need is fully handled or they want to end the call",
        },
      },
      {
        id: "edge-3",
        source: "webhook-1",
        target: "end-1",
        data: { label: "Synced", condition: "Always" },
      },
    ],
  };
}

// ---------- Operations ----------

export async function dograhHealth(): Promise<boolean> {
  try {
    await request("GET", PATHS.health);
    return true;
  } catch {
    return false;
  }
}

export async function dograhCreateWorkflow(
  name: string,
  definition: Record<string, unknown>
): Promise<DograhWorkflow> {
  return request("POST", PATHS.createWorkflow, { name, workflow_definition: definition });
}

export async function dograhUpdateWorkflow(
  id: number,
  patch: { name?: string; workflow_definition?: Record<string, unknown>; workflow_configurations?: Record<string, unknown> }
): Promise<DograhWorkflow> {
  return request("PUT", PATHS.workflow(id), patch);
}

export async function dograhPublishWorkflow(id: number): Promise<void> {
  await request("POST", PATHS.publishWorkflow(id));
}

export async function dograhGetRun(workflowId: number, runId: number): Promise<DograhRun> {
  return request("GET", PATHS.run(workflowId, runId));
}

/** Place ONE outbound call. Auth: X-API-Key (required on this public path). */
export async function dograhTriggerCall(
  workflowUuid: string,
  input: { phoneNumber: string; initialContext?: Record<string, string> }
): Promise<DograhTriggerResponse> {
  return request("POST", PATHS.triggerByUuid(workflowUuid), {
    phone_number: input.phoneNumber,
    initial_context: input.initialContext ?? {},
  });
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

**Live smoke (Hermes):**
```bash
cd /root/vaani-ai
npx tsx -e "
import('tsx/cjs').then(async () => {
  const { dograhHealth, dograhCreateWorkflow, buildWorkflowDefinition, dograhPublishWorkflow } = await import('./src/lib/dograh');
  const ok = await dograhHealth();
  console.log('health:', ok);
  if (!ok) process.exit(1);
  const wf = await dograhCreateWorkflow('vaani-smoke-test', buildWorkflowDefinition({
    name: 'smoke', greeting: 'Hello, this is a test.', systemPrompt: 'You are a test agent. Be brief.', maxCallSeconds: 300,
  }));
  console.log('created id:', wf.id, 'uuid:', wf.workflow_uuid, 'status:', wf.status);
  await dograhPublishWorkflow(wf.id);
  console.log('published OK');
}).catch(e => { console.error(String(e).slice(0,300)); process.exit(1); });
"
```
**Expected:** `health: true`, `created id: <number> uuid: <string>`, `published OK`.
(The smoke workflow stays in Dograh — harmless; the operator can delete it in the UI.)
**If it fails:** `Dograh 401` → bad `DOGRAH_API_KEY` (Step 3). `Dograh 422` → the live
workflow schema differs from the contract — fetch
`curl -s $DOGRAH_BASE_URL/openapi.json > /tmp/live.json` and compare the
`CreateWorkflowRequest` schema; adjust ONLY `buildWorkflowDefinition`/PATHS and report
the deviation. `ECONNREFUSED` → wrong `DOGRAH_BASE_URL` or Dograh down.

---

## Step 6: Store both Dograh identifiers (small migration)

The trigger endpoint needs `workflow_uuid`; update/publish need the numeric `id`.
Add a column:

**Edit `prisma/schema.prisma`:** in `model Agent`, directly under the line
`dograhWorkflowId String?     // set after publishing to Dograh`, add:
```prisma
  dograhWorkflowUuid String?   // Dograh workflow_uuid — used by the public call-trigger endpoint
```

**Do:**
```bash
cd /root/vaani-ai
npx prisma migrate dev --name agent_dograh_uuid && npm run typecheck
```
**Expected:** migration applied, typecheck exit 0.

---

## Step 7: Webhook receiver — accept HMAC **or** the static shared secret

Dograh's webhook node sends a static `x-webhook-secret` header (from
`buildWorkflowDefinition`), while our tests use HMAC. Accept both.

**Edit `src/app/api/webhooks/dograh/route.ts`** — replace the whole
`verifySignature` function with:

```ts
/** Accept either our HMAC signature (tests/integrations) or the static shared
 *  secret that Dograh's webhook node sends as x-webhook-secret. */
function verifySignature(req: NextRequest, rawBody: string): boolean {
  const secret = process.env.DOGRAH_WEBHOOK_SECRET;
  if (!secret) return true; // dev fallback

  const staticHeader = req.headers.get("x-webhook-secret");
  if (staticHeader && staticHeader === secret) return true;

  const sig = req.headers.get("x-dograh-signature") ?? req.headers.get("x-webhook-signature");
  if (!sig) return false;
  const expected = createHmac("sha256", secret).update(rawBody).digest("hex");
  const a = Buffer.from(sig);
  const b = Buffer.from(expected);
  return a.length === b.length && timingSafeEqual(a, b);
}
```

Also: real Dograh payloads carry `recording_url` pointing at a *public* recording URL
— the existing tolerant extraction already maps it into `recordingKey =
"pending:<url>"` and guide 08's sweeper ingests it into MinIO. No change needed there.

**Verify (simulation, dev server):**
```bash
cd /root/vaani-ai
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15
docker exec vaani-db psql -U vaani -d vaani -c \
 "INSERT INTO \"PhoneNumber\" (id, \"workspaceId\", number) SELECT 'pn_test', id, '+918040001234' FROM \"Workspace\" WHERE slug='demo-clinic';"
docker exec vaani-db psql -U vaani -d vaani -c \
 "INSERT INTO \"Call\" (id, \"workspaceId\", \"dograhCallId\", direction, status, \"fromNumber\", \"toNumber\") SELECT 'call_test', id, '12:9001', 'INBOUND', 'IN_PROGRESS', '+919812345678', '+918040001234' FROM \"Workspace\" WHERE slug='demo-clinic';"

SECRET=$(grep DOGRAH_WEBHOOK_SECRET .env | cut -d= -f2)
BODY='{"event":"call.ended","data":{"call_id":"12:9001","duration_seconds":95,"summary":"Test summary: caller asked timings.","transcript":"AI: Namaste...\nCaller: timings?"}}'

# Path 1: static secret header (what Dograh's webhook node really sends)
curl -s -X POST http://localhost:3000/api/webhooks/dograh \
  -H "Content-Type: application/json" -H "x-webhook-secret: $SECRET" -d "$BODY"; echo

# Path 2: HMAC signature (integrations/tests)
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $2}')
curl -s -X POST http://localhost:3000/api/webhooks/dograh \
  -H "Content-Type: application/json" -H "x-dograh-signature: $SIG" -d "$BODY"; echo

# Path 3: no/garbage auth must fail
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3000/api/webhooks/dograh \
  -H "Content-Type: application/json" -d "$BODY"
```
**Expected:** `{"ok":true}` twice, then `401`.

DB check + cleanup:
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT status, \"durationSec\" FROM \"Call\" WHERE \"dograhCallId\"='12:9001';"
```
**Expected:** `COMPLETED | 95`.
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 "DELETE FROM \"CallEvent\" WHERE \"callId\"='call_test'; DELETE FROM \"Call\" WHERE id='call_test'; DELETE FROM \"PhoneNumber\" WHERE id='pn_test';"
pkill -f "next dev" || true
```

---

## Step 8: Live end-to-end proof (needs operator)

**Option A — real DID:** after guide 12 (public HTTPS), bind the DID to a published
workflow in Dograh (guide 06), call it from a mobile. **Option B — now:** use Dograh's
browser test-call feature (its UI offers talking to an agent without telephony) or
trigger an outbound call to the OPERATOR'S OWN mobile:

```bash
source /root/vaani-ai/.env
WF_UUID="<uuid printed by the Step 5 smoke test>"
curl -s -X POST "$DOGRAH_BASE_URL/api/v1/public/agent/workflow/$WF_UUID" \
  -H "X-API-Key: $DOGRAH_API_KEY" -H "Content-Type: application/json" \
  -d '{"phone_number": "+91<OPERATOR_MOBILE>", "initial_context": {}}'
```
**Expected:** `{"status":"...","workflow_run_id":<n>,...}` and the operator's phone
rings within a minute, AI says the test greeting. (This costs a few paise — fine.)

**Operator conversation script:**

| You say | Expected AI behavior |
|---|---|
| (call connects) | Test greeting within ~2 seconds |
| Anything / "testing" | Brief polite response (smoke agent), no >3s dead air |

**Hermes verify afterwards:**
```bash
cd /root/dograh && docker compose logs --tail 150 | grep -i -E "sarvam|openrouter|error|401|429" | tail -n 15
```
**Expected:** provider activity, no repeated 401/429/stack traces.

If neither option is possible yet (KYC pending): mark `DEFERRED — operator reason`,
continue; guides 05–09 work with the Step 7 simulation. Re-run before final
acceptance (guide 11 checklist).

---

## Step 9: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 04: Dograh client on exact OpenAPI contracts, workflow-definition builder, dual-auth webhook"
```

---

## Acceptance Checklist

- [ ] Dograh containers Up; `GET /api/v1/health` → 200
- [ ] Sarvam + OpenRouter keys accepted (Step 0 curls)
- [ ] `DOGRAH_API_KEY` verified against `/api/v1/workflow/fetch` → 200
- [ ] Vobiz telephony config created (UI or API) without auth errors
- [ ] Smoke workflow created + published via `src/lib/dograh.ts` (real id + uuid)
- [ ] Migration `agent_dograh_uuid` applied
- [ ] Webhook: static-secret AND HMAC accepted, garbage rejected (401)
- [ ] Live call answered by AI (or explicitly DEFERRED with reason)
- [ ] Git commit `phase 04: ...` exists

## FINAL REPORT format

```
STEP 0..9: PASS/FAIL/DEFERRED — <one line of evidence each>
DOGRAH BASE URL: <url>   REPO USED: <git url>
SMOKE WORKFLOW: id=<n> uuid=<uuid>
DEVIATIONS: <any PATHS/schema changes vs this guide>
ACCEPTANCE: n/9 checked
```
