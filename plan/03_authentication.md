# 03 — Authentication, Workspaces & Roles

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/03_authentication.md` exactly. Follow every step in order,
> create every file EXACTLY as shown (full contents, no truncation), run every
> **Verify**, compare with **Expected**, and use **If it fails** (max 2 attempts)
> before stopping to report. Do not swap the auth approach, do not add NextAuth, do not
> add packages. End with the FINAL REPORT.
> ---

---

## Goal

Email + password auth with an httpOnly JWT session cookie backed by the `Session`
table; register flow that creates a workspace + OWNER membership + wallet + trial
subscription in one transaction; login/logout; middleware route protection; role
helpers (`requireUser`, `requireWorkspace`, `requireRole`); an `audit()` helper that
later guides use for the audit log.

**Design (do not change):** the cookie stores a random session token; the token is
also stored in the `Session` table so we can revoke sessions and track the active
workspace. The JWT layer (jose) signs the token value so a forged cookie without the
DB row still fails, and we verify expiry both in JWT and DB.

**Time estimate:** 2 hours. **Prerequisite:** guide 02 green (seed done).

---

## Step 1: Core auth library

**File `src/lib/auth.ts`** (full content):

```ts
import { cookies } from "next/headers";
import { cache } from "react";
import { SignJWT, jwtVerify } from "jose";
import { db } from "./db";
import type { Role, User, Membership } from "@prisma/client";

const COOKIE_NAME = "vaani_session";
const SESSION_DAYS = 7;

function secretKey() {
  const secret = process.env.SESSION_SECRET;
  if (!secret || secret.length < 32) {
    throw new Error("SESSION_SECRET missing or too short (need 32+ chars)");
  }
  return new TextEncoder().encode(secret);
}

export type SessionPayload = { sessionId: string; userId: string };

/** Create a DB session + signed cookie. Returns the session token. */
export async function createSession(userId: string, activeWorkspaceId?: string) {
  const expiresAt = new Date(Date.now() + SESSION_DAYS * 24 * 60 * 60 * 1000);
  const session = await db.session.create({
    data: {
      token: crypto.randomUUID(),
      userId,
      activeWorkspaceId: activeWorkspaceId ?? null,
      expiresAt,
    },
  });

  const jwt = await new SignJWT({ sessionId: session.id, userId })
    .setProtectedHeader({ alg: "HS256" })
    .setExpirationTime(expiresAt)
    .sign(secretKey());

  // cookie value = "<dbToken>.<jwt>"
  const value = `${session.token}.${jwt}`;
  cookies().set(COOKIE_NAME, value, {
    httpOnly: true,
    sameSite: "lax",
    secure: process.env.NODE_ENV === "production",
    path: "/",
    expires: expiresAt,
  });
  return session;
}

export async function destroySession() {
  const payload = await readCookiePayload();
  if (payload) {
    await db.session.deleteMany({ where: { id: payload.sessionId } });
  }
  cookies().delete(COOKIE_NAME);
}

async function readCookiePayload(): Promise<SessionPayload | null> {
  const raw = cookies().get(COOKIE_NAME)?.value;
  if (!raw) return null;
  const [token, jwt] = raw.split(".");
  if (!token || !jwt) return null;
  try {
    const { payload } = await jwtVerify(jwt, secretKey());
    return { sessionId: payload.sessionId as string, userId: payload.userId as string };
  } catch {
    return null;
  }
}

/** Current user from cookie + DB session. Cached per request. Returns null if logged out. */
export const getCurrentUser = cache(async (): Promise<User | null> => {
  const payload = await readCookiePayload();
  if (!payload) return null;
  const session = await db.session.findUnique({ where: { id: payload.sessionId } });
  if (!session || session.expiresAt < new Date()) return null;
  return db.user.findUnique({ where: { id: session.userId } });
});

export const getCurrentSession = cache(async () => {
  const payload = await readCookiePayload();
  if (!payload) return null;
  const session = await db.session.findUnique({ where: { id: payload.sessionId } });
  if (!session || session.expiresAt < new Date()) return null;
  return session;
});

/** Throwing variants for server actions / protected pages. */
export async function requireUser(): Promise<User> {
  const user = await getCurrentUser();
  if (!user) throw new Error("UNAUTHENTICATED");
  return user;
}

export type WorkspaceContext = {
  user: User;
  workspaceId: string;
  membership: Membership;
};

/** The multi-tenancy gate. EVERY tenant-scoped query uses the workspaceId from here. */
export const requireWorkspace = cache(async (): Promise<WorkspaceContext> => {
  const user = await requireUser();
  const session = await getCurrentSession();
  if (!session?.activeWorkspaceId) throw new Error("NO_WORKSPACE");
  const membership = await db.membership.findUnique({
    where: {
      userId_workspaceId: { userId: user.id, workspaceId: session.activeWorkspaceId },
    },
  });
  if (!membership) throw new Error("NO_WORKSPACE");
  return { user, workspaceId: session.activeWorkspaceId, membership };
});

const ROLE_RANK: Record<Role, number> = {
  VIEWER: 1,
  AGENT: 2,
  MANAGER: 3,
  ADMIN: 4,
  OWNER: 5,
};

/** Throws unless the current membership role is >= minRole. */
export async function requireRole(minRole: Role): Promise<WorkspaceContext> {
  const ctx = await requireWorkspace();
  if (ROLE_RANK[ctx.membership.role] < ROLE_RANK[minRole]) {
    throw new Error("FORBIDDEN");
  }
  return ctx;
}

/** Switch the active workspace stored on the session. */
export async function setActiveWorkspace(workspaceId: string) {
  const session = await getCurrentSession();
  if (!session) throw new Error("UNAUTHENTICATED");
  await db.session.update({
    where: { id: session.id },
    data: { activeWorkspaceId: workspaceId },
  });
}
```

**File `src/lib/audit.ts`** (full content):

```ts
import { db } from "./db";

/** Append an audit log entry. Never throws — audit failure must not break requests. */
export async function audit(input: {
  workspaceId: string;
  userId?: string;
  action: string; // e.g. "agent.create", "campaign.start"
  entity: string; // e.g. "Agent", "Campaign"
  entityId?: string;
  metadata?: Record<string, unknown>;
}) {
  try {
    await db.auditLog.create({
      data: {
        workspaceId: input.workspaceId,
        userId: input.userId,
        action: input.action,
        entity: input.entity,
        entityId: input.entityId,
        metadata: input.metadata ?? undefined,
      },
    });
  } catch (e) {
    console.error("audit failed", e);
  }
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0. (You may see an error that pages using these do not exist yet —
that is NOT expected here; these two files alone must compile.)
**If it fails:** check `SESSION_SECRET` exists in `.env` (compile does not need it, but
confirm anyway); fix the exact type error by re-copying the file.

---

## Step 2: Middleware — protect app routes

**File `src/middleware.ts`** (full content):

```ts
import { NextRequest, NextResponse } from "next/server";

const PUBLIC_PATHS = ["/", "/login", "/register"];
const PUBLIC_PREFIXES = ["/api/webhooks/", "/_next/", "/favicon.ico"];

export function middleware(req: NextRequest) {
  const { pathname } = req.nextUrl;

  if (PUBLIC_PATHS.includes(pathname)) return NextResponse.next();
  if (PUBLIC_PREFIXES.some((p) => pathname.startsWith(p))) return NextResponse.next();

  const session = req.cookies.get("vaani_session")?.value;
  if (!session) {
    const url = req.nextUrl.clone();
    url.pathname = "/login";
    url.searchParams.set("next", pathname);
    return NextResponse.redirect(url);
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/((?!_next/static|_next/image).*)"],
};
```

Note: middleware only checks cookie EXISTENCE (edge runtime cannot do the DB check);
the real verification happens in `requireUser`/`requireWorkspace` on every page/action.

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 3: Server actions — register, login, logout

**File `src/server/actions/auth.ts`** (full content):

```ts
"use server";

import { z } from "zod";
import bcrypt from "bcryptjs";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { createSession, destroySession, requireUser, setActiveWorkspace } from "@/lib/auth";
import { audit } from "@/lib/audit";

export type ActionResult = { ok: boolean; error?: string };

const registerSchema = z.object({
  fullName: z.string().min(2).max(80),
  email: z.string().email().toLowerCase(),
  password: z.string().min(8).max(100),
  businessName: z.string().min(2).max(80),
});

function slugify(name: string) {
  const base = name
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-+|-+$/g, "")
    .slice(0, 30);
  return `${base}-${Math.random().toString(36).slice(2, 7)}`;
}

export async function registerAction(input: unknown): Promise<ActionResult> {
  const parsed = registerSchema.safeParse(input);
  if (!parsed.success) return { ok: false, error: "Invalid details. Password must be 8+ characters." };
  const { fullName, email, password, businessName } = parsed.data;

  const existing = await db.user.findUnique({ where: { email } });
  if (existing) return { ok: false, error: "An account with this email already exists." };

  const passwordHash = await bcrypt.hash(password, 10);

  const { user, workspace } = await db.$transaction(async (tx) => {
    const user = await tx.user.create({ data: { fullName, email, passwordHash } });
    const workspace = await tx.workspace.create({
      data: { name: businessName, slug: slugify(businessName) },
    });
    await tx.membership.create({
      data: { userId: user.id, workspaceId: workspace.id, role: "OWNER" },
    });
    const starter = await tx.plan.findUnique({ where: { code: "starter" } });
    if (starter) {
      await tx.subscription.create({
        data: {
          workspaceId: workspace.id,
          planId: starter.id,
          status: "active",
          currentPeriodEnd: new Date(Date.now() + 14 * 24 * 60 * 60 * 1000), // 14-day trial
        },
      });
    }
    const wallet = await tx.wallet.create({
      data: { workspaceId: workspace.id, balancePaise: 0 },
    });
    await tx.walletTransaction.create({
      data: {
        walletId: wallet.id,
        type: "TRIAL_CREDIT",
        amountPaise: 100000, // ₹1,000 trial credit
        balanceAfterPaise: 100000,
        note: "Welcome trial credit",
      },
    });
    await tx.wallet.update({
      where: { id: wallet.id },
      data: { balancePaise: 100000 },
    });
    return { user, workspace };
  });

  await createSession(user.id, workspace.id);
  await audit({
    workspaceId: workspace.id,
    userId: user.id,
    action: "workspace.create",
    entity: "Workspace",
    entityId: workspace.id,
    metadata: { businessName },
  });
  return { ok: true };
}

const loginSchema = z.object({
  email: z.string().email().toLowerCase(),
  password: z.string().min(1),
});

export async function loginAction(input: unknown): Promise<ActionResult> {
  const parsed = loginSchema.safeParse(input);
  if (!parsed.success) return { ok: false, error: "Invalid email or password." };

  const user = await db.user.findUnique({ where: { email: parsed.data.email } });
  if (!user) return { ok: false, error: "Invalid email or password." };

  const valid = await bcrypt.compare(parsed.data.password, user.passwordHash);
  if (!valid) return { ok: false, error: "Invalid email or password." };

  const membership = await db.membership.findFirst({
    where: { userId: user.id },
    orderBy: { createdAt: "asc" },
  });
  await createSession(user.id, membership?.workspaceId);
  return { ok: true };
}

export async function logoutAction() {
  await destroySession();
  redirect("/login");
}

/** Used later by a workspace switcher UI. */
export async function switchWorkspaceAction(workspaceId: string): Promise<ActionResult> {
  const user = await requireUser();
  const membership = await db.membership.findUnique({
    where: { userId_workspaceId: { userId: user.id, workspaceId } },
  });
  if (!membership) return { ok: false, error: "Not a member of this workspace." };
  await setActiveWorkspace(workspaceId);
  return { ok: true };
}
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 4: Minimal UI components (shadcn-style, used by all later pages)

Create these three files EXACTLY. Later guides add more components in the same style.

**File `src/components/ui/button.tsx`:**
```tsx
import * as React from "react";
import { Slot } from "@radix-ui/react-slot";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/lib/utils";

const buttonVariants = cva(
  "inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground shadow hover:bg-primary/90",
        outline: "border border-border bg-transparent shadow-sm hover:bg-muted",
        ghost: "hover:bg-muted",
        destructive: "bg-red-600 text-white shadow-sm hover:bg-red-500",
      },
      size: {
        default: "h-9 px-4 py-2",
        sm: "h-8 rounded-md px-3 text-xs",
        lg: "h-10 rounded-md px-8",
      },
    },
    defaultVariants: { variant: "default", size: "default" },
  }
);

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : "button";
    return <Comp className={cn(buttonVariants({ variant, size, className }))} ref={ref} {...props} />;
  }
);
Button.displayName = "Button";

export { Button, buttonVariants };
```

**File `src/components/ui/input.tsx`:**
```tsx
import * as React from "react";
import { cn } from "@/lib/utils";

export interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {}

const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ className, type, ...props }, ref) => (
    <input
      type={type}
      className={cn(
        "flex h-9 w-full rounded-md border border-border bg-transparent px-3 py-1 text-sm shadow-sm transition-colors placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50",
        className
      )}
      ref={ref}
      {...props}
    />
  )
);
Input.displayName = "Input";

export { Input };
```

**File `src/components/ui/card.tsx`:**
```tsx
import * as React from "react";
import { cn } from "@/lib/utils";

const Card = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div ref={ref} className={cn("rounded-lg border bg-card text-card-foreground shadow", className)} {...props} />
  )
);
Card.displayName = "Card";

const CardHeader = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div ref={ref} className={cn("flex flex-col space-y-1.5 p-6", className)} {...props} />
  )
);
CardHeader.displayName = "CardHeader";

const CardTitle = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div ref={ref} className={cn("font-semibold leading-none tracking-tight", className)} {...props} />
  )
);
CardTitle.displayName = "CardTitle";

const CardContent = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div ref={ref} className={cn("p-6 pt-0", className)} {...props} />
  )
);
CardContent.displayName = "CardContent";

export { Card, CardHeader, CardTitle, CardContent };
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 5: Login & Register pages

**File `src/app/(auth)/login/page.tsx`:**
```tsx
"use client";

import { useState } from "react";
import { useRouter, useSearchParams } from "next/navigation";
import Link from "next/link";
import { loginAction } from "@/server/actions/auth";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default function LoginPage() {
  const router = useRouter();
  const search = useSearchParams();
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  async function onSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    setLoading(true);
    setError(null);
    const form = new FormData(e.currentTarget);
    const res = await loginAction({
      email: form.get("email"),
      password: form.get("password"),
    });
    setLoading(false);
    if (!res.ok) return setError(res.error ?? "Login failed.");
    router.push(search.get("next") ?? "/dashboard");
    router.refresh();
  }

  return (
    <main className="flex min-h-screen items-center justify-center p-4">
      <Card className="w-full max-w-sm">
        <CardHeader>
          <CardTitle className="text-xl">
            Sign in to <span className="text-primary">Vaani AI</span>
          </CardTitle>
        </CardHeader>
        <CardContent>
          <form onSubmit={onSubmit} className="space-y-4">
            <Input name="email" type="email" placeholder="you@business.com" required />
            <Input name="password" type="password" placeholder="Password" required />
            {error && <p className="text-sm text-red-400">{error}</p>}
            <Button className="w-full" disabled={loading}>
              {loading ? "Signing in…" : "Sign in"}
            </Button>
          </form>
          <p className="mt-4 text-center text-sm text-muted-foreground">
            No account?{" "}
            <Link href="/register" className="text-primary hover:underline">
              Start free trial
            </Link>
          </p>
        </CardContent>
      </Card>
    </main>
  );
}
```

**File `src/app/(auth)/register/page.tsx`:**
```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import Link from "next/link";
import { registerAction } from "@/server/actions/auth";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default function RegisterPage() {
  const router = useRouter();
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  async function onSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    setLoading(true);
    setError(null);
    const form = new FormData(e.currentTarget);
    const res = await registerAction({
      fullName: form.get("fullName"),
      email: form.get("email"),
      password: form.get("password"),
      businessName: form.get("businessName"),
    });
    setLoading(false);
    if (!res.ok) return setError(res.error ?? "Registration failed.");
    router.push("/dashboard");
    router.refresh();
  }

  return (
    <main className="flex min-h-screen items-center justify-center p-4">
      <Card className="w-full max-w-sm">
        <CardHeader>
          <CardTitle className="text-xl">
            Create your <span className="text-primary">Vaani AI</span> workspace
          </CardTitle>
          <p className="text-sm text-muted-foreground">
            ₹1,000 free call credit. No card required.
          </p>
        </CardHeader>
        <CardContent>
          <form onSubmit={onSubmit} className="space-y-4">
            <Input name="fullName" placeholder="Your name" required />
            <Input name="businessName" placeholder="Business name (e.g. Sharma Dental)" required />
            <Input name="email" type="email" placeholder="you@business.com" required />
            <Input name="password" type="password" placeholder="Password (8+ chars)" required minLength={8} />
            {error && <p className="text-sm text-red-400">{error}</p>}
            <Button className="w-full" disabled={loading}>
              {loading ? "Creating…" : "Create workspace"}
            </Button>
          </form>
          <p className="mt-4 text-center text-sm text-muted-foreground">
            Already registered?{" "}
            <Link href="/login" className="text-primary hover:underline">
              Sign in
            </Link>
          </p>
        </CardContent>
      </Card>
    </main>
  );
}
```

**Verify:**
```bash
npm run typecheck && npm run build
```
**Expected:** typecheck exit 0; build succeeds and the route table includes
`/login` and `/register`.
**If it fails:** fix the named file by re-copying it exactly.

---

## Step 6: Temporary dashboard page (replaced by guide 08, needed now to test auth)

**File `src/app/(app)/dashboard/page.tsx`:**
```tsx
import { requireWorkspace } from "@/lib/auth";
import { logoutAction } from "@/server/actions/auth";
import { db } from "@/lib/db";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { formatINR } from "@/lib/money";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  let ctx;
  try {
    ctx = await requireWorkspace();
  } catch {
    redirect("/login");
  }
  const workspace = await db.workspace.findUnique({ where: { id: ctx.workspaceId } });
  const wallet = await db.wallet.findUnique({ where: { workspaceId: ctx.workspaceId } });

  return (
    <main className="mx-auto max-w-3xl p-8">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">{workspace?.name}</h1>
        <form action={logoutAction}>
          <Button variant="outline" size="sm">Sign out</Button>
        </form>
      </div>
      <div className="mt-6 grid gap-4 sm:grid-cols-2">
        <Card>
          <CardHeader><CardTitle>Wallet balance</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold text-primary">
            {formatINR(wallet?.balancePaise ?? 0)}
          </CardContent>
        </Card>
        <Card>
          <CardHeader><CardTitle>Signed in as</CardTitle></CardHeader>
          <CardContent>
            <p>{ctx.user.fullName}</p>
            <p className="text-sm text-muted-foreground">{ctx.user.email} · {ctx.membership.role}</p>
          </CardContent>
        </Card>
      </div>
    </main>
  );
}
```

**Verify (full auth flow, with dev server running):**
```bash
cd /root/vaani-ai
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15
```

Then run these exact API-level tests:

```bash
# 1. Protected route redirects when logged out
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/dashboard
```
**Expected:** `307` (redirect to /login).

```bash
# 2. Login page renders
curl -s http://localhost:3000/login | grep -o "Sign in to" | head -n 1
```
**Expected:** `Sign in to`.

Then the browser test (operator does this, Hermes reports it cannot — that's fine, the
operator confirms): open `http://<VPS_IP>:3000/register` — note UFW blocks port 3000
from outside; use SSH port-forward: `ssh -L 3000:localhost:3000 root@<VPS_IP>` then open
`http://localhost:3000/register` on your laptop. Register a new business. **Expected:**
you land on `/dashboard`, see your business name, `₹1,000.00` wallet balance, and your
role `OWNER`. Click **Sign out** → lands on `/login`. Log in as `demo@vaani.ai` /
`demo1234` → dashboard shows `Demo Dental Clinic`.

**CLI fallback test (if no browser available):** verify the seed login path works at
the DB level:
```bash
docker exec vaani-db psql -U vaani -d vaani -c 'SELECT w.name, wa."balancePaise" FROM "Workspace" w JOIN "Wallet" wa ON wa."workspaceId" = w.id;'
```
**Expected:** at least the `Demo Dental Clinic | 100000` row, plus your new workspace
with `100000` if you registered.

Stop the dev server after tests: `pkill -f "next dev" || true`.

---

## Step 7: Negative tests (security invariants — do not skip)

```bash
# Forged cookie must NOT authenticate
curl -s -o /dev/null -w "%{http_code}" -H "Cookie: vaani_session=fake.fake" http://localhost:3000/dashboard
```
(Start dev server again first if stopped.) **Expected:** `307` — and even if a page
were reached, `requireWorkspace` would throw. Confirm no 200.

```bash
# Register page rejects short password (client-side minLength; server zod double-check)
grep -n "min(8)" src/server/actions/auth.ts
```
**Expected:** one match line.

Stop dev server: `pkill -f "next dev" || true`.

---

## Step 8: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 03: auth (register/login/logout), sessions, roles, middleware, base UI components"
```

---

## Acceptance Checklist

- [ ] `/dashboard` without cookie → 307 to `/login`
- [ ] Register creates: user + workspace + OWNER membership + wallet ₹1,000 trial +
      14-day starter subscription (verify via psql if needed)
- [ ] Login with `demo@vaani.ai / demo1234` shows demo workspace dashboard
- [ ] Logout returns to `/login` and cookie is cleared
- [ ] Forged cookie does not authenticate
- [ ] `npm run typecheck` and `npm run build` both exit 0
- [ ] Git commit `phase 03: ...` exists

## FINAL REPORT format

```
STEP 1..8: PASS/FAIL — <one line of evidence each>
ACCEPTANCE: n/7 checked
NOTES: <deviations>
```
