# Deployment Guide — Hearth v1.3.5

> **Purpose:** Production deployment runbook for Hearth self-hosted family location sharing.
> **Date:** 2026-11-28
> **Project:** Hearth (fork: https://github.com/diegoalgg88/hearth)
> **Server:** dg-server (Ubuntu 24.04.5 LTS, x86_64)

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         PRODUCTION DEPLOYMENT                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────────┐     ┌──────────────┐     ┌──────────────┐               │
│   │  Internet    │────►│ Tailscale    │────►│   API :4000  │               │
│   │  Users       │     │ Funnel       │     │  (Fastify)   │               │
│   └──────────────┘     └──────────────┘     └──────┬───────┘               │
│                                                     │                        │
│                         ┌───────────────────────────┼───────────────────┐  │
│                         ▼                           ▼                   ▼  │
│                  ┌──────────────┐            ┌──────────────┐  ┌──────────┐ │
│                  │  PostgreSQL  │            │    MinIO     │  │   ntfy   │ │
│                  │    :5432     │            │    :9000     │  │   :8093  │ │
│                  └──────────────┘            └──────────────┘  └────┬─────┘ │
│                                                                     │      │
│                                    Cloudflare Tunnel                │      │
│                                    ntfy.dg-development.com ◄────────┘      │
│                                                                     │      │
│                                                      ┌──────────────────┘      │
│                                                      ▼                         │
│                                              Cloudflare Worker               │
│                                              ntfy-auth-preserver             │
│                                              (injects NTFY_TOKEN)            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📋 Pre-Deployment Checklist

### Server Requirements
| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **OS** | Ubuntu 22.04+ | Ubuntu 24.04 LTS |
| **CPU** | 2 vCPU | 4 vCPU |
| **RAM** | 4 GB | 8 GB |
| **Disk** | 20 GB SSD | 50 GB NVMe |
| **Architecture** | x86_64 / ARM64 | x86_64 |

### Required Accounts & Access
- [ ] **Tailscale** account (for API funnel)
- [ ] **Cloudflare** account with domain `dg-development.com`
- [ ] **Firebase** project `dg-hearth` (for FCM)
- [ ] **Expo** account `diegoalgg88` (for EAS builds)
- [ ] **SSH key** access to dg-server (`id_ed25519_dgserver`)

### Secrets Prepared (in password manager)
- [ ] `JWT_SECRET` (64-char base64)
- [ ] `POSTGRES_PASSWORD` (48-char hex)
- [ ] `S3_SECRET_ACCESS_KEY` (48-char hex)
- [ ] `NTFY_TOKEN` (from ntfy token command)
- [ ] `ADMIN_PASSWORD`
- [ ] `ADMIN_EMAIL` = `diegoalgg88@gmail.com`

---

## 🚀 Initial Deployment (First Time)

### 1. Server Preparation
```bash
# On dg-server (as dg_develop user)

# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# Install Docker Compose (v2)
sudo apt install docker-compose-plugin

# Install cloudflared
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb

# Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
# Authenticate via browser
```

### 2. Clone Repository
```bash
cd /home/dg_develop
git clone https://github.com/diegoalgg88/hearth.git
cd hearth
```

### 3. Configure Environment
```bash
cp .env.example .env
# Edit .env with ALL secrets:
# - JWT_SECRET
# - PUBLIC_URL=https://dg-server.tailc8b93e.ts.net
# - POSTGRES_PASSWORD
# - S3_SECRET_ACCESS_KEY
# - ADMIN_EMAIL=diegoalgg88@gmail.com
# - ADMIN_PASSWORD
# - NTFY_TOKEN (after ntfy setup)
# - NTFY_BASE_URL=https://ntfy.dg-development.com
```

### 4. Deploy Database & Services
```bash
# Start core services (DB, MinIO, ntfy)
docker compose up -d db minio

# Wait for DB health
docker compose ps db
# Should show: Healthy

# Run migrations
docker compose exec api pnpm db:migrate
# Or if API not built yet:
docker run --rm --network hearth_default \
  -e DATABASE_URL=postgres://hearth:$POSTGRES_PASSWORD@db:5432/hearth \
  hearth-api:local pnpm db:migrate
```

### 5. Setup ntfy (One-time)
```bash
# Start ntfy
docker compose -f docker-compose.yml -f docker-compose.ntfy.yml up -d ntfy

# Create user & token
docker exec -i hearth-ntfy-1 ntfy user add diegoalgg88 <<< $'Sav230911\nSav230911'
docker exec hearth-ntfy-1 ntfy token add diegoalgg88
# → Save token: tk_llrghwbn7ow6ljuxwzkmqumro6vu9

# Grant topic access
docker exec hearth-ntfy-1 ntfy access diegoalgg88 'hearth-*' rw

# Update .env with token
sed -i 's|NTFY_TOKEN=.*|NTFY_TOKEN=tk_llrghwbn7ow6ljuxwzkmqumro6vu9|' .env
sed -i 's|NTFY_BASE_URL=.*|NTFY_BASE_URL=https://ntfy.dg-development.com|' .env
```

### 6. Build & Deploy API
```bash
# Build API image
docker compose build api

# Deploy API
docker compose up -d api

# Verify
docker compose ps api
# Should show: Healthy

curl https://dg-server.tailc8b93e.ts.net/readyz
# → {"ok":true}
```

### 7. Setup Tailscale Funnel (API)
```bash
sudo tailscale funnel --bg 4000
# Exposes https://dg-server.tailc8b93e.ts.net → localhost:4000

# Verify
curl https://dg-server.tailc8b93e.ts.net/readyz
# → {"ok":true}
```

### 8. Setup Cloudflare Tunnel (ntfy)
```bash
# On LOCAL machine (Windows):
# 1. Install cloudflared
winget install Cloudflare.cloudflared

# 2. Authenticate
cloudflared tunnel login

# 3. Create tunnel
cloudflared tunnel create hearth-tunnel
# → Credentials: ~/.cloudflared/<tunnel-id>.json

# 4. Create config: ~/.cloudflared/config-hearth-server.yml
tunnel: <tunnel-id>
credentials-file: ~/.cloudflared/<tunnel-id>.json
protocol: http2

ingress:
  - hostname: ntfy.dg-development.com
    service: http://localhost:8093
  - service: http_status:404

# 4. Route DNS
cloudflared tunnel route dns hearth-tunnel ntfy.dg-development.com

# 5. Deploy to server
scp ~/.cloudflared/<tunnel-id>.json dg_develop@dg-server:~/.cloudflared/
scp config-hearth-server.yml dg_develop@dg-server:~/.cloudflared/config.yml

# 6. Create Worker (Cloudflare Dashboard)
# Workers → Create Worker: ntfy-auth-preserver
# Code: injects NTFY_TOKEN from env binding
# Route: ntfy.dg-development.com/* → ntfy-auth-preserver
# Binding: NTFY_TOKEN = tk_llrghwbn7ow6ljuxwzkmqumro6vu9

# 7. Run tunnel on server
ssh dg_develop@dg-server "
  pkill cloudflared 2>/dev/null; sleep 2
  nohup cloudflared tunnel run hearth-tunnel > ~/cloudflared.log 2>&1 &
"

# Verify
curl https://ntfy.dg-development.com/health | head -3
# Should return ntfy HTML
```

### 9. Final Verification
```bash
# API
curl https://dg-server.tailc8b93e.ts.net/readyz
curl https://dg-server.tailc8b93e.ts.net/api/v1/server-info | jq .pushProvider,.ntfyBaseUrl

# ntfy
curl https://ntfy.dg-development.com/health | head -3
curl -X POST https://ntfy.dg-development.com/test -H "Content-Type: application/json" -d '{"title":"test"}'

# Admin portal
open https://dg-server.tailc8b93e.ts.net
# Login: diegoalgg88@gmail.com / Sav230911!
```

---

## 🔄 Routine Deployment (Updates)

### Standard Update
```bash
# On dg-server
cd /home/dg_develop/hearth

# 1. Pull latest
git pull origin main

# 2. Rebuild API if source changed
docker compose build api

# 3. Deploy with zero-downtime
docker compose up -d --force-recreate api

# 4. Verify
curl https://dg-server.tailc8b93e.ts.net/readyz
```

### Configuration Changes (.env)
```bash
# 1. Edit .env
vim .env

# 2. Restart affected services
# For API config changes:
docker compose up -d --force-recreate api

# For ntfy config changes:
docker compose -f docker-compose.yml -f docker-compose.ntfy.yml up -d --force-recreate ntfy
docker compose up -d --force-recreate api
```

### Database Migrations
```bash
# Automatic on API start (MIGRATE_ON_START=true)
# Manual if needed:
docker compose exec api pnpm db:migrate

# Verify
docker exec hearth-db-1 psql -U hearth -d hearth -c "\dt"
```

### ntfy Token Rotation (Quarterly)
```bash
# 1. Generate new token
docker exec hearth-ntfy-1 ntfy token add diegoalgg88
# → New token: tk_new...

# 2. Update Cloudflare Worker binding
# Dashboard → Workers → ntfy-auth-preserver → Variables → NTFY_TOKEN

# 3. Update .env
sed -i 's|NTFY_TOKEN=.*|NTFY_TOKEN=tk_new...|' .env

# 4. Restart API
docker compose up -d --force-recreate api
```

---

## 🔙 Rollback Procedures

### API Rollback
```bash
# 1. Check available images
docker images hearth-api

# 2. Tag previous version
docker tag hearth-api:local hearth-api:rollback-$(date +%s)

# 3. Deploy previous version
# Option A: If using git tags
git checkout v1.3.4
docker compose build api
docker compose up -d --force-recreate api

# Option B: If using image tags
docker tag hearth-api:previous hearth-api:local
docker compose up -d --force-recreate api
```

### Database Rollback
```bash
# 1. Stop API
docker compose stop api

# 2. Restore from backup
gunzip -c /backups/hearth-2026-11-27.sql.gz | docker exec -i hearth-db-1 psql -U hearth -d hearth

# 3. Restart API
docker compose start api
```

### Full Stack Rollback
```bash
# Nuclear option
cd /home/dg_develop/hearth
docker compose down -v
git checkout v1.3.4
docker compose up -d
```

---

## 📊 Scaling Considerations

### Current Capacity (dg-server)
| Resource | Current | Headroom | Scale Trigger |
|----------|---------|----------|---------------|
| **CPU** | ~15% | 85% | >70% sustained |
| **RAM** | 1.2/11 GB | 89% | >80% |
| **Disk** | 43/455 GB | 90% | >80% |
| **DB Connections** | ~20/100 | 80% | >80 |

### Horizontal Scaling (Future)
| Component | Strategy |
|-----------|----------|
| **API** | Add replicas behind load balancer; shared Redis for sessions |
| **PostgreSQL** | Read replicas; connection pooling (PgBouncer) |
| **MinIO** | Distributed MinIO cluster |
| **ntfy** | Single writer (Cloudflare Worker handles auth); scale ntfy separately |

### Redis for Multi-instance (When Needed)
```yaml
# docker-compose.redis.yml
services:
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data

# Add to .env
REDIS_URL=redis://redis:6379
```

---

## 📈 Monitoring & Alerting

### Health Endpoints
| Endpoint | Purpose | Expected |
|----------|---------|----------|
| `/readyz` | Liveness | `{"ok":true}` |
| `/api/v1/server-info` | Config check | `pushProvider: "ntfy"` |
| `https://ntfy.dg-development.com/health` | ntfy health | HTML response |

### Key Metrics to Watch
```bash
# System
docker stats --no-stream

# API logs
docker compose logs -f api | jq 'select(.level >= 40)'

# Database
docker exec hearth-db-1 psql -U hearth -c "SELECT * FROM pg_stat_activity;"

# ntfy
docker logs hearth-ntfy-1 --tail 50
```

### Log Aggregation (Future)
```yaml
# Add to docker-compose.yml
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
```

---

## 🔐 Security Hardening

### Server Hardening (Already Applied)
- [x] SSH: ED25519 only, PasswordAuthentication no
- [x] UFW: Default deny, allow 22/tcp (LAN), tailscale0 all
- [x] Fail2ban: SSH jail (3 failures = 1h ban)
- [x] Tailscale: MagicDNS, ACLs default
- [x] Docker: Non-root containers, read-only rootfs where possible

### Application Security
- [x] JWT: HS256, 15min access / 60d refresh
- [x] Passwords: scrypt via `hashPassword`/`verifyPassword`
- [x] Rate limiting: per-IP + per-account on auth
- [x] CORS: Restricted to `PUBLIC_URL`
- [x] Helmet headers, `TRUST_PROXY=true`
- [x] Device binding: sessions tied to fingerprint

### Secret Rotation Schedule
| Secret | Frequency | Procedure |
|--------|-----------|-----------|
| `JWT_SECRET` | 90 days | Update .env → `docker compose up -d --force-recreate api` |
| `POSTGRES_PASSWORD` | 180 days | Update .env & DB → `docker compose up -d --force-recreate` |
| `S3_SECRET_ACCESS_KEY` | 180 days | Update .env & MinIO → `docker compose up -d --force-recreate minio api` |
| `NTFY_TOKEN` | 90 days | Regenerate via ntfy CLI → Update Worker binding → Restart API |
| Tailscale auth key | On device loss | `tailscale up --reset` on affected device |

---

## 🚨 Emergency Procedures

### API Down (502/503)
```bash
# 1. Check container
docker compose ps api

# 2. Check logs
docker compose logs api --tail 100

# 3. Restart
docker compose restart api

# 4. If persistent, rebuild
docker compose build api && docker compose up -d --force-recreate api
```

### Database Unavailable
```bash
# 1. Check container
docker compose ps db

# 2. Check logs
docker compose logs db --tail 50

# 3. Test connection
docker exec hearth-db-1 pg_isready -U hearth -d hearth

# 4. Restart if needed
docker compose restart db
```

### ntfy Push Failing
```bash
# 1. Check ntfy health
curl https://ntfy.dg-development.com/health

# 2. Check Worker
# Cloudflare Dashboard → Workers → ntfy-auth-preserver → Logs

# 3. Test internal
docker exec hearth-api-1 curl -X POST http://ntfy:80/test \
  -H "Authorization: Bearer $NTFY_TOKEN" \
  -d '{"title":"test"}'

# 4. Verify token
docker exec hearth-ntfy-1 ntfy token list
```

### Lost Tailscale Access
```bash
# Physical console access required
# 1. Login as dg_develop
# 2. sudo tailscale up --reset
# 3. Open auth URL in browser
# 4. sudo tailscale funnel --bg 4000
```

### Forgot Admin Password
```bash
# 1. Access DB
docker exec -it hearth-db-1 psql -U hearth -d hearth

# 2. Option A: Reset via SQL (scrypt hash)
# Option B: Delete admin user, restart API (MIGRATE_ON_START recreates from .env)
docker compose down
docker compose up -d
```

---

## 📋 Post-Deployment Verification

Run after every deploy:

- [ ] `curl https://dg-server.tailc8b93e.ts.net/readyz` → `{"ok":true}`
- [ ] `curl https://dg-server.tailc8b93e.ts.net/api/v1/server-info` → shows version, `pushProvider: "ntfy"`, `ntfyBaseUrl: "https://ntfy.dg-development.com"`
- [ ] Admin login works at `https://dg-server.tailc8b93e.ts.net`
- [ ] `docker compose ps` → all services Healthy/Running
- [ ] `docker compose logs api --tail 20` → no errors
- [ ] Mobile app can register/login (test with dev build)
- [ ] Push notification test from admin portal → arrives on phone
- [ ] Backup job runs successfully (check `/backups/`)

---

## 📚 Related Documentation

| Doc | Path |
|-----|------|
| Installation Guide | `INSTALLATION_DOCUMENTATION.md` |
| Development Guide | `DEVELOPMENT.md` |
| EAS Configuration | `EAS_CONFIGURATION.md` |
| Cloudflare Tunnel | `CLOUDFLARE_CONFIGURATION.md` |
| AGENTS Rules | `AGENTS.md` |

---

*Generated: 2026-11-28 | For Hearth production deployment*