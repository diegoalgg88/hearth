# Hearth Self-Hosted Installation Documentation

**Project:** Hearth v1.3.5 — Family Location Sharing Self-Hosted
**Server:** dg-server (Ubuntu 24.04.5 LTS, x86_64)
**Date:** 2026-11-27
**Deployed by:** DiegoGzz
**Fork:** https://github.com/diegoalgg88/hearth (from Qureshi-DH/hearth)

---

## 📋 Executive Summary

| Aspect | Details |
|--------|---------|
| **URL** | https://dg-server.tailc8b93e.ts.net |
| **Admin Email** | diegoalgg88@gmail.com |
| **Admin Password** | Sav230911! |
| **Tailscale Funnel** | Enabled (HTTPS auto-terminated) |
| **Push Provider** | ntfy (self-hosted) |
| **Database** | PostgreSQL 16 (Docker) |
| **Object Storage** | MinIO (Docker, S3-compatible) |
| **Ingress (Dual)** | API: Tailscale Funnel (port 4000) → `https://dg-server.tailc8b93e.ts.net` \| ntfy: Cloudflare Tunnel (port 8093) → `https://ntfy.dg-development.com` |
| **Registration Mode** | Invite-only (default) |
| **Git Repository** | https://github.com/diegoalgg88/hearth |

---

## 🖥️ Server Specifications

```
OS:           Ubuntu 24.04.5 LTS (GNU/Linux 6.8.0-139-generic x86_64)
Hostname:     dg-server
CPU:          x86_64 (load avg ~0.86)
RAM:          11 GiB total, ~1.2 GiB used (10 GiB available)
Swap:         7.7 GiB
Disk:         455 GB (43 GB used, 394 GB free) — /dev/mapper/ubuntu--vg-ubuntu--lv
IPv4 LAN:     192.168.1.34 (wlp3s0)
IPv6:         2806:230:3008:c5bf:e206:e6ff:fe18:81a
Tailscale IP: 100.73.254.127 / fd7a:115c:a1e0::b43b:fe80
Tailscale FQDN: dg-server.tailc8b93e.ts.net
Docker:       29.8.0 (Engine + Compose v5.5.1)
```

---

## 🔐 Prerequisites & Access

### SSH Access (from Windows)
```powershell
$DG_KEY = "$env:USERPROFILE\.ssh\id_ed25519_dgserver"
$DG_IP  = "100.73.254.127"
$DG_USER = "dg_develop"

function ssh-dg { ssh -i $DG_KEY -o IdentitiesOnly=yes $DG_USER@$DG_IP @args }
function scp-dg { scp -i $DG_KEY -o IdentitiesOnly=yes @args }

# Usage
ssh-dg "docker ps"
scp-dg archivo.txt $DG_USER@$DG_IP:~/
```

### Tailscale
- **Account:** diegoalgg88@gmail.com
- **MagicDNS suffix:** `tailc8b93e.ts.net`
- **Funnel:** Enabled on ports 4000 (API) and 8093 (ntfy internal)

### Portainer
- **URL:** https://100.73.254.127:9443
- **User:** admin
- **Password:** Sav230911GonSa

---

## 📦 Docker Services

| Container | Image | Ports | Status |
|-----------|-------|-------|--------|
| hearth-api-1 | hearth-api:local (built from source) | 127.0.0.1:4000→4000 | Healthy |
| hearth-db-1 | postgres:16-alpine | 5432 (internal) | Healthy |
| hearth-minio-1 | quay.io/minio/minio:latest | 9000/9001 (internal) | Healthy |
| hearth-ntfy-1 | binwiederhier/ntfy:v2.34.0 | 127.0.0.1:8093→80 | Running |
| portainer | portainer/portainer-ce:latest | 8000, 9000, 9443 | Running |

### Docker Volumes
```
hearth_postgres-data    → /var/lib/postgresql/data
hearth_minio-data       → /data (MinIO)
hearth_ntfy-cache       → /var/cache/ntfy
hearth_ntfy-data        → /var/lib/ntfy
portainer_data          → /var/lib/docker/volumes/portainer_data/_data
```

---

## ⚙️ Configuration (.env)

**Location:** `/home/dg_develop/hearth/.env`

```env
# ============================================================================
#  Hearth server configuration - dg-server deployment
#  Generated: 2026-11-26
# ============================================================================

# --- Required ----------------------------------------------------------------
JWT_SECRET=GtfB3uRxySNNtfGHDFPTcQRDZKhQskNItTclmXVYRTwlU70a2+kH0oCZ2t5ZRQmr
PUBLIC_URL=https://dg-server.tailc8b93e.ts.net
ADMIN_EMAIL=diegoalgg88@gmail.com
ADMIN_PASSWORD=Sav230911!
ADMIN_NAME=Diego

# --- Database ----------------------------------------------------------------
POSTGRES_USER=hearth
POSTGRES_PASSWORD=1309c212c18b27a699f76fe2b5155acb461bda0173cfb313
POSTGRES_DB=hearth

# --- Server ------------------------------------------------------------------
HOST=::
SERVER_NAME=Hearth
REGISTRATION_MODE=invite
TRUST_PROXY=true
CORS_ORIGINS=https://dg-server.tailc8b93e.ts.net
LOG_LEVEL=info

# --- Docker Compose only ------------------------------------------------------
HEARTH_PORT=4000
HEARTH_BIND=127.0.0.1

# --- Object storage (MinIO) ---------------------------------------------------
S3_BUCKET=hearth
S3_ACCESS_KEY_ID=hearth
S3_SECRET_ACCESS_KEY=d68533a0e7709aa5bb358b49faa20a8f4b3f6be2a65919f7
S3_REGION=us-east-1
S3_FORCE_PATH_STYLE=true

# --- Push notifications (ntfy) -----------------------------------------------
PUSH_PROVIDER=ntfy
NTFY_BASE_URL=https://dg-server.tailc8b93e.ts.net
NTFY_INTERNAL_URL=http://ntfy:80
NTFY_TOKEN=tk_llrghwbn7ow6ljuxwzkmqumro6vu9
NTFY_TOPIC_PREFIX=hearth

# --- Maps --------------------------------------------------------------------
MAP_STYLE_URL=https://tiles.openfreemap.org/styles/liberty
MAP_STYLE_URL_DARK=https://tiles.openfreemap.org/styles/dark
MAP_ATTRIBUTION=© OpenStreetMap contributors

# --- Data retention & tuning -------------------------------------------------
MAX_HISTORY_RETENTION_DAYS=90
ACCESS_TOKEN_TTL_SECONDS=900
REFRESH_TOKEN_TTL_DAYS=60
RATE_LIMIT_MAX=300
RATE_LIMIT_WINDOW=1 minute
JOB_INTERVAL_SECONDS=60
PING_MOVING_INTERVAL_SECONDS=120
ENABLE_SWAGGER=true
ENABLE_ADMIN_PORTAL=true

# --- Optional: multi-instance realtime ---------------------------------------
# REDIS_URL=redis://redis:6379
```

### Secrets Generated
| Secret | Value | Length |
|--------|-------|--------|
| JWT_SECRET | `GtfB3uRxySNNtfGHDFPTcQRDZKhQskNItTclmXVYRTwlU70a2+kH0oCZ2t5ZRQmr` | 64 chars (base64) |
| POSTGRES_PASSWORD | `1309c212c18b27a699f76fe2b5155acb461bda0173cfb313` | 48 chars (hex) |
| S3_SECRET_ACCESS_KEY | `d68533a0e7709aa5bb358b49faa20a8f4b3f6be2a65919f7` | 48 chars (hex) |

> ⚠️ **Backup these secrets** — they are not stored anywhere else.

---

## 🚀 Deployment Commands

### Initial Deploy
```bash
# On dg-server
cd /home/dg_develop/hearth
docker compose up -d
```

### Rebuild API after .env changes
```bash
cd /home/dg_develop/hearth
docker compose up -d --force-recreate api
```

### Full Stack Restart
```bash
cd /home/dg_develop/hearth
docker compose down
docker compose up -d
```

### With ntfy overlay
```bash
cd /home/dg_develop/hearth
docker compose -f docker-compose.yml -f docker-compose.ntfy.yml up -d
```

### View Logs
```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f api
docker compose logs -f db
docker compose logs -f ntfy
```

---

## ✅ Health Checks & Verification

### API Health
```bash
curl https://dg-server.tailc8b93e.ts.net/readyz
# → {"ok":true}
```

### Server Info
```bash
curl https://dg-server.tailc8b93e.ts.net/api/v1/server-info
# → JSON with version, pushProvider: "ntfy", ntfyBaseUrl, etc.
```

### Admin Login (API)
```bash
curl -X POST https://dg-server.tailc8b93e.ts.net/api/v1/auth/portal/login \
  -H "Content-Type: application/json" \
  -d '{"email":"diegoalgg88@gmail.com","password":"Sav230911!","deviceId":"dg-server-admin"}'
# → Returns accessToken, refreshToken (cookie), user object
```

### Admin Portal (Browser)
Open: https://dg-server.tailc8b93e.ts.net
- Serves the React admin SPA
- Login with diegoalgg88@gmail.com / Sav230911!

### Database
```bash
docker exec -it hearth-db-1 psql -U hearth -d hearth
# \dt  → list tables (20 tables from Drizzle migrations)
```

### MinIO Console
```bash
# Internal only (port 9001)
# Access via SSH tunnel:
ssh -L 9001:localhost:9001 dg_develop@100.73.254.127
# Then open http://localhost:9001
# User: hearth / Pass: S3_SECRET_ACCESS_KEY
```

### ntfy Health
```bash
# Internal
docker exec hearth-api-1 curl -fsS http://ntfy:80/health
# Returns HTML (ntfy web UI) — service is up
```

---

## 🔧 Tailscale Funnel Configuration

### Current State
```bash
sudo tailscale serve status
sudo tailscale funnel status
```

### API (port 4000) — Public Internet
```bash
sudo tailscale serve --bg 4000
sudo tailscale funnel --bg 4000
# → https://dg-server.tailc8b93e.ts.net/ → proxies to http://127.0.0.1:4000
```

### ntfy (port 8093) — Internal Only (for API→ntfy calls)
```bash
# ntfy runs on 127.0.0.1:8093 inside Docker
# API reaches it via http://ntfy:80 (Docker DNS)
# No public funnel needed for ntfy
```

### Reset & Reconfigure
```bash
sudo tailscale serve reset
sudo tailscale funnel reset
sudo tailscale serve --bg 4000
sudo tailscale funnel --bg 4000
```

---

## 🗄️ PostgreSQL Configuration

### Connection Details
- **Host:** db (Docker service name)
- **Port:** 5432
- **Database:** hearth
- **User:** hearth
- **Password:** from POSTGRES_PASSWORD in .env
- **Connection URL:** `postgres://hearth:<pass>@db:5432/hearth`

### Migrations
- **Tool:** Drizzle ORM
- **Location:** `/home/dg_develop/hearth/server/src/db/migrations/` (18 SQL files)
- **Auto-run:** `MIGRATE_ON_START=true` in docker-compose.yml → runs on API container start
- **Manual:**
  ```bash
  docker exec hearth-api-1 node server/dist/db/migrate-cli.js
  ```

### Backup (pg_dump)
```bash
# Daily backup to /backups (create directory first)
mkdir -p /backups
docker exec hearth-db-1 pg_dump -U hearth hearth | gzip > /backups/hearth-$(date +%F).sql.gz

# Keep last 30 days
find /backups -name "hearth-*.sql.gz" -mtime +30 -delete
```

### Restore
```bash
gunzip -c /backups/hearth-2026-11-27.sql.gz | docker exec -i hearth-db-1 psql -U hearth -d hearth
```

---

## 📁 MinIO (S3) Configuration

### Connection Details
- **Endpoint:** http://minio:9000 (internal)
- **Access Key:** hearth
- **Secret Key:** S3_SECRET_ACCESS_KEY from .env
- **Bucket:** hearth
- **Region:** us-east-1
- **Path Style:** true

### Console Access
```bash
ssh -L 9001:localhost:9001 dg_develop@100.73.254.127
# Open http://localhost:9001
# Login: hearth / <S3_SECRET_ACCESS_KEY>
```

### Backup
```bash
# MinIO data is in Docker volume hearth_minio-data
# Use mc (MinIO client) or backup the volume directly:
docker run --rm -v hearth_minio-data:/data -v /backups:/backup alpine tar czf /backup/minio-$(date +%F).tar.gz -C /data .
```

---

## 🔔 Push Notifications (ntfy)

### Architecture (Final: Dual Ingress)
```
┌─────────────────────────────────────────────────────────────────┐
│                    HEARTH INFRASTRUCTURE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📱 Mobile App                                                 │
│       │                                                         │
│       ├─── API calls ──────► https://dg-server.tailc8b93e.ts.net │
│       │                        (Tailscale Funnel → API:4000)    │
│       │                                                         │
│       └─── UnifiedPush ────► https://ntfy.dg-development.com    │
│                                 (Cloudflare Tunnel → ntfy:8093) │
│                                                                 │
│  🖥️ Server (dg-server)                                         │
│       ├── API (port 4000) ──► Tailscale Funnel (port 4000)     │
│       ├── ntfy (port 8093) ──► Cloudflare Tunnel (port 8093)   │
│       ├── PostgreSQL (5432)                                      │
│       └── MinIO (9000)                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Configuration in .env
```env
PUSH_PROVIDER=ntfy
NTFY_BASE_URL=https://ntfy.dg-development.com        # Public ntfy URL (Cloudflare Tunnel)
NTFY_INTERNAL_URL=http://ntfy:80                     # API→ntfy internal (Docker DNS)
NTFY_TOKEN=tk_llrghwbn7ow6ljuxwzkmqumro6vu9          # Access token for ntfy publishing
NTFY_TOPIC_PREFIX=hearth
```

### ntfy Setup (Token Authentication + Cloudflare Tunnel)
```bash
# 1. Create ntfy user and access token
docker exec -i hearth-ntfy-1 ntfy user add diegoalgg88 <<< $'Sav230911\nSav230911'
docker exec hearth-ntfy-1 ntfy token add diegoalgg88
# → Returns token: tk_llrghwbn7ow6ljuxwzkmqumro6vu9

# 2. Grant topic access to user
docker exec hearth-ntfy-1 ntfy access diegoalgg88 'hearth-*' rw

# 3. Update .env with token
NTFY_TOKEN=tk_llrghwbn7ow6ljuxwzkmqumro6vu9

# 4. Restart API to pick up token
docker compose up -d --force-recreate api
```

### Cloudflare Tunnel for ntfy (Public Access)
> **Tailscale Funnel only exposes one service per domain root.** The API uses `https://dg-server.tailc8b93e.ts.net/`. ntfy needs its own public endpoint.
>
> **Solution:** Cloudflare Tunnel for `ntfy.dg-development.com` → `localhost:8093`
> + Cloudflare Worker to inject `NTFY_TOKEN` (since Cloudflare strips `Authorization` header).

**Setup on Windows (local):**
```bash
# 1. Install cloudflared
winget install Cloudflare.cloudflared

# 2. Create tunnel
cloudflared tunnel create hearth-tunnel
# → Credentials saved to ~/.cloudflared/<tunnel-id>.json

# 3. Configure ingress (~/.cloudflared/config.yml):
# tunnel: <tunnel-id>
# credentials-file: ~/.cloudflared/<tunnel-id>.json
# protocol: http2
# ingress:
#   - hostname: ntfy.dg-development.com
#     service: http://localhost:8093
#   - service: http_status:404

# 5. Route DNS
cloudflared tunnel route dns hearth-tunnel ntfy.dg-development.com

# 6. Create Worker (ntfy-auth-preserver) to inject NTFY_TOKEN env var
#    See: Cloudflare Dashboard → Workers → ntfy-auth-preserver

# 7. Run tunnel on server:
scp ~/.cloudflared/<tunnel-id>.json dg_develop@dg-server:~/.cloudflared/
scp config-hearth.yml dg_develop@dg-server:~/.cloudflared/config.yml
ssh dg_develop@dg-server "nohup cloudflared tunnel run hearth-tunnel > ~/cloudflared.log 2>&1 &"
```

### ntfy Web UI
```bash
# Via SSH tunnel (local only):
ssh -L 8093:localhost:8093 dg_develop@100.73.254.127
# Open http://localhost:8093
# Login: diegoalgg88 / Sav230911

# Or publicly (if DNS propagated):
https://ntfy.dg-development.com
# Login: diegoalgg88 / Sav230911
```

### Mobile App Setup (UnifiedPush) ✅ WORKING
1. Install **ntfy app** on phone (F-Droid / Play Store)
2. In ntfy app: Settings → UnifiedPush → Register
3. Server URL: `https://ntfy.dg-development.com`
4. In Hearth app: Settings → Push → UnifiedPush → enters same URL
5. ntfy app subscribes to topic `hearth-<hash>` per device

### Alternative: Expo Push (requires EAS build)
```env
PUSH_PROVIDER=expo
EXPO_ACCESS_TOKEN=<from expo.dev>
```
> Requires own Expo/Firebase/APNs credentials. Not configured currently.

---

## 📱 Mobile App (APK Build)

### Repository
**Fork:** https://github.com/diegoalgg88/hearth (from Qureshi-DH/hearth)
```bash
git clone https://github.com/diegoalgg88/hearth.git
cd hearth/apps/mobile
```

### Prerequisites
```bash
cd C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile
npm install -g eas-cli
eas login
```

### Configuration (app.config.ts)
- **Server URL:** Set via `HEARTH_APP_LINK_HOST` at build time or runtime
- **Plain HTTP:** Only allowed in development builds (`HEARTH_ALLOW_HTTP=1`)
- **Google Services (FCM Push):** Place `google-services.json` in `apps/mobile/` (required for FCM)
- **App Links:** Set `HEARTH_APP_LINK_HOST=hearth.yourdomain.com` for Android App Links

### Firebase / google-services.json Setup (FCM Push)

**1. Create Firebase Project**
```bash
# Firebase Console → Add Project → Name: "dg-hearth"
# Enable: Google Analytics (opcional)
```

**2. Add Android App to Firebase Project**
```
Package name: com.binary.rewind.hearth
App nickname: Hearth
Debug signing certificate SHA-1: (opcional, para Dynamic Links)
```

**3. Download google-services.json**
```
Firebase Console → Project Settings → General → Your apps → Android (com.binary.rewind.hearth)
→ Download google-services.json
→ Place in: C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\google-services.json
```

**4. Add Google Services Gradle Plugin (Project Level)**
```gradle
// android/build.gradle
buildscript {
  dependencies {
    // ... existing dependencies
    classpath('com.google.gms:google-services:4.6.0')  // ADD THIS LINE
  }
}
```

**5. Apply Google Services Plugin (App Level)**
```gradle
// android/app/build.gradle
apply plugin: "com.android.application"
apply plugin: "org.jetbrains.kotlin.android"
apply plugin: "com.facebook.react"
apply plugin: "com.google.gms.google-services"  // ADD THIS LINE
```

**6. Verify google-services.json is in place**
```bash
# Should exist at:
C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\google-services.json
```

> **Nota:** El archivo `google-services.example.json` incluido en el repo es solo un template. Debe reemplazarse con el archivo real descargado de Firebase Console para que FCM funcione correctamente.

### Build Commands

#### Option A: EAS Cloud Build (Recommended)
```bash
# Development build (internal distribution, dev client)
eas build --platform android --profile development

# Production AAB (Play Store)
eas build --platform android --profile production

# Production APK (direct install)
eas build --platform android --profile production:apk

# iOS (requires Apple Developer account)
eas build --platform ios --profile production
```

#### Option B: Local Gradle Build (Windows/Linux/macOS)
> **Use when EAS cloud fails** (e.g., Windows `file://` protocol issue)
```bash
cd C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\android
.\gradlew.bat assembleRelease
# Output: app/build/outputs/apk/release/app-release.apk (~183 MB, signed with local keystore)
```

**Local build requirements:**
- `google-services.json` at `apps/mobile/google-services.json` (copied to `android/app/` at build)
- `hearth-release-key.jks` at `apps/mobile/hearth-release-key.jks`
- `android/gradle.properties` configured with `HEARTH_UPLOAD_STORE_FILE=../../hearth-release-key.jks`

### Build Profiles (eas.json)
| Profile | Output | Distribution | Use Case |
|---------|--------|--------------|----------|
| development | .apk / .app | internal | Dev client testing |
| production | .aab | store | Play Store release |
| production:apk | .apk | internal | Direct install / sideload |

### Environment Variables for Build
```bash
# Set server URL for the build
HEARTH_APP_LINK_HOST=hearth.example.com eas build --platform android --profile production:apk

# Allow plain HTTP (dev only)
HEARTH_ALLOW_HTTP=1 eas build --platform android --profile development
```

---

## 👥 User Management (Invites & Registration)

### Registration Modes
Controlled by `REGISTRATION_MODE` in `.env`:
| Mode | Behavior |
|------|----------|
| `open` | Anyone can register (no invite needed) |
| `invite` | **Default.** Invite code required to register |
| `closed` | No new registrations allowed |

> **Current config:** `REGISTRATION_MODE=invite` in `.env`

### Adding Users (Invite Flow)

#### 1. Create Circle & Get Invite Code (API)
```bash
# Admin creates a circle
curl -X POST https://dg-server.tailc8b93e.ts.net/api/v1/circles \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Family", "emoji": "🏠"}'

# Response includes invite code:
# {"id": "<circle-id>", "invite": {"code": "ABC123"}}
```

#### 2. Share Invite Link with User
```
https://dg-server.tailc8b93e.ts.net/join/ABC123
# or app deep link:
hearth://join/ABC123?server=https://dg-server.tailc8b93e.ts.net
```

#### 3. User Registers with Invite Code
- User opens link → directed to app or web
- In app: Register screen → enters email, password, display name, **invite code**
- API: `POST /api/v1/auth/register` with `inviteCode` field

#### 4. Alternative: Admin Portal (Web UI)
1. Open https://dg-server.tailc8b93e.ts.net
2. Login as admin (diegoalgg88@gmail.com / Sav230911!)
3. Go to **Circles** → select circle → **Invite member**
4. Copy/shares invite code or link

### Admin User Management (Portal)

| Section | Capabilities |
|---------|--------------|
| **Dashboard** | Overview of users, circles, activity |
| **Accounts** | List all users, deactivate/reactivate, promote to admin |
| **Circles** | View circles, members, create invites, revoke invites |
| **Settings** | Registration mode, server name, retention, rate limits |
| **Notifications** | Test push, view notification history |
| **Activity** | Audit log of all admin actions |
| **Users (Platform Admin)** | Full user list, impersonation, account deletion |

### API Endpoints for User Management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/v1/circles` | POST | User | Create circle (returns invite) |
| `/api/v1/circles/{id}/invites` | POST | Circle admin | Create new invite code |
| `/api/v1/circles/{id}/invites` | GET | Circle member | List invites for circle |
| `/api/v1/invites/{code}` | GET | Public | Preview invite (no auth) |
| `/api/v1/invites/{code}/accept` | POST | User | Join circle with invite |
| `/api/v1/auth/register` | POST | Public | Register with optional inviteCode |
| `/api/v1/auth/portal/login` | POST | Admin | Admin portal login |
| `/api/v1/admin/users` | GET | Platform admin | List all users |
| `/api/v1/admin/users/{id}` | PATCH | Platform admin | Update user (role, active) |
| `/api/v1/admin/users/{id}` | DELETE | Platform admin | Delete user |

### First Admin Setup
The first admin is created automatically at boot from `.env`:
```env
ADMIN_EMAIL=diegoalgg88@gmail.com
ADMIN_PASSWORD=Sav230911!
ADMIN_NAME=Diego
```
- On first startup, API creates this user with `isAdmin=true`
- If `ADMIN_EMAIL` not set, first registered user becomes admin (⚠️ security risk)
- Additional admins can be promoted via Admin Portal → Accounts

### Troubleshooting User Registration

| Issue | Cause | Fix |
|-------|-------|-----|
| "An invite code is required" | `REGISTRATION_MODE=invite` but no code provided | User must register with valid invite code |
| "That invite code is not valid" | Code expired, revoked, exhausted, or user already member | Check invite status via `GET /api/v1/invites/{code}` |
| "This server is not accepting new accounts" | `REGISTRATION_MODE=closed` | Change to `invite` or `open` in `.env` → restart API |
| "An account with that email already exists" | Duplicate registration | User should login instead |
| Admin can't login | Wrong credentials or user not admin | Verify `.env` ADMIN_EMAIL/PASSWORD; check `isAdmin` in DB |

### Changing Registration Mode
```bash
# 1. Edit .env
REGISTRATION_MODE=open  # or invite, closed

# 2. Restart API to reload config
docker compose up -d --force-recreate api
```

---

## 🌐 Web Client / Admin Portal

### Admin Portal
- **URL:** https://dg-server.tailc8b93e.ts.net
- **Tech:** React + Vite, embedded in API container at `/admin`
- **Features:** Dashboard, Accounts, Circles, Settings, Notifications, Activity, Users (platform admin)

### Public Landing Page
- Served at root `/` (same as admin portal currently)
- Static HTML in `/home/dg_develop/hearth/web/index.html`

### API Documentation (Swagger)
```bash
# Enabled via ENABLE_SWAGGER=true
curl https://dg-server.tailc8b93e.ts.net/docs
# Returns OpenAPI JSON
```

---

## 🔄 Maintenance Procedures

### Daily
- [ ] Check `docker compose ps` — all services healthy
- [ ] Check disk space: `df -h /`
- [ ] Check API health: `curl https://dg-server.tailc8b93e.ts.net/readyz`
- [ ] PostgreSQL backup (cron job)

### Weekly
- [ ] Update Docker images: `docker compose pull && docker compose up -d`
- [ ] Check logs for errors: `docker compose logs --since=7d | grep -i error`
- [ ] Verify ntfy delivery: send test push from admin portal
- [ ] Check Tailscale status: `tailscale status`

### Monthly
- [ ] Rotate JWT_SECRET (requires re-login for all users)
- [ ] Review PostgreSQL metrics: `docker exec hearth-db-1 psql -U hearth -c "SELECT * FROM pg_stat_database;"`
- [ ] Review MinIO usage: `mc admin info local` (via mc client)
- [ ] Update server OS: `apt update && apt upgrade -y`
- [ ] Review Tailscale ACLs and device list

### Quarterly
- [ ] Full disaster recovery test (restore from backup)
- [ ] Review and update documentation
- [ ] Audit user accounts and admin access
- [ ] Check SSL/TLS (handled by Tailscale Funnel automatically)

---

## 🔧 Troubleshooting

### API Returns 502 Bad Gateway
```bash
# 1. Check API container
docker compose logs api --tail 50

# 2. Check if API is healthy
docker compose ps api

# 3. Verify Tailscale funnel points to 4000
sudo tailscale funnel status

# 4. Restart API
docker compose restart api
```

### ntfy Push Not Working
```bash
# 1. Check ntfy container
docker compose logs ntfy --tail 50

# 2. Test internal connectivity
docker exec hearth-api-1 curl -fsS http://ntfy:80/health

# 3. Verify .env has correct NTFY_* vars
cat /home/dg_develop/hearth/.env | grep NTFY

# 4. Check server-info for pushProvider
curl https://dg-server.tailc8b93e.ts.net/api/v1/server-info | jq .pushProvider
```

### Database Connection Failed
```bash
# 1. Check DB container
docker compose logs db --tail 50

# 2. Test connection
docker exec hearth-db-1 pg_isready -U hearth -d hearth

# 3. Check .env POSTGRES_PASSWORD matches
```

### Tailscale Funnel Not Working
```bash
# 1. Check Tailscale status
tailscale status

# 2. Re-auth if needed
sudo tailscale down && sudo tailscale up

# 3. Reset funnel
sudo tailscale funnel reset
sudo tailscale serve reset
sudo tailscale serve --bg 4000
sudo tailscale funnel --bg 4000
```

### Mobile App Can't Connect
- Verify `PUBLIC_URL` in .env matches `https://dg-server.tailc8b93e.ts.net`
- Check `TRUST_PROXY=true` in .env
- Verify CORS_ORIGINS includes the public URL
- For dev builds: ensure `HEARTH_ALLOW_HTTP=1` if using HTTP

---

## 📊 Monitoring & Observability

### Logs
```bash
# Structured JSON logs (Pino)
docker compose logs -f api | jq .

# Filter by level
docker compose logs api | jq 'select(.level >= 40)'  # warnings + errors
```

### Metrics (via Docker)
```bash
# Resource usage
docker stats --no-stream

# Per container
docker stats hearth-api-1 hearth-db-1 hearth-minio-1 hearth-ntfy-1
```

### Health Endpoints
| Endpoint | Purpose |
|----------|---------|
| `/readyz` | Liveness probe (load balancer) |
| `/api/v1/server-info` | Version, config, features |
| `/api/v1/healthz` | Detailed health (if implemented) |

---

## 🔐 Security Checklist

- [x] SSH: ED25519 keys only, PasswordAuthentication disabled
- [x] UFW: Default deny, allow 22/tcp (LAN), allow all on tailscale0
- [x] Fail2ban: SSH jail (3 failures = 1h ban), Tailscale CGNAT whitelisted
- [x] Tailscale: MagicDNS, DERP auto, ACLs default
- [x] Docker: Non-root user in containers, read-only rootfs where possible
- [x] API: JWT HS256 (15m access / 60d refresh), device binding
- [x] Admin Portal: HttpOnly Secure SameSite=Strict cookies
- [x] Database: Internal network only, no exposed ports
- [x] MinIO: Internal network only, bucket private
- [x] ntfy: Internal network only, auth enabled
- [x] TLS: Terminated by Tailscale Funnel (Let's Encrypt auto)

### Rotation Schedule
| Secret | Frequency | Procedure |
|--------|-----------|-----------|
| JWT_SECRET | 90 days | Update .env → `docker compose up -d --force-recreate api` → all users re-login |
| POSTGRES_PASSWORD | 180 days | Update .env & DB → `docker compose up -d --force-recreate` |
| S3_SECRET_ACCESS_KEY | 180 days | Update .env & MinIO → `docker compose up -d --force-recreate minio api` |
| Tailscale auth key | On device loss | `tailscale up --reset` on affected device |

---

## 📝 Important File Locations

### Server (dg-server)

| File | Path | Description |
|------|------|-------------|
| Docker Compose (main) | `/home/dg_develop/hearth/docker-compose.yml` | Production stack (API, DB, MinIO) |
| ntfy Overlay | `/home/dg_develop/hearth/docker-compose.ntfy.yml` | ntfy service overlay |
| Environment | `/home/dg_develop/hearth/.env` | All secrets & config |
| API Source | `/home/dg_develop/hearth/server/src/` | Fastify application |
| Migrations | `/home/dg_develop/hearth/server/src/db/migrations/` | 18 Drizzle SQL files |
| Shared Types | `/home/dg_develop/hearth/packages/shared/` | Cross-package TS types |
| Tailscale Config | `/var/lib/tailscale/` | Tailscale state |
| SSH Keys | `/home/dg_develop/.ssh/` | ED25519 keys |
| Backup Dir | `/backups/` | pg_dump output (create) |

### Cloudflare Tunnel (ntfy public access)

| File | Path | Description |
|------|------|-------------|
| Tunnel Config | `/home/dg_develop/.cloudflared/config.yml` | Ingress rules (ntfy-only, HTTP/2) |
| Tunnel Credentials | `/home/dg_develop/.cloudflared/2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97.json` | hearth-tunnel auth |
| Worker (ntfy-auth-preserver) | Cloudflare Dashboard → Workers | Inyects `NTFY_TOKEN` env var |

### Mobile App Build (Windows/local)

| File | Path | Description |
|------|------|-------------|
| EAS Config | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\eas.json` | Build profiles |
| App Config | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app.config.ts` | Dynamic config (app.config.ts) |
| Gradle Properties | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\android\gradle.properties` | Keystore path for local build |
| Keystore (release) | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\hearth-release-key.jks` | Local signing key |
| FCM Config | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\google-services.json` | Firebase config (gitignored) |

### Agent Rules

| File | Path | Description |
|------|------|-------------|
| AGENTS.md | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\AGENTS.md` | Rules for AI agents |

### Cloudflare Tunnel Setup (Windows/local)

| File | Path | Description |
|------|------|-------------|
| Tunnel Config (local) | `C:\Users\DiegoGzz\.cloudflared\config-hearth-server.yml` | Config to deploy to server |
| Tunnel Credentials (local) | `C:\Users\DiegoGzz\.cloudflared\2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97.json` | Credentials for hearth-tunnel |

---

## 🚨 Emergency Procedures

### Full Stack Down
```bash
cd /home/dg_develop/hearth
docker compose down -v
docker compose up -d
```

### Database Corruption
```bash
# 1. Stop API
docker compose stop api

# 2. Restore from latest backup
gunzip -c /backups/hearth-$(date -d "yesterday" +%F).sql.gz | docker exec -i hearth-db-1 psql -U hearth -d hearth

# 3. Restart API
docker compose start api
```

### Lost Tailscale Access
```bash
# Physical console access required
# 1. Login as dg_develop / Sav230911
# 2. sudo tailscale up --reset
# 3. Open auth URL in browser
# 4. sudo tailscale funnel --bg 4000
```

### Forgot Admin Password
```bash
# 1. Access DB
docker exec -it hearth-db-1 psql -U hearth -d hearth

# 2. Reset password (scrypt hash)
# Or delete admin user and restart API (MIGRATE_ON_START recreates from .env)
docker compose down
docker compose up -d
```

---

## 📚 References

- **Hearth Repo:** https://github.com/Qureshi-DH/hearth
- **Self-Hosting Guide:** https://github.com/Qureshi-DH/hearth/tree/main/docs/docs/install
- **Push Notifications:** https://github.com/Qureshi-DH/hearth/tree/main/docs/docs/install/push-notifications.md
- **Tailscale Funnel:** https://tailscale.com/kb/1242/tailscale-serve
- **Drizzle ORM:** https://orm.drizzle.team/
- **ntfy Docs:** https://ntfy.sh/docs/
- **EAS Build:** https://docs.expo.dev/build/introduction/

---

## ✅ Deployment Verification Checklist

Run after every deploy:

- [ ] `curl https://dg-server.tailc8b93e.ts.net/readyz` → `{"ok":true}`
- [ ] `curl https://dg-server.tailc8b93e.ts.net/api/v1/server-info` → shows version, pushProvider=ntfy
- [ ] Admin login works at https://dg-server.tailc8b93e.ts.net
- [ ] `docker compose ps` → all services Healthy/Running
- [ ] `docker compose logs api --tail 20` → no errors
- [ ] Mobile app can register/login (test with dev build)
- [ ] Push notification test from admin portal → arrives on phone
- [ ] Backup job runs successfully (check `/backups/`)

---

*Document generated: 2026-11-27*
*Server: dg-server (Ubuntu 24.04.5 LTS)*
*Deployment: Hearth v1.3.5 via Docker Compose + Tailscale Funnel*