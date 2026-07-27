# 00 — MASTER PLAN: Vaani AI (Read This First, Always)

> **What this folder is:** A complete, step-by-step playbook for building **Vaani AI** — a
> multi-tenant AI Voice Agent SaaS (inbound AI receptionist + outbound AI telecaller) —
> based on `../AI_Voice_Agent_SaaS_Feature_Specification.md`.
>
> **Who executes it:** A cheap/small LLM agent (Hermes on a VPS). All planning and
> decisions are ALREADY MADE in these files. The executor must NOT redesign, swap
> libraries, or "improve" the architecture. It only follows steps, runs the verification
> commands, and reports results
>
> **Human operator (you):** Your job is to (1) create the external accounts listed in
> §10, (2) paste each guide's kickoff prompt into Hermes, (3) check the verification
> outputs Hermes reports, (4) approve the git checkpoint at the end of each phase.

---

## 1. The Product in One Paragraph

Vaani AI lets any Indian business create an AI phone agent in under 30 minutes. It
answers every inbound call 24/7 in 11+ Indian languages (AI receptionist) and runs
outbound calling campaigns from a CSV upload (AI telecaller). Telephony is **Vobiz**,
voice orchestration is self-hosted **Dograh**, speech is **Sarvam.ai** (STT + TTS), and
the LLM brain is **OpenRouter**. Because Dograh is self-hosted, we pay **zero per-minute
platform fees** — that is the margin. We sell subscriptions + metered minutes with a markup.

**Tagline for the landing page:** *"The AI receptionist that speaks your customer's
language. Answers every call. Never takes a day off. Costs less than one day of a
telecaller's salary."*

---

## 2. Architecture (Final — Do Not Change)

```
                          ┌────────────────────────────────────────────┐
                          │                 VPS (Ubuntu 24.04)          │
                          │                                            │
   PSTN calls             │   ┌─────────┐      ┌──────────────────┐    │
 ◄──────────► Vobiz SIP ──┼──►│ Dograh  │─────►│ Sarvam.ai (STT/  │    │
  (DID numbers,           │   │ (Docker)│      │ TTS streaming)   │    │
   WebSocket audio)       │   └────┬────┘      └──────────────────┘    │
                          │        │              ┌──────────────────┐ │
                          │        └─────────────►│ OpenRouter (LLM) │ │
                          │        REST/webhooks  └──────────────────┘ │
                          │        ▼                                   │
                          │   ┌─────────────────────────────────────┐  │
   Browser ◄──HTTPS──► Caddy│   │ Vaani AI App (Next.js 14)         │  │
                          │   │  - Dashboard (agents, campaigns,    │  │
                          │   │    calls, analytics, billing)       │  │
                          │   │  - REST API + Dograh webhooks       │  │
                          │   └───────┬─────────────┬──────────────┘  │
                          │           ▼             ▼                  │
                          │      PostgreSQL 16   Redis 7 (BullMQ)      │
                          │           ▼             ▼                  │
                          │      MinIO (recordings)  Worker (campaign  │
                          │                          dialer process)   │
                          └────────────────────────────────────────────┘
```

**Responsibilities**
- **Dograh** (self-hosted, its own docker-compose): real-time voice pipeline
  (STT→LLM→TTS), call orchestration, telephony abstraction to Vobiz, agent workflows,
  call logs. We do NOT rebuild this — we configure it and call its API.
- **Vaani AI App** (the code we write): multi-tenant SaaS layer around Dograh —
  workspaces, users/roles, agent CRUD (which creates Dograh workflows via API), campaign
  engine, contacts, CDR/transcript/recordings viewer, analytics, billing/wallet,
  landing page.
- **Worker** (same repo, separate process): BullMQ consumer that dials campaign contacts
  through Dograh/Vobiz with pacing, retries, and schedule windows.

---

## 3. Tech Stack — PINNED VERSIONS (install exactly these, nothing newer)

| Layer | Choice | Pinned version |
|---|---|---|
| OS | Ubuntu Server | 24.04 LTS |
| Node | LTS via apt NodeSource | Node 20.x, npm 10.x |
| Framework | Next.js (App Router, TypeScript) | `next@14.2.15`, `react@18.3.1`, `typescript@5.6.3` |
| Styling | Tailwind CSS | `tailwindcss@3.4.14` |
| UI components | shadcn/ui pattern (copied manually — code is given in the guides, do NOT run the interactive CLI) | — |
| Charts | Recharts | `recharts@2.13.3` |
| DB ORM | Prisma | `prisma@5.22.0` + `@prisma/client@5.22.0` |
| DB | PostgreSQL | `postgres:16` (Docker) |
| Queue | BullMQ | `bullmq@5.25.1`, `ioredis@5.4.1` |
| Cache/queue broker | Redis | `redis:7` (Docker) |
| Object storage | MinIO (S3-compatible) | `minio/minio:latest`, client `minio@8.0.2` |
| Auth | Custom: email+password, `bcryptjs@2.4.3`, JWT session cookie via `jose@5.9.6`, sessions table in Postgres | — |
| Validation | Zod | `zod@3.23.8` |
| CSV parsing | PapaParse | `papaparse@5.4.1` |
| Payments | Razorpay (test mode first) | `razorpay@2.9.4` |
| Voice orchestration | Dograh (self-hosted Docker, BSD-2) | latest stable from its repo (guide 04 verifies) |
| Telephony | Vobiz | account + SIP trunk (guide 04) |
| STT/TTS | Sarvam.ai Saarika/Bulbul | API key (guide 04) |
| LLM | OpenRouter | API key (guide 04); default model `meta-llama/llama-3.1-70b-instruct` with fallback chain |
| Reverse proxy | Caddy (auto-HTTPS) | `caddy:2` (Docker) |
| Tests | Vitest for units, curl scripts + manual UI checklists for E2E | `vitest@2.1.3` |

**Why these choices (so nobody re-litigates them):** Next.js App Router + Prisma +
Tailwind is the single most-documented stack in existence — a small model makes the
fewest mistakes on it. Custom cookie auth is fully explicit code (no magic) and avoids
NextAuth version churn. BullMQ gives us retries/scheduling for free. Caddy gives
one-line HTTPS.

---

## 4. Repository Layout (Final)

```
vaani-ai/
├── plan/                        # this playbook (kept in repo for reference)
├── docker-compose.yml           # dev infra: postgres, redis, minio
├── docker-compose.prod.yml      # full prod stack: app, worker, db, redis, minio, caddy
├── Caddyfile
├── .env.example                 # every var documented; real .env is NEVER committed
├── package.json
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── middleware.ts            # auth guard for /dashboard etc.
│   ├── app/
│   │   ├── layout.tsx           # root layout, fonts, theme
│   │   ├── page.tsx             # landing page (marketing)
│   │   ├── (auth)/login/page.tsx
│   │   ├── (auth)/register/page.tsx
│   │   ├── (app)/dashboard/page.tsx
│   │   ├── (app)/agents/...     # agent builder UI
│   │   ├── (app)/campaigns/...  # outbound campaigns
│   │   ├── (app)/contacts/...
│   │   ├── (app)/calls/...      # CDR, transcripts, recordings
│   │   ├── (app)/numbers/...
│   │   ├── (app)/analytics/...
│   │   ├── (app)/billing/...
│   │   ├── (app)/settings/...
│   │   └── api/
│   │       ├── webhooks/dograh/route.ts    # call events from Dograh
│   │       ├── webhooks/razorpay/route.ts
│   │       └── v1/...                       # public REST API (Phase 3)
│   ├── components/ui/           # button.tsx, card.tsx, input.tsx ... (provided in guides)
│   ├── components/              # app-specific components
│   ├── lib/
│   │   ├── db.ts                # Prisma singleton
│   │   ├── auth.ts              # session create/verify, requireUser(), requireRole()
│   │   ├── workspace.ts         # requireWorkspace() tenant scoping helper
│   │   ├── dograh.ts            # Dograh API client (typed, single file)
│   │   ├── queue.ts             # BullMQ queue definitions
│   │   ├── storage.ts           # MinIO client
│   │   ├── money.ts             # paise/rupee helpers, cost calc
│   │   └── utils.ts             # cn() etc.
│   ├── server/actions/          # Next.js server actions (mutations)
│   └── worker/
│       └── index.ts             # campaign dialer worker (run with tsx)
└── scripts/
    ├── smoke-test.sh            # end-to-end curl checks
    └── backup.sh
```

---

## 5. Coding Conventions (Executor MUST Follow)

1. **TypeScript strict.** No `any` unless a guide explicitly uses it. All API payloads
   validated with Zod at the boundary.
2. **Multi-tenancy rule (the most important rule in the project):** EVERY Prisma query
   on a tenant-owned model MUST include `workspaceId` from `requireWorkspace()`.
   Never trust a `workspaceId` from the client. Guides show the pattern; copy it.
3. **Money is integer paise** (INR × 100). Never floats. Helpers live in `lib/money.ts`.
4. **All mutations are Server Actions or Route Handlers** — no client-side direct fetch
   to our DB logic. Forms use `useFormStatus`/`useActionState` as shown in guides.
5. **Every server action:** auth check → zod validate → tenant scope → Prisma →
   `revalidatePath`. In that order.
6. **Errors:** never leak stack traces to the client; return `{ ok: false, error: "..." }`.
   Log the real error server-side with `console.error`.
7. **Secrets** only in `.env`, read via `process.env`. Never in code, never committed.
8. **UI:** dark, premium SaaS look (defined in guide 10). shadcn-style components,
   Tailwind only — no other CSS framework, no inline `style=` blobs.
9. **Every file a guide creates is shown IN FULL.** If a guide shows a file, create it
   exactly. Do not truncate with `// ...rest unchanged`.
10. **Git checkpoint at the end of every phase** (the human operator commits, or Hermes
    commits if the operator's prompt says so — default: Hermes commits with the exact
    message given in the guide).

---

## 6. Executor Operating Rules (Paste Into Hermes System Prompt)

The full copy-paste block lives in `01_vps_and_project_setup.md` §2. Summary:

- You are the **executor**. This playbook is the **plan**. The plan wins every conflict.
- Work on ONE guide file at a time, in numeric order. Never skip ahead.
- After every step: run the **Verify** command, compare against **Expected**, and paste
  both into your final report. If output differs: follow the step's **If it fails**
  block. If still failing after 2 attempts: STOP and report the exact command + full
  error output. Do not improvise fixes outside the guide.
- Never install different versions than pinned. Never add dependencies not listed in
  the guide. Never delete or rewrite files outside the current guide's steps.
- If a guide seems to contradict reality (e.g., an external service UI changed), do the
  minimal thing that satisfies the guide's **Expected** output and note the deviation
  in your report.

---

## 7. Phase Map (the .md files in this folder)

| File | Phase | Output (done =) |
|---|---|---|
| `01_vps_and_project_setup.md` | VPS + project skeleton | VPS hardened, Docker up, repo created, Next.js boots, CI-less but reproducible |
| `02_database_schema_and_prisma.md` | Data model | Full schema migrated, seed data, `npx prisma studio` shows rows |
| `03_authentication.md` | Auth + workspaces + roles | Register/login/logout, session cookie, role guard, audit log |
| `04_dograh_vobiz_sarvam_openrouter_integration.md` | Voice stack | Dograh running, Sarvam/OpenRouter keys live, Vobiz trunk, API client built on Dograh's exact OpenAPI contracts (see `dograh_api_docs.txt`), first real phone call answered by AI |
| `05_agent_builder.md` | Agent CRUD + templates | Create/edit/clone agents from industry templates; saved to DB + Dograh |
| `06_inbound_receptionist.md` | Inbound | Number → agent assignment, greeting, FAQ from KB, message-taking, after-call summary |
| `07_outbound_campaign_engine.md` | Outbound | CSV upload → campaign → worker dials with pacing/retries → live status |
| `08_calls_recordings_analytics.md` | CDR + analytics | Call list/detail, transcript, recording playback, dashboards with charts, cost per call |
| `09_billing_wallet_razorpay.md` | Monetization | Plans, wallet top-up via Razorpay test mode, per-second metering with markup, invoices |
| `10_ui_polish_and_landing_page.md` | Million-dollar UI | Landing page, dark theme, loading/empty states, responsive pass |
| `11_testing_and_acceptance.md` | QA | Vitest suite green, smoke-test.sh green, full manual checklist, test prompts + expected outputs |
| `12_production_deployment.md` | Ship it | docker-compose.prod on VPS, Caddy HTTPS, backups, monitoring, runbook |
| `13_troubleshooting_playbook.md` | When stuck | Symptom → cause → fix table for every known failure mode |

Each guide file is self-contained: goal, prerequisites, exact steps (commands + full
file contents), verify/expected/if-fails per step, and an acceptance checklist.

---

## 8. Scope Reality Check (Honest Note to the Operator)

The full spec document describes a 24-week, 4-phase product. This playbook builds a
**production-ready, revenue-capable v1**: everything in the spec's Phase 1 plus the
most valuable Phase 2 items (multi-tenancy, wallet billing, campaign scheduling/retries,
analytics). Features intentionally deferred to a later playbook (they are NOT skipped,
they are sequenced): live listen/whisper/barge, CRM two-way syncs, white-label/reseller
panel, SAML SSO, WhatsApp campaigns, AI QA auto-scoring, voice cloning. Each is listed
in `11_testing_and_acceptance.md` as the v2 backlog so nothing is lost.

---

## 9. Definition of "Production Ready" for v1

- [ ] A new user can register → create workspace → pick a template agent → assign a
      number → receive a real phone call answered by the AI → see transcript + recording
      + cost in the dashboard. (The "golden path")
- [ ] A user can upload a CSV of 50 contacts → start a campaign → the worker dials with
      pacing and retries → per-contact outcomes visible live.
- [ ] Wallet: Razorpay test-mode top-up credits the wallet; calls debit it per-second
      with markup; low-balance warning shows.
- [ ] All tests in guide 11 pass; smoke-test.sh exits 0 on the production URL.
- [ ] HTTPS on a real domain, daily DB backups, log rotation, uptime ping.

---

## 10. Accounts & Secrets the HUMAN Must Create (Hermes cannot)

Do these BEFORE starting guide 04 (start now — KYC can take days):

| Service | What to get | Where it goes (.env key) |
|---|---|---|
| VPS (Hetzner/DigitalOcean, 4 vCPU/8GB min) | IP + SSH access | — |
| Domain (e.g. vaani.ai / any .com) | DNS A-record → VPS IP | `DOMAIN` |
| Vobiz | account, SIP trunk credentials, 1 test DID number | `VOBIZ_*` (into Dograh's env) |
| Sarvam.ai | API subscription key | `SARVAM_API_KEY` (into Dograh's env) |
| OpenRouter | API key + $10 credit | `OPENROUTER_API_KEY` (into Dograh's env) |
| Razorpay | test-mode Key ID + Secret | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` |
| (optional) Google OAuth | client id/secret for SSO | deferred to v2 |

`.env.example` (created in guide 01) documents every key. The operator pastes real
values into `.env` on the VPS; Hermes never invents or commits secrets.

---

## 11. How to Run This Playbook (Operator Workflow)

1. Read this file fully.
2. Do the account creation in §10.
3. Open `01_vps_and_project_setup.md`. Paste its **kickoff prompt** into Hermes.
4. Watch Hermes work. When it reports, compare its verification outputs against the
   guide's **Expected** blocks.
5. If green → approve the git checkpoint → move to the next guide.
6. If red → paste Hermes the relevant section of `13_troubleshooting_playbook.md`.
7. Guides 01–03 and 05–10 need no paid API calls. Guide 04 is where real money starts
   (small amounts — keep Vobiz/OpenRouter balances low during testing).

**Estimated executor time:** guides 01–03 ≈ 1 day, 04 ≈ 0.5–1 day (depends on Vobiz
KYC), 05–09 ≈ 2–3 days, 10–12 ≈ 1–2 days. A beginner following this should ship v1 in
**5–8 focused days**.
