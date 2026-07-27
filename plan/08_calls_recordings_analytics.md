# 08 — Calls, Recordings & Analytics

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/08_calls_recordings_analytics.md` exactly. Create files with the
> EXACT contents shown. Run every Verify, compare with Expected, max 2 fix attempts,
> then STOP and report. Tenant rule: every query through `requireWorkspace()`. End with
> the FINAL REPORT.
> ---

---

## Goal

Every call becomes inspectable: a searchable **Calls** list (CDR), a call detail page
with transcript + audio playback (recordings stored in MinIO, served via short-lived
presigned URLs), and an **Analytics** page with charts (calls/day, outcomes, cost
breakdown) — the numbers a paying customer checks every morning.

**Time estimate:** 3 hours. **Prerequisites:** guides 01–07 green, MinIO container up.

---

## Step 1: MinIO storage client + bucket bootstrap

**File `src/lib/storage.ts`** (full content):

```ts
import * as Minio from "minio";

const ENDPOINT = new URL(process.env.S3_ENDPOINT ?? "http://localhost:9000");

export const s3 = new Minio.Client({
  endPoint: ENDPOINT.hostname,
  port: Number(ENDPOINT.port || 9000),
  useSSL: ENDPOINT.protocol === "https:",
  accessKey: process.env.S3_ACCESS_KEY ?? "",
  secretKey: process.env.S3_SECRET_KEY ?? "",
});

export const RECORDINGS_BUCKET = process.env.S3_BUCKET_RECORDINGS ?? "vaani-recordings";

let bootstrapped = false;
export async function ensureBucket() {
  if (bootstrapped) return;
  const exists = await s3.bucketExists(RECORDINGS_BUCKET).catch(() => false);
  if (!exists) await s3.makeBucket(RECORDINGS_BUCKET);
  bootstrapped = true;
}

/** Presigned GET URL, valid 15 minutes. */
export async function recordingUrl(key: string): Promise<string> {
  await ensureBucket();
  return s3.presignedGetObject(RECORDINGS_BUCKET, key, 15 * 60);
}

/** Download a remote recording (from Dograh/Vobiz URL) and store it in MinIO. */
export async function ingestRecording(sourceUrl: string, key: string): Promise<void> {
  await ensureBucket();
  const res = await fetch(sourceUrl);
  if (!res.ok || !res.body) throw new Error(`recording fetch failed: ${res.status}`);
  const buf = Buffer.from(await res.arrayBuffer());
  await s3.putObject(RECORDINGS_BUCKET, key, buf, buf.length, {
    "Content-Type": res.headers.get("content-type") ?? "audio/wav",
  });
}
```

**File `scripts/bootstrap-minio.ts`** (full content):

```ts
import { ensureBucket, RECORDINGS_BUCKET } from "../src/lib/storage";

ensureBucket()
  .then(() => {
    console.log(`bucket ready: ${RECORDINGS_BUCKET}`);
    process.exit(0);
  })
  .catch((e) => {
    console.error(e);
    process.exit(1);
  });
```

**Do:**
```bash
cd /root/vaani-ai
npx tsx scripts/bootstrap-minio.ts
```
**Expected:** `bucket ready: vaani-recordings`.
**If it fails:** `docker compose ps` — minio must be running; `.env` S3_* values must
match guide 01 (`vaani` / `vaani_dev_minio_password`).

Then `npm run typecheck` → expected exit 0.

---

## Step 2: Calls list page (CDR) with filters

**File `src/app/(app)/calls/page.tsx`** (full content):

```tsx
import Link from "next/link";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { Card, CardContent } from "@/components/ui/card";
import { formatINR } from "@/lib/money";

const STATUS_COLOR: Record<string, string> = {
  COMPLETED: "text-green-400",
  FAILED: "text-red-400",
  NO_ANSWER: "text-orange-400",
  BUSY: "text-orange-400",
  IN_PROGRESS: "text-blue-400",
  RINGING: "text-blue-400",
  VOICEMAIL: "text-muted-foreground",
};

function fmtDur(sec: number) {
  const m = Math.floor(sec / 60);
  const s = sec % 60;
  return m > 0 ? `${m}m ${s}s` : `${s}s`;
}

export default async function CallsPage({
  searchParams,
}: {
  searchParams: { direction?: string; status?: string; q?: string };
}) {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }

  const where = {
    workspaceId: ctx.workspaceId,
    ...(searchParams.direction ? { direction: searchParams.direction as "INBOUND" | "OUTBOUND" } : {}),
    ...(searchParams.status ? { status: searchParams.status as never } : {}),
    ...(searchParams.q
      ? {
          OR: [
            { fromNumber: { contains: searchParams.q } },
            { toNumber: { contains: searchParams.q } },
            { summary: { contains: searchParams.q, mode: "insensitive" as const } },
          ],
        }
      : {}),
  };

  const calls = await db.call.findMany({
    where,
    include: { agent: { select: { name: true } } },
    orderBy: { createdAt: "desc" },
    take: 100,
  });

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">Calls</h1>

      <form className="flex flex-wrap gap-2">
        <input name="q" defaultValue={searchParams.q} placeholder="Search number or summary…"
          className="h-9 w-64 rounded-md border border-border bg-transparent px-3 text-sm" />
        <select name="direction" defaultValue={searchParams.direction ?? ""}
          className="h-9 rounded-md border border-border bg-card px-3 text-sm">
          <option value="">All directions</option>
          <option value="INBOUND">Inbound</option>
          <option value="OUTBOUND">Outbound</option>
        </select>
        <select name="status" defaultValue={searchParams.status ?? ""}
          className="h-9 rounded-md border border-border bg-card px-3 text-sm">
          <option value="">All statuses</option>
          {["COMPLETED", "FAILED", "NO_ANSWER", "BUSY", "IN_PROGRESS", "VOICEMAIL"].map((s) => (
            <option key={s} value={s}>{s}</option>
          ))}
        </select>
        <button className="h-9 rounded-md bg-primary px-4 text-sm font-medium text-primary-foreground">Filter</button>
      </form>

      <Card>
        <CardContent className="overflow-x-auto p-0">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="p-3">When</th><th className="p-3">Dir</th><th className="p-3">From → To</th>
                <th className="p-3">Agent</th><th className="p-3">Status</th><th className="p-3">Duration</th>
                <th className="p-3">Outcome</th><th className="p-3">Billed</th><th className="p-3">Summary</th>
              </tr>
            </thead>
            <tbody>
              {calls.map((c) => (
                <tr key={c.id} className="border-b last:border-0 hover:bg-muted/40">
                  <td className="p-3 whitespace-nowrap text-muted-foreground">
                    {c.createdAt.toLocaleString("en-IN", { dateStyle: "short", timeStyle: "short" })}
                  </td>
                  <td className="p-3">{c.direction === "INBOUND" ? "↙" : "↗"}</td>
                  <td className="p-3 font-mono text-xs">
                    <Link href={`/calls/${c.id}`} className="hover:text-primary hover:underline">
                      {c.fromNumber} → {c.toNumber}
                    </Link>
                  </td>
                  <td className="p-3">{c.agent?.name ?? "—"}</td>
                  <td className={`p-3 ${STATUS_COLOR[c.status] ?? ""}`}>{c.status}</td>
                  <td className="p-3">{fmtDur(c.durationSec)}</td>
                  <td className="p-3">{c.outcome ?? "—"}</td>
                  <td className="p-3">{c.billedPaise > 0 ? formatINR(c.billedPaise) : "—"}</td>
                  <td className="max-w-64 truncate p-3 text-muted-foreground">{c.summary ?? "—"}</td>
                </tr>
              ))}
              {calls.length === 0 && (
                <tr><td colSpan={9} className="p-8 text-center text-muted-foreground">
                  No calls yet. They appear here the moment your agent answers or dials.
                </td></tr>
              )}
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
npm run typecheck
```
**Expected:** exit 0.

---

## Step 3: Call detail page — transcript + playback + cost breakdown

**File `src/app/(app)/calls/[id]/page.tsx`** (full content):

```tsx
import { notFound, redirect } from "next/navigation";
import Link from "next/link";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { recordingUrl } from "@/lib/storage";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { formatINR } from "@/lib/money";

export default async function CallDetailPage({ params }: { params: { id: string } }) {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }

  const call = await db.call.findFirst({
    where: { id: params.id, workspaceId: ctx.workspaceId },
    include: {
      agent: { select: { name: true } },
      campaign: { select: { name: true } },
      events: { orderBy: { createdAt: "asc" }, take: 100 },
    },
  });
  if (!call) notFound();

  let audioUrl: string | null = null;
  if (call.recordingKey && !call.recordingKey.startsWith("pending:")) {
    audioUrl = await recordingUrl(call.recordingKey).catch(() => null);
  }

  const costRows = [
    ["Telephony (Vobiz)", call.costTelephonyPaise],
    ["Speech-to-text (Sarvam)", call.costSttPaise],
    ["LLM (OpenRouter)", call.costLlmPaise],
    ["Text-to-speech (Sarvam)", call.costTtsPaise],
  ] as const;
  const totalCost = costRows.reduce((a, [, v]) => a + v, 0);

  return (
    <div className="max-w-4xl space-y-6">
      <div className="flex items-center gap-4">
        <Link href="/calls" className="text-sm text-muted-foreground hover:text-primary">← All calls</Link>
        <h1 className="text-xl font-bold font-mono">{call.fromNumber} → {call.toNumber}</h1>
        <span className="rounded-full border px-3 py-1 text-xs">{call.status}</span>
      </div>

      <div className="grid gap-4 sm:grid-cols-2">
        <Card>
          <CardHeader><CardTitle>Details</CardTitle></CardHeader>
          <CardContent className="space-y-1 text-sm">
            <p>Direction: {call.direction}</p>
            <p>Agent: {call.agent?.name ?? "—"}</p>
            {call.campaign && <p>Campaign: {call.campaign.name}</p>}
            <p>Duration: {call.durationSec}s</p>
            <p>Outcome: {call.outcome ?? "—"} · Sentiment: {call.sentiment ?? "—"}</p>
            <p className="text-muted-foreground">{call.createdAt.toLocaleString("en-IN")}</p>
          </CardContent>
        </Card>
        <Card>
          <CardHeader><CardTitle>Unit economics</CardTitle></CardHeader>
          <CardContent className="space-y-1 text-sm">
            {costRows.map(([label, v]) => (
              <p key={label} className="flex justify-between"><span className="text-muted-foreground">{label}</span><span>{formatINR(v)}</span></p>
            ))}
            <p className="flex justify-between border-t pt-1"><span>Wholesale cost</span><span>{formatINR(totalCost)}</span></p>
            <p className="flex justify-between font-semibold text-primary"><span>Billed to customer</span><span>{formatINR(call.billedPaise)}</span></p>
          </CardContent>
        </Card>
      </div>

      {call.summary && (
        <Card>
          <CardHeader><CardTitle>AI summary</CardTitle></CardHeader>
          <CardContent className="text-sm">{call.summary}</CardContent>
        </Card>
      )}

      {audioUrl ? (
        <Card>
          <CardHeader><CardTitle>Recording</CardTitle></CardHeader>
          <CardContent>
            <audio controls src={audioUrl} className="w-full" />
            <p className="mt-1 text-xs text-muted-foreground">Link expires in 15 minutes.</p>
          </CardContent>
        </Card>
      ) : call.recordingKey?.startsWith("pending:") ? (
        <p className="text-sm text-muted-foreground">Recording is being ingested — refresh in a minute.</p>
      ) : null}

      <Card>
        <CardHeader><CardTitle>Transcript</CardTitle></CardHeader>
        <CardContent>
          {call.transcript ? (
            <pre className="whitespace-pre-wrap font-sans text-sm leading-relaxed">{call.transcript}</pre>
          ) : (
            <p className="text-sm text-muted-foreground">No transcript captured.</p>
          )}
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Event timeline ({call.events.length})</CardTitle></CardHeader>
        <CardContent className="space-y-1 text-xs text-muted-foreground">
          {call.events.map((e) => (
            <p key={e.id}>
              <span className="font-mono">{e.createdAt.toLocaleTimeString("en-IN")}</span>{" "}
              <span className="text-foreground">{e.type}</span>
            </p>
          ))}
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
**Expected:** exit 0 both; routes `/calls` and `/calls/[id]` present.

**Browser test (operator):** login → `/calls` → the seeded demo call (guide 02) is
listed with outcome `booked`, billed ₹3.62 → click it → detail page shows summary,
transcript, event timeline, and the unit-economics card (wholesale ₹2.59, billed
₹3.62). Filter box: search `Ramesh` → summary match narrows the list.

---

## Step 4: Recording ingestion worker job

When the webhook stores `recordingKey = "pending:<url>"`, something must download the
audio into MinIO. Add a small repeatable sweeper to the worker (simple, no new queue).

**Edit `src/worker/index.ts`:** add this import at the top:
```ts
import { ingestRecording } from "../lib/storage";
```

Add this function after `dialJob`:
```ts
/** Sweep calls whose recording is still a pending remote URL; ingest into MinIO. */
async function recordingSweeper() {
  const pending = await db.call.findMany({
    where: { recordingKey: { startsWith: "pending:" } },
    take: 10,
    orderBy: { createdAt: "asc" },
  });
  for (const call of pending) {
    const sourceUrl = call.recordingKey!.slice("pending:".length);
    const key = `${call.workspaceId}/${call.id}.wav`;
    try {
      await ingestRecording(sourceUrl, key);
      await db.call.update({ where: { id: call.id }, data: { recordingKey: key } });
      log(`[recordings] ingested ${call.id}`);
    } catch (e) {
      console.error(`[recordings] failed for ${call.id}`, e);
      // Leave as pending; retried on next sweep. After 24h of failures, give up:
      if (Date.now() - call.createdAt.getTime() > 24 * 3600 * 1000) {
        await db.call.update({ where: { id: call.id }, data: { recordingKey: null } });
      }
    }
  }
}
```

Inside `main()`, after the two `new Worker(...)` lines, add:
```ts
  setInterval(() => {
    recordingSweeper().catch((e) => console.error("[recordings] sweep error", e));
  }, 60_000);
```

**Verify:**
```bash
npm run typecheck
```
**Expected:** exit 0.

**Functional test (simulated ingestion with a real public audio file):**
```bash
cd /root/vaani-ai
(npm run worker > /tmp/worker.log 2>&1 &)
sleep 8
# create a call with a pending recording pointing at a small public sample
docker exec vaani-db psql -U vaani -d vaani -c \
 "INSERT INTO \"Call\" (id, \"workspaceId\", direction, status, \"fromNumber\", \"toNumber\", \"recordingKey\") SELECT 'call_rec_test', id, 'INBOUND', 'COMPLETED', '+919900000009', '+918040001234', 'pending:https://www2.cs.uic.edu/~i101/SoundFiles/taunt.wav' FROM \"Workspace\" WHERE slug='demo-clinic';"
sleep 70   # one sweeper interval
tail -n 5 /tmp/worker.log
docker exec vaani-db psql -U vaani -d vaani -c \
 "SELECT \"recordingKey\" FROM \"Call\" WHERE id='call_rec_test';"
```
**Expected:** worker log line `[recordings] ingested call_rec_test`; recordingKey
changed to `<workspaceId>/call_rec_test.wav` (no `pending:` prefix).

Verify the object exists in MinIO:
```bash
docker exec vaani-minio mc 2>/dev/null || true
docker exec vaani-db psql -U vaani -d vaani -t -c \
 "SELECT \"recordingKey\" FROM \"Call\" WHERE id='call_rec_test';" | tr -d ' \n' > /tmp/reckey
node -e "
const Minio=require('minio');
const c=new Minio.Client({endPoint:'localhost',port:9000,useSSL:false,accessKey:'vaani',secretKey:'vaani_dev_minio_password'});
c.statObject('vaani-recordings', require('fs').readFileSync('/tmp/reckey','utf8')).then(s=>console.log('object size:',s.size)).catch(e=>{console.error('MISSING');process.exit(1)});
"
```
**Expected:** `object size:` followed by a number > 0.

Cleanup:
```bash
docker exec vaani-db psql -U vaani -d vaani -c "DELETE FROM \"Call\" WHERE id='call_rec_test';"
pkill -f "tsx src/worker" || true
```

**If it fails:** if the sample URL 404s (external site changed), substitute any small
public `.wav`/`.mp3` URL and note the deviation. If `ingestRecording` throws
connection errors → MinIO container down: `docker compose up -d minio`.

---

## Step 5: Analytics page with charts

**File `src/app/(app)/analytics/page.tsx`** (server component, full content):

```tsx
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { formatINR } from "@/lib/money";
import { AnalyticsCharts } from "./charts";

export default async function AnalyticsPage() {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }

  const since = new Date(Date.now() - 30 * 24 * 3600 * 1000);
  const calls = await db.call.findMany({
    where: { workspaceId: ctx.workspaceId, createdAt: { gte: since } },
    select: {
      createdAt: true, status: true, direction: true, outcome: true,
      durationSec: true, billedPaise: true,
      costTelephonyPaise: true, costSttPaise: true, costLlmPaise: true, costTtsPaise: true,
    },
    orderBy: { createdAt: "asc" },
  });

  // --- Aggregate per day ---
  const byDay = new Map<string, { date: string; calls: number; minutes: number; billed: number }>();
  for (const c of calls) {
    const date = c.createdAt.toISOString().slice(0, 10);
    const row = byDay.get(date) ?? { date, calls: 0, minutes: 0, billed: 0 };
    row.calls++;
    row.minutes += Math.round(c.durationSec / 60);
    row.billed += c.billedPaise / 100;
    byDay.set(date, row);
  }
  const daily = [...byDay.values()];

  // --- Outcomes + costs ---
  const outcomes = new Map<string, number>();
  let cost = { telephony: 0, stt: 0, llm: 0, tts: 0 };
  let totalBilled = 0;
  let answered = 0;
  for (const c of calls) {
    if (c.outcome) outcomes.set(c.outcome, (outcomes.get(c.outcome) ?? 0) + 1);
    cost.telephony += c.costTelephonyPaise / 100;
    cost.stt += c.costSttPaise / 100;
    cost.llm += c.costLlmPaise / 100;
    cost.tts += c.costTtsPaise / 100;
    totalBilled += c.billedPaise / 100;
    if (c.status === "COMPLETED") answered++;
  }
  const outcomeData = [...outcomes.entries()].map(([name, value]) => ({ name, value }));
  const costData = [
    { name: "Telephony", value: Math.round(cost.telephony * 100) / 100 },
    { name: "STT", value: Math.round(cost.stt * 100) / 100 },
    { name: "LLM", value: Math.round(cost.llm * 100) / 100 },
    { name: "TTS", value: Math.round(cost.tts * 100) / 100 },
  ];
  const totalCost = cost.telephony + cost.stt + cost.llm + cost.tts;
  const asr = calls.length ? Math.round((answered / calls.length) * 100) : 0;
  const aht = calls.length ? Math.round(calls.reduce((a, c) => a + c.durationSec, 0) / calls.length) : 0;

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">Analytics — last 30 days</h1>

      <div className="grid gap-4 sm:grid-cols-4">
        <Card><CardHeader><CardTitle className="text-sm">Total calls</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold">{calls.length}</CardContent></Card>
        <Card><CardHeader><CardTitle className="text-sm">Answer rate (ASR)</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold text-primary">{asr}%</CardContent></Card>
        <Card><CardHeader><CardTitle className="text-sm">Avg call (AHT)</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold">{aht}s</CardContent></Card>
        <Card><CardHeader><CardTitle className="text-sm">Gross margin</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold text-green-400">
            {formatINR(Math.round((totalBilled - totalCost) * 100))}
          </CardContent></Card>
      </div>

      <AnalyticsCharts daily={daily} outcomes={outcomeData} costs={costData} />
    </div>
  );
}
```

**File `src/app/(app)/analytics/charts.tsx`** (client component, full content):

```tsx
"use client";

import {
  ResponsiveContainer, AreaChart, Area, XAxis, YAxis, Tooltip,
  BarChart, Bar, PieChart, Pie, Cell, Legend,
} from "recharts";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

const TEAL = "#2dd4bf";
const COLORS = ["#2dd4bf", "#60a5fa", "#f59e0b", "#f87171", "#a78bfa", "#34d399"];

type Daily = { date: string; calls: number; minutes: number; billed: number };
type Named = { name: string; value: number };

export function AnalyticsCharts({ daily, outcomes, costs }: {
  daily: Daily[]; outcomes: Named[]; costs: Named[];
}) {
  return (
    <div className="grid gap-4 lg:grid-cols-2">
      <Card className="lg:col-span-2">
        <CardHeader><CardTitle>Calls per day</CardTitle></CardHeader>
        <CardContent className="h-64">
          <ResponsiveContainer width="100%" height="100%">
            <AreaChart data={daily}>
              <XAxis dataKey="date" stroke="#6b7a90" fontSize={12} />
              <YAxis stroke="#6b7a90" fontSize={12} allowDecimals={false} />
              <Tooltip contentStyle={{ background: "#0d1526", border: "1px solid #1e2a40" }} />
              <Area type="monotone" dataKey="calls" stroke={TEAL} fill={TEAL} fillOpacity={0.15} />
            </AreaChart>
          </ResponsiveContainer>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Revenue billed per day (₹)</CardTitle></CardHeader>
        <CardContent className="h-64">
          <ResponsiveContainer width="100%" height="100%">
            <BarChart data={daily}>
              <XAxis dataKey="date" stroke="#6b7a90" fontSize={12} />
              <YAxis stroke="#6b7a90" fontSize={12} />
              <Tooltip contentStyle={{ background: "#0d1526", border: "1px solid #1e2a40" }} />
              <Bar dataKey="billed" fill={TEAL} radius={[4, 4, 0, 0]} />
            </BarChart>
          </ResponsiveContainer>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle>Outcomes</CardTitle></CardHeader>
        <CardContent className="h-64">
          {outcomes.length === 0 ? (
            <p className="pt-16 text-center text-sm text-muted-foreground">No outcomes yet.</p>
          ) : (
            <ResponsiveContainer width="100%" height="100%">
              <PieChart>
                <Pie data={outcomes} dataKey="value" nameKey="name" outerRadius={80} label>
                  {outcomes.map((_, i) => <Cell key={i} fill={COLORS[i % COLORS.length]} />)}
                </Pie>
                <Legend />
                <Tooltip contentStyle={{ background: "#0d1526", border: "1px solid #1e2a40" }} />
              </PieChart>
            </ResponsiveContainer>
          )}
        </CardContent>
      </Card>

      <Card className="lg:col-span-2">
        <CardHeader><CardTitle>Wholesale cost breakdown (₹, 30 days)</CardTitle></CardHeader>
        <CardContent className="h-56">
          <ResponsiveContainer width="100%" height="100%">
            <BarChart data={costs} layout="vertical">
              <XAxis type="number" stroke="#6b7a90" fontSize={12} />
              <YAxis type="category" dataKey="name" stroke="#6b7a90" fontSize={12} width={90} />
              <Tooltip contentStyle={{ background: "#0d1526", border: "1px solid #1e2a40" }} />
              <Bar dataKey="value" fill="#60a5fa" radius={[0, 4, 4, 0]} />
            </BarChart>
          </ResponsiveContainer>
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
**Expected:** exit 0 both; route `/analytics`.

**Browser test (operator):** `/analytics` loads with 4 stat cards and 4 charts; the
seeded demo call makes the outcome pie show `booked (1)` and the margin card shows a
positive amount. No client errors in the browser console.

---

## Step 6: Upgrade the dashboard (replace guide 03 placeholder)

**File `src/app/(app)/dashboard/page.tsx`** — replace the WHOLE file:

```tsx
import Link from "next/link";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";
import { requireWorkspace } from "@/lib/auth";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { formatINR } from "@/lib/money";

export const dynamic = "force-dynamic";

export default async function DashboardPage() {
  let ctx;
  try { ctx = await requireWorkspace(); } catch { redirect("/login"); }

  const todayStart = new Date();
  todayStart.setHours(0, 0, 0, 0);

  const [workspace, wallet, agentsPublished, callsToday, liveCalls, runningCampaigns, recentCalls] =
    await Promise.all([
      db.workspace.findUnique({ where: { id: ctx.workspaceId } }),
      db.wallet.findUnique({ where: { workspaceId: ctx.workspaceId } }),
      db.agent.count({ where: { workspaceId: ctx.workspaceId, status: "PUBLISHED" } }),
      db.call.count({ where: { workspaceId: ctx.workspaceId, createdAt: { gte: todayStart } } }),
      db.call.count({ where: { workspaceId: ctx.workspaceId, status: { in: ["RINGING", "IN_PROGRESS"] } } }),
      db.campaign.count({ where: { workspaceId: ctx.workspaceId, status: "RUNNING" } }),
      db.call.findMany({
        where: { workspaceId: ctx.workspaceId },
        orderBy: { createdAt: "desc" },
        take: 5,
        include: { agent: { select: { name: true } } },
      }),
    ]);

  const lowBalance = (wallet?.balancePaise ?? 0) <= (wallet?.lowBalanceAlertPaise ?? 50000);

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">{workspace?.name}</h1>
        <Button asChild><Link href="/campaigns/new">Launch campaign</Link></Button>
      </div>

      {lowBalance && (
        <div className="rounded-lg border border-yellow-500/40 bg-yellow-500/10 p-4 text-sm text-yellow-300">
          Wallet balance is low ({formatINR(wallet?.balancePaise ?? 0)}).{" "}
          <Link href="/billing" className="underline">Top up now</Link> to keep your agents answering.
        </div>
      )}

      <div className="grid gap-4 sm:grid-cols-2 xl:grid-cols-5">
        <Card><CardHeader><CardTitle className="text-sm">Live calls now</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold text-primary">{liveCalls}</CardContent></Card>
        <Card><CardHeader><CardTitle className="text-sm">Calls today</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold">{callsToday}</CardContent></Card>
        <Card><CardHeader><CardTitle className="text-sm">Published agents</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold">{agentsPublished}</CardContent></Card>
        <Card><CardHeader><CardTitle className="text-sm">Running campaigns</CardTitle></CardHeader>
          <CardContent className="text-3xl font-bold">{runningCampaigns}</CardContent></Card>
        <Card><CardHeader><CardTitle className="text-sm">Wallet</CardTitle></CardHeader>
          <CardContent className={`text-3xl font-bold ${lowBalance ? "text-yellow-400" : "text-green-400"}`}>
            {formatINR(wallet?.balancePaise ?? 0)}
          </CardContent></Card>
      </div>

      <Card>
        <CardHeader><CardTitle>Latest calls</CardTitle></CardHeader>
        <CardContent className="space-y-2">
          {recentCalls.length === 0 && (
            <div className="py-6 text-center">
              <p className="text-muted-foreground">Your AI is ready for its first call.</p>
              <Button asChild variant="outline" className="mt-3"><Link href="/numbers">Assign a number →</Link></Button>
            </div>
          )}
          {recentCalls.map((c) => (
            <Link key={c.id} href={`/calls/${c.id}`}
              className="flex items-center justify-between rounded-md border p-3 text-sm hover:border-primary/50">
              <span className="font-mono">{c.fromNumber} → {c.toNumber}</span>
              <span className="text-muted-foreground">{c.agent?.name ?? "—"}</span>
              <span>{c.status}</span>
            </Link>
          ))}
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
**Expected:** exit 0 both. Browser: `/dashboard` shows the 5 stat cards + latest calls.

---

## Step 7: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 08: calls CDR + detail, MinIO recording ingestion, analytics charts, real dashboard"
```

---

## Acceptance Checklist

- [ ] MinIO bucket created via bootstrap script
- [ ] `/calls`: filters work, demo call visible, click-through to detail
- [ ] Call detail: summary, transcript, timeline, unit economics (wholesale vs billed)
- [ ] Recording sweeper ingests a `pending:` URL into MinIO (object exists, key updated)
- [ ] `/analytics`: 4 stat cards + 4 charts render with real aggregates
- [ ] `/dashboard`: stat cards + low-balance warning logic + latest calls
- [ ] `npm run typecheck` + `npm run build` exit 0
- [ ] Git commit `phase 08: ...` exists

## FINAL REPORT format

```
STEP 1..7: PASS/FAIL — <one line of evidence each>
RECORDING TEST: ingested / failed(reason)
ACCEPTANCE: n/8 checked
NOTES: <deviations>
```
