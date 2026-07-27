# 09 — Billing: Wallet, Metering & Razorpay

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/09_billing_wallet_razorpay.md` exactly. Create files with the
> EXACT contents shown. Run every Verify, compare with Expected, max 2 fix attempts,
> then STOP and report. Money rules: integer paise only, wallet ledger is append-only,
> every balance change writes a WalletTransaction row in the SAME DB transaction. Never
> use real Razorpay keys — TEST mode only. End with the FINAL REPORT.
> ---

---

## Goal

The SaaS makes money: (1) **top-up** — customer pays via Razorpay (test mode), webhook
verifies signature and credits the wallet; (2) **metering** — every completed call
computes wholesale cost (telephony+STT+LLM+TTS), applies the plan's markup, debits the
wallet with a ledger entry; (3) **billing page** — balance, top-up, transaction
history, invoices, plan display.

**Time estimate:** 3 hours. **Prerequisites:** guides 01–08 green. Operator has
Razorpay TEST keys in `.env` (`RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`,
`RAZORPAY_WEBHOOK_SECRET` — the webhook secret is a string the operator invents and
also pastes into the Razorpay dashboard in Step 4).

---

## Step 1: Billing library — cost computation + wallet debit

**File `src/lib/billing.ts`** (full content):

```ts
import { db } from "./db";
import { withMarkup } from "./money";
import type { Call } from "@prisma/client";

/**
 * Wholesale per-second rates (paise), from our provider pricing.
 * Update these when Vobiz/Sarvam/OpenRouter rates change. These are WHAT WE PAY.
 */
export const WHOLESALE_RATES = {
  telephonyPerSec: 0.5, // Vobiz ~₹0.50/sec blended ≈ 0.5 paise... realistic placeholder
  sttPerSec: 0.3,
  ttsPerSec: 0.4,
  llmPerSec: 0.2, // blended across cheap/premium models
} as const;

/** Compute and store wholesale cost components for a call. Idempotent per duration change. */
export function computeCallCosts(call: Call) {
  const sec = Math.max(1, call.durationSec);
  return {
    costTelephonyPaise: Math.round(sec * WHOLESALE_RATES.telephonyPerSec),
    costSttPaise: Math.round(sec * WHOLESALE_RATES.sttPerSec),
    costLlmPaise: Math.round(sec * WHOLESALE_RATES.llmPerSec),
    costTtsPaise: Math.round(sec * WHOLESALE_RATES.ttsPerSec),
  };
}

/**
 * Bill a completed call: compute wholesale cost, apply plan markup, debit wallet.
 * Idempotent: skips if the call was already billed (billedPaise > 0).
 * Returns the billed amount in paise, or null if skipped/failed.
 */
export async function billCall(callId: string): Promise<number | null> {
  const call = await db.call.findUnique({ where: { id: callId } });
  if (!call || call.billedPaise > 0 || call.durationSec <= 0) return null;

  const costs = computeCallCosts(call);
  const wholesale =
    costs.costTelephonyPaise + costs.costSttPaise + costs.costLlmPaise + costs.costTtsPaise;

  const sub = await db.subscription.findUnique({
    where: { workspaceId: call.workspaceId },
    include: { plan: true },
  });
  const markup = sub?.plan.markupPercent ?? 40;
  const billed = withMarkup(wholesale, markup);

  await db.$transaction(async (tx) => {
    const wallet = await tx.wallet.findUnique({ where: { workspaceId: call.workspaceId } });
    if (!wallet) throw new Error(`no wallet for workspace ${call.workspaceId}`);
    const newBalance = wallet.balancePaise - billed;
    await tx.wallet.update({
      where: { id: wallet.id },
      data: { balancePaise: newBalance },
    });
    await tx.walletTransaction.create({
      data: {
        walletId: wallet.id,
        type: "CALL_DEBIT",
        amountPaise: -billed,
        balanceAfterPaise: newBalance,
        reference: call.id,
        note: `Call ${call.fromNumber} → ${call.toNumber} (${call.durationSec}s)`,
      },
    });
    await tx.call.update({
      where: { id: call.id },
      data: { ...costs, billedPaise: billed },
    });
  });

  return billed;
}

/** Credit the wallet (top-up / refund). Ledger row in same transaction. */
export async function creditWallet(input: {
  workspaceId: string;
  amountPaise: number;
  type: "TOPUP" | "REFUND";
  reference?: string;
  note?: string;
}): Promise<number> {
  return db.$transaction(async (tx) => {
    const wallet = await tx.wallet.findUnique({ where: { workspaceId: input.workspaceId } });
    if (!wallet) throw new Error("wallet not found");
    const newBalance = wallet.balancePaise + input.amountPaise;
    await tx.wallet.update({ where: { id: wallet.id }, data: { balancePaise: newBalance } });
    await tx.walletTransaction.create({
      data: {
        walletId: wallet.id,
        type: input.type,
        amountPaise: input.amountPaise,
        balanceAfterPaise: newBalance,
        reference: input.reference,
        note: input.note,
      },
    });
    return newBalance;
  });
}
```

Wire billing into the post-call pipeline. **Edit `src/lib/postcall.ts`:** add the
import `import { billCall } from "./billing";` and at the END of
`processCompletedCall`, after the DNC block, add:

```ts
  // Meter the call: wholesale cost + markup → wallet debit.
  try {
    await billCall(call.id);
  } catch (e) {
    console.error("billing failed for call", call.id, e);
  }
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

---

## Step 2: Unit tests for the money path (first vitest files)

**File `vitest.config.ts`:**
```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: { environment: "node", include: ["src/**/*.test.ts"] },
  resolve: { alias: { "@": new URL("./src", import.meta.url).pathname } },
});
```

**File `src/lib/money.test.ts`:**
```ts
import { describe, it, expect } from "vitest";
import { withMarkup, formatINR, paiseToRupees } from "./money";

describe("money", () => {
  it("applies markup correctly", () => {
    expect(withMarkup(100, 40)).toBe(140);
    expect(withMarkup(259, 40)).toBe(363); // rounding: 259*1.4=362.6 → 363
    expect(withMarkup(0, 50)).toBe(0);
  });
  it("formats INR", () => {
    expect(paiseToRupees(100000)).toBe("1000.00");
    expect(formatINR(362)).toContain("3.62");
  });
});
```

**File `src/lib/billing.test.ts`:**
```ts
import { describe, it, expect } from "vitest";
import { computeCallCosts, WHOLESALE_RATES } from "./billing";
import type { Call } from "@prisma/client";

const fakeCall = (durationSec: number) =>
  ({ durationSec }) as Call;

describe("computeCallCosts", () => {
  it("scales linearly with duration", () => {
    const c = computeCallCosts(fakeCall(100));
    expect(c.costTelephonyPaise).toBe(Math.round(100 * WHOLESALE_RATES.telephonyPerSec));
    expect(c.costSttPaise).toBe(Math.round(100 * WHOLESALE_RATES.sttPerSec));
    expect(c.costLlmPaise).toBe(Math.round(100 * WHOLESALE_RATES.llmPerSec));
    expect(c.costTtsPaise).toBe(Math.round(100 * WHOLESALE_RATES.ttsPerSec));
  });
  it("bills a minimum of 1 second", () => {
    const c = computeCallCosts(fakeCall(0));
    expect(c.costTelephonyPaise).toBeGreaterThanOrEqual(0);
    // uses max(1, sec) internally — no negative or NaN values
    for (const v of Object.values(c)) {
      expect(Number.isFinite(v)).toBe(true);
      expect(v).toBeGreaterThanOrEqual(0);
    }
  });
});
```

**Do:**
```bash
cd /root/vaani-ai && npm test
```
**Expected:** `Test Files 2 passed (2)`, `Tests 4 passed (4)` (or 5 — counts must all
be green, zero failed).
**If it fails:** read the failing assertion; the fix is in the test file matching the
implementation — re-copy both files exactly.

---

## Step 3: Razorpay top-up — order creation + checkout

**File `src/server/actions/billing.ts`** (full content):

```ts
"use server";

import Razorpay from "razorpay";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";

export type OrderResult = { ok: boolean; error?: string; orderId?: string; amountPaise?: number; keyId?: string };

const TOPUP_AMOUNTS = [50000, 100000, 250000, 500000]; // ₹500 / ₹1,000 / ₹2,500 / ₹5,000

export async function createTopupOrderAction(amountPaise: number): Promise<OrderResult> {
  try {
    const ctx = await requireWorkspace();
    if (!TOPUP_AMOUNTS.includes(amountPaise)) {
      return { ok: false, error: "Pick one of the preset top-up amounts." };
    }
    const rzp = new Razorpay({
      key_id: process.env.RAZORPAY_KEY_ID!,
      key_secret: process.env.RAZORPAY_KEY_SECRET!,
    });
    const order = await rzp.orders.create({
      amount: amountPaise,
      currency: "INR",
      receipt: `topup_${ctx.workspaceId.slice(-8)}_${Date.now()}`,
      notes: { workspaceId: ctx.workspaceId },
    });
    await db.invoice.create({
      data: {
        workspaceId: ctx.workspaceId,
        razorpayOrderId: order.id,
        amountPaise,
        gstPaise: Math.round((amountPaise * 18) / 118), // GST included component
        status: "pending",
      },
    });
    return { ok: true, orderId: order.id, amountPaise, keyId: process.env.RAZORPAY_KEY_ID };
  } catch (e) {
    console.error(e);
    return { ok: false, error: "Could not create payment order. Check Razorpay keys." };
  }
}
```

**File `src/app/(app)/billing/page.tsx`** (full content):

```tsx
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { formatINR } from "@/lib/money";
import { TopupButtons } from "./topup";

export const dynamic = "force-dynamic";

export default async function BillingPage() {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }

  const [wallet, subscription, transactions, invoices] = await Promise.all([
    db.wallet.findUnique({ where: { workspaceId: ctx.workspaceId } }),
    db.subscription.findUnique({ where: { workspaceId: ctx.workspaceId }, include: { plan: true } }),
    db.walletTransaction.findMany({
      where: { wallet: { workspaceId: ctx.workspaceId } },
      orderBy: { createdAt: "desc" },
      take: 50,
    }),
    db.invoice.findMany({
      where: { workspaceId: ctx.workspaceId },
      orderBy: { createdAt: "desc" },
      take: 20,
    }),
  ]);

  return (
    <div className="max-w-4xl space-y-6">
      <h1 className="text-2xl font-bold">Billing</h1>

      <div className="grid gap-4 sm:grid-cols-2">
        <Card>
          <CardHeader><CardTitle className="text-sm">Wallet balance</CardTitle></CardHeader>
          <CardContent>
            <p className="text-4xl font-bold text-primary">{formatINR(wallet?.balancePaise ?? 0)}</p>
            <p className="mt-1 text-xs text-muted-foreground">
              Low-balance alert at {formatINR(wallet?.lowBalanceAlertPaise ?? 50000)}
            </p>
          </CardContent>
        </Card>
        <Card>
          <CardHeader><CardTitle className="text-sm">Plan</CardTitle></CardHeader>
          <CardContent>
            <p className="text-2xl font-bold">{subscription?.plan.name ?? "—"}</p>
            <p className="text-sm text-muted-foreground">
              {subscription ? `${formatINR(subscription.plan.monthlyPricePaise)}/mo · ` : ""}
              {subscription?.plan.includedMinutes ?? 0} included min ·{" "}
              {subscription?.plan.markupPercent ?? 0}% usage rate
            </p>
            <p className="mt-1 text-xs text-muted-foreground">
              Status: {subscription?.status ?? "none"} · renews{" "}
              {subscription?.currentPeriodEnd.toLocaleDateString("en-IN")}
            </p>
          </CardContent>
        </Card>
      </div>

      <Card>
        <CardHeader><CardTitle>Top up wallet</CardTitle></CardHeader>
        <CardContent>
          <TopupButtons />
          <p className="mt-2 text-xs text-muted-foreground">
            Razorpay TEST mode — use card 4111 1111 1111 1111, any future expiry, any CVV.
          </p>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Transactions (latest 50)</CardTitle></CardHeader>
        <CardContent className="overflow-x-auto p-0">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="p-3">When</th><th className="p-3">Type</th>
                <th className="p-3">Amount</th><th className="p-3">Balance after</th><th className="p-3">Note</th>
              </tr>
            </thead>
            <tbody>
              {transactions.map((t) => (
                <tr key={t.id} className="border-b last:border-0">
                  <td className="p-3 text-muted-foreground whitespace-nowrap">
                    {t.createdAt.toLocaleString("en-IN", { dateStyle: "short", timeStyle: "short" })}
                  </td>
                  <td className="p-3">{t.type}</td>
                  <td className={`p-3 font-semibold ${t.amountPaise >= 0 ? "text-green-400" : "text-red-400"}`}>
                    {t.amountPaise >= 0 ? "+" : ""}{formatINR(t.amountPaise)}
                  </td>
                  <td className="p-3">{formatINR(t.balanceAfterPaise)}</td>
                  <td className="max-w-64 truncate p-3 text-muted-foreground">{t.note ?? t.reference ?? "—"}</td>
                </tr>
              ))}
              {transactions.length === 0 && (
                <tr><td colSpan={5} className="p-6 text-center text-muted-foreground">No transactions yet.</td></tr>
              )}
            </tbody>
          </table>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Invoices</CardTitle></CardHeader>
        <CardContent className="overflow-x-auto p-0">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="p-3">When</th><th className="p-3">Amount</th>
                <th className="p-3">GST (incl.)</th><th className="p-3">Status</th><th className="p-3">Order</th>
              </tr>
            </thead>
            <tbody>
              {invoices.map((i) => (
                <tr key={i.id} className="border-b last:border-0">
                  <td className="p-3 text-muted-foreground">{i.createdAt.toLocaleDateString("en-IN")}</td>
                  <td className="p-3">{formatINR(i.amountPaise)}</td>
                  <td className="p-3">{formatINR(i.gstPaise)}</td>
                  <td className={`p-3 ${i.status === "paid" ? "text-green-400" : i.status === "failed" ? "text-red-400" : "text-yellow-400"}`}>
                    {i.status}
                  </td>
                  <td className="p-3 font-mono text-xs">{i.razorpayOrderId ?? "—"}</td>
                </tr>
              ))}
              {invoices.length === 0 && (
                <tr><td colSpan={5} className="p-6 text-center text-muted-foreground">No invoices yet.</td></tr>
              )}
            </tbody>
          </table>
        </CardContent>
      </Card>
    </div>
  );
}
```

**File `src/app/(app)/billing/topup.tsx`** (client component, full content):

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { createTopupOrderAction } from "@/server/actions/billing";
import { Button } from "@/components/ui/button";

declare global {
  interface Window { Razorpay?: new (opts: Record<string, unknown>) => { open: () => void } }
}

const AMOUNTS = [
  { paise: 50000, label: "₹500" },
  { paise: 100000, label: "₹1,000" },
  { paise: 250000, label: "₹2,500" },
  { paise: 500000, label: "₹5,000" },
];

export function TopupButtons() {
  const router = useRouter();
  const [busy, setBusy] = useState<number | null>(null);
  const [error, setError] = useState<string | null>(null);

  async function pay(amountPaise: number) {
    setBusy(amountPaise); setError(null);
    const res = await createTopupOrderAction(amountPaise);
    if (!res.ok || !res.orderId) { setBusy(null); return setError(res.error ?? "Failed."); }

    // Load Razorpay checkout.js on demand
    if (!window.Razorpay) {
      await new Promise<void>((resolve, reject) => {
        const s = document.createElement("script");
        s.src = "https://checkout.razorpay.com/v1/checkout.js";
        s.onload = () => resolve();
        s.onerror = () => reject(new Error("checkout.js failed to load"));
        document.body.appendChild(s);
      }).catch((e) => { setBusy(null); return setError(String(e)); });
    }

    const rzp = new window.Razorpay!({
      key: res.keyId,
      amount: res.amountPaise,
      currency: "INR",
      name: "Vaani AI",
      description: "Wallet top-up",
      order_id: res.orderId,
      theme: { color: "#2dd4bf" },
      handler: () => {
        // The webhook credits the wallet; this just refreshes the page.
        setTimeout(() => { setBusy(null); router.refresh(); }, 2000);
      },
      modal: { ondismiss: () => setBusy(null) },
    });
    rzp.open();
  }

  return (
    <div>
      <div className="flex flex-wrap gap-2">
        {AMOUNTS.map((a) => (
          <Button key={a.paise} variant="outline" disabled={busy !== null} onClick={() => pay(a.paise)}>
            {busy === a.paise ? "Opening…" : `+ ${a.label}`}
          </Button>
        ))}
      </div>
      {error && <p className="mt-2 text-sm text-red-400">{error}</p>}
    </div>
  );
}
```

**Verify:**
```bash
npm run typecheck && npm run build
```
**Expected:** exit 0 both; route `/billing` present.

---

## Step 4: Razorpay webhook — verified crediting

**File `src/app/api/webhooks/razorpay/route.ts`** (full content):

```ts
import { NextRequest, NextResponse } from "next/server";
import { createHmac, timingSafeEqual } from "crypto";
import { db } from "@/lib/db";
import { creditWallet } from "@/lib/billing";

export async function POST(req: NextRequest) {
  const raw = await req.text();
  const secret = process.env.RAZORPAY_WEBHOOK_SECRET ?? "";
  const sig = req.headers.get("x-razorpay-signature") ?? "";
  const expected = createHmac("sha256", secret).update(raw).digest("hex");
  const a = Buffer.from(sig);
  const b = Buffer.from(expected);
  if (a.length !== b.length || !timingSafeEqual(a, b)) {
    return NextResponse.json({ ok: false, error: "bad signature" }, { status: 401 });
  }

  let body: { event?: string; payload?: { payment?: { entity?: { id?: string; order_id?: string; status?: string } } } };
  try {
    body = JSON.parse(raw);
  } catch {
    return NextResponse.json({ ok: false }, { status: 400 });
  }

  if (body.event !== "payment.captured") {
    return NextResponse.json({ ok: true, ignored: body.event });
  }

  const payment = body.payload?.payment?.entity;
  const orderId = payment?.order_id;
  const paymentId = payment?.id;
  if (!orderId || !paymentId) return NextResponse.json({ ok: true, ignored: "no ids" });

  // Idempotent: razorpayPaymentId is @unique — a retry hits the catch and exits OK.
  const invoice = await db.invoice.findFirst({ where: { razorpayOrderId: orderId } });
  if (!invoice) return NextResponse.json({ ok: true, ignored: "unknown order" });
  if (invoice.status === "paid") return NextResponse.json({ ok: true, already: true });

  try {
    await db.invoice.update({
      where: { id: invoice.id },
      data: { status: "paid", razorpayPaymentId: paymentId },
    });
    await creditWallet({
      workspaceId: invoice.workspaceId,
      amountPaise: invoice.amountPaise,
      type: "TOPUP",
      reference: paymentId,
      note: `Razorpay top-up ${paymentId}`,
    });
  } catch (e) {
    if (String(e).includes("Unique constraint")) {
      return NextResponse.json({ ok: true, already: true }); // duplicate delivery
    }
    console.error(e);
    return NextResponse.json({ ok: false }, { status: 500 });
  }

  return NextResponse.json({ ok: true });
}
```

**Operator action (Razorpay dashboard):** Settings → Webhooks → add webhook URL
`https://<your-domain>/api/webhooks/razorpay` (after guide 12; for local testing now,
the simulation below covers it) with secret = `RAZORPAY_WEBHOOK_SECRET` from `.env`,
event `payment.captured`.

**Webhook simulation test (Hermes, dev server running):**
```bash
cd /root/vaani-ai
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15

# create a pending invoice like the top-up action would
ORDER_ID="order_sim_$(date +%s)"
docker exec vaani-db psql -U vaani -d vaani -c \
 "INSERT INTO \"Invoice\" (id, \"workspaceId\", \"razorpayOrderId\", \"amountPaise\", \"gstPaise\", status) SELECT 'inv_sim', id, '$ORDER_ID', 100000, 15254, 'pending' FROM \"Workspace\" WHERE slug='demo-clinic';"

BEFORE=$(docker exec vaani-db psql -U vaani -d vaani -t -c \
 "SELECT \"balancePaise\" FROM \"Wallet\" w JOIN \"Workspace\" ws ON w.\"workspaceId\"=ws.id WHERE ws.slug='demo-clinic';" | tr -d ' ')
echo "balance before: $BEFORE"

SECRET=$(grep RAZORPAY_WEBHOOK_SECRET .env | cut -d= -f2)
BODY="{\"event\":\"payment.captured\",\"payload\":{\"payment\":{\"entity\":{\"id\":\"pay_sim_1\",\"order_id\":\"$ORDER_ID\",\"status\":\"captured\"}}}}"
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $2}')

curl -s -X POST http://localhost:3000/api/webhooks/razorpay \
  -H "Content-Type: application/json" -H "x-razorpay-signature: $SIG" -d "$BODY"
echo
# replay the same delivery — must be idempotent
curl -s -X POST http://localhost:3000/api/webhooks/razorpay \
  -H "Content-Type: application/json" -H "x-razorpay-signature: $SIG" -d "$BODY"
echo
# bad signature must be rejected
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3000/api/webhooks/razorpay \
  -H "Content-Type: application/json" -H "x-razorpay-signature: deadbeef" -d "$BODY"

AFTER=$(docker exec vaani-db psql -U vaani -d vaani -t -c \
 "SELECT \"balancePaise\" FROM \"Wallet\" w JOIN \"Workspace\" ws ON w.\"workspaceId\"=ws.id WHERE ws.slug='demo-clinic';" | tr -d ' ')
echo "balance after: $AFTER"
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT type, \"amountPaise\", \"balanceAfterPaise\" FROM \"WalletTransaction\" ORDER BY \"createdAt\" DESC LIMIT 1;"
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT status, \"razorpayPaymentId\" FROM \"Invoice\" WHERE id='inv_sim';"
```

**Expected:**
- First POST: `{"ok":true}`. Second POST (replay): `{"ok":true,"already":true}` —
  balance credited ONLY ONCE. Bad signature: `401`.
- `AFTER` = `BEFORE` + 100000 (e.g. before 100000 → after 200000).
- Latest WalletTransaction: `TOPUP | 100000 | <AFTER>`.
- Invoice: `paid | pay_sim_1`.

**Cleanup:**
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 "DELETE FROM \"WalletTransaction\" WHERE reference='pay_sim_1';
  UPDATE \"Wallet\" w SET \"balancePaise\"=\"balancePaise\"-100000 FROM \"Workspace\" ws WHERE w.\"workspaceId\"=ws.id AND ws.slug='demo-clinic';
  DELETE FROM \"Invoice\" WHERE id='inv_sim';"
pkill -f "next dev" || true
```

**If it fails:** 401 on the signed request → the `.env` webhook secret didn't reach
the dev server (restart it). Balance not changing → `tail -n 30 /tmp/next-dev.log`.

---

## Step 5: Call-billing end-to-end test (dry, no Razorpay)

Simulate a completed call and watch the wallet debit with markup:

```bash
cd /root/vaani-ai
(npm run dev > /tmp/next-dev.log 2>&1 &)
sleep 15

SECRET=$(grep DOGRAH_WEBHOOK_SECRET .env | cut -d= -f2)
BAL_BEFORE=$(docker exec vaani-db psql -U vaani -d vaani -t -c \
 "SELECT \"balancePaise\" FROM \"Wallet\" w JOIN \"Workspace\" ws ON w.\"workspaceId\"=ws.id WHERE ws.slug='demo-clinic';" | tr -d ' ')
echo "wallet before: $BAL_BEFORE"

BODY='{"event":"call.started","data":{"call_id":"dograh_bill_1","from_number":"+919900000077","to_number":"+918040001234"}}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $2}')
# need a PhoneNumber row for the unknown-number path
docker exec vaani-db psql -U vaani -d vaani -c \
 "INSERT INTO \"PhoneNumber\" (id, \"workspaceId\", number) SELECT 'pn_bill', id, '+918040001234' FROM \"Workspace\" WHERE slug='demo-clinic';"
curl -s -X POST http://localhost:3000/api/webhooks/dograh -H "Content-Type: application/json" -H "x-dograh-signature: $SIG" -d "$BODY"; echo

BODY='{"event":"call.ended","data":{"call_id":"dograh_bill_1","duration_seconds":200,"summary":"Billing test call.","transcript":"AI: Namaste!\nCaller: Test."}}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $2}')
curl -s -X POST http://localhost:3000/api/webhooks/dograh -H "Content-Type: application/json" -H "x-dograh-signature: $SIG" -d "$BODY"; echo
sleep 4

docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT \"durationSec\", \"costTelephonyPaise\", \"costSttPaise\", \"costLlmPaise\", \"costTtsPaise\", \"billedPaise\" FROM \"Call\" WHERE \"dograhCallId\"='dograh_bill_1';"
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT type, \"amountPaise\", note FROM \"WalletTransaction\" WHERE note LIKE 'Call +919900000077%' ORDER BY \"createdAt\" DESC LIMIT 1;"
BAL_AFTER=$(docker exec vaani-db psql -U vaani -d vaani -t -c \
 "SELECT \"balancePaise\" FROM \"Wallet\" w JOIN \"Workspace\" ws ON w.\"workspaceId\"=ws.id WHERE ws.slug='demo-clinic';" | tr -d ' ')
echo "wallet after: $BAL_AFTER"
```

**Expected (200s call, starter markup 40%):**
- Call row: `200 | 100 | 60 | 40 | 80 | 392`
  (telephony 200×0.5=100, stt 200×0.3=60, llm 200×0.2=40, tts 200×0.4=80 →
  wholesale 280 × 1.4 = 392).
- WalletTransaction: `CALL_DEBIT | -392 | Call +919900000077 → +918040001234 (200s)`.
- `BAL_AFTER` = `BAL_BEFORE` − 392.

**Cleanup:**
```bash
docker exec vaani-db psql -U vaani -d vaani -c \
 "DELETE FROM \"CallEvent\" WHERE \"callId\" IN (SELECT id FROM \"Call\" WHERE \"dograhCallId\"='dograh_bill_1');
  DELETE FROM \"WalletTransaction\" WHERE reference IN (SELECT id FROM \"Call\" WHERE \"dograhCallId\"='dograh_bill_1');
  DELETE FROM \"Call\" WHERE \"dograhCallId\"='dograh_bill_1';
  DELETE FROM \"PhoneNumber\" WHERE id='pn_bill';
  UPDATE \"Wallet\" w SET \"balancePaise\"=$BAL_BEFORE FROM \"Workspace\" ws WHERE w.\"workspaceId\"=ws.id AND ws.slug='demo-clinic';"
pkill -f "next dev" || true
```

---

## Step 6: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 09: billing — wallet ledger, per-call metering with markup, Razorpay top-up + webhook"
```

---

## Acceptance Checklist

- [ ] `npm test`: money + billing unit tests green
- [ ] Billing page: balance, plan, transactions, invoices render
- [ ] Top-up order action creates a Razorpay order + pending invoice (test keys)
- [ ] Webhook: valid signature credits wallet exactly once; replay idempotent; bad
      signature → 401
- [ ] Completed call → cost components + billedPaise = wholesale × 1.4 → wallet
      debited with ledger row (200s test: 392 paise)
- [ ] No float money anywhere (grep: `grep -rn "balancePaise" src/lib/billing.ts` uses
      integers)
- [ ] `npm run typecheck` + `npm run build` exit 0
- [ ] Git commit `phase 09: ...` exists

## FINAL REPORT format

```
STEP 1..6: PASS/FAIL — <one line of evidence each>
TOPUP SIM: credited once=YES/NO, replay=<response>, bad-sig=<code>
CALL BILLING: billed=<paise> expected 392
ACCEPTANCE: n/8 checked
NOTES: <deviations>
```
