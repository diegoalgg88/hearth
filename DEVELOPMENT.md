# Development Guide — Hearth v1.3.5

> **Purpose:** Local development workflow for Hearth self-hosted family location sharing.
> **Date:** 2026-11-28
> **Project:** Hearth (fork: https://github.com/diegoalgg88/hearth)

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
├── docker-compose.yml   # Production stack
├── docker-compose.dev.yml  # Development stack
├── docker-compose.ntfy.yml  # ntfy overlay
├── pnpm-workspace.yaml
└── package.json
```

---

## 🛠️ Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| **Node.js** | 20.x | `.nvmrc` / `package.json#engines` |
| **pnpm** | 9.x | `corepack enable && corepack prepare pnpm@latest --activate` |
| **Docker** | 27+ | Docker Desktop / Engine + Compose v2 |
| **PostgreSQL** | 16 | Via Docker |
| **Expo CLI** | Latest | `pnpm add -g eas-cli` |
| **Android SDK** | 34 | For mobile builds |

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pnpm install
```

### 2. Configure Environment
```bash
cp .env.example .env
# Edit .env with required secrets:
# JWT_SECRET, POSTGRES_PASSWORD, S3_SECRET_ACCESS_KEY, ADMIN_EMAIL, ADMIN_PASSWORD
```

### 3. Start Development Stack
```bash
# All services (API, DB, MinIO, ntfy)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Or just database + services
docker compose up -d db minio ntfy
```

### 4. Run Database Migrations
```bash
# Auto-run on API container start (MIGRATE_ON_START=true)
# Or manual:
docker compose exec api pnpm db:migrate
```

### 5. Start Development Servers
```bash
# All packages (API, mobile, admin)
pnpm dev

# Or individually:
pnpm --filter @hearth/server dev      # API on :4000
pnpm --filter @hearth/mobile dev      # Expo on :8081
pnpm --filter @hearth/admin dev       # Vite on :5173
```

---

## 🔧 Development Workflow

### API Development (`server/`)

```bash
cd server

# Start with hot reload
pnpm dev

# Run tests
pnpm test

# Type check
pnpm typecheck

# Lint
pnpm lint

# Database commands
pnpm db:generate   # Generate migration from schema changes
pnpm db:migrate    # Run migrations
pnpm db:studio     # Open Drizzle Studio
pnpm db:seed       # Seed test data (if available)
```

**Key Files:**
- `src/app.ts` — Fastify app setup, plugin registration
- `src/modules/` — Route modules (auth, circles, locations, places, etc.)
- `src/services/` — Business logic (push, invites, settings, locations)
- `src/db/schema/` — Drizzle table definitions
- `src/plugins/auth.ts` — JWT authentication plugin

### Mobile Development (`apps/mobile/`)

```bash
cd apps/mobile

# Start Expo dev server
pnpm dev

# Or with specific options
pnpm dev --clear      # Clear cache
pnpm dev --tunnel     # ngrok tunnel for device testing

# Platform-specific
pnpm android          # Open Android Studio / run on device
pnpm ios              # Open Xcode / run on simulator (macOS only)

# Build commands
pnpm build:android    # Local Gradle build
pnpm build:ios        # Local Xcode build (macOS only)

# EAS Cloud builds
eas build --platform android --profile development
eas build --platform android --profile production:apk
```

**Key Files:**
- `app.config.ts` — Dynamic Expo config (permissions, plugins, env)
- `app.json` — Static Expo config
- `eas.json` — EAS build profiles
- `src/app/` — Expo Router screens
- `src/services/notifications.ts` — Push notification setup

### Admin Portal Development (`apps/admin/`)

```bash
cd apps/admin

# Start Vite dev server
pnpm dev

# Build for production
pnpm build

# Preview production build
pnpm preview
```

**Key Files:**
- `src/main.tsx` — React entry point
- `src/App.tsx` — Main app with routing
- `src/pages/` — Page components (Dashboard, Circles, Settings, etc.)
- `src/components/` — Shared UI components
- `vite.config.ts` — Vite configuration

---

## 🧪 Testing

### All Tests
```bash
# Full test suite
pnpm test

# Per package
pnpm --filter @hearth/server test
pnpm --filter @hearth/mobile test
pnpm --filter @hearth/admin test
```

### Server Tests (Fastify + Vitest)
```bash
cd server

# All tests
pnpm test

# Specific test file
pnpm test -- tests/api.test.ts

# Watch mode
pnpm test --watch

# Coverage
pnpm test --coverage
```

**Test Helpers (`server/src/test/helpers.ts`):**
- `startTestApp()` — Boots real Fastify app with test DB
- `registerUser()` — Creates user with device
- `createCircle()` — Creates circle, returns invite code
- `joinCircle()` — Accepts invite
- `uploadFixes()` — Submits location points

### Mobile Tests (React Native Testing Library)
```bash
cd apps/mobile
pnpm test

# Specific
pnpm test -- notifications.test.ts
```

### Admin Tests (Vitest + React Testing Library)
```bash
cd apps/admin
pnpm test
```

---

## 🗄️ Database Operations

### Migrations (Drizzle ORM)
```bash
# Generate migration from schema changes
pnpm --filter @hearth/server db:generate

# Run migrations
pnpm --filter @hearth/server db:migrate

# Open Drizzle Studio (GUI)
pnpm --filter @hearth/server db:studio

# Reset database (DANGEROUS - dev only)
docker compose exec db psql -U hearth -d hearth -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
docker compose exec api pnpm db:migrate
```

### Schema Location
`server/src/db/schema/` — One file per table:
- `users.ts` — Accounts, auth, profile
- `circles.ts` — Family groups
- `circle_members.ts` — Membership + roles
- `invites.ts` — Join codes
- `location_points.ts` — GPS fixes
- `user_presence.ts` — Online/offline + health
- `notification_outbox.ts` — Push queue
- `audit_log.ts` — Admin actions

### Backup/Restore (Development)
```bash
# Backup
docker exec hearth-db-1 pg_dump -U hearth hearth | gzip > backup-$(date +%F).sql.gz

# Restore
gunzip -c backup-2026-11-27.sql.gz | docker exec -i hearth-db-1 psql -U hearth -d hearth
```

---

## 🐳 Docker Development Stack

### `docker-compose.dev.yml` — Development Overrides

```yaml
services:
  api:
    build:
      context: .
      dockerfile: server/Dockerfile.dev  # Hot reload
    volumes:
      - ./server:/app/server:cached
      - ./packages/shared:/app/packages/shared:cached
    environment:
      NODE_ENV: development
      LOG_LEVEL: debug
```

### Common Commands
```bash
# Start all
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Logs
docker compose logs -f api
docker compose logs -f db

# Rebuild API after dependency changes
docker compose up -d --build api

# Shell into container
docker compose exec api sh
docker compose exec db psql -U hearth -d hearth

# Restart single service
docker compose restart api
```

---

## 🔐 Environment Variables (Development)

### `.env` — Required
```env
# Required
JWT_SECRET=dev-secret-dev-secret-dev-secret-dev-secret
PUBLIC_URL=http://localhost:4000
POSTGRES_PASSWORD=hearth
S3_SECRET_ACCESS_KEY=minio-secret-key

# Admin
ADMIN_EMAIL=admin@local
ADMIN_PASSWORD=admin123
ADMIN_NAME=Admin

# Development
REGISTRATION_MODE=open
LOG_LEVEL=debug
ENABLE_SWAGGER=true
ENABLE_ADMIN_PORTAL=true

# Push (optional for dev)
PUSH_PROVIDER=none
# PUSH_PROVIDER=ntfy
# NTFY_BASE_URL=http://localhost:8093
# NTFY_INTERNAL_URL=http://ntfy:80
```

### Mobile App (`apps/mobile/.env` or env vars)
```bash
# Server URL for dev build
HEARTH_APP_LINK_HOST=localhost:4000
HEARTH_ALLOW_HTTP=1

# For EAS builds
HEARTH_APP_LINK_HOST=your-domain.com eas build --profile development
```

---

## 🐛 Debugging

### API Debugging
```bash
# Logs
docker compose logs -f api | jq .

# VS Code Debug (launch.json)
{
  "type": "node",
  "request": "attach",
  "name": "Attach to API",
  "port": 9229,
  "restart": true,
  "localRoot": "${workspaceFolder}/server",
  "remoteRoot": "/app/server"
}

# API runs with --inspect=0.0.0.0:9229 in dev Dockerfile
```

### Database Debugging
```bash
# Direct SQL
docker exec -it hearth-db-1 psql -U hearth -d hearth

# Common queries
\dt                    -- List tables
SELECT * FROM users;   -- All users
SELECT * FROM circles; -- All circles
```

### Mobile Debugging
```bash
# Expo DevTools
pnpm dev  # Press 'd' for DevTools

# React Native Debugger
# 1. Start: pnpm dev
# 2. Press 'j' to open debugger
# 3. Connect to Metro

# Device logs
adb logcat | grep -i hearth
```

### Network Debugging
```bash
# Test API from host
curl http://localhost:4000/readyz
curl http://localhost:4000/api/v1/server-info

# Test from mobile device (same network)
# Use machine IP: http://192.168.x.x:4000
# Or ngrok tunnel: pnpm dev --tunnel
```

---

## 🔄 Hot Reload & File Watching

### API (tsx watch)
```dockerfile
# server/Dockerfile.dev
CMD ["pnpm", "dev"]  # Runs: tsx watch src/app.ts
```

### Mobile (Metro)
```bash
# Auto-reload on file change
# Press 'r' to reload
# Press 'm' for menu
```

### Admin (Vite HMR)
```bash
# Vite HMR enabled by default
# Sub-second updates
```

---

## 📦 Dependency Management

### Adding Dependencies
```bash
# Workspace root
pnpm add <pkg>              # Production
pnpm add -D <pkg>           # Dev dependency

# Specific package
pnpm --filter @hearth/server add <pkg>
pnpm --filter @hearth/mobile add <pkg>
pnpm --filter @hearth/admin add <pkg>

# Shared package
pnpm --filter @hearth/shared add <pkg>
```

### Updating Dependencies
```bash
# Check outdated
pnpm outdated

# Update all (interactive)
pnpm update -i

# Update specific
pnpm add <pkg>@latest
```

### Lockfile
- `pnpm-lock.yaml` must be committed
- Run `pnpm install` after lockfile changes
- Never use `--shamefully-hoist`

---

## 🔨 Build Verification

### Pre-commit Checks
```bash
# TypeScript
pnpm --filter @hearth/server typecheck
pnpm --filter @hearth/mobile typecheck
pnpm --filter @hearth/admin typecheck

# Lint
pnpm --filter @hearth/server lint
pnpm --filter @hearth/mobile lint
pnpm --filter @hearth/admin lint

# Tests
pnpm test
```

### Production Build Test
```bash
# API
docker build -f server/Dockerfile -t hearth-api:test .

# Mobile (local)
cd apps/mobile/android && .\gradlew.bat assembleRelease

# Admin
cd apps/admin && pnpm build
```

---

## 🔗 Related Documentation

| Doc | Path |
|-----|------|
| Installation Guide | `INSTALLATION_DOCUMENTATION.md` |
| Deployment Guide | `DEPLOYMENT.md` |
| EAS Configuration | `EAS_CONFIGURATION.md` |
| Cloudflare Tunnel | `CLOUDFLARE_CONFIGURATION.md` |
| AGENTS Rules | `AGENTS.md` |

---

*Generated: 2026-11-28 | For Hearth development team*