# AGENTS.md — Hearth v1.3.5 Self-Hosted Family Location Sharing

> **Project:** Hearth — Self-hosted family location sharing
> **Repo:** https://github.com/diegoalgg88/hearth (fork of Qureshi-DH/hearth)
> **License:** AGPL-3.0-only
> **Last Updated:** 2026-11-28

---

## 🎯 Project Overview

Hearth is a self-hosted family location sharing application with three main components:

| Component | Technology | Port | Purpose |
|-----------|------------|------|---------|
| **API Server** | Node.js (Fastify) + TypeScript | 4000 | REST API, WebSocket, push notifications |
| **Mobile App** | React Native + Expo | — | iOS/Android location sharing |
| **Admin Portal** | React + Vite | 4000 (embedded) | Web dashboard for administration |
| **Shared Types** | TypeScript | — | Cross-package type definitions |

**Database:** PostgreSQL 16 (Docker)  
**Object Storage:** MinIO (S3-compatible)  
**Push:** ntfy (self-hosted, UnifiedPush)  
**Ingress:** Tailscale Funnel (API) + Cloudflare Tunnel (ntfy)

---

## 🏗️ Repository Structure

```
hearth/
├── apps/
│   ├── mobile/          # React Native + Expo app
│   ├── admin/           # React + Vite admin portal
│   └── web/             # Static landing page
├── packages/
│   └── shared/          # Shared TypeScript types/constants
├── server/              # Fastify API server
│   ├── src/
│   │   ├── modules/     # Route modules (auth, circles, locations, etc.)
│   │   ├── services/    # Business logic (push, invites, settings)
│   │   ├── db/          # Drizzle ORM schema & migrations
│   │   ├── plugins/     # Fastify plugins (auth, rate-limit)
│   │   └── test/        # Test helpers & specs
│   └── Dockerfile
├── deploy/              # Deployment scripts
├── docs/                # Documentation
├── docker-compose.yml   # Production stack
├── docker-compose.ntfy.yml  # ntfy overlay
├── pnpm-workspace.yaml
└── package.json
```

---

## 🛠️ Development Setup

### Prerequisites
- **Node.js:** 20.x (check `.nvmrc` or `package.json#engines`)
- **pnpm:** 9.x (`corepack enable && corepack prepare pnpm@latest --activate`)
- **Docker:** 27+ with Compose v2
- **PostgreSQL:** 16 (via Docker)
- **Expo CLI:** `pnpm add -g eas-cli` (for mobile builds)

### First-time Setup
```bash
# 1. Install dependencies
pnpm install

# 2. Configure environment
cp .env.example .env
# Edit .env with required secrets (JWT_SECRET, POSTGRES_PASSWORD, etc.)

# 3. Start database & services
docker compose up -d

# 4. Run database migrations
docker compose exec api pnpm db:migrate

# 5. Start development servers
pnpm dev          # All packages
# Or individually:
pnpm --filter @hearth/server dev
pnpm --filter @hearth/mobile dev
pnpm --filter @hearth/admin dev
```

### Mobile Development
```bash
cd apps/mobile
pnpm install
# For EAS builds:
eas login
eas build --platform android --profile development
# For local Gradle build (Windows):
cd android && .\gradlew.bat assembleRelease
```

---

## 🔐 Environment Variables (`.env`)

### Required
| Variable | Description | Example |
|----------|-------------|---------|
| `JWT_SECRET` | 64-char base64 for JWT signing | `GtfB3uRxySNNtfGHDFPTcQRDZKhQskNItTclmXVYRTwlU70a2+kH0oCZ2t5ZRQmr` |
| `PUBLIC_URL` | Public API URL (Tailscale Funnel) | `https://dg-server.tailc8b93e.ts.net` |
| `POSTGRES_PASSWORD` | Database password | `1309c212c18b27a699f76fe2b5155acb461bda0173cfb313` |
| `S3_SECRET_ACCESS_KEY` | MinIO secret key | `d68533a0e7709aa5bb358b49faa20a8f4b3f6be2a65919f7` |

### Push Notifications (ntfy)
| Variable | Value | Notes |
|----------|-------|-------|
| `PUSH_PROVIDER` | `ntfy` | |
| `NTFY_BASE_URL` | `https://ntfy.dg-development.com` | Public URL (Cloudflare Tunnel) |
| `NTFY_INTERNAL_URL` | `http://ntfy:80` | Internal Docker DNS |
| `NTFY_TOKEN` | `tk_llrghwbn7ow6ljuxwzkmqumro6vu9` | Access token for publishing |
| `NTFY_TOPIC_PREFIX` | `hearth` | Topic prefix per device |

### Admin
| Variable | Description |
|----------|-------------|
| `ADMIN_EMAIL` | `diegoalgg88@gmail.com` |
| `ADMIN_PASSWORD` | `Sav230911!` |
| `ADMIN_NAME` | `Diego` |

### Optional
| Variable | Default | Description |
|----------|---------|-------------|
| `REGISTRATION_MODE` | `invite` | `open` / `invite` / `closed` |
| `MAX_HISTORY_RETENTION_DAYS` | `90` | Hard ceiling for location history |
| `ENABLE_ADMIN_PORTAL` | `true` | Embed admin UI in API container |

---

## 🐳 Docker Deployment

### Production Stack
```bash
# Full stack with ntfy
docker compose -f docker-compose.yml -f docker-compose.ntfy.yml up -d

# Rebuild API after .env changes
docker compose up -d --force-recreate api

# View logs
docker compose logs -f api
docker compose logs -f ntfy
```

### Health Checks
```bash
# API readiness
curl https://dg-server.tailc8b93e.ts.net/readyz
# → {"ok":true}

# Server info (version, push provider, config)
curl https://dg-server.tailc8b93e.ts.net/api/v1/server-info

# ntfy health (internal)
docker exec hearth-api-1 curl -fsS http://ntfy:80/health
```

### ntfy Setup (One-time)
```bash
# 1. Create user & token
docker exec -i hearth-ntfy-1 ntfy user add diegoalgg88 <<< $'Sav230911\nSav230911'
docker exec hearth-ntfy-1 ntfy token add diegoalgg88
# → Returns token: tk_llrghwbn7ow6ljuxwzkmqumro6vu9

# 2. Grant topic access
docker exec hearth-ntfy-1 ntfy access diegoalgg88 'hearth-*' rw

# 3. Update .env with token & restart API
NTFY_TOKEN=tk_llrghwbn7ow6ljuxwzkmqumro6vu9
docker compose up -d --force-recreate api
```

---

## 🌐 Ingress Architecture (Dual Ingress)

| Service | Public URL | Method |
|---------|------------|--------|
| **Hearth API** | `https://dg-server.tailc8b93e.ts.net` | Tailscale Funnel → port 4000 |
| **ntfy** | `https://ntfy.dg-development.com` | Cloudflare Tunnel → port 8093 |

### Tailscale Funnel (API)
```bash
sudo tailscale funnel --bg 4000
# Exposes port 4000 at https://dg-server.tailc8b93e.ts.net/
```

### Cloudflare Tunnel (ntfy)
**On Windows (local):**
```bash
# 1. Install cloudflared
winget install Cloudflare.cloudflared

# 2. Create tunnel
cloudflared tunnel create hearth-tunnel

# 3. Configure ~/.cloudflared/config.yml:
# tunnel: <tunnel-id>
# credentials-file: ~/.cloudflared/<tunnel-id>.json
# protocol: http2
# ingress:
#   - hostname: ntfy.dg-development.com
#     service: http://localhost:8093
#   - service: http_status:404

# 4. Route DNS
cloudflared tunnel route dns hearth-tunnel ntfy.dg-development.com

# 5. Create Worker (ntfy-auth-preserver) to inject NTFY_TOKEN
#    Cloudflare Dashboard → Workers → nfy-auth-preserver
#    Binds: NTFY_TOKEN = tk_llrghwbn7ow6ljuxwzkmqumro6vu9

# 6. Deploy to server
scp ~/.cloudflared/<tunnel-id>.json dg_develop@dg-server:~/.cloudflared/
scp config-hearth.yml dg_develop@dg-server:~/.cloudflared/config.yml
ssh dg_develop@dg-server "nohup cloudflared tunnel run hearth-tunnel > ~/cloudflared.log 2>&1 &"
```

---

## 📱 Mobile App Build

### EAS Cloud Build (Recommended)
```bash
cd apps/mobile
eas login
# Development
eas build --platform android --profile development
# Production APK (sideload)
eas build --platform android --profile production:apk
# Production AAB (Play Store)
eas build --platform android --profile production
```

### Local Gradle Build (Windows fallback)
```bash
cd apps/mobile/android
.\gradlew.bat assembleRelease
# Output: app/build/outputs/apk/release/app-release.apk (~183 MB)
```
**Requirements:**
- `google-services.json` at `apps/mobile/google-services.json`
- `hearth-release-key.jks` at `apps/mobile/hearth-release-key.jks`
- `android/gradle.properties` with `HEARTH_UPLOAD_STORE_FILE=../../hearth-release-key.jks`

### Firebase / google-services.json
1. Firebase Console → Project Settings → Android app (`com.binary.rewind.hearth`)
2. Download `google-services.json` → place in `apps/mobile/`
3. Ensure `android/app/build.gradle` has `apply plugin: "com.google.gms.google-services"`

---

## 🧪 Testing

```bash
# All tests
pnpm test

# Server tests only
pnpm --filter @hearth/server test

# Mobile tests
pnpm --filter @hearth/mobile test

# Admin tests
pnpm --filter @hearth/admin test
```

**Test Database:** Uses `TEST_DATABASE_URL` or `DATABASE_URL` with `NODE_ENV=test`. Migrations run fresh per test suite via `startTestApp()` helper.

---

## 📦 Package Manager Rules

- **Use pnpm exclusively** — no npm/yarn
- **Workspace commands:** `pnpm -w <cmd>` or `pnpm --filter <pkg> <cmd>`
- **Lockfile:** `pnpm-lock.yaml` must be committed
- **No `--shamefully-hoist`** — strict dependencies

---

## 🔒 Security Rules

### MUST
- ✅ All secrets in `.env` (never committed)
- ✅ JWT tokens: HS256, 15min access / 60d refresh
- ✅ Passwords: scrypt (via `hashPassword`/`verifyPassword`)
- ✅ Rate limiting: per-IP + per-account on auth endpoints
- ✅ CORS: `CORS_ORIGINS` restricted to `PUBLIC_URL`
- ✅ Helmet headers, `TRUST_PROXY=true` for reverse proxy
- ✅ Device binding: sessions tied to device fingerprint

### NEVER
- ❌ Commit `.env`, `*.jks`, `google-services.json`, API keys
- ❌ Use `any` in TypeScript — prefer `unknown` + narrowing
- ❌ Mutate state — use immutable patterns (`...spread`)
- ❌ Skip rate limiting on credential endpoints
- ❌ Expose PostgreSQL/MinIO/ntfy ports publicly
- ❌ Use `console.log` in production code — use Pino logger
- ❌ Hardcode strings — use `packages/shared/src/constants.ts`

---

## 📝 Code Style (TypeScript)

### Conventions
- **Files:** `kebab-case.ts`, max 400 lines
- **Variables/Functions:** `camelCase`
- **Types/Interfaces:** `PascalCase`
- **Constants:** `UPPER_SNAKE_CASE`
- **Booleans:** `is`/`has`/`should`/`can` prefix
- **Interfaces** for extensible object shapes, `type` for unions/utils

### Patterns
```typescript
// ✅ Good: explicit types on public APIs
export interface User { id: string; email: string }
export function getUser(id: string): Promise<User | null>

// ✅ Good: immutable updates
const updated = { ...user, name: newName }

// ✅ Good: Zod validation at boundaries
const schema = z.object({ email: z.string().email() })
const input = schema.parse(request.body)

// ✅ Good: async/await + try/catch
try {
  const user = await fetchUser(id)
} catch (error: unknown) {
  logger.error('fetch failed', error)
  throw error
}
```

### Anti-patterns
| ❌ Avoid | ✅ Use Instead |
|----------|----------------|
| `any` | `unknown` + type guards |
| `as Type` assertions | Fix the type at source |
| `React.FC` | Plain function components |
| `useEffect` for derived state | `useMemo` |
| Prop drilling >3 levels | Context or state management |
| Inline event handlers | Named handler functions |
| Direct DOM manipulation | Refs or state-driven rendering |

---

## 🗃️ Database (Drizzle ORM)

### Schema Location
`server/src/db/schema/` — one file per table

### Migrations
```bash
# Generate migration
pnpm --filter @hearth/server db:generate

# Run migrations
pnpm --filter @hearth/server db:migrate

# Production (auto on container start)
MIGRATE_ON_START=true
```

### Key Tables
| Table | Purpose |
|-------|---------|
| `users` | Accounts, auth, profile |
| `circles` | Family groups |
| `circle_members` | Membership + roles |
| `invites` | Join codes |
| `location_points` | GPS fixes |
| `user_presence` | Online/offline + health |
| `notification_outbox` | Push queue |
| `audit_log` | Admin actions |

---

## 📋 Git & Commits

### Conventional Commits
```
feat: add SOS alert feature
fix: handle ntfy auth header stripping
docs: update INSTALLATION_DOCUMENTATION.md
refactor: extract push driver interface
chore: update pnpm to 9.x
```

### Rules
- **Never** `git add .` — stage explicit paths
- **Never** `git stash` in shared repos — use worktrees
- **Never** force push
- **Pre-commit:** lint + typecheck + tests must pass
- **User:** `Diego Gonzalez <diegoalgg88@gmail.com>`

---

## 🚨 Troubleshooting Quick Reference

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| API returns 502 | API container unhealthy | `docker compose logs api` → restart |
| ntfy push 403 | Missing auth header / token | Check Worker + `NTFY_TOKEN` env |
| Tailscale 404 | Funnel off / wrong port | `sudo tailscale funnel --bg 4000` |
| Cloudflare 403 | Auth header stripped | Worker injects `NTFY_TOKEN` |
| POST body lost in Tunnel | QUIC/HTTP/3 body buffering | Force `protocol: http2` in cloudflared |
| Mobile build fails | Missing `google-services.json` | Place in `apps/mobile/` |
| Migration fails | DB locked / schema drift | `docker compose restart db` |
| Rate limited | Too many requests | Check `RATE_LIMIT_MAX`, `credentialLimit` |

---

## 🔗 Key References

| Resource | URL |
|----------|-----|
| **Repo (fork)** | https://github.com/diegoalgg88/hearth |
| **Upstream** | https://github.com/Qureshi-DH/hearth |
| **Self-Hosting Guide** | https://github.com/Qureshi-DH/hearth/tree/main/docs/docs/install |
| **Push Notifications** | https://github.com/Qureshi-DH/hearth/tree/main/docs/docs/install/push-notifications.md |
| **Tailscale Funnel** | https://tailscale.com/kb/1242/tailscale-serve |
| **Cloudflare Tunnel** | https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/ |
| **ntfy Docs** | https://ntfy.sh/docs/ |
| **EAS Build** | https://docs.expo.dev/build/introduction/ |
| **Drizzle ORM** | https://orm.drizzle.team/ |

---

## 📄 License & Credits

- **License:** AGPL-3.0-only
- **Upstream:** Qureshi-DH/hearth
- **Fork Maintainer:** DiegoGzz (diegoalgg88)
- **Server:** dg-server (Ubuntu 24.04.5 LTS, x86_64)

---

*Generated: 2026-11-28 | For agents working on Hearth self-hosted deployment*