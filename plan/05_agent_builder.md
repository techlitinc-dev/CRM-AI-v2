# 05 — AI Agent Builder

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/05_agent_builder.md` exactly. Create every file with the EXACT
> contents shown. Run every Verify, compare with Expected, max 2 fix attempts, then
> STOP and report. All DB queries MUST go through `requireWorkspace()` — never trust
> client-supplied workspace ids. End with the FINAL REPORT.
> ---

---

## Goal

The heart of the product: users create AI voice agents from industry templates,
edit persona/voice/language/LLM, and **publish** — which creates (or updates) the
matching workflow in Dograh. After this phase the app has: template gallery, agent
list page, agent create/edit form, publish/unpublish, clone, archive.

**Time estimate:** 3 hours. **Prerequisites:** guides 01–04 green (04 Step 7 may be
deferred, but `src/lib/dograh.ts` must exist).

---

## Step 1: Industry template library

These templates are the "go live in 30 minutes" magic. Full file, exact content.

**File `src/lib/templates.ts`:**

```ts
export type AgentTemplate = {
  code: string;
  name: string;
  industry: string;
  description: string;
  greeting: string;
  systemPrompt: string;
  suggestedVoice: string;
};

export const AGENT_TEMPLATES: AgentTemplate[] = [
  {
    code: "clinic-receptionist",
    name: "Clinic Receptionist",
    industry: "Healthcare",
    description: "Answers FAQs, books/reschedules appointments, takes messages for doctors.",
    greeting: "Namaste! Thank you for calling {{business_name}}. How may I help you today?",
    suggestedVoice: "anushka",
    systemPrompt: `You are the AI receptionist of {{business_name}}.
You speak Hindi, English and Hinglish — always match the caller's language.
Jobs: (1) answer FAQs about timings, location, services and prices using only the
facts given to you, (2) book, reschedule or cancel appointments — always confirm the
caller's name and phone number before booking, (3) take a detailed message for the
doctor or manager when needed.
Rules: never give medical advice or diagnoses; be warm, patient and concise; if the
caller is upset or explicitly asks for a human, promise a callback from the clinic
manager. End every call by summarizing what was agreed.`,
  },
  {
    code: "real-estate-qualifier",
    name: "Real Estate Lead Qualifier",
    industry: "Real Estate",
    description: "Qualifies property inquiries: budget, location, timeline; schedules site visits.",
    greeting: "Hello! Thank you for your interest in {{business_name}}. I'd love to help you find the right property.",
    suggestedVoice: "arvind",
    systemPrompt: `You are a property consultant for {{business_name}}.
Match the caller's language (Hindi/English/Hinglish).
Jobs: (1) understand requirement — buy/rent, BHK, budget range, preferred locations,
possession timeline, (2) answer project questions from provided facts only,
(3) schedule a site visit — confirm date, time and phone number.
Rules: never invent prices, offers or possession dates; if unsure, say the sales team
will confirm on WhatsApp. Score the lead before ending: HOT (site visit fixed or
budget+timeline clear), WARM (interested, no timeline), COLD (just browsing) — and say
the next step clearly.`,
  },
  {
    code: "emi-reminder",
    name: "EMI / Payment Reminder",
    industry: "BFSI / Collections",
    description: "Polite payment reminders with amount, due date and payment-link offer.",
    greeting: "Namaste, this is a courtesy call from {{business_name}} regarding your account.",
    suggestedVoice: "anushka",
    systemPrompt: `You are a polite payment-reminder agent for {{business_name}}.
Match the caller's language. ALWAYS identify yourself as an automated calling agent
in the first sentence.
Jobs: (1) remind about the pending amount and due date (use only provided values),
(2) offer to send a payment link on WhatsApp/SMS, (3) note a promise-to-pay date if
the caller gives one.
Rules: NEVER threaten, harass, or call the caller's character into question; follow
RBI fair-practices tone; if the caller disputes the amount, log the dispute and say
the accounts team will call back; if the caller says "stop calling", apologize,
confirm the number will be marked do-not-call, and end immediately.`,
  },
  {
    code: "salon-booking",
    name: "Salon & Spa Booking",
    industry: "Beauty & Wellness",
    description: "Books services, quotes prices, manages slots and cancellations.",
    greeting: "Hi! Thanks for calling {{business_name}}. Looking to book a service today?",
    suggestedVoice: "anushka",
    systemPrompt: `You are the front-desk assistant of {{business_name}} salon.
Match the caller's language.
Jobs: (1) quote services and prices from the provided list only, (2) book appointments
— service, date, time, stylist preference, caller name + phone, (3) reschedule or
cancel bookings.
Rules: suggest the next available slot if the requested one is taken; never invent
discounts; end by repeating the full booking details back to the caller.`,
  },
  {
    code: "delivery-confirmation",
    name: "Delivery / Order Confirmation",
    industry: "E-commerce & Logistics",
    description: "Confirms orders, delivery slots and COD amounts; reduces RTO.",
    greeting: "Hello! This is an automated confirmation call from {{business_name}} about your recent order.",
    suggestedVoice: "arvind",
    systemPrompt: `You are an order-confirmation agent for {{business_name}}.
Match the caller's language. Identify yourself as an automated agent immediately.
Jobs: (1) confirm the order id, items count and COD amount (use provided values only),
(2) confirm or reschedule the delivery date/slot, (3) confirm the delivery address
landmark.
Rules: if the caller cancels, capture the reason politely; if unreachable answers
(voicemail), end cleanly. Keep the call under 90 seconds unless the caller has
questions. End with a one-line summary: confirmed / rescheduled / cancelled + reason.`,
  },
  {
    code: "nps-survey",
    name: "Feedback / NPS Survey",
    industry: "Any",
    description: "Short post-service surveys with score capture and verbatim feedback.",
    greeting: "Hi! This is a 30-second feedback call from {{business_name}}. Is now a good time?",
    suggestedVoice: "anushka",
    systemPrompt: `You are a feedback-collection agent for {{business_name}}.
Match the caller's language. Identify as automated; ask permission before starting.
Jobs: (1) ask for a 0-10 rating, (2) ask the main reason for the score,
(3) if score <= 6, apologize and ask what went wrong; if >= 9, thank warmly and ask
what they loved.
Rules: maximum 3 questions; if the caller declines, thank them and end immediately;
end by thanking them and summarizing the score given.`,
  },
];

export function getTemplate(code: string): AgentTemplate | undefined {
  return AGENT_TEMPLATES.find((t) => t.code === code);
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 2: Server actions — agent CRUD + publish to Dograh

**File `src/server/actions/agents.ts`** (full content):

```ts
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";
import { requireRole } from "@/lib/auth";
import { audit } from "@/lib/audit";
import { getTemplate } from "@/lib/templates";
import {
  buildWorkflowDefinition,
  dograhCreateWorkflow,
  dograhUpdateWorkflow,
  dograhPublishWorkflow,
  DograhError,
} from "@/lib/dograh";

export type ActionResult = { ok: boolean; error?: string; id?: string };

const agentSchema = z.object({
  name: z.string().min(2).max(80),
  template: z.string().optional(),
  greeting: z.string().min(5).max(500),
  systemPrompt: z.string().min(20).max(8000),
  languageMode: z.enum(["auto", "fixed", "caller-select"]),
  fixedLanguage: z.string().max(10).optional(),
  voiceId: z.string().min(1).max(40),
  llmModel: z.string().min(3).max(120),
  maxCallSeconds: z.coerce.number().int().min(60).max(3600),
});

export async function createAgentAction(input: unknown): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const parsed = agentSchema.safeParse(input);
    if (!parsed.success) return { ok: false, error: "Please check the form fields." };

    const agent = await db.agent.create({
      data: { ...parsed.data, workspaceId: ctx.workspaceId, status: "DRAFT" },
    });
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "agent.create", entity: "Agent", entityId: agent.id,
      metadata: { name: agent.name },
    });
    revalidatePath("/agents");
    return { ok: true, id: agent.id };
  } catch (e) {
    return handleError(e);
  }
}

export async function createAgentFromTemplateAction(templateCode: string): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const t = getTemplate(templateCode);
    if (!t) return { ok: false, error: "Unknown template." };
    const workspace = await db.workspace.findUniqueOrThrow({ where: { id: ctx.workspaceId } });

    const agent = await db.agent.create({
      data: {
        workspaceId: ctx.workspaceId,
        name: `${t.name} — ${workspace.name}`,
        template: t.code,
        greeting: t.greeting,
        systemPrompt: t.systemPrompt,
        languageMode: "auto",
        voiceId: t.suggestedVoice,
        status: "DRAFT",
      },
    });
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "agent.create_from_template", entity: "Agent", entityId: agent.id,
      metadata: { template: templateCode },
    });
    revalidatePath("/agents");
    return { ok: true, id: agent.id };
  } catch (e) {
    return handleError(e);
  }
}

export async function updateAgentAction(agentId: string, input: unknown): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const parsed = agentSchema.safeParse(input);
    if (!parsed.success) return { ok: false, error: "Please check the form fields." };

    // Tenant scope: the WHERE includes workspaceId — an id from the URL is not enough.
    const updated = await db.agent.updateMany({
      where: { id: agentId, workspaceId: ctx.workspaceId },
      data: { ...parsed.data, version: { increment: 1 } },
    });
    if (updated.count === 0) return { ok: false, error: "Agent not found." };

    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "agent.update", entity: "Agent", entityId: agentId,
    });
    revalidatePath("/agents");
    revalidatePath(`/agents/${agentId}`);
    return { ok: true, id: agentId };
  } catch (e) {
    return handleError(e);
  }
}

export async function publishAgentAction(agentId: string): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const agent = await db.agent.findFirst({
      where: { id: agentId, workspaceId: ctx.workspaceId },
    });
    if (!agent) return { ok: false, error: "Agent not found." };
    const workspace = await db.workspace.findUniqueOrThrow({ where: { id: ctx.workspaceId } });

    // Build a real Dograh workflow_definition (startCall → agentNode → webhook → endCall).
    // Dograh caps max_call_duration at 1200s — clamp.
    const fill = (t: string) => t.replaceAll("{{business_name}}", workspace.name);
    const maxSecs = Math.min(1200, agent.maxCallSeconds);
    const definition = buildWorkflowDefinition({
      name: agent.name,
      greeting: fill(agent.greeting),
      systemPrompt: fill(agent.systemPrompt),
      maxCallSeconds: maxSecs,
    });

    let dograhWorkflowId = agent.dograhWorkflowId;
    let dograhWorkflowUuid = agent.dograhWorkflowUuid;
    if (dograhWorkflowId) {
      await dograhUpdateWorkflow(Number(dograhWorkflowId), {
        name: agent.name,
        workflow_definition: definition,
        workflow_configurations: { max_call_duration: maxSecs },
      });
    } else {
      const wf = await dograhCreateWorkflow(agent.name, definition);
      dograhWorkflowId = String(wf.id);
      dograhWorkflowUuid = wf.workflow_uuid ?? null;
    }
    await dograhPublishWorkflow(Number(dograhWorkflowId));

    await db.agent.update({
      where: { id: agent.id },
      data: { status: "PUBLISHED", dograhWorkflowId, dograhWorkflowUuid },
    });
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "agent.publish", entity: "Agent", entityId: agent.id,
      metadata: { dograhWorkflowId },
    });
    revalidatePath("/agents");
    return { ok: true, id: agent.id };
  } catch (e) {
    return handleError(e);
  }
}

export async function cloneAgentAction(agentId: string): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const agent = await db.agent.findFirst({
      where: { id: agentId, workspaceId: ctx.workspaceId },
    });
    if (!agent) return { ok: false, error: "Agent not found." };
    const { id, dograhWorkflowId, createdAt, updatedAt, ...rest } = agent;
    const copy = await db.agent.create({
      data: { ...rest, name: `${agent.name} (copy)`, status: "DRAFT", version: 1 },
    });
    revalidatePath("/agents");
    return { ok: true, id: copy.id };
  } catch (e) {
    return handleError(e);
  }
}

export async function archiveAgentAction(agentId: string): Promise<ActionResult> {
  try {
    const ctx = await requireRole("ADMIN");
    const updated = await db.agent.updateMany({
      where: { id: agentId, workspaceId: ctx.workspaceId },
      data: { status: "ARCHIVED" },
    });
    if (updated.count === 0) return { ok: false, error: "Agent not found." };
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "agent.archive", entity: "Agent", entityId: agentId,
    });
    revalidatePath("/agents");
    return { ok: true };
  } catch (e) {
    return handleError(e);
  }
}

function handleError(e: unknown): ActionResult {
  if (e instanceof DograhError) {
    console.error(e);
    return { ok: false, error: "Voice engine error. Check Dograh is running (guide 04)." };
  }
  if (e instanceof Error && e.message === "FORBIDDEN") {
    return { ok: false, error: "You need an Admin or Owner role for this." };
  }
  console.error(e);
  return { ok: false, error: "Something went wrong. Please try again." };
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0. (If `cloneAgentAction` warns about unused vars `id`,
`dograhWorkflowId` etc. — that is a lint warning, not a type error; typecheck must pass.)

**Note on voice / LLM / language settings (v1 simplification):** the agent form
collects `voiceId`, `llmModel`, and `languageMode`, and they are stored per agent —
but the minimal `workflow_definition` we publish does not pin them per node. Dograh
applies its org-level model configurations (Sarvam STT/TTS + OpenRouter LLM, set in
guide 04 Step 2) as the defaults. Per-agent voice/model pinning maps to Dograh's
model-configuration API and is a v2 item (guide 11 Step 7 backlog); the fields are
already in the DB so no migration is needed later. Do not try to hack them into the
definition in v1.

---

## Step 3: App shell — sidebar layout for the (app) group

All app pages share this shell. Full files.

**File `src/app/(app)/layout.tsx`:**
```tsx
import Link from "next/link";
import { redirect } from "next/navigation";
import { requireWorkspace } from "@/lib/auth";
import { logoutAction } from "@/server/actions/auth";
import { Button } from "@/components/ui/button";
import { db } from "@/lib/db";
import { formatINR } from "@/lib/money";
import {
  LayoutDashboard, Bot, PhoneOutgoing, Users, PhoneCall, Phone, BarChart3, Wallet, Settings,
} from "lucide-react";

const NAV = [
  { href: "/dashboard", label: "Dashboard", icon: LayoutDashboard },
  { href: "/agents", label: "Agents", icon: Bot },
  { href: "/campaigns", label: "Campaigns", icon: PhoneOutgoing },
  { href: "/contacts", label: "Contacts", icon: Users },
  { href: "/calls", label: "Calls", icon: PhoneCall },
  { href: "/numbers", label: "Numbers", icon: Phone },
  { href: "/analytics", label: "Analytics", icon: BarChart3 },
  { href: "/billing", label: "Billing", icon: Wallet },
  { href: "/settings", label: "Settings", icon: Settings },
];

export default async function AppLayout({ children }: { children: React.ReactNode }) {
  let ctx;
  try {
    ctx = await requireWorkspace();
  } catch {
    redirect("/login");
  }
  const wallet = await db.wallet.findUnique({ where: { workspaceId: ctx.workspaceId } });

  return (
    <div className="flex min-h-screen">
      <aside className="flex w-60 flex-col border-r bg-card">
        <div className="p-5 text-lg font-bold">
          Vaani <span className="text-primary">AI</span>
        </div>
        <nav className="flex-1 space-y-1 px-3">
          {NAV.map(({ href, label, icon: Icon }) => (
            <Link
              key={href}
              href={href}
              className="flex items-center gap-3 rounded-md px-3 py-2 text-sm text-muted-foreground transition-colors hover:bg-muted hover:text-foreground"
            >
              <Icon className="h-4 w-4" />
              {label}
            </Link>
          ))}
        </nav>
        <div className="border-t p-4">
          <p className="text-xs text-muted-foreground">Wallet</p>
          <p className="font-semibold text-primary">{formatINR(wallet?.balancePaise ?? 0)}</p>
          <p className="mt-2 truncate text-xs text-muted-foreground">{ctx.user.email}</p>
          <form action={logoutAction} className="mt-2">
            <Button variant="ghost" size="sm" className="w-full justify-start px-0">
              Sign out
            </Button>
          </form>
        </div>
      </aside>
      <main className="flex-1 p-8">{children}</main>
    </div>
  );
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 4: Agents list page + template gallery

**File `src/app/(app)/agents/page.tsx`:**
```tsx
import Link from "next/link";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { AGENT_TEMPLATES } from "@/lib/templates";
import { createAgentFromTemplateAction } from "@/server/actions/agents";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { redirect } from "next/navigation";

const STATUS_STYLE: Record<string, string> = {
  DRAFT: "bg-yellow-500/10 text-yellow-400",
  PUBLISHED: "bg-green-500/10 text-green-400",
  ARCHIVED: "bg-muted text-muted-foreground",
};

export default async function AgentsPage() {
  let ctx;
  try {
    ctx = await requireWorkspace();
  } catch {
    redirect("/login");
  }
  const agents = await db.agent.findMany({
    where: { workspaceId: ctx.workspaceId, NOT: { status: "ARCHIVED" } },
    orderBy: { updatedAt: "desc" },
  });

  async function fromTemplate(formData: FormData) {
    "use server";
    const code = String(formData.get("template"));
    const res = await createAgentFromTemplateAction(code);
    if (res.ok && res.id) redirect(`/agents/${res.id}`);
  }

  return (
    <div className="space-y-8">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">AI Agents</h1>
        <Button asChild><Link href="/agents/new">New blank agent</Link></Button>
      </div>

      {agents.length === 0 ? (
        <p className="text-muted-foreground">
          No agents yet. Start from a template below — you can be live in 30 minutes.
        </p>
      ) : (
        <div className="grid gap-4 sm:grid-cols-2 xl:grid-cols-3">
          {agents.map((a) => (
            <Link key={a.id} href={`/agents/${a.id}`}>
              <Card className="h-full transition-colors hover:border-primary/50">
                <CardHeader>
                  <div className="flex items-center justify-between">
                    <CardTitle className="text-base">{a.name}</CardTitle>
                    <span className={`rounded-full px-2 py-0.5 text-xs ${STATUS_STYLE[a.status]}`}>
                      {a.status}
                    </span>
                  </div>
                </CardHeader>
                <CardContent className="space-y-1 text-sm text-muted-foreground">
                  <p>Voice: {a.voiceId} · Lang: {a.languageMode}</p>
                  <p className="truncate">{a.llmModel}</p>
                  <p>v{a.version}</p>
                </CardContent>
              </Card>
            </Link>
          ))}
        </div>
      )}

      <section>
        <h2 className="mb-4 text-lg font-semibold">Template gallery</h2>
        <div className="grid gap-4 sm:grid-cols-2 xl:grid-cols-3">
          {AGENT_TEMPLATES.map((t) => (
            <Card key={t.code}>
              <CardHeader>
                <CardTitle className="text-base">{t.name}</CardTitle>
                <p className="text-xs text-primary">{t.industry}</p>
              </CardHeader>
              <CardContent className="space-y-3">
                <p className="text-sm text-muted-foreground">{t.description}</p>
                <form action={fromTemplate}>
                  <input type="hidden" name="template" value={t.code} />
                  <Button variant="outline" size="sm" className="w-full">Use template</Button>
                </form>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>
    </div>
  );
}
```

---

## Step 5: Agent editor (new + edit share one form)

**File `src/app/(app)/agents/new/page.tsx`:**
```tsx
import { AgentForm } from "../agent-form";

export default function NewAgentPage() {
  return (
    <div className="max-w-2xl space-y-6">
      <h1 className="text-2xl font-bold">New agent</h1>
      <AgentForm mode="create" />
    </div>
  );
}
```

**File `src/app/(app)/agents/[id]/page.tsx`:**
```tsx
import { notFound, redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { AgentForm } from "../agent-form";

export default async function EditAgentPage({ params }: { params: { id: string } }) {
  let ctx;
  try {
    ctx = await requireWorkspace();
  } catch {
    redirect("/login");
  }
  const agent = await db.agent.findFirst({
    where: { id: params.id, workspaceId: ctx.workspaceId },
  });
  if (!agent) notFound();

  return (
    <div className="max-w-2xl space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">{agent.name}</h1>
        <span className="text-sm text-muted-foreground">status: {agent.status} · v{agent.version}</span>
      </div>
      <AgentForm mode="edit" agent={agent} />
    </div>
  );
}
```

**File `src/app/(app)/agents/agent-form.tsx`** (client component, full content):
```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import type { Agent } from "@prisma/client";
import {
  createAgentAction, updateAgentAction, publishAgentAction,
  cloneAgentAction, archiveAgentAction,
} from "@/server/actions/agents";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

const VOICES = ["anushka", "arvind", "abhilash", "manisha", "vidya", "arya", "karun", "hitesh"];
const MODELS = [
  { id: "meta-llama/llama-3.1-70b-instruct", label: "Llama 3.1 70B — balanced (default)" },
  { id: "deepseek/deepseek-chat", label: "DeepSeek Chat — cheapest, simple FAQ agents" },
  { id: "google/gemini-flash-1.5", label: "Gemini Flash — fast, good Hinglish" },
  { id: "anthropic/claude-3.5-sonnet", label: "Claude 3.5 Sonnet — premium sales calls" },
];
const LANGUAGES = [
  { id: "auto", label: "Auto-detect (recommended)" },
  { id: "fixed", label: "Fixed language" },
  { id: "caller-select", label: "Caller chooses (IVR-style)" },
];

export function AgentForm({ mode, agent }: { mode: "create" | "edit"; agent?: Agent }) {
  const router = useRouter();
  const [error, setError] = useState<string | null>(null);
  const [notice, setNotice] = useState<string | null>(null);
  const [busy, setBusy] = useState<string | null>(null);

  async function run(label: string, fn: () => Promise<{ ok: boolean; error?: string; id?: string }>) {
    setBusy(label); setError(null); setNotice(null);
    const res = await fn();
    setBusy(null);
    if (!res.ok) return setError(res.error ?? "Failed.");
    setNotice(`${label} done.`);
    router.refresh();
    if (mode === "create" && res.id) router.push(`/agents/${res.id}`);
  }

  function formData(e: React.FormEvent<HTMLFormElement>) {
    const f = new FormData(e.currentTarget);
    return {
      name: f.get("name"), greeting: f.get("greeting"), systemPrompt: f.get("systemPrompt"),
      languageMode: f.get("languageMode"), fixedLanguage: f.get("fixedLanguage") || undefined,
      voiceId: f.get("voiceId"), llmModel: f.get("llmModel"), maxCallSeconds: f.get("maxCallSeconds"),
      template: agent?.template ?? undefined,
    };
  }

  return (
    <Card>
      <CardHeader><CardTitle>Configuration</CardTitle></CardHeader>
      <CardContent>
        <form
          onSubmit={(e) => {
            e.preventDefault();
            run(mode === "create" ? "Create" : "Save", () =>
              mode === "create" ? createAgentAction(formData(e)) : updateAgentAction(agent!.id, formData(e))
            );
          }}
          className="space-y-4"
        >
          <label className="block space-y-1">
            <span className="text-sm text-muted-foreground">Agent name</span>
            <Input name="name" defaultValue={agent?.name} required placeholder="Front Desk — Priya" />
          </label>
          <label className="block space-y-1">
            <span className="text-sm text-muted-foreground">Greeting (first thing callers hear)</span>
            <textarea name="greeting" defaultValue={agent?.greeting} required rows={2}
              className="w-full rounded-md border border-border bg-transparent px-3 py-2 text-sm" />
          </label>
          <label className="block space-y-1">
            <span className="text-sm text-muted-foreground">System prompt (personality, rules, knowledge)</span>
            <textarea name="systemPrompt" defaultValue={agent?.systemPrompt} required rows={10}
              className="w-full rounded-md border border-border bg-transparent px-3 py-2 text-sm font-mono" />
          </label>
          <div className="grid gap-4 sm:grid-cols-2">
            <label className="block space-y-1">
              <span className="text-sm text-muted-foreground">Language mode</span>
              <select name="languageMode" defaultValue={agent?.languageMode ?? "auto"}
                className="h-9 w-full rounded-md border border-border bg-card px-3 text-sm">
                {LANGUAGES.map((l) => <option key={l.id} value={l.id}>{l.label}</option>)}
              </select>
            </label>
            <label className="block space-y-1">
              <span className="text-sm text-muted-foreground">Fixed language (if fixed)</span>
              <Input name="fixedLanguage" defaultValue={agent?.fixedLanguage ?? ""} placeholder="hi / en-IN / ta…" />
            </label>
            <label className="block space-y-1">
              <span className="text-sm text-muted-foreground">Voice (Sarvam Bulbul)</span>
              <select name="voiceId" defaultValue={agent?.voiceId ?? "anushka"}
                className="h-9 w-full rounded-md border border-border bg-card px-3 text-sm">
                {VOICES.map((v) => <option key={v} value={v}>{v}</option>)}
              </select>
            </label>
            <label className="block space-y-1">
              <span className="text-sm text-muted-foreground">LLM (OpenRouter)</span>
              <select name="llmModel" defaultValue={agent?.llmModel ?? MODELS[0].id}
                className="h-9 w-full rounded-md border border-border bg-card px-3 text-sm">
                {MODELS.map((m) => <option key={m.id} value={m.id}>{m.label}</option>)}
              </select>
            </label>
            <label className="block space-y-1">
              <span className="text-sm text-muted-foreground">Max call length (seconds)</span>
              <Input name="maxCallSeconds" type="number" defaultValue={agent?.maxCallSeconds ?? 600} min={60} max={3600} />
            </label>
          </div>

          {error && <p className="text-sm text-red-400">{error}</p>}
          {notice && <p className="text-sm text-green-400">{notice}</p>}

          <div className="flex flex-wrap gap-2 pt-2">
            <Button type="submit" disabled={busy !== null}>
              {busy === "Create" || busy === "Save" ? "Saving…" : mode === "create" ? "Create agent" : "Save changes"}
            </Button>
            {mode === "edit" && (
              <>
                <Button type="button" variant="outline" disabled={busy !== null}
                  onClick={() => run("Publish", () => publishAgentAction(agent!.id))}>
                  {busy === "Publish" ? "Publishing…" : "Publish to voice engine"}
                </Button>
                <Button type="button" variant="ghost" disabled={busy !== null}
                  onClick={() => run("Clone", () => cloneAgentAction(agent!.id))}>
                  Clone
                </Button>
                <Button type="button" variant="destructive" disabled={busy !== null}
                  onClick={() => run("Archive", async () => {
                    const r = await archiveAgentAction(agent!.id);
                    if (r.ok) router.push("/agents");
                    return r;
                  })}>
                  Archive
                </Button>
              </>
            )}
          </div>
          {mode === "edit" && agent?.dograhWorkflowId && (
            <p className="text-xs text-muted-foreground">Dograh workflow: {agent.dograhWorkflowId}</p>
          )}
        </form>
      </CardContent>
    </Card>
  );
}
```

**Verify:**
```bash
npm run typecheck && npm run build
```
**Expected:** both exit 0; build route table includes `/agents`, `/agents/new`,
`/agents/[id]`.
**If it fails:** the error names the file — re-copy that file exactly.

---

## Step 6: Functional test (dev server + browser or curl-assisted)

```bash
cd /root/vaani-ai
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15
```

**Browser test (operator, via SSH tunnel `ssh -L 3000:localhost:3000 root@<VPS_IP>`):**

| # | Action | Expected |
|---|---|---|
| 1 | Login as `demo@vaani.ai / demo1234`, open `/agents` | Seed agent "Front Desk — Priya" appears as DRAFT; 6 template cards visible; sidebar shows ₹1,000.00 wallet |
| 2 | Click **Use template** on "Real Estate Lead Qualifier" | Redirected to edit page; name pre-filled "Real Estate Lead Qualifier — Demo Dental Clinic" |
| 3 | Change greeting text, click **Save changes** | Green "Save done." notice; version increments to v2 |
| 4 | Click **Clone** | "Clone done."; back on `/agents` a "… (copy)" DRAFT appears |
| 5 | Click **Publish to voice engine** | If Dograh is up (guide 04): green notice, status flips to PUBLISHED, Dograh workflow id shows at bottom. If Dograh is NOT running: red error "Voice engine error…" — this is also a correct result for this test; note it |
| 6 | On the copy, click **Archive** | Returns to `/agents`; copy no longer listed |

**DB verification (Hermes runs):**
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 'SELECT name, status, version, "dograhWorkflowId" IS NOT NULL AS published FROM "Agent" ORDER BY "createdAt";'
docker exec vaani-db psql -U vaani -d vaani -c \
 'SELECT action, entity FROM "AuditLog" ORDER BY "createdAt" DESC LIMIT 5;'
```
**Expected:** agents with expected statuses; audit rows for
`agent.create_from_template`, `agent.update`, `agent.create`/`agent.publish` etc.

Stop dev server: `pkill -f "next dev" || true`.

---

## Step 7: Tenant-isolation negative test (do not skip)

The multi-tenancy rule: user A must never read/write workspace B's agent.

```bash
# Register a second workspace via psql-free path: use the UI (register with a second
# email in a private window), OR simulate by querying with the wrong workspace id:
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT count(*) FROM \"Agent\" a JOIN \"Workspace\" w ON a.\"workspaceId\"=w.id WHERE w.slug != 'demo-clinic';"
```
**Expected (code-level proof Hermes can cite):** every query in
`src/server/actions/agents.ts` and the two pages includes `workspaceId:
ctx.workspaceId` — Hermes: run
```bash
grep -c "workspaceId" src/server/actions/agents.ts src/app/\(app\)/agents/page.tsx src/app/\(app\)/agents/\[id\]/page.tsx
```
**Expected:** counts ≥ 6, ≥ 1, ≥ 1 respectively (zero anywhere = FAIL, fix before
continuing).

---

## Step 8: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 05: agent builder — templates, CRUD, publish to Dograh, app shell"
```

---

## Acceptance Checklist

- [ ] `/agents` renders list + 6 templates; template → prefilled editor
- [ ] Save increments version; Clone and Archive work
- [ ] Publish sets `dograhWorkflowId` + PUBLISHED when Dograh is up (or clean error when down)
- [ ] All agent queries are workspace-scoped (grep counts pass)
- [ ] AuditLog rows exist for agent actions
- [ ] `npm run typecheck` + `npm run build` exit 0
- [ ] Git commit `phase 05: ...` exists

## FINAL REPORT format

```
STEP 1..8: PASS/FAIL — <one line of evidence each>
PUBLISH TEST: WORKED / DOGRAH-DOWN-EXPECTED-ERROR
ACCEPTANCE: n/7 checked
NOTES: <deviations>
```
