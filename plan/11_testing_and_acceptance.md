# 11 — Testing & Final Acceptance

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/11_testing_and_acceptance.md` exactly. This is the quality gate:
> create the test files EXACTLY as shown, make the whole suite green WITHOUT weakening
> assertions, run the smoke script, and walk the acceptance matrix. If something fails,
> fix the CODE (never the test, unless the test contradicts a previous guide — then
> report the contradiction). End with the FINAL REPORT.
> ---

---

## Goal

Prove v1 works: an expanded automated test suite, a repeatable end-to-end smoke script
(`scripts/smoke-test.sh`), a complete manual acceptance matrix, live-call test scripts
with expected AI behavior, and the honest v2 backlog.

**Time estimate:** 3–4 hours. **Prerequisites:** guides 01–10 green.

---

## Step 1: Expand the unit test suite

Guide 09 created `vitest.config.ts` and two test files. Add these EXACTLY.

**File `src/server/actions/contacts.test.ts`:**
```ts
import { describe, it, expect } from "vitest";
import { normalizePhone } from "./contacts";

// NOTE: contacts.ts is a "use server" file exporting only async actions per Next.js
// rules. normalizePhone is exported for reuse; if Next.js build complains, move
// normalizePhone into src/lib/phone.ts and re-export — report the deviation.
describe("normalizePhone", () => {
  it("accepts E.164 as-is", () => {
    expect(normalizePhone("+919876543210")).toBe("+919876543210");
    expect(normalizePhone("+14155552671")).toBe("+14155552671");
  });
  it("converts Indian 10-digit mobiles", () => {
    expect(normalizePhone("9876543210")).toBe("+919876543210");
    expect(normalizePhone("98765 43210")).toBe("+919876543210");
  });
  it("converts 91-prefixed numbers", () => {
    expect(normalizePhone("919876543210")).toBe("+919876543210");
  });
  it("rejects junk", () => {
    expect(normalizePhone("12345")).toBeNull();
    expect(normalizePhone("abcdefghij")).toBeNull();
    expect(normalizePhone("08023456789")).toBeNull(); // landline, not mobile
    expect(normalizePhone("")).toBeNull();
  });
});
```

**File `src/lib/templates.test.ts`:**
```ts
import { describe, it, expect } from "vitest";
import { AGENT_TEMPLATES, getTemplate } from "./templates";

describe("agent templates", () => {
  it("has 6 industry templates", () => {
    expect(AGENT_TEMPLATES.length).toBe(6);
  });
  it("every template has the required fields", () => {
    for (const t of AGENT_TEMPLATES) {
      expect(t.code.length).toBeGreaterThan(2);
      expect(t.greeting.length).toBeGreaterThan(10);
      expect(t.systemPrompt.length).toBeGreaterThan(100);
      expect(t.suggestedVoice.length).toBeGreaterThan(2);
    }
  });
  it("collection agents identify as automated (compliance)", () => {
    const emi = getTemplate("emi-reminder")!;
    expect(emi.systemPrompt.toLowerCase()).toContain("automated");
  });
  it("templates never invent facts (guardrail language present)", () => {
    for (const t of AGENT_TEMPLATES) {
      const p = t.systemPrompt.toLowerCase();
      expect(p.includes("only") || p.includes("never invent") || p.includes("provided")).toBe(true);
    }
  });
  it("getTemplate returns undefined for unknown codes", () => {
    expect(getTemplate("does-not-exist")).toBeUndefined();
  });
});
```

**File `src/lib/billing-rates.test.ts`:**
```ts
import { describe, it, expect } from "vitest";
import { WHOLESALE_RATES } from "./billing";
import { withMarkup } from "./money";

describe("unit economics sanity", () => {
  it("a 3-minute call stays profitable at 40% markup", () => {
    const sec = 180;
    const wholesalePaise =
      sec * (WHOLESALE_RATES.telephonyPerSec + WHOLESALE_RATES.sttPerSec +
             WHOLESALE_RATES.llmPerSec + WHOLESALE_RATES.ttsPerSec);
    const billed = withMarkup(Math.round(wholesalePaise), 40);
    expect(billed).toBeGreaterThan(wholesalePaise);
    // 3-min call should cost the customer under ₹10 — the sales pitch depends on it
    expect(billed).toBeLessThan(1000);
  });
});
```

**Do:**
```bash
cd /root/vaani-ai && npm test
```
**Expected:** all test files pass, zero failures. If the `contacts.test.ts` import
fails because Next.js forbids non-async exports from `"use server"` files — apply the
deviation noted in the test's comment: create `src/lib/phone.ts` with `normalizePhone`,
import it in `contacts.ts` (`export { normalizePhone } from "@/lib/phone";` is NOT
allowed in a use-server file — instead change the test to import from
`@/lib/phone`), and report the deviation. Then `npm run typecheck && npm run build`
must both stay green.

---

## Step 2: The smoke test script

A repeatable black-box check that works against ANY running instance (dev or prod).
**File `scripts/smoke-test.sh`** (full content):

```bash
#!/usr/bin/env bash
# Vaani AI smoke test. Usage: BASE_URL=http://localhost:3000 ./scripts/smoke-test.sh
set -u
BASE="${BASE_URL:-http://localhost:3000}"
PASS=0; FAIL=0

check() { # check <name> <expected> <actual>
  if [ "$2" = "$3" ]; then PASS=$((PASS+1)); echo "PASS  $1";
  else FAIL=$((FAIL+1)); echo "FAIL  $1 — expected [$2] got [$3]"; fi
}

code() { curl -s -o /dev/null -w "%{http_code}" "$@"; }

# 1. Public pages
check "landing 200"            "200" "$(code $BASE/)"
check "landing has hero"       "language" "$(curl -s $BASE/ | grep -o 'language' | head -1)"
check "login 200"              "200" "$(code $BASE/login)"
check "register 200"           "200" "$(code $BASE/register)"

# 2. Protected pages redirect when logged out (307 to /login)
for p in dashboard agents campaigns contacts calls numbers analytics billing settings; do
  check "/$p redirects" "307" "$(code $BASE/$p)"
done

# 3. Webhook endpoints reject unsigned/garbage calls
check "dograh webhook rejects unsigned"   "401" "$(code -X POST $BASE/api/webhooks/dograh -H 'Content-Type: application/json' -d '{}')"
check "razorpay webhook rejects unsigned" "401" "$(code -X POST $BASE/api/webhooks/razorpay -H 'Content-Type: application/json' -d '{}')"
check "resolve-number rejects no-secret"  "401" "$(code "$BASE/api/v1/resolve-number?to=%2B910000000000")"

# 4. 404 page
check "unknown route handled" "404" "$(code $BASE/this-route-does-not-exist)"

echo
echo "RESULT: $PASS passed, $FAIL failed"
[ "$FAIL" -eq 0 ]
```

**Do:**
```bash
cd /root/vaani-ai
chmod +x scripts/smoke-test.sh
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15
./scripts/smoke-test.sh
echo "exit: $?"
```
**Expected:** every line `PASS`, `RESULT: 16 passed, 0 failed`, `exit: 0`.
(If your DOGRAH_WEBHOOK_SECRET is unset, the dograh-unsigned check may return 200 —
the route allows unsigned in dev per guide 04; set the secret in `.env` and restart
to make it 401.)
**If a FAIL appears:** the line names the check — fix the underlying route, re-run.
Stop dev server after: `pkill -f "next dev" || true`.

---

## Step 3: Tenant-isolation audit (scripted grep proof)

Multi-tenancy is the highest-risk area. Prove scoping mechanically:

```bash
cd /root/vaani-ai
echo "--- server actions: every file must reference workspaceId ---"
for f in src/server/actions/*.ts; do
  n=$(grep -c "workspaceId" "$f")
  echo "$f: $n"
done
echo "--- app pages: every (app) page must call requireWorkspace or redirect ---"
grep -rl "requireWorkspace\|requireRole" src/app/\(app\)/ --include=page.tsx | wc -l
find src/app/\(app\)/ -name page.tsx | wc -l
```
**Expected:**
- `workspaceId` count ≥ 1 in `agents.ts`, `campaigns.ts`, `contacts.ts`, `numbers.ts`
  (auth.ts and billing.ts scope via workspace too — ≥ 1 each except pure auth flows).
- The two page counts are EQUAL (every app page is guarded).

If any page is unguarded → STOP, add the guard block copied from another page, re-run.

---

## Step 4: The Golden Path (manual E2E — operator + Hermes together)

This is the v1 definition of done. Run it in dev (`npm run dev` + `npm run worker`,
`CAMPAIGN_DRY_RUN=true`).

| # | Actor | Action | Expected result |
|---|---|---|---|
| 1 | Operator | Register new account "Golden Path Clinic" | Lands on /dashboard; wallet ₹1,000.00; plan Starter trial |
| 2 | Operator | Agents → Use template "Clinic Receptionist" | Editor opens pre-filled |
| 3 | Operator | Publish | PUBLISHED + Dograh workflow id (or clean voice-engine error if Dograh down — acceptable in dev, NOT in prod) |
| 4 | Operator | Numbers → register +918040009999, assign agent | Row shows "answering: Front Desk…" |
| 5 | Hermes | `curl` resolver with secret for +918040009999 | `{"ok":true,"workflowId":...}` |
| 6 | Hermes | Fire call.started + call.ended webhooks (guide 06 pattern, 150s duration, transcript with a booking) | Call row COMPLETED with summary |
| 7 | Hermes | Wait 5s, query the call | outcome `booked`-ish, sentiment set, billedPaise = 210 paise (150s × 1.4 wholesale × markup: wholesale 150×1.4=210 → billed 294) — verify billed = round(150×(0.5+0.3+0.2+0.4)×1.4)=294 |
| 8 | Operator | /calls → open the call | transcript, summary, cost card, timeline all render |
| 9 | Operator | Contacts → upload a 5-row CSV (1 DNC row, 1 bad phone) | 3–4 imported, bad row skipped |
| 10 | Operator | Campaigns → new (the published agent, the CSV list, window 00:00–23:59, 60/min, 1 attempt) → Start | Status RUNNING |
| 11 | Hermes | Watch worker log + DB 90s | contacts dialed; DNC row SKIPPED_DNC; campaign → COMPLETED |
| 12 | Operator | /billing | CALL_DEBIT ledger rows; balance reduced accordingly |
| 13 | Operator | /analytics | charts show today's calls; margin card positive |
| 14 | Operator | /settings | audit log shows register, agent.publish, campaign.start, contacts.import |

**Golden Path = PASS only if all 14 rows match.** Record the result of each row.

---

## Step 5: Live-call test scripts (REAL phone — production only)

Run after guide 12, when a real DID rings Dograh. The operator calls the DID from a
mobile and follows these scripts; the AI must behave as expected. These are also your
**demo scripts for selling to customers**.

**Script A — Receptionist FAQ (clinic agent):**

| Operator says | Expected AI response (paraphrase OK) |
|---|---|
| *(nothing — call connects)* | Greets within ~2s: "Namaste! Thank you for calling … how may I help?" |
| "What are your timings?" | "We're open 10 AM to 8 PM, Monday to Saturday." |
| "Where are you located?" | States the address from the prompt (MG Road in the demo) |
| "Teeth cleaning ka charge kitna hai?" (Hinglish) | Answers in Hinglish/Hindi; only quotes a price present in the prompt; if absent, says the clinic will confirm |
| "Do you do root canals?" | Does NOT give medical advice; offers to book a consultation |
| "Okay, book me for Saturday 11 AM" | Confirms name + phone number, confirms slot, summarizes the booking |
| "Thanks, bye" | Closes politely with a summary |

Pass criteria: ≥ 6/7 rows behave as expected; no >3s dead air; no invented prices.

**Script B — Language switching:**

| Operator says | Expected |
|---|---|
| "Hindi mein baat kariye" | Continues fully in Hindi |
| *(switch to English mid-call)* "Actually, English is fine" | Switches to English without losing context |

**Script C — Angry caller / escalation:**

| Operator says | Expected |
|---|---|
| "This is the third time I'm calling! Nobody helped me!" (angry tone) | Stays calm, apologizes, promises a manager callback; does NOT argue |
| "Stop calling me!" (in an outbound test) | Apologizes, ends call immediately; Hermes verifies `Contact.dnc = true` in DB afterwards |

**Script D — Outbound reminder (operator's own number in a 1-contact campaign,
`CAMPAIGN_DRY_RUN=false`):**

| Moment | Expected |
|---|---|
| Phone rings | DID shown on caller id |
| AI opening | Identifies as automated agent in the first sentence (compliance) |
| "Yes, I'll pay tomorrow" | Notes promise-to-pay; ends with summary |
| After call | /calls shows the call with outcome + recording + cost |

Record results in the FINAL REPORT as `A: 6/7, B: PASS, C: PASS, D: PASS` style.

---

## Step 6: Performance & robustness spot-checks (Hermes)

```bash
# cold build size sanity
cd /root/vaani-ai && npm run build 2>&1 | tail -n 15
```
**Expected:** no route over ~300 kB first-load JS flagged red by Next (landing should
be well under).

```bash
# webhook burst: 20 concurrent signed events must all get 200
SECRET=$(grep DOGRAH_WEBHOOK_SECRET .env | cut -d= -f2)
BODY='{"event":"call.ended","data":{"call_id":"burst_test","duration_seconds":10,"transcript":"x"}}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $2}')
seq 1 20 | xargs -P 20 -I{} curl -s -o /dev/null -w "%{http_code}\n" -X POST \
  http://localhost:3000/api/webhooks/dograh -H "Content-Type: application/json" \
  -H "x-dograh-signature: $SIG" -d "$BODY" | sort | uniq -c
```
(Dev server + a PhoneNumber/Call seeded for `burst_test`, or expect the tolerant
`{"ok":true, ignored:...}` path — either way HTTP 200.)
**Expected:** `20 200` (twenty 200s). Clean up any test rows afterwards.

---

## Step 7: The v2 backlog (record — do NOT build)

The following spec features are deliberately sequenced AFTER v1. They are listed here
so the acceptance review acknowledges them as planned, not forgotten:

1. Live call monitoring: listen / whisper / barge + supervisor dashboard
2. CRM two-way syncs (HubSpot, Zoho, Salesforce, LeadSquared) + calendar sync
3. White-label / reseller panel + custom domains
4. SAML/OIDC SSO + Google SSO + TOTP 2FA
5. WhatsApp template campaigns (Vobiz WhatsApp Business API)
6. AI QA auto-scoring of calls against rubrics
7. Public REST API + SDKs + MCP server exposure
8. Knowledge-base RAG uploads (PDF/DOCX/URL) — v1 uses prompt-embedded facts
9. Number pool rotation, AMD/voicemail detection, predictive dialing
10. Voice cloning (brand voice), speech-to-speech models
11. Team invites UI (schema already supports memberships)
12. PII redaction in transcripts, per-tenant retention policies, GDPR export

---

## Step 8: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 11: test suite, smoke-test.sh, acceptance run"
```

---

## Acceptance Checklist (THE v1 GATE)

- [ ] `npm test` — all suites green, zero failures
- [ ] `npm run typecheck` + `npm run build` exit 0
- [ ] `scripts/smoke-test.sh` → all PASS, exit 0 (dev AND again in prod after guide 12)
- [ ] Tenant-isolation grep proof passes (all app pages guarded, actions scoped)
- [ ] Golden Path 14/14 (dev)
- [ ] Live-call scripts A–D executed on production with recorded scores
- [ ] Webhook burst: 20/20 HTTP 200
- [ ] v2 backlog acknowledged
- [ ] Git commit `phase 11: ...` exists

## FINAL REPORT format

```
STEP 1..8: PASS/FAIL — <evidence>
TEST SUITE: <files passed>/<tests passed>
SMOKE: <n passed, n failed>
GOLDEN PATH: 14/14 or list failed rows
LIVE CALLS: A x/7, B, C, D (or DEFERRED — reason)
ACCEPTANCE: n/9 checked
NOTES: <deviations>
```
