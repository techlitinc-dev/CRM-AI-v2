# 10 — UI Polish, Landing Page & Settings

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/10_ui_polish_and_landing_page.md` exactly. Create files with the
> EXACT contents shown — landing page copy is deliberate sales copy, do not rewrite it.
> Run every Verify, compare with Expected, max 2 fix attempts, then STOP and report.
> End with the FINAL REPORT.
> ---

---

## Goal

The app looks like a funded startup, not a side project: a conversion-focused landing
page, polished loading/empty states, a real Settings page (workspace profile + audit
log + danger zone), and a responsive pass so everything works on a phone.

**Time estimate:** 3 hours. **Prerequisites:** guides 01–09 green.

---

## Step 1: The landing page (replaces the placeholder)

**File `src/app/page.tsx`** — replace the WHOLE file:

```tsx
import Link from "next/link";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import {
  PhoneCall, Languages, IndianRupee, Clock, ShieldCheck, BarChart3,
  PhoneOutgoing, CalendarCheck, CheckCircle2,
} from "lucide-react";

const FEATURES = [
  { icon: PhoneCall, title: "Answers every call, 24/7", desc: "No hold music. No missed leads. Unlimited simultaneous calls — even at 2 AM on a Sunday." },
  { icon: Languages, title: "Speaks 11+ Indian languages", desc: "Hindi, Tamil, Telugu, Bengali, Marathi, Hinglish — your AI matches the caller's language automatically." },
  { icon: PhoneOutgoing, title: "Outbound campaigns at scale", desc: "Upload a CSV, pick an agent, press start. Reminders, follow-ups, surveys — thousands of calls a day." },
  { icon: CalendarCheck, title: "Books while it talks", desc: "Appointments, site visits, callbacks — confirmed on the call, not in a follow-up email." },
  { icon: BarChart3, title: "Every call, measured", desc: "Transcripts, recordings, outcomes and cost-per-call on one dashboard. Know exactly what your AI earns you." },
  { icon: ShieldCheck, title: "Compliance built in", desc: "TRAI-friendly calling windows, DNC honoring, call recording controls and full audit trails." },
];

const PLANS = [
  { name: "Starter", price: "₹2,999", period: "/mo", points: ["500 included minutes", "2 AI agents", "2 team seats", "Inbound receptionist", "Email support"], cta: "Start free trial" },
  { name: "Growth", price: "₹7,999", period: "/mo", points: ["2,500 included minutes", "10 AI agents", "10 team seats", "Outbound campaigns", "Priority support"], cta: "Start free trial", featured: true },
  { name: "Enterprise", price: "₹24,999", period: "/mo", points: ["12,000 included minutes", "Unlimited agents", "50 team seats", "White-label ready", "Dedicated success manager"], cta: "Talk to us" },
];

export default function LandingPage() {
  return (
    <main className="mx-auto max-w-6xl px-4">
      {/* Nav */}
      <header className="flex items-center justify-between py-6">
        <span className="text-xl font-bold">Vaani <span className="text-primary">AI</span></span>
        <div className="flex items-center gap-3">
          <Link href="/login" className="text-sm text-muted-foreground hover:text-foreground">Sign in</Link>
          <Button asChild size="sm"><Link href="/register">Start free — ₹1,000 credit</Link></Button>
        </div>
      </header>

      {/* Hero */}
      <section className="py-20 text-center">
        <p className="mx-auto mb-4 w-fit rounded-full border border-primary/30 bg-primary/10 px-4 py-1 text-sm text-primary">
          AI voice agents for Indian businesses
        </p>
        <h1 className="mx-auto max-w-3xl text-4xl font-extrabold leading-tight tracking-tight sm:text-6xl">
          The receptionist that speaks your customer&apos;s{" "}
          <span className="text-primary">language</span>
        </h1>
        <p className="mx-auto mt-6 max-w-2xl text-lg text-muted-foreground">
          Vaani AI answers every inbound call and runs your outbound campaigns — in
          Hindi, English and 9 more languages — for less than one day of a
          telecaller&apos;s salary per month.
        </p>
        <div className="mt-8 flex items-center justify-center gap-4">
          <Button asChild size="lg"><Link href="/register">Go live in 30 minutes</Link></Button>
          <Button asChild size="lg" variant="outline"><Link href="#pricing">See pricing</Link></Button>
        </div>
        <div className="mx-auto mt-12 grid max-w-3xl grid-cols-3 gap-4 text-center">
          <div><p className="text-3xl font-bold text-primary">24/7</p><p className="text-sm text-muted-foreground">always answering</p></div>
          <div><p className="text-3xl font-bold text-primary">11+</p><p className="text-sm text-muted-foreground">Indian languages</p></div>
          <div><p className="text-3xl font-bold text-primary">~90%</p><p className="text-sm text-muted-foreground">cheaper than telecallers</p></div>
        </div>
      </section>

      {/* How it works */}
      <section className="py-16">
        <h2 className="text-center text-3xl font-bold">Live before lunch</h2>
        <div className="mt-10 grid gap-6 sm:grid-cols-3">
          {[
            ["1", "Pick a template", "Clinic receptionist, real-estate qualifier, EMI reminders — proven scripts, ready to go."],
            ["2", "Make it yours", "Your business name, your prices, your rules. Change the script any time, no code."],
            ["3", "Get a number & go live", "Attach a phone number and your AI starts answering. Transcripts and recordings land on your dashboard."],
          ].map(([n, t, d]) => (
            <Card key={n}>
              <CardHeader>
                <span className="flex h-10 w-10 items-center justify-center rounded-full bg-primary/10 text-lg font-bold text-primary">{n}</span>
                <CardTitle className="text-lg">{t}</CardTitle>
              </CardHeader>
              <CardContent className="text-sm text-muted-foreground">{d}</CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Features */}
      <section className="py-16">
        <h2 className="text-center text-3xl font-bold">One AI. Every phone job in your business.</h2>
        <div className="mt-10 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          {FEATURES.map((f) => (
            <Card key={f.title}>
              <CardHeader>
                <f.icon className="h-6 w-6 text-primary" />
                <CardTitle className="text-base">{f.title}</CardTitle>
              </CardHeader>
              <CardContent className="text-sm text-muted-foreground">{f.desc}</CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Pricing */}
      <section id="pricing" className="py-16">
        <h2 className="text-center text-3xl font-bold">Pricing that pays for itself in a week</h2>
        <p className="mt-3 text-center text-muted-foreground">
          A telecaller costs ₹15,000–25,000/month and handles one call at a time.
        </p>
        <div className="mt-10 grid gap-6 lg:grid-cols-3">
          {PLANS.map((p) => (
            <Card key={p.name} className={p.featured ? "border-primary" : ""}>
              <CardHeader>
                {p.featured && <span className="mb-1 text-xs font-semibold uppercase tracking-wide text-primary">Most popular</span>}
                <CardTitle>{p.name}</CardTitle>
                <p className="text-3xl font-bold">{p.price}<span className="text-base font-normal text-muted-foreground">{p.period}</span></p>
              </CardHeader>
              <CardContent className="space-y-4">
                <ul className="space-y-2 text-sm">
                  {p.points.map((pt) => (
                    <li key={pt} className="flex items-center gap-2">
                      <CheckCircle2 className="h-4 w-4 shrink-0 text-primary" />{pt}
                    </li>
                  ))}
                </ul>
                <Button asChild className="w-full" variant={p.featured ? "default" : "outline"}>
                  <Link href="/register">{p.cta}</Link>
                </Button>
              </CardContent>
            </Card>
          ))}
        </div>
        <p className="mt-6 text-center text-sm text-muted-foreground">
          <IndianRupee className="mr-1 inline h-4 w-4" />
          Every plan starts with ₹1,000 free call credit. Extra usage billed per second from your wallet.
        </p>
      </section>

      {/* Final CTA */}
      <section className="py-20 text-center">
        <h2 className="text-3xl font-bold">Your next customer is calling right now.</h2>
        <p className="mt-3 text-muted-foreground">Will a human pick up — or your AI?</p>
        <Button asChild size="lg" className="mt-6"><Link href="/register">Start free trial</Link></Button>
      </section>

      <footer className="flex flex-wrap items-center justify-between gap-4 border-t py-8 text-sm text-muted-foreground">
        <span>Vaani <span className="text-primary">AI</span> — AI voice agents for India</span>
        <div className="flex items-center gap-4">
          <Clock className="h-4 w-4" /> Built on Vobiz · Dograh · Sarvam · OpenRouter
        </div>
      </footer>
    </main>
  );
}
```

**Verify:**
```bash
npm run typecheck && npm run build
```
**Expected:** exit 0 both.

**Browser test (operator):** open `/` logged out → hero with the exact headline,
3-step section, 6 feature cards, 3 pricing cards (Growth highlighted), footer. On a
phone-width viewport (dev tools): nav collapses gracefully, pricing cards stack, no
horizontal scroll.

---

## Step 2: Loading & error states for every app route

Next.js conventions — one file per route segment. Create ALL of these exactly.

**File `src/app/(app)/loading.tsx`:**
```tsx
export default function Loading() {
  return (
    <div className="space-y-4">
      <div className="h-8 w-48 animate-pulse rounded bg-muted" />
      <div className="grid gap-4 sm:grid-cols-3">
        {[1, 2, 3].map((i) => <div key={i} className="h-28 animate-pulse rounded-lg bg-muted" />)}
      </div>
      <div className="h-64 animate-pulse rounded-lg bg-muted" />
    </div>
  );
}
```

**File `src/app/(app)/error.tsx`:**
```tsx
"use client";

import { Button } from "@/components/ui/button";

export default function ErrorPage({ reset }: { error: Error; reset: () => void }) {
  return (
    <div className="flex min-h-[50vh] flex-col items-center justify-center gap-4 text-center">
      <h2 className="text-xl font-bold">Something went wrong</h2>
      <p className="text-sm text-muted-foreground">
        The team has been notified via server logs. Try again — if it persists, check the status page.
      </p>
      <Button onClick={reset}>Retry</Button>
    </div>
  );
}
```

**File `src/app/not-found.tsx`:**
```tsx
import Link from "next/link";
import { Button } from "@/components/ui/button";

export default function NotFound() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center gap-4 text-center">
      <p className="text-6xl font-bold text-primary">404</p>
      <p className="text-muted-foreground">This page hung up on us.</p>
      <Button asChild variant="outline"><Link href="/dashboard">Back to dashboard</Link></Button>
    </main>
  );
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0. (Browser: throttle network in dev tools, open `/calls` →
skeleton appears; open a nonsense URL inside the app → the 404 page shows.)

---

## Step 3: Settings page (the last nav item)

**File `src/app/(app)/settings/page.tsx`** (full content):

```tsx
import { redirect } from "next/navigation";
import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";
import { requireRole, requireWorkspace } from "@/lib/auth";
import { audit } from "@/lib/audit";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

export default async function SettingsPage() {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }

  const [workspace, members, auditLogs] = await Promise.all([
    db.workspace.findUnique({ where: { id: ctx.workspaceId } }),
    db.membership.findMany({
      where: { workspaceId: ctx.workspaceId },
      include: { user: { select: { email: true, fullName: true } } },
    }),
    db.auditLog.findMany({
      where: { workspaceId: ctx.workspaceId },
      orderBy: { createdAt: "desc" },
      take: 30,
    }),
  ]);

  async function renameWorkspace(formData: FormData) {
    "use server";
    const ctx = await requireRole("ADMIN");
    const name = String(formData.get("name") ?? "").trim();
    if (name.length < 2) return;
    await db.workspace.update({ where: { id: ctx.workspaceId }, data: { name } });
    await audit({
      workspaceId: ctx.workspaceId, userId: ctx.user.id,
      action: "workspace.rename", entity: "Workspace", entityId: ctx.workspaceId,
      metadata: { name },
    });
    revalidatePath("/settings");
  }

  async function setIndustry(formData: FormData) {
    "use server";
    const ctx = await requireRole("ADMIN");
    const industry = String(formData.get("industry") ?? "").trim() || null;
    await db.workspace.update({ where: { id: ctx.workspaceId }, data: { industry } });
    revalidatePath("/settings");
  }

  return (
    <div className="max-w-3xl space-y-6">
      <h1 className="text-2xl font-bold">Settings</h1>

      <Card>
        <CardHeader><CardTitle>Workspace</CardTitle></CardHeader>
        <CardContent className="space-y-4">
          <form action={renameWorkspace} className="flex gap-2">
            <Input name="name" defaultValue={workspace?.name} className="max-w-xs" />
            <Button type="submit" variant="outline">Rename</Button>
          </form>
          <form action={setIndustry} className="flex gap-2">
            <select name="industry" defaultValue={workspace?.industry ?? ""}
              className="h-9 rounded-md border border-border bg-card px-3 text-sm">
              <option value="">— industry —</option>
              {["healthcare", "real-estate", "education", "bfsi", "e-commerce", "logistics", "salon-spa", "hospitality", "recruitment", "d2c", "agency"].map((i) => (
                <option key={i} value={i}>{i}</option>
              ))}
            </select>
            <Button type="submit" variant="outline">Save</Button>
          </form>
          <p className="text-xs text-muted-foreground">Workspace slug: {workspace?.slug}</p>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Team</CardTitle></CardHeader>
        <CardContent className="space-y-2">
          {members.map((m) => (
            <div key={m.id} className="flex items-center justify-between border-b pb-2 text-sm last:border-0">
              <span>{m.user.fullName} <span className="text-muted-foreground">({m.user.email})</span></span>
              <span className="rounded-full border px-2 py-0.5 text-xs">{m.role}</span>
            </div>
          ))}
          <p className="pt-2 text-xs text-muted-foreground">
            Inviting teammates ships in v2 — today the workspace owner manages everything.
          </p>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Audit log (latest 30)</CardTitle></CardHeader>
        <CardContent className="space-y-1 text-xs">
          {auditLogs.map((a) => (
            <p key={a.id} className="flex justify-between gap-4 border-b pb-1 last:border-0">
              <span><span className="text-primary">{a.action}</span> · {a.entity}</span>
              <span className="text-muted-foreground whitespace-nowrap">
                {a.createdAt.toLocaleString("en-IN", { dateStyle: "short", timeStyle: "short" })}
              </span>
            </p>
          ))}
          {auditLogs.length === 0 && <p className="text-muted-foreground">No activity yet.</p>}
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
**Expected:** exit 0 both; route `/settings` present. Browser: rename the workspace →
name updates in the sidebar/dashboard; audit log shows `workspace.rename`.

---

## Step 4: Micro-polish pass (small, exact edits)

1. **Active nav highlight.** Edit `src/app/(app)/layout.tsx`: convert the `<nav>` item
   rendering to use the current path. Replace the line
   `const NAV = [...]` — keep it — and change the nav `<Link>` rendering: wrap the
   layout's nav in a client component is overkill; instead, simplest correct approach:
   create **file `src/app/(app)/nav-link.tsx`**:
   ```tsx
   "use client";
   import Link from "next/link";
   import { usePathname } from "next/navigation";
   import type { LucideIcon } from "lucide-react";

   export function NavLink({ href, label, icon: Icon }: { href: string; label: string; icon: LucideIcon }) {
     const pathname = usePathname();
     const active = pathname === href || pathname.startsWith(`${href}/`);
     return (
       <Link
         href={href}
         className={`flex items-center gap-3 rounded-md px-3 py-2 text-sm transition-colors ${
           active ? "bg-primary/10 text-primary" : "text-muted-foreground hover:bg-muted hover:text-foreground"
         }`}
       >
         <Icon className="h-4 w-4" />
         {label}
       </Link>
     );
   }
   ```
   Then in `src/app/(app)/layout.tsx`: add `import { NavLink } from "./nav-link";` and
   replace the entire `{NAV.map(...)}` block with:
   ```tsx
   {NAV.map((item) => <NavLink key={item.href} {...item} />)}
   ```
   (and remove the now-unused `Link` import IF it is no longer used elsewhere in that
   file — check before deleting.)

2. **Page titles.** Add to `src/app/(app)/dashboard/page.tsx` (and each app page that
   lacks one) an export near the top:
   ```tsx
   export const metadata = { title: "Dashboard — Vaani AI" };
   ```
   Do this for: dashboard, agents, campaigns, contacts, calls, numbers, analytics,
   billing, settings (title = the page name). Note: pages with
   `export const dynamic = "force-dynamic"` can have both exports.

**Verify:**
```bash
npm run typecheck && npm run build
```
**Expected:** exit 0 both. Browser: current page is highlighted teal in the sidebar;
browser tab titles read e.g. "Calls — Vaani AI".

---

## Step 5: Responsive smoke pass (operator, 10 minutes)

On a real phone or dev-tools device toolbar (iPhone SE width), check each page:

| Page | Expected on mobile |
|---|---|
| `/` (landing) | stacked sections, readable hero, no horizontal scroll |
| `/login`, `/register` | card fits width, inputs tappable |
| `/dashboard` | stat cards wrap to 2 columns |
| `/calls` | table scrolls horizontally inside its card, page doesn't break |
| `/agents`, `/campaigns` | cards stack single-column |

Note: the fixed 240px sidebar does NOT collapse in v1 (accepted trade-off — app is
desktop-first for business users; landing + auth must be perfect on mobile). Any
BROKEN layout on landing/auth = fix before continuing; app pages must at least not
overflow the viewport.

---

## Step 6: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 10: landing page, loading/error/404 states, settings page, nav highlight, titles"
```

---

## Acceptance Checklist

- [ ] Landing page: hero, 3 steps, 6 features, 3 pricing tiers, CTA, footer — exact copy
- [ ] Landing + auth pages flawless at mobile width
- [ ] loading.tsx skeleton, error.tsx retry, branded 404
- [ ] Settings: rename workspace, set industry, team list, audit log visible
- [ ] Sidebar highlights current page; every app page has a proper tab title
- [ ] `npm run typecheck` + `npm run build` exit 0
- [ ] Git commit `phase 10: ...` exists

## FINAL REPORT format

```
STEP 1..6: PASS/FAIL — <one line of evidence each>
MOBILE PASS: landing/auth OK=YES/NO, app issues=<list or none>
ACCEPTANCE: n/7 checked
NOTES: <deviations>
```
