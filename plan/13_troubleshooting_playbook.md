# 13 — Troubleshooting Playbook

> **How to use this file:** when Hermes reports a FAIL or you hit a wall, find the
> symptom below, paste the relevant row(s) into Hermes, and have it apply the fix.
> Each entry is written as: **Symptom → Likely cause → Exact fix → How to verify.**
> If nothing matches, Hermes' instruction is: gather the exact command, full error
> output, and the last 40 lines of the relevant log — and report. Do NOT improvise
> large refactors to escape an error.

---

## A. Setup & Infrastructure (guide 01)

**A1. `docker compose ps` shows a container `Restarting`**
→ Cause: bad env value or port conflict.
→ Fix: `docker compose logs <service> --tail 40`. For port conflicts:
`ss -tlnp | grep -E '5432|6379|9000'` — if a host process owns the port, stop it
(`systemctl stop postgresql` / `redis-server` are the usual squatters on fresh VPS).
→ Verify: `docker compose up -d && docker compose ps` → `Up (healthy)`.

**A2. `npx create-next-app` hangs or asks questions**
→ Cause: interactive prompt despite flags (TTY weirdness).
→ Fix: press Ctrl+C, re-run the EXACT command from guide 01 Step 7 with
`CI=true` prefixed: `CI=true npx --yes create-next-app@14.2.15 . ...`
→ Verify: `package.json` exists with `next` dependency.

**A3. `npm install` fails with `ERESOLVE` peer dependency errors**
→ Cause: a registry-side peer bump.
→ Fix: re-run the same command with `--legacy-peer-deps` appended. Record the
deviation in the report.
→ Verify: `npm ls next react` → exact pinned versions.

**A4. Node version is wrong (v18/v22)**
→ Cause: distro package shadowed NodeSource.
→ Fix: `apt-get remove -y nodejs && apt-get install -y nodejs` after re-running the
NodeSource setup script from guide 01 Step 5. Never "fix" this by switching to nvm
mid-project.
→ Verify: `node --version` → `v20.x`.

**A5. `ufw` enabled and now SSH is at risk**
→ NEVER disable ufw to fix connectivity. `ufw allow 22/tcp` FIRST, always.
→ Verify: `ufw status` lists 22/tcp before any other change.

---

## B. Database & Prisma (guide 02)

**B1. `prisma migrate dev` → `P1001 Can't reach database server`**
→ Cause: db container down or wrong `DATABASE_URL`.
→ Fix: `docker compose up -d db && sleep 10`; confirm `.env` has
`postgresql://vaani:vaani_dev_password@localhost:5432/vaani` (dev) — in prod
containers the host is `db`, not `localhost`.
→ Verify: `npx prisma migrate status` → "up to date".

**B2. `Unique constraint failed` during seed**
→ Cause: seed ran twice (createMany isn't idempotent for contacts).
→ Fix (dev only): `npx prisma migrate reset --force && npm run prisma:seed`.
→ Verify: seed prints the credentials block.

**B3. `prisma generate` types missing (`@prisma/client` has no `agent`)**
→ Cause: client not regenerated after schema change.
→ Fix: `npx prisma generate` then restart the dev server.
→ Verify: `npm run typecheck` exit 0.

**B4. Prod: `prisma migrate deploy` says database schema is not empty / drift**
→ Cause: someone ran `migrate dev` against prod.
→ Fix: STOP. Report output of `npx prisma migrate status`. Resolution is
case-by-case — do NOT run `--force` anything against prod without operator sign-off.

---

## C. Auth (guide 03)

**C1. Login succeeds but immediately redirects back to /login**
→ Cause: cookie not sticking — `secure` cookie over http, or clock skew.
→ Fix: dev over plain http needs `NODE_ENV=development` in `.env` (secure flag is
production-only by design). Check server clock: `date` vs real time.
→ Verify: login → dashboard renders workspace name.

**C2. `SESSION_SECRET missing or too short`**
→ Cause: `.env` not loaded or placeholder not replaced.
→ Fix: guide 01 Step 10 generated it — re-run:
`sed -i "s/CHANGE_ME_openssl_rand_hex_32/$(openssl rand -hex 32)/" .env` and restart.
→ Verify: `grep -c CHANGE_ME .env` → only provider keys remain.

**C3. "UNAUTHENTICATED" thrown inside a server action but user IS logged in**
→ Cause: action called from a context where cookies aren't forwarded (rare in App
Router) — usually means the page wrapped the call in a try that swallowed the real
error.
→ Fix: check dev server log for the true underlying error; actions return
`{ ok:false }` by design — the page must display `error`.
→ Verify: reproduce with dev log visible.

---

## D. Voice stack (guide 04)

**D1. Dograh containers won't start**
→ Fix: `cd /root/dograh && docker compose logs --tail 60`. Missing env var is cause
#1 — compare `.env` against the repo's `.env.example` key by key.
→ Verify: health endpoint 200 (guide 04 Step 2).

**D2. Calls connect but AI is silent / no transcription**
→ Cause (most likely): Sarvam key wrong or out of credit; less often: OpenRouter key.
→ Fix: `docker compose logs | grep -i -E "sarvam|openrouter|401|403|429"`. Re-check
keys with the Step 0 curl tests. Top up credits if 402/429.
→ Verify: a new test call produces transcript lines in Dograh logs.

**D3. Latency is awful (multi-second pauses)**
→ Cause: non-streaming path, a slow LLM model, or the VPS is far from Sarvam/Vobiz
edges (region).
→ Fix: switch the agent's LLM to a faster model (Gemini Flash / Llama via `:nitro`),
confirm Dograh streaming is enabled per its docs; check VPS CPU steal with `htop`.
→ Verify: greeting plays within ~2s of pickup.

**D4. Our webhook never receives events**
→ Cause: the workflow's webhook node points at an unreachable `endpoint_url` — it is
built from `APP_URL` in `buildWorkflowDefinition` (guide 04 Step 5). In dev, Dograh
(in Docker) cannot reach `http://localhost:3000` — use
`host.docker.internal` (guide 12 Step 6) or the LAN IP; in prod `APP_URL` must be the
public https domain. Also check the workflow was re-published after `APP_URL` changed.
→ Fix: correct `APP_URL` in `.env`, re-publish the agent (guide 05), then simulate
with the signed curl from guide 04 Step 7 to prove our side works.
→ Verify: simulation inserts a CallEvent row; next real call appears in `/calls`.

**D5. `{"ok":true,"ignored":"unknown destination number"}` on real inbound calls**
→ Cause: the DID as dialed doesn't match the `PhoneNumber.number` string — usually
E.164 formatting (Vobiz may send `9180...` without `+`).
→ Fix: register the number in the exact format observed in the Dograh event payload
(check a CallEvent raw payload), or normalize in the webhook (minimal change; report
deviation).
→ Verify: next call creates a Call row.

---

## E. Campaigns & Worker (guide 07)

**E1. Worker log shows `ECONNREFUSED 6379`**
→ Fix: Redis down — `docker compose up -d redis` (dev) /
`docker compose -f docker-compose.prod.yml up -d redis` (prod).
→ Verify: `worker ready — waiting for campaigns` in log.

**E2. Campaign RUNNING but nothing dials**
→ Checklist in order: (1) worker process actually running? (2) campaign inside
calling window? (test with 00:00–23:59) (3) contacts still PENDING?
(4) `AuditLog` has `campaign.start`? (5) BullMQ repeatable job exists:
`docker exec vaani-redis redis-cli KEYS 'bull:campaign-scheduler:*' | head`.
→ Fix the first failing item. Most common: worker not started.
→ Verify: `enqueued N dial(s)` appears within 30s.

**E3. All dials instantly FAILED**
→ Cause: `CAMPAIGN_DRY_RUN=false` with Dograh down or agent not published.
→ Fix: either set `CAMPAIGN_DRY_RUN=true` for testing, or fix Dograh + publish the
agent (PUBLISHED + `dograhWorkflowId` present).
→ Verify: one dry-run campaign completes (guide 07 Step 6).

**E4. Retries never fire**
→ Cause: `nextAttemptAt` in the future is correct behavior — wait `retryDelayMin`.
If long past due: worker was down during the window; scheduler only runs while the
campaign is RUNNING — pause/start the campaign to re-register the tick.
→ Verify: `RETRY_SCHEDULED` rows get re-claimed after their `nextAttemptAt`.

**E5. CSV imports 0 contacts**
→ Cause: header row missing/wrong (`phone`/`mobile` required) or file isn't real CSV
(Excel .xlsx!).
→ Fix: export as CSV (UTF-8), ensure first line is headers.
→ Verify: import message counts match expectations.

---

## F. Billing (guide 09)

**F1. Razorpay checkout opens but wallet never credits**
→ Cause: webhook not reaching the app (URL/secret) — checkout success alone doesn't
credit; the WEBHOOK does.
→ Fix: dashboard webhook URL + secret = `RAZORPAY_WEBHOOK_SECRET`; test with the
simulation in guide 09 Step 4. In Razorpay dashboard check webhook delivery attempts.
→ Verify: simulation credits exactly once.

**F2. `bad signature` on real Razorpay webhooks**
→ Cause: dashboard secret ≠ `.env` secret (whitespace counts).
→ Fix: re-paste both, restart app (`docker compose -f docker-compose.prod.yml up -d app`).
→ Verify: HMAC simulation passes.

**F3. Call completed but `billedPaise = 0`**
→ Cause: `durationSec = 0` (billing skips zero-duration), or billing threw — check
logs for `billing failed for call`.
→ Fix: if duration missing, the telephony payload didn't include it — see D5
(payload shape). Manual repair: set durationSec, then re-run billCall via a one-off
`npx tsx -e` script — report what you ran.
→ Verify: call row shows cost components + billedPaise > 0.

**F4. Wallet went negative**
→ By design for v1 (calls in flight debit as they complete). The dashboard
low-balance warning + operator top-up is the control. Do NOT "fix" by clamping —
the ledger must reflect reality.

---

## G. Build & Runtime (all phases)

**G1. `npm run build` fails with a type error that `typecheck` didn't show**
→ Fix: `npm run typecheck` uses the same tsconfig — a divergence usually means a
stale `.next` dir: `rm -rf .next && npm run build`. (Safe: `.next` is build output.)
→ Verify: build green.

**G2. Page shows stale data after a mutation**
→ Cause: missing `revalidatePath` in the action, or the page cached.
→ Fix: confirm the action calls `revalidatePath` for the affected route; pages that
must always be fresh have `export const dynamic = "force-dynamic"`.
→ Verify: mutation → immediate UI change on refresh.

**G3. `EADDRINUSE :::3000`**
→ Fix: an old dev server is still running: `pkill -f "next dev"` then start again.
→ Verify: `curl -s -o /dev/null -w "%{http_code}" localhost:3000` → 200.

**G4. Out of disk on the VPS (`no space left on device`)**
→ Fix: check `df -h`; usual suspects are docker logs (guide 12 Step 5 caps them) and
old images: `docker image prune -f` (safe — removes only unused images). NEVER
`docker system prune -a --volumes` (destroys database volumes).
→ Verify: `df -h /` below 80%.

**G5. MinIO `signature does not match` from the app**
→ Cause: `S3_ACCESS_KEY`/`S3_SECRET_KEY` ≠ MinIO root credentials (desync after prod
password rotation, guide 12 Step 2).
→ Fix: align the two, restart app/worker.
→ Verify: `npx tsx scripts/bootstrap-minio.ts` → `bucket ready`.

---

## H. Production (guide 12)

**H1. Caddy 502 Bad Gateway**
→ Cause: app container down or still booting.
→ Fix: `docker logs vaani-app --tail 40`; `docker compose -f docker-compose.prod.yml ps`.
→ Verify: `curl -s localhost:3000` from inside the app network:
`docker exec vaani-caddy wget -qO- http://app:3000 | head -c 100`.

**H2. TLS certificate not issuing**
→ Cause: DNS not pointing at the VPS, or ports 80/443 blocked, or rate limit from
repeated attempts.
→ Fix: `dig +short <domain>` must equal the VPS IP; `ufw status` allows 80/443;
check `docker logs vaani-caddy --tail 40`. If Let's Encrypt rate-limited: wait 1h.
→ Verify: `curl -sI https://<domain>` → 200 with valid cert.

**H3. App works but worker keeps crashing in prod**
→ Fix: `docker logs vaani-worker --tail 40`. Most common: `DATABASE_URL`/`REDIS_URL`
still pointing at `localhost` inside containers — must be `db`/`redis` (compose
service names). The prod compose sets these via `environment:` — confirm your `.env`
edits didn't override them.
→ Verify: worker log shows `worker ready`.

**H4. Restore from backup**
→ Fix (careful, operator-approved only):
```bash
docker cp /root/backups/vaani-<stamp>.dump vaani-db-prod:/tmp/restore.dump
docker exec vaani-db-prod pg_restore -U vaani -d vaani --clean --if-exists /tmp/restore.dump
docker exec vaani-db-prod rm /tmp/restore.dump
```
→ Verify: app queries return restored data; run smoke test.

---

## I. Escalation protocol (for Hermes)

If a problem is NOT in this playbook after 2 fix attempts:

1. Freeze. Do not refactor, reinstall the OS, or drop data to "start clean".
2. Collect: the exact command, full stdout/stderr, relevant log tails
   (`/tmp/next-dev.log`, `/tmp/worker.log`, `docker logs <svc> --tail 40`,
   `docker compose -f docker-compose.prod.yml ps`).
3. State: which guide + step you are on, what Verify expected, what you got.
4. Report to the operator and WAIT. The operator brings the report back to the
   planner (Kimi) for a playbook amendment.

## J. Operator FAQ

- **"Calls cost real money in tests?"** No — `CAMPAIGN_DRY_RUN=true` (default)
  simulates. Real money starts when the operator flips it to `false` (guide 12 Step 7).
- **"Where are recordings?"** MinIO bucket `vaani-recordings`, per-workspace prefix;
  playback via 15-minute presigned URLs on the call detail page.
- **"How do I change prices?"** `Plan` table (`docker exec vaani-db psql ...` or a
  one-off tsx script) + landing page copy in `src/app/page.tsx` + seed defaults in
  `prisma/seed.ts`.
- **"How do I add a team member?"** v1: insert a `User` + `Membership` row directly
  (script it with tsx). UI invites are v2 (guide 11 Step 7).
- **"Something is on fire and customers are affected."** Pause all RUNNING campaigns
  (one SQL: `UPDATE "Campaign" SET status='PAUSED' WHERE status='RUNNING';`), check
  `docker logs vaani-app`, then work this playbook top-down from the symptom.
