# 02 — Database Schema & Prisma

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and then execute
> `/root/vaani-ai/plan/02_database_schema_and_prisma.md` exactly. Follow every step in
> order, create every file EXACTLY as shown, run every **Verify** command, and compare
> with **Expected**. On mismatch use the **If it fails** block (max 2 attempts), then
> STOP and report the step number, command, and full error. Never change versions or
> invent new fields/models beyond this guide. End with the FINAL REPORT.
> ---

---

## Goal

The complete v1 data model, migrated into PostgreSQL, with seed data. After this file,
`npx prisma studio` shows a fully relational schema: workspaces, users, memberships,
sessions, audit logs, agents, phone numbers, contacts, contact lists, campaigns,
campaign contacts, calls, call events, wallet + transactions, plans, subscriptions,
invoices.

**Time estimate:** 1–2 hours. **Prerequisite:** guide 01 fully green (docker dev infra
running, `.env` present).

---

## Data model overview (context — do not code from this section)

Tenancy: a `Workspace` owns everything. A `User` can belong to many workspaces via
`Membership` (with a `Role`). The active workspace is stored in the `Session` row.
Every tenant-owned table has `workspaceId` + an index on it.

Billing: `Plan` defines tiers; `Subscription` ties a workspace to a plan; `Wallet`
holds prepaid paise; `WalletTransaction` is an append-only ledger (top-ups and
per-call debits); `Invoice` records Razorpay payments.

Voice: `Agent` is our config record that maps 1:1 to a Dograh workflow
(`dograhWorkflowId`). `PhoneNumber` maps a Vobiz DID to an agent. `Call` is the CDR
(one row per call, updated by webhooks); `CallEvent` is the append-only event stream
(transcript turns, tool calls, status changes).

Outbound: `ContactList` → `Contact`; `Campaign` → `CampaignContact` (per-contact
dial state machine: PENDING → DIALING → ANSWERED/COMPLETED/FAILED/RETRY_SCHEDULED/SKIPPED).

---

## Step 1: prisma.config + schema file

Create `prisma/schema.prisma` with EXACTLY this content (this is the full schema — do
not add or remove models):

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ---------- Tenancy & Auth ----------

enum Role {
  OWNER
  ADMIN
  MANAGER
  AGENT
  VIEWER
}

model Workspace {
  id        String   @id @default(cuid())
  name      String
  slug      String   @unique
  industry  String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  memberships       Membership[]
  agents            Agent[]
  phoneNumbers      PhoneNumber[]
  contactLists      ContactList[]
  contacts          Contact[]
  campaigns         Campaign[]
  calls             Call[]
  wallet            Wallet?
  subscription      Subscription?
  invoices          Invoice[]
  auditLogs         AuditLog[]
}

model User {
  id           String   @id @default(cuid())
  email        String   @unique
  passwordHash String
  fullName     String
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  memberships Membership[]
  sessions    Session[]
}

model Membership {
  id          String   @id @default(cuid())
  userId      String
  workspaceId String
  role        Role     @default(VIEWER)
  createdAt   DateTime @default(now())

  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  workspace Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)

  @@unique([userId, workspaceId])
  @@index([workspaceId])
}

model Session {
  id                String   @id @default(cuid())
  token             String   @unique
  userId            String
  activeWorkspaceId String?
  expiresAt         DateTime
  createdAt         DateTime @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}

model AuditLog {
  id          String   @id @default(cuid())
  workspaceId String
  userId      String?
  action      String
  entity      String
  entityId    String?
  metadata    Json?
  createdAt   DateTime @default(now())

  workspace Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)

  @@index([workspaceId, createdAt])
}

// ---------- Voice Agents & Telephony ----------

enum AgentStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

model Agent {
  id               String      @id @default(cuid())
  workspaceId      String
  name             String
  template         String?     // e.g. "clinic-receptionist"
  systemPrompt     String
  greeting         String
  languageMode     String      @default("auto") // auto | fixed | caller-select
  fixedLanguage    String?     // e.g. "hi", "en-IN"
  voiceId          String      @default("anushka") // Sarvam Bulbul speaker
  llmModel         String      @default("meta-llama/llama-3.1-70b-instruct")
  maxCallSeconds   Int         @default(600)
  dograhWorkflowId String?     // set after publishing to Dograh
  status           AgentStatus @default(DRAFT)
  version          Int         @default(1)
  createdAt        DateTime    @default(now())
  updatedAt        DateTime    @updatedAt

  workspace    Workspace     @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  phoneNumbers PhoneNumber[]
  campaigns    Campaign[]
  calls        Call[]

  @@index([workspaceId])
}

model PhoneNumber {
  id             String   @id @default(cuid())
  workspaceId    String
  number         String   // E.164, e.g. "+9180XXXXXX01"
  label          String?
  provider       String   @default("vobiz")
  vobizNumberId  String?
  agentId        String?
  monthlyRentPaise Int    @default(0)
  createdAt      DateTime @default(now())

  workspace Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  agent     Agent?    @relation(fields: [agentId], references: [id], onDelete: SetNull)

  @@unique([workspaceId, number])
  @@index([workspaceId])
}

// ---------- Contacts & Campaigns ----------

model ContactList {
  id          String   @id @default(cuid())
  workspaceId String
  name        String
  createdAt   DateTime @default(now())

  workspace Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  contacts  Contact[]
  campaigns Campaign[]

  @@index([workspaceId])
}

model Contact {
  id          String   @id @default(cuid())
  workspaceId String
  listId      String?
  phone       String   // E.164
  name        String?
  attributes  Json?    // arbitrary CSV columns, e.g. {"city":"Pune","loan_id":"LN123"}
  dnc         Boolean  @default(false) // do-not-call flag
  createdAt   DateTime @default(now())

  workspace Workspace   @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  list      ContactList? @relation(fields: [listId], references: [id], onDelete: SetNull)
  campaignContacts CampaignContact[]

  @@unique([workspaceId, phone])
  @@index([workspaceId])
}

enum CampaignStatus {
  DRAFT
  SCHEDULED
  RUNNING
  PAUSED
  COMPLETED
  CANCELLED
}

model Campaign {
  id             String         @id @default(cuid())
  workspaceId    String
  name           String
  agentId        String
  listId         String
  status         CampaignStatus @default(DRAFT)
  callsPerMinute Int            @default(10)
  maxAttempts    Int            @default(2)
  retryDelayMin  Int            @default(60)
  callingWindowStart String     @default("09:00") // HH:mm, tenant-local
  callingWindowEnd   String     @default("19:00")
  scheduledAt    DateTime?
  startedAt      DateTime?
  finishedAt     DateTime?
  createdAt      DateTime       @default(now())
  updatedAt      DateTime       @updatedAt

  workspace Workspace        @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  agent     Agent            @relation(fields: [agentId], references: [id])
  list      ContactList      @relation(fields: [listId], references: [id])
  contacts  CampaignContact[]
  calls     Call[]

  @@index([workspaceId])
}

enum CampaignContactStatus {
  PENDING
  DIALING
  COMPLETED
  FAILED
  RETRY_SCHEDULED
  SKIPPED_DNC
}

model CampaignContact {
  id           String                @id @default(cuid())
  campaignId   String
  contactId    String
  status       CampaignContactStatus @default(PENDING)
  attempts     Int                   @default(0)
  lastResult   String?               // e.g. "no-answer", "busy", "completed", "voicemail"
  nextAttemptAt DateTime?
  updatedAt    DateTime              @updatedAt

  campaign Campaign @relation(fields: [campaignId], references: [id], onDelete: Cascade)
  contact  Contact  @relation(fields: [contactId], references: [id], onDelete: Cascade)

  @@unique([campaignId, contactId])
  @@index([campaignId, status])
}

// ---------- Calls (CDR) ----------

enum CallDirection {
  INBOUND
  OUTBOUND
}

enum CallStatus {
  RINGING
  IN_PROGRESS
  COMPLETED
  FAILED
  NO_ANSWER
  BUSY
  VOICEMAIL
}

model Call {
  id             String        @id @default(cuid())
  workspaceId    String
  dograhCallId   String?       @unique
  direction      CallDirection
  status         CallStatus    @default(RINGING)
  fromNumber     String
  toNumber       String
  agentId        String?
  campaignId     String?
  startedAt      DateTime      @default(now())
  answeredAt     DateTime?
  endedAt        DateTime?
  durationSec    Int           @default(0)
  summary        String?
  sentiment      String?       // positive | neutral | negative
  outcome        String?       // e.g. "booked", "qualified", "not-interested", "message-taken"
  recordingKey   String?       // MinIO object key
  transcript     String?       // full plain-text transcript
  costTelephonyPaise Int       @default(0)
  costSttPaise       Int       @default(0)
  costLlmPaise       Int       @default(0)
  costTtsPaise       Int       @default(0)
  billedPaise        Int       @default(0) // what WE charge the tenant (cost + markup)
  createdAt      DateTime      @default(now())

  workspace Workspace  @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  agent     Agent?     @relation(fields: [agentId], references: [id], onDelete: SetNull)
  campaign  Campaign?  @relation(fields: [campaignId], references: [id], onDelete: SetNull)
  events    CallEvent[]

  @@index([workspaceId, createdAt])
  @@index([workspaceId, campaignId])
}

model CallEvent {
  id        String   @id @default(cuid())
  callId    String
  type      String   // "status" | "transcript" | "tool" | "summary"
  payload   Json
  createdAt DateTime @default(now())

  call Call @relation(fields: [callId], references: [id], onDelete: Cascade)

  @@index([callId, createdAt])
}

// ---------- Billing ----------

model Plan {
  id             String  @id @default(cuid())
  code           String  @unique // "starter" | "growth" | "enterprise"
  name           String
  monthlyPricePaise Int
  includedMinutes   Int
  maxAgents         Int
  maxSeats          Int
  markupPercent     Int  @default(40) // our margin over wholesale cost
}

model Subscription {
  id          String   @id @default(cuid())
  workspaceId String   @unique
  planId      String
  status      String   @default("active") // active | past_due | cancelled
  currentPeriodEnd DateTime
  createdAt   DateTime @default(now())

  workspace Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  plan      Plan      @relation(fields: [planId], references: [id])
}

model Wallet {
  id          String   @id @default(cuid())
  workspaceId String   @unique
  balancePaise Int     @default(0)
  lowBalanceAlertPaise Int @default(50000) // ₹500
  updatedAt   DateTime @updatedAt

  workspace Workspace         @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  transactions WalletTransaction[]
}

enum TxnType {
  TOPUP
  CALL_DEBIT
  NUMBER_RENT
  REFUND
  TRIAL_CREDIT
}

model WalletTransaction {
  id          String   @id @default(cuid())
  walletId    String
  type        TxnType
  amountPaise Int      // positive = credit, negative = debit
  balanceAfterPaise Int
  reference   String?  // call id / razorpay payment id
  note        String?
  createdAt   DateTime @default(now())

  wallet Wallet @relation(fields: [walletId], references: [id], onDelete: Cascade)

  @@index([walletId, createdAt])
}

model Invoice {
  id             String   @id @default(cuid())
  workspaceId    String
  razorpayPaymentId String? @unique
  razorpayOrderId   String?
  amountPaise    Int
  gstPaise       Int      @default(0)
  status         String   @default("pending") // pending | paid | failed
  createdAt      DateTime @default(now())

  workspace Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)

  @@index([workspaceId, createdAt])
}
```

**Verify:**
```bash
cd /root/vaani-ai && npx prisma format && npx prisma validate
```
**Expected:** `Prisma schema loaded from prisma/schema.prisma` and
`The schema at prisma/schema.prisma is valid 🚀` (or "valid" without the emoji).
**If it fails:** the error names the line — fix the schema to match the guide text
exactly (most common: a missing closing brace from a copy truncation).

---

## Step 2: Run the first migration

Make sure dev infra from guide 01 is up: `docker compose ps` shows `vaani-db` healthy.

**Do:**
```bash
cd /root/vaani-ai
npx prisma migrate dev --name init
```

**Expected:** `Applying migration '...._init'` then `Your database is now in sync with
your schema.` and `✔ Generated Prisma Client`.
**If it fails:**
- `Can't reach database server` → `docker compose up -d && sleep 10` then retry.
- `P1001`/auth errors → confirm `DATABASE_URL` in `.env` matches
  `postgresql://vaani:vaani_dev_password@localhost:5432/vaani`.

---

## Step 3: Prisma client singleton + money helpers

**File `src/lib/db.ts`:**
```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["warn", "error"] : ["error"],
  });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = db;
```

**File `src/lib/money.ts`:**
```ts
/** All money in this codebase is integer paise (1 INR = 100 paise). */

export function paiseToRupees(paise: number): string {
  return (paise / 100).toFixed(2);
}

export function formatINR(paise: number): string {
  return new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR",
    minimumFractionDigits: 2,
  }).format(paise / 100);
}

/** Apply our markup % to a wholesale cost. */
export function withMarkup(costPaise: number, markupPercent: number): number {
  return Math.round(costPaise * (1 + markupPercent / 100));
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** silent, exit 0.
**If it fails:** `prisma generate` was not run — run `npx prisma generate` and retry.

---

## Step 4: Seed script — plans, demo workspace, demo user, demo data

**File `prisma/seed.ts`** (full content):

```ts
import { PrismaClient } from "@prisma/client";
import bcrypt from "bcryptjs";

const db = new PrismaClient();

async function main() {
  // --- Plans (from the pricing strategy) ---
  const starter = await db.plan.upsert({
    where: { code: "starter" },
    update: {},
    create: {
      code: "starter",
      name: "Starter",
      monthlyPricePaise: 299900, // ₹2,999/mo
      includedMinutes: 500,
      maxAgents: 2,
      maxSeats: 2,
      markupPercent: 40,
    },
  });
  await db.plan.upsert({
    where: { code: "growth" },
    update: {},
    create: {
      code: "growth",
      name: "Growth",
      monthlyPricePaise: 799900, // ₹7,999/mo
      includedMinutes: 2500,
      maxAgents: 10,
      maxSeats: 10,
      markupPercent: 45,
    },
  });
  await db.plan.upsert({
    where: { code: "enterprise" },
    update: {},
    create: {
      code: "enterprise",
      name: "Enterprise",
      monthlyPricePaise: 2499900, // ₹24,999/mo
      includedMinutes: 12000,
      maxAgents: 100,
      maxSeats: 50,
      markupPercent: 50,
    },
  });

  // --- Demo workspace + user (login: demo@vaani.ai / demo1234) ---
  const passwordHash = await bcrypt.hash("demo1234", 10);
  const user = await db.user.upsert({
    where: { email: "demo@vaani.ai" },
    update: {},
    create: { email: "demo@vaani.ai", passwordHash, fullName: "Demo Owner" },
  });

  const workspace = await db.workspace.upsert({
    where: { slug: "demo-clinic" },
    update: {},
    create: { name: "Demo Dental Clinic", slug: "demo-clinic", industry: "healthcare" },
  });

  await db.membership.upsert({
    where: { userId_workspaceId: { userId: user.id, workspaceId: workspace.id } },
    update: { role: "OWNER" },
    create: { userId: user.id, workspaceId: workspace.id, role: "OWNER" },
  });

  await db.wallet.upsert({
    where: { workspaceId: workspace.id },
    update: {},
    create: { workspaceId: workspace.id, balancePaise: 100000 }, // ₹1,000 trial credit
  });

  await db.subscription.upsert({
    where: { workspaceId: workspace.id },
    update: {},
    create: {
      workspaceId: workspace.id,
      planId: starter.id,
      status: "active",
      currentPeriodEnd: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000),
    },
  });

  // --- Demo agent (template: clinic receptionist) ---
  const agent = await db.agent.create({
    data: {
      workspaceId: workspace.id,
      name: "Front Desk — Priya",
      template: "clinic-receptionist",
      greeting:
        "Namaste! Thank you for calling Demo Dental Clinic. Main aapki kya madad kar sakti hoon?",
      systemPrompt: `You are Priya, the AI receptionist of Demo Dental Clinic, Bengaluru.
You speak Hindi, English, and Hinglish, matching the caller's language.
Your jobs: (1) answer FAQs — timings 10am-8pm Mon-Sat, address MG Road, (2) book,
reschedule or cancel appointments, (3) take a message for the doctor.
Rules: be warm and concise, never give medical advice, confirm name + phone number
before booking, and if the caller is upset or asks for a human, say you will have the
clinic manager call back. End every call by summarizing what was agreed.`,
      languageMode: "auto",
      voiceId: "anushka",
      status: "DRAFT",
    },
  });

  // --- Demo contact list + contacts ---
  const list = await db.contactList.create({
    data: { workspaceId: workspace.id, name: "Appointment reminders — July" },
  });
  await db.contact.createMany({
    data: [
      { workspaceId: workspace.id, listId: list.id, phone: "+919900000001", name: "Ravi Kumar", attributes: { city: "Bengaluru" } },
      { workspaceId: workspace.id, listId: list.id, phone: "+919900000002", name: "Sunita Sharma", attributes: { city: "Mysuru" } },
      { workspaceId: workspace.id, listId: list.id, phone: "+919900000003", name: "Amit Patel", attributes: { city: "Hubballi" }, dnc: true },
    ],
  });

  // --- Demo campaign (draft) ---
  await db.campaign.create({
    data: {
      workspaceId: workspace.id,
      name: "July checkup reminders",
      agentId: agent.id,
      listId: list.id,
      status: "DRAFT",
      callsPerMinute: 5,
    },
  });

  // --- One demo call (so the calls page has data before real telephony exists) ---
  await db.call.create({
    data: {
      workspaceId: workspace.id,
      direction: "INBOUND",
      status: "COMPLETED",
      fromNumber: "+919812345678",
      toNumber: "+918040001234",
      agentId: agent.id,
      durationSec: 184,
      summary:
        "Caller Ramesh asked about teeth-cleaning pricing (₹1,500) and booked a slot for Saturday 11am. Confirmed phone number. Sent no SMS (demo).",
      sentiment: "positive",
      outcome: "booked",
      transcript:
        "AI: Namaste! Thank you for calling Demo Dental Clinic...\nCaller: Kitna charge hai cleaning ka?\nAI: Cleaning ka charge ₹1,500 hai...",
      costTelephonyPaise: 92,
      costSttPaise: 55,
      costLlmPaise: 38,
      costTtsPaise: 74,
      billedPaise: 362,
    },
  });

  console.log("Seed complete:");
  console.log("  login:    demo@vaani.ai / demo1234");
  console.log("  workspace: Demo Dental Clinic (demo-clinic)");
  console.log("  plans:    starter, growth, enterprise");
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(() => db.$disconnect());
```

Add this to `package.json` at top level (merge, do not replace other keys):
```json
"prisma": {
  "seed": "tsx prisma/seed.ts"
}
```

**Do:**
```bash
cd /root/vaani-ai && npm run prisma:seed
```
**Expected:** prints `Seed complete:` plus the three info lines, exit code 0.
**If it fails:** `Unique constraint` errors mean it ran twice — safe to re-run
(createMany on contacts is not idempotent; if re-running causes duplicates, run
`npx prisma migrate reset --force` then seed again — this wipes dev data, which is
fine in development).

---

## Step 5: Verify the data is real

**Do:**
```bash
cd /root/vaani-ai
docker exec vaani-db psql -U vaani -d vaani -c "\dt" | head -n 25
docker exec vaani-db psql -U vaani -d vaani -c 'SELECT code, "monthlyPricePaise" FROM "Plan" ORDER BY 1;'
docker exec vaani-db psql -U vaani -d vaani -c 'SELECT email FROM "User";'
docker exec vaani-db psql -U vaani -d vaani -c 'SELECT count(*) FROM "Contact";'
```

**Expected:**
- `\dt` lists ~18 tables including `Agent`, `Call`, `CallEvent`, `Campaign`,
  `CampaignContact`, `Contact`, `Invoice`, `Membership`, `Plan`, `Session`,
  `Subscription`, `User`, `Wallet`, `WalletTransaction`, `Workspace`.
- Plans: three rows (`enterprise 2499900`, `growth 799900`, `starter 299900`).
- Users: `demo@vaani.ai`.
- Contacts count: `3`.

**If it fails:** report which query returned wrong output and the migration log from
`ls prisma/migrations/`.

---

## Step 6: Git checkpoint

**Do:**
```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 02: full prisma schema, migrations, seed data"
```

---

## Acceptance Checklist

- [ ] `npx prisma validate` passes
- [ ] `prisma/migrations/` contains one `*_init` migration
- [ ] Seed script exits 0 and prints the demo credentials
- [ ] psql shows 18 app tables, 3 plans, 1 user, 3 contacts
- [ ] `npm run typecheck` exits 0
- [ ] Git commit `phase 02: ...` exists

## FINAL REPORT format

```
STEP 1..6: PASS/FAIL — <one line of evidence each>
ACCEPTANCE: n/6 checked
NOTES: <deviations, e.g. migrate reset used>
```
