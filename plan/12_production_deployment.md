# 12 — Production Deployment

> **KICKOFF PROMPT — copy everything between the lines and paste into Hermes:**
>
> ---
> You are the EXECUTOR for the Vaani AI project. Read
> `/root/vaani-ai/plan/00_MASTER_PLAN.md` and execute
> `/root/vaani-ai/plan/12_production_deployment.md` exactly. This phase touches the
> LIVE system: follow steps in order, never skip a Verify, never run destructive
> commands (rm -rf, DROP, prune) — if a step seems to require one, STOP and report.
> Create files EXACTLY as shown. Secrets go only in `.env`. End with the FINAL REPORT.
> ---

---

## Goal

Vaani AI running in production on the VPS: Dockerized app + worker + Postgres + Redis
+ MinIO behind Caddy with automatic HTTPS on the real domain, database migrations
applied, daily backups, log discipline, and the smoke test green against the public
URL. Ends with `CAMPAIGN_DRY_RUN=false` readiness (operator decision).

**Time estimate:** 3–4 hours. **Prerequisites:** guides 01–11 green. Operator: domain
DNS A-record pointing at the VPS IP (verify: `dig +short <domain>` returns the VPS IP).

---

## Step 1: Dockerfile for the app

**File `Dockerfile`** (full content):

```dockerfile
# ---- deps ----
FROM node:20-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps

# ---- build ----
FROM node:20-bookworm-slim AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
# Build needs a DATABASE_URL-shaped var present; it is not used at build time.
ARG DATABASE_URL="postgresql://build:build@localhost:5432/build"
ENV DATABASE_URL=$DATABASE_URL
RUN npx prisma generate && npm run build

# ---- runner ----
FROM node:20-bookworm-slim AS runner
WORKDIR /app
ENV NODE_ENV=production NEXT_TELEMETRY_DISABLED=1
RUN apt-get update && apt-get install -y --no-install-recommends openssl curl && rm -rf /var/lib/apt/lists/*
COPY --from=build /app/package.json ./package.json
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/.next ./.next
COPY --from=build /app/public ./public
COPY --from=build /app/prisma ./prisma
COPY --from=build /app/src ./src
COPY --from=build /app/next.config.mjs ./next.config.mjs
COPY --from=build /app/tsconfig.json ./tsconfig.json
EXPOSE 3000
# default command runs the web app; the worker overrides it in compose
CMD ["npm", "run", "start"]
```

**File `.dockerignore`** (full content):

```
node_modules
.next
.git
plan
.env
*.log
/tmp
```

**Verify (build the image — takes a few minutes):**
```bash
cd /root/vaani-ai
docker build -t vaani-app:latest .
```
**Expected:** ends with `naming to docker.io/library/vaani-app:latest` (or
`DONE`/`writing image`). No red error layers.
**If it fails:** read the failing layer's log. Common: `npm ci` peer conflicts → the
`--legacy-peer-deps` flag handles it (already in the file); a missing file in COPY →
confirm the file exists in the repo.

---

## Step 2: Production compose + Caddy

**File `docker-compose.prod.yml`** (full content):

```yaml
services:
  app:
    image: vaani-app:latest
    container_name: vaani-app
    restart: unless-stopped
    env_file: .env
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://vaani:${DB_PASSWORD}@db:5432/vaani
      REDIS_URL: redis://redis:6379
      S3_ENDPOINT: http://minio:9000
      APP_URL: https://${DOMAIN}
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_healthy }
    networks: [internal, web]

  worker:
    image: vaani-app:latest
    container_name: vaani-worker
    restart: unless-stopped
    command: ["npx", "tsx", "src/worker/index.ts"]
    env_file: .env
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://vaani:${DB_PASSWORD}@db:5432/vaani
      REDIS_URL: redis://redis:6379
      S3_ENDPOINT: http://minio:9000
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_healthy }
    networks: [internal]

  db:
    image: postgres:16
    container_name: vaani-db-prod
    restart: unless-stopped
    environment:
      POSTGRES_USER: vaani
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: vaani
    volumes:
      - pgdata_prod:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U vaani -d vaani"]
      interval: 5s
      timeout: 3s
      retries: 30
    networks: [internal]

  redis:
    image: redis:7
    container_name: vaani-redis-prod
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 30
    networks: [internal]

  minio:
    image: minio/minio:latest
    container_name: vaani-minio-prod
    restart: unless-stopped
    command: server /data
    environment:
      MINIO_ROOT_USER: vaani
      MINIO_ROOT_PASSWORD: ${MINIO_PASSWORD}
    volumes:
      - miniodata_prod:/data
    networks: [internal]

  caddy:
    image: caddy:2
    container_name: vaani-caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    networks: [web]
    depends_on: [app]

networks:
  internal: {}   # no inbound from outside
  web: {}

volumes:
  pgdata_prod:
  miniodata_prod:
  caddy_data:
```

**File `Caddyfile`** (full content — replace `example.com` via env note below):

```
{$DOMAIN} {
	reverse_proxy app:3000
	encode gzip
	log {
		output file /data/access.log {
			roll_size 50mb
			roll_keep 5
		}
	}
}
```

**Important:** production database is a FRESH Postgres (prod data must not mix with
dev). Dev containers from guide 01 keep running on host ports — in production the prod
compose services are internal-only; only Caddy publishes ports. If you want to stop
the dev stack to save RAM: `docker compose down` (dev compose file) — dev data remains
in its volume.

**Update `.env`** for production (Hermes edits; operator provides DOMAIN):
```bash
cd /root/vaani-ai
# generate strong passwords and write production values
DB_PW=$(openssl rand -hex 24)
MINIO_PW=$(openssl rand -hex 24)
sed -i "s/^DB_PASSWORD=.*/DB_PASSWORD=$DB_PW/" .env 2>/dev/null || echo "DB_PASSWORD=$DB_PW" >> .env
grep -q '^MINIO_PASSWORD=' .env && sed -i "s/^MINIO_PASSWORD=.*/MINIO_PASSWORD=$MINIO_PW/" .env || echo "MINIO_PASSWORD=$MINIO_PW" >> .env
grep -q '^DOMAIN=' .env || echo "DOMAIN=your-domain-here.com" >> .env
# S3 secret must match MinIO root password for the app's internal access
sed -i "s/^S3_SECRET_KEY=.*/S3_SECRET_KEY=$MINIO_PW/" .env
sed -i "s/^NODE_ENV=.*/NODE_ENV=production/" .env
```
**Operator now:** set `DOMAIN` in `.env` to the real domain (e.g. `app.vaani.ai`),
confirm DNS A-record → VPS IP.

**Verify:**
```bash
cd /root/vaani-ai
grep -E "^(DOMAIN|DB_PASSWORD|MINIO_PASSWORD|S3_SECRET_KEY|NODE_ENV)=" .env | sed 's/=.*/=<set>/'
dig +short $(grep '^DOMAIN=' .env | cut -d= -f2)
```
**Expected:** all five vars `<set>`; dig returns the VPS public IP.
**If dig returns nothing:** operator fixes DNS before continuing — Caddy cannot issue
TLS without it.

---

## Step 3: Migrate + launch

```bash
cd /root/vaani-ai
# stop dev stack to free resources (dev data preserved in its own volumes)
docker compose down || true

docker compose -f docker-compose.prod.yml up -d
sleep 20
docker compose -f docker-compose.prod.yml ps
```
**Expected:** all 6 containers `Up` (db/redis healthy).

**Run migrations + seed against the PROD database:**
```bash
docker exec vaani-app npx prisma migrate deploy
docker exec vaani-app npx tsx prisma/seed.ts
```
**Expected:** `Applying migration ... init` / "All migrations have been successfully
applied"; seed prints the demo credentials block.
(Seed creates the demo workspace — acceptable for day 1; the operator may delete it
from the DB later. Do NOT skip the Plans it seeds — billing needs them.)

**Verify the full public path:**
```bash
DOMAIN=$(grep '^DOMAIN=' /root/vaani-ai/.env | cut -d= -f2)
curl -s -o /dev/null -w "%{http_code}\n" "https://$DOMAIN/"
curl -s "https://$DOMAIN/" | grep -o "language" | head -1
curl -s -o /dev/null -w "%{http_code}\n" "http://$DOMAIN/"   # http must redirect
```
**Expected:** `200`, `language`, `308` (or 301/302 — a redirect to https).
**If it fails:**
- 502 → app container not up: `docker logs vaani-app --tail 40`.
- TLS error / timeout → DNS not propagated yet (`dig` again) or ports 80/443 blocked:
  `ufw status` (must allow 80,443 — guide 01 did this).
- Caddy cert errors: `docker logs vaani-caddy --tail 40` and report.

**Worker check:**
```bash
docker logs vaani-worker --tail 5
```
**Expected:** `worker ready — waiting for campaigns` (DRY_RUN value shown).

---

## Step 4: Production smoke test

```bash
cd /root/vaani-ai
DOMAIN=$(grep '^DOMAIN=' .env | cut -d= -f2)
BASE_URL="https://$DOMAIN" ./scripts/smoke-test.sh
```
**Expected:** all PASS, `RESULT: 16 passed, 0 failed`, exit 0.
Then register a REAL account via the public URL (operator) and log in — the golden
path rows 1–3 should work in prod.

---

## Step 5: Backups + log rotation + uptime

**File `scripts/backup.sh`** (full content):

```bash
#!/usr/bin/env bash
# Daily Postgres backup. Keeps 14 days. Run via cron.
set -euo pipefail
DIR=/root/backups
mkdir -p "$DIR"
STAMP=$(date +%Y%m%d-%H%M%S)
docker exec vaani-db-prod pg_dump -U vaani -d vaani --format=custom -f "/tmp/vaani-$STAMP.dump"
docker cp "vaani-db-prod:/tmp/vaani-$STAMP.dump" "$DIR/vaani-$STAMP.dump"
docker exec vaani-db-prod rm "/tmp/vaani-$STAMP.dump"
find "$DIR" -name "vaani-*.dump" -mtime +14 -delete
echo "backup ok: $DIR/vaani-$STAMP.dump ($(du -h "$DIR/vaani-$STAMP.dump" | cut -f1))"
```

**Do:**
```bash
cd /root/vaani-ai
chmod +x scripts/backup.sh
./scripts/backup.sh
```
**Expected:** `backup ok: /root/backups/vaani-<stamp>.dump (<size>)`.

**Install the cron job (daily 03:17 — off the herd minutes):**
```bash
( crontab -l 2>/dev/null | grep -v backup.sh ; echo "17 3 * * * /root/vaani-ai/scripts/backup.sh >> /var/log/vaani-backup.log 2>&1" ) | crontab -
crontab -l | grep backup
```
**Expected:** the cron line prints.

**Docker log rotation (system-wide):**
```bash
cat > /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "5" }
}
EOF
systemctl restart docker
docker compose -f /root/vaani-ai/docker-compose.prod.yml up -d
```
**Expected:** compose recreates containers and all return to `Up`. Verify with
`docker compose -f docker-compose.prod.yml ps`.

**Uptime (operator):** create a free UptimeRobot/BetterStack monitor hitting
`https://<domain>/login` every 5 minutes, alerts to the operator's email. Hermes:
record the monitor as an operator TODO in the report — cannot be done via CLI.

---

## Step 6: Point the voice stack at production

1. **Razorpay webhook:** operator sets webhook URL `https://<domain>/api/webhooks/razorpay`
   in the Razorpay dashboard (secret = `RAZORPAY_WEBHOOK_SECRET` from `.env`).
2. **Vobiz/Dograh:** update the inbound webhook/stream destination for the DID to the
   production URL of Dograh. Dograh itself runs on this VPS (guide 04) — ensure its
   compose is up (`docker ps | grep -i dograh`) and its public endpoint is reachable.
   If Dograh must also be behind HTTPS, add a second block to the Caddyfile, e.g.:
   ```
   voice.{$DOMAIN} {
   	reverse_proxy localhost:8000
   }
   ```
   then `docker restart vaani-caddy`. (Use the actual Dograh port from guide 04 Step 2.)
3. **`DOGRAH_BASE_URL`** in `.env` must be the value the APP containers can reach:
   Dograh runs on the host → use `http://host.docker.internal:<port>` and add to the
   app/worker service in `docker-compose.prod.yml` under each of them:
   ```yaml
   extra_hosts:
     - "host.docker.internal:host-gateway"
   ```
   Then `docker compose -f docker-compose.prod.yml up -d` again.

**Verify voice path (prod):**
```bash
docker exec vaani-app node -e "fetch(process.env.DOGRAH_BASE_URL + '/').then(r=>console.log('dograh reachable:', r.status)).catch(e=>{console.error('UNREACHABLE');process.exit(1)})" 2>/dev/null || \
docker exec vaani-app sh -c 'curl -s -o /dev/null -w "dograh reachable: %{http_code}\n" $DOGRAH_BASE_URL/ || echo UNREACHABLE'
```
**Expected:** a reachable HTTP status (200/404 both prove connectivity; connection
refused = fix the extra_hosts/port).

---

## Step 7: Go-live checklist with the OPERATOR (human decisions)

Hermes presents these; the OPERATOR answers yes/no:

1. [ ] **Flip live dialing:** set `CAMPAIGN_DRY_RUN=false` in `.env` and
       `docker compose -f docker-compose.prod.yml up -d worker`. Until this, campaigns
       simulate. — operator decision: ___
2. [ ] **Real DID live:** live-call scripts A–D from guide 11 Step 5 executed and
       scores recorded. — done: ___
3. [ ] **Razorpay live keys:** only when real payments are accepted — swap test keys
       for live keys in `.env` + webhook. Until then, top-ups stay in test mode. — deferred: ___
4. [ ] **Uptime monitor** created. — done: ___
5. [ ] **First backup verified:** `ls -la /root/backups/` has a file from today. — done: ___

---

## Step 8: Git checkpoint

```bash
cd /root/vaani-ai
git add -A
git commit -m "phase 12: production deployment — docker prod stack, caddy https, backups, log rotation"
git log --oneline | head -n 12
```
**Expected:** 12 phase commits visible — the full build history.

---

## Acceptance Checklist

- [ ] `docker compose -f docker-compose.prod.yml ps` → 6 containers Up
- [ ] `https://<domain>` → 200 landing page with valid TLS; http redirects to https
- [ ] `prisma migrate deploy` applied; Plans seeded
- [ ] Public smoke test: all PASS
- [ ] New account registration works over the public URL
- [ ] Worker running; app can reach Dograh
- [ ] Daily backup cron installed; one backup file exists; docker logs capped at 50m×5
- [ ] Git commit `phase 12: ...` exists

## FINAL REPORT format

```
STEP 1..8: PASS/FAIL — <evidence>
DOMAIN: <domain>   TLS: OK/FAILED
SMOKE (prod): <n passed, n failed>
VOICE PATH: reachable=<status> / UNREACHABLE
GO-LIVE ANSWERS: <operator's 5 answers>
ACCEPTANCE: n/8 checked
NOTES: <deviations>
```
