# Análisis Técnico Profundo del Codebase Hearth

**Proyecto:** Hearth — Family Location Sharing Self-Hosted  
**Versión:** 1.3.5  
**Fecha:** 2026-11-26  
**Root Path:** `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth`  
**Licencia:** AGPL-3.0-only

---

## 1. File Map Completo

### 1.1 Estructura de Directorios Raíz (tree ASCII)

```
hearth/
├── .do/                          # DigitalOcean app spec
├── .github/                      # GitHub workflows
├── .qwen/                        # Qwen Code config
├── apps/
│   ├── admin/                    # Admin portal (React + Vite)
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── api.ts            # Admin API client
│   │   │   ├── router.tsx        # SPA router
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── package.json
│   │   └── vite.config.ts
│   └── mobile/                   # React Native / Expo app
│       ├── app/
│       │   ├── components/       # 44 UI components (memoized)
│       │   ├── config/
│       │   ├── devtools/
│       │   ├── hooks/            # 12 custom hooks
│       │   ├── i18n/
│       │   ├── navigators/
│       │   ├── screens/          # 50+ screen components
│       │   ├── services/
│       │   │   ├── api/
│       │   │   ├── location/     # Tracker, motion, control, native
│       │   │   ├── health.ts
│       │   │   ├── incidentAlarm.ts
│       │   │   ├── notifications.ts
│       │   │   ├── permissions.ts
│       │   │   ├── phoneClock.ts
│       │   │   ├── queryClient.ts
│       │   │   ├── realtime.ts   # WebSocket client
│       │   │   ├── realtimeConnection.tsx
│       │   │   ├── session.ts
│       │   │   └── socketAlerts.ts
│       │   ├── stores/           # 12 Zustand stores (auth, tracking, etc.)
│       │   ├── theme/
│       │   ├── utils/            # 36 utilities (map, trail, presence, etc.)
│       │   ├── AppProviders.tsx
│       │   └── app.tsx
│       ├── modules/
│       │   └── hearth-motion/    # Native motion module (iOS Swift + Android Kotlin)
│       ├── app.config.ts         # Expo config with dynamic plugins
│       ├── package.json
│       └── tsconfig.json
├── deploy/
│   ├── compose/
│   │   └── docker-compose.yml
│   └── install.sh                # One-command installer
├── docs/                         # Documentation (MDX)
├── packages/
│   └── shared/                   # Shared types & utilities
│       ├── src/
│       │   ├── constants.ts      # Enums, defaults, DEFAULTS
│       │   ├── geo.ts            # Haversine, geofence, coarsen
│       │   ├── types.ts          # All shared interfaces
│       │   ├── impact.ts         # Crash detection thresholds
│       │   ├── speed.ts          # Speed run detection
│       │   ├── battery.ts
│       │   └── index.ts
├── patches/                      # pnpm patches
├── scripts/                      # Build/deploy scripts
├── server/                       # Fastify API server
│   ├── src/
│   │   ├── db/
│   │   │   ├── migrations/       # 18 SQL migrations
│   │   │   ├── schema.ts         # Drizzle schema (20 tables)
│   │   │   ├── client.ts
│   │   │   ├── migrate.ts
│   │   │   └── seed.ts
│   │   ├── lib/
│   │   │   ├── base-path.ts      # Public URL path prefix
│   │   │   ├── bus.ts            # Realtime bus (memory/Redis)
│   │   │   ├── cookies.ts        # HttpOnly SameSite=Strict cookie utils
│   │   │   ├── email.ts          # Zod email schema
│   │   │   ├── errors.ts         # AppError classes
│   │   │   ├── ids.ts            # Invite codes, tokens, avatar colors
│   │   │   ├── net.ts            # Public-only fetch agent (SSRF protection)
│   │   │   ├── password.ts       # scrypt (N=32768, r=8, p=1) password hashing
│   │   │   ├── serialize.ts      # DB row → shared type serializers
│   │   │   └── logger.ts
│   │   ├── modules/              # Route modules (13)
│   │   │   ├── admin.routes.ts
│   │   │   ├── auth.routes.ts
│   │   │   ├── circles.routes.ts
│   │   │   ├── events.routes.ts
│   │   │   ├── locations.routes.ts
│   │   │   ├── media.routes.ts
│   │   │   ├── places.routes.ts
│   │   │   ├── portal.routes.ts
│   │   │   ├── push.routes.ts
│   │   │   ├── safety.routes.ts
│   │   │   ├── system.routes.ts
│   │   │   ├── trips.routes.ts
│   │   │   └── ws.routes.ts
│   │   ├── plugins/              # Fastify plugins
│   │   │   ├── auth.ts           # JWT auth + device binding
│   │   │   ├── password-guesses.ts
│   │   │   ├── portal.ts         # Admin portal auth
│   │   │   └── security.ts
│   │   ├── services/             # Business logic (24 services)
│   │   │   ├── admin-overview.ts
│   │   │   ├── admin.ts
│   │   │   ├── auth.ts
│   │   │   ├── checks.ts         # Admin health checks
│   │   │   ├── control.ts        # Control channel (watch/wake)
│   │   │   ├── export.ts
│   │   │   ├── feed.ts           # Activity feed events
│   │   │   ├── geofence.ts       # Place arrival/leave logic
│   │   │   ├── invites.ts
│   │   │   ├── notification-groups.ts
│   │   │   ├── notification-settings.ts
│   │   │   ├── outbox-visibility.ts
│   │   │   ├── place-news.ts     # Place wording for pushes
│   │   │   ├── presence.ts       # Member presence projection
│   │   │   ├── push.ts           # Push drivers + outbox drain
│   │   │   ├── reporting.ts
│   │   │   ├── settings.ts
│   │   │   ├── sos.ts
│   │   │   ├── storage.ts        # MinIO/S3 avatars
│   │   │   ├── trips.ts
│   │   │   ├── uploadKey.ts
│   │   │   ├── wake.ts
│   │   │   └── watch.ts          # Live watch window mgmt
│   │   ├── app.ts                # Fastify app setup
│   │   ├── env.ts                # Config validation (Zod)
│   │   ├── index.ts              # Entry point
│   │   ├── logger.ts
│   │   └── runtime.ts            # Singleton runtime (bus, push)
│   ├── Dockerfile                # Multi-stage build
│   └── package.json
├── store-assets/                 # App store screenshots
├── web/                          # Static landing page
│   ├── index.html                # Full marketing page
│   ├── assets/
│   └── screens/
├── docker-compose.yml            # Production stack
├── docker-compose.dev.yml
├── docker-compose.ntfy.yml
├── docker-compose.redis.yml
├── package.json                  # Root workspace
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── README.md
└── .env.example
```

### 1.2 Módulos Principales — Tabla de Responsabilidades

| Módulo | Path | Responsabilidad | Líneas Aprox |
|--------|------|----------------|-------------|
| **Server API** | `server/src/` | REST API, WebSocket, jobs, auth | ~15,000 |
| **Mobile App** | `apps/mobile/app/` | React Native UI, tracker, realtime | ~25,000 |
| **Admin Portal** | `apps/admin/src/` | Admin dashboard, user/circle mgmt | ~5,000 |
| **Shared Types** | `packages/shared/src/` | Types, geo, constants, schemas | ~3,000 |
| **Web Landing** | `web/` | Static marketing site | ~2,000 |
| **Database** | `server/src/db/` | Drizzle schema, 18 migrations | ~2,500 |

---

## 2. Arquitectura Core

### 2.1 Visión General (Diagrama ASCII)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           HEARTH ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐                │
│  │  Mobile App  │     │  Admin Portal│     │  Web Landing │                │
│  │  (iOS/Android)│     │   (React)    │     │  (Static)    │                │
│  └──────┬───────┘     └──────┬───────┘     └──────┬───────┘                │
│         │                    │                    │                         │
│         │ HTTPS/WSS          │ HTTPS              │ HTTPS                   │
│         ▼                    ▼                    ▼                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                        REVERSE PROXY (Caddy/Traefik)                  │   │
│  │                         TLS Termination                               │   │
│  └────────────────────────────────┬──────────────────────────────────────┘   │
│                                   │                                         │
│                                   ▼                                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                        FASTIFY API SERVER                             │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────────┐   │   │
│  │  │ Auth    │ │ Circles │ │Locations│ │ Places  │ │  Realtime    │   │   │
│  │  │ Routes  │ │ Routes  │ │ Routes  │ │ Routes  │ │  (WS)        │   │   │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └──────┬───────┘   │   │
│  └───────┼───────────┼───────────┼───────────┼────────────┼────────────┘   │
│          │           │           │           │            │                │
│          ▼           ▼           ▼           ▼            ▼                │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                      SERVICES LAYER (24 services)                    │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────────┐  │   │
│  │  │ Ingest     │ │ Geofence   │ │ Presence   │ │ Push + Outbox    │  │   │
│  │  │ Points     │ │ Evaluation │ │ Projection │ │ Drain            │  │   │
│  │  └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └────────┬─────────┘  │   │
│  │        │              │              │               │              │   │
│  │  ┌─────┴──────┐ ┌─────┴──────┐ ┌─────┴──────┐ ┌─────┴──────┐      │   │
│  │  │ Control    │ │ Watch      │ │ Feed/Events│ │ SOS/Trips  │      │   │
│  │  │ Channel    │ │ Manager    │ │            │ │            │      │   │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘      │   │
│  └──────────────────────────────┬─────────────────────────────────────┘   │
│                                 │                                         │
│         ┌───────────────────────┼───────────────────────┐                │
│         ▼                       ▼                       ▼                │
│  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐        │
│  │  PostgreSQL │         │    Redis    │         │   MinIO/S3  │        │
│  │  (Primary)  │         │  (Realtime  │         │  (Avatars)  │        │
│  │  Drizzle ORM│         │   Bus/PubSub)│        │             │        │
│  └─────────────┘         └─────────────┘         └─────────────┘        │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    MOBILE TRACKER (Background)                       │   │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────┐   │   │
│  │  │ Motion     │ │ Location   │ │ Native     │ │ Control        │   │   │
│  │  │ Classifier │ │ Session    │ │ Queue      │ │ Channel Handler│   │   │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────────┘   │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Componentes Principales

| Componente | Archivo Principal | Responsabilidad |
|------------|-------------------|-----------------|
| **Fastify App** | `server/src/app.ts` | Server setup, plugins, routes, error handling |
| **Auth Plugin** | `server/src/plugins/auth.ts` | JWT verification, device binding, token rotation |
| **Ingest Points** | `server/src/services/locations.ts:ingestPoints()` | Location batch validation, dedupe, persistence |
| **Geofence Engine** | `server/src/services/geofence.ts:evaluateGeofenceBatch()` | Place arrival/leave detection with carrier arbitration |
| **Presence Projection** | `server/src/services/presence.ts` | Per-circle precise/approximate/paused views |
| **Realtime Bus** | `server/src/lib/bus.ts` | Memory/Redis pubsub with AES-256-GCM envelope sealing |
| **Push Outbox** | `server/src/services/push.ts:drainOutbox()` | Multi-provider (Expo/ntfy/WebPush) with retry/backoff |
| **Control Channel** | `server/src/services/control.ts` | WebSocket control socket + silent push fallback |
| **Watch Manager** | `server/src/services/watch.ts` | Live window hold/extend/release logic |
| **Mobile Tracker** | `apps/mobile/app/services/location/tracker.ts` | Background location, motion, live, drive detection |
| **Realtime Client** | `apps/mobile/app/services/realtime.ts` | Foreground WebSocket with ping/pong, reconnection |
| **Auth Store** | `apps/mobile/app/stores/auth.ts` | Session, server URL, device ID, invite handling |
| **Tracking Store** | `apps/mobile/app/stores/tracking.ts` | Queue (chunked MMKV), policy, mode, drive state |

---

## 3. Flujo de Datos — Casos Principales

### 3.1 Flujo 1: Location Upload → Presence → Realtime → Push

**Secuencia:**

```
1. Phone (background)
   ├─ Motion classifier says "still" → repeat last fix (no GPS)
   ├─ Motion classifier says "moving" → Wi-Fi fix (balanced accuracy)
   └─ Live page open → GPS fix every 1s (high accuracy)
        │
2. POST /locations/batch (LocationBatchRequest)
   ├─ Auth: Bearer accessToken (JWT, 15m) + deviceId
   ├─ Body: points[{recordedAt, lat, lon, accuracyMeters, speedMps, ...}]
   └─ Headers: x-upload-key (Android native tracker only)
        │
3. Server: ingestPoints() [locations.ts:180]
   ├─ normalize() → clamp to float32-safe ranges
   ├─ Dedupe by timestamp (per device)
   ├─ Insert location_points (ON CONFLICT DO UPDATE activity='still')
   ├─ markHeard() → user_presence.last_heard_at, wake_count=0
   ├─ Upsert user_presence (only if newer OR other device not leading)
   ├─ resumeExpiredPauses() → sharing_resumed events
   ├─ evaluateGeofenceBatch() [geofence.ts:200]
   │   ├─ Load places + memberships for visible circles (precise only)
   │   ├─ Carrier arbitration: device with max displacement wins
│   │   ├─ judge() per fix: half-error-circle clearance rule
│   │   ├─ Transient visit filter (2min), settle (1min), still leave hold (45min)
│   │   ├─ Re-entry quiet period (10min leave → 15min quiet)
│   │   └─ Write place_memberships + place_events atomically
│   ├─ maybeRaiseDrivingAlerts() [locations.ts:400]
│   │   ├─ Speed alert: streak > threshold held for N seconds
│   │   ├─ Possible incident: stop from road speed + stillness + deceleration
│   │   └─ Cooldown per circle (member + circle_member latches)
│   ├─ maybeRaiseBatteryAlert() [locations.ts:580]
│   ├─ broadcastPresence() → RealtimeBus.publish(circle:<id>, location)
│   │   └─ Payload: raw presence + trail fixes (for Live page)
│   └─ Return: {accepted, rejected, placeEvents, watchedUntil, policy}
        │
4. Realtime (WS)
   ├─ Server: ws.routes.ts → on "subscribe" → circle:<id>
   ├─ Client: realtime.ts → RealtimeClient.connect()
   ├─ onmessage "location" → queryClient.setQueryData(presence)
   ├─ onmessage "event" → queryClient.setQueryData(events)
   └─ onmessage "control" (watch/wake) → tracker.answerWake()
        │
5. Push Notifications (async, outbox)
   ├─ recordEvent() → notification_outbox (status=pending)
   ├─ pg_notify('hearth_outbox') → drainOutbox() wakes
   ├─ claimDue() → SKIP LOCKED + advisory lock per user+group
   ├─ Fold departures into arrivals, quiet hours, former members
   ├─ Compose cards (Expo replaces by collapseId/tag)
   ├─ Driver.send() → Expo/ntfy/WebPush
   ├─ Receipts (Expo) → clear dead tokens (DeviceNotRegistered)
   └─ Update status: sent/failed/skipped + next_attempt_at
```

**Diagrama de Flujo:**

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌────────────┐
│ Phone   │────▶│ POST /batch  │────▶│ ingestPoints│────▶│ Geofence   │
│ Tracker │     │ (batch ≤200) │     │ (validate,  │     │ Engine     │
└─────────┘     └──────────────┘     │  dedupe)    │     └─────┬──────┘
                                     └──────┬──────┘           │
                                            │                 │
                    ┌───────────────────────┼─────────────────┘
                    ▼                       ▼                 ▼
             ┌────────────┐         ┌─────────────┐   ┌─────────────┐
             │ Presence   │         │ Feed/Events │   │ Realtime Bus│
             │ Upsert     │         │ (speed,     │   │ (circle:<id)│
             └─────┬──────┘         │  incident,  │   └──────┬──────┘
                   │                │  battery)   │          │
                   │                └──────┬──────┘          │
                   │                       │                 │
                   ▼                       ▼                 ▼
            ┌────────────┐         ┌─────────────┐   ┌─────────────┐
            │ Outbox     │         │ WS Clients  │   │ Control Ch  │
            │ (push)     │         │ (presence,  │   │ (watch/wake)│
            └────────────┘         │  events)    │   └─────────────┘
                                   └─────────────┘
```

### 3.2 Flujo 2: Live Watch Window (Second-by-Second Updates)

```
1. User opens MemberDetail/Live screen
   ├─ Client: realtime.watchClosely() → 5s ping / 4s pong deadline
   └─ POST /circles/:id/members/:userId/watch {seconds}
        │
2. Server: holdWatch() [watch.ts:30]
   ├─ INSERT live_watches (user_id, viewer_id, circle_id, until)
   ├─ settleWindow() → DELETE expired, keep latest until
   ├─ Upsert user_presence.watched_until
   └─ pushForWatch() → sendControl() OR silent push
        │
3. sendControl() [control.ts:90]
   ├─ Check user_presence.control_seen_at < 5min (fresh)
   ├─ Check no outstanding ask unanswered > 20s
   ├─ Advisory lock → set control_asked_at = now
   ├─ Generate ask UUID, listen for control_ack on user:<id>
   ├─ Bus.publish(user:<id>, {type:"control", command:"watch", seconds, ask})
   └─ Wait ack (3s default) → true=socket, false=push
        │
4. Phone receives control message
   ├─ RealtimeClient.onmessage → handle "control" → command:"watch"
   ├─ tracker.enterWatched(seconds) [tracker.ts:1100]
   │   ├─ Start location session (iOS: BACKGROUND_LOCATION_TASK)
   │   ├─ Android native: service answers natively if has upload key
   │   └─ Arm watch timer (until + 1s)
   └─ ack → {type:"control_ack", ask:<uuid>} via WS
        │
5. Live fixes flow: tracker → ingestPoints → broadcastPresence
   ├─ location message includes fixes[] (TrailFix[])
   ├─ Client: addLiveFixes() → mergeTrail() into liveTrail query
   └─ Map draws every fix (not just latest per upload)
        │
6. Window ends (viewer leaves / timer / server releases)
   ├─ endWatches() → settleWindow() → watchedUntil = null
   ├─ sendControl(watch, seconds:0) → tracker.endWatch()
   └─ Stop location session, resume drive session if crash alerts on
```

### 3.3 Flujo 3: Geofence Evaluation (Places Arrival/Leave)

```
Input: Batch of fixes (newest upload) + existing place_memberships

For each place in user's circles (precise sharing only):
  1. Load membership row (is_inside, since, last_evaluated_at, settles_at)
  2. For each fix newer than last_evaluated_at:
       judge(place, fix, wasInside)
         ├─ metres = haversine(fix, place.center)
         ├─ margin = accuracy/2 (or 2*accuracy if coarse > 500m)
         ├─ clear = metres - margin > radius + exitBuffer (100m)
         └─ isInside = wasInside ? !clear : metres + margin <= radius
  3. Collect crossings → filter transient visits (< 2min)
  4. Carrier arbitration (multi-device):
       ├─ Each device: corner-to-corner displacement over lookback (1hr)
       ├─ Device with max displacement > threshold (minRadius+buffer) wins
       ├─ Tie → null (no device moves fences)
       └─ Non-carrier fixes: stored in history, move map, NOT fences
  5. Departure hold:
       ├─ Still phone (activity=still, speed<5m/s) → 45min hold
       ├─ Moving/coarse → 1min settle wait for 2nd fix outside
       └─ Release when confirmed OR next fix inside
  6. Re-entry quiet: leave → arrive < 10min → quiet 15min
  7. Write place_memberships (last_evaluated_at forward only)
  8. Write place_events (arrive/leave)
  9. Build journey for arrival (distance, duration, from place)
  10. Word place news per reader (time zone, late after 30min)
  11. Enqueue push (deferred by hold/quiet) → outbox
```

---

## 4. Dominio Específico — Location Tracker (Mobile) — Detalle Completo

### 4.1 Arquitectura del Tracker

El tracker (`apps/mobile/app/services/location/tracker.ts`, ~2,800 líneas) es el componente más crítico. Gestiona:

- **Estados de tracking:** `enabled` (master switch), `mode` ("on"|"off"), `permission`, `servicesEnabled`
- **Política dinámica:** `minUpdateIntervalSeconds`, `distanceFilterMeters` (viene del server por círculo)
- **Ventana Live:** `watchedUntil` — teléfono envía fix/seg mientras alguien mira
- **Detección de conducción (drive):** crash alerts → GPS continuo + sensores (acelerómetro, giroscopio, barómetro)
- **Clasificador de movimiento:** Core Motion (iOS) / Activity Recognition (Android) → verdicts: `still`, `walking`, `running`, `cycling`, `automotive`
- **Cola de uploads:** Chunked en MMKV (100 fixes/chunk, máx 2000), persiste entre reinicios
- **Canal de control:** WebSocket (foreground) + silent push (background) para `watch`/`wake`

### 4.2 Implementación Crítica (Code Excerpts)

**Heartbeat Foreground (tracker.ts:720-780):**

```typescript
// Cada intervalo (configurable por círculo, default 5min)
async function heartbeatTick(): Promise<void> {
  if (AppState.currentState !== "active") return
  if (!store.enabled || store.mode === "off" || watchedNow()) return
  if (store.permission === "denied") return
  if (!store.servicesEnabled) return
  if (acquisitionInFlight()) return  // Evita solicitudes concurrentes

  // Procesa cola nativa (Android) primero
  if (androidNative()) await processNativeQueue()

  const last = store.lastFix
  const age = last ? Date.now() - Date.parse(last.recordedAt) : Infinity
  if (age < intervalMs()) return  // Respeta distance filter

  // Teléfono quieto → repite último fix sin encender GPS
  if (await stillSinceLastFix()) {
    await repeatLastFix()  // activity="still", source="nudge"
    return
  }

  await considerDrive()  // Inicia drive si motion dice automotive

  acquisitionStarted(FIX_TIMEOUT_MS)
  try {
    const { location } = await acquireFix(Location.Accuracy.Balanced, FIX_TIMEOUT_MS, false)
    const fix = toFix(location, "nudge", await batterySnapshot())
    store.enqueue([fix])
    noteRealFix(fix)
    await flush()
  } finally { acquisitionEnded() }
}
```

**Stillness Re-use (tracker.ts:1000-1040):**

```typescript
// Hasta 1 hora (STILL_REUSE_MS) reusa último fix si motion dice "still"
async function stillSinceLastFix(): Promise<boolean> {
  const { lastFix, lastRealFixAt, driveSince, permission } = store.getState()
  if (!lastFix || !lastRealFixAt || driveSince || permission !== "always") return false
  const realAt = Date.parse(lastRealFixAt)
  const age = Date.now() - realAt
  if (!(age >= 0 && age < STILL_REUSE_MS)) return false  // 1 hora máx

  if ((await motionPermission()) !== "granted") return false
  if (Platform.OS === "ios") {
    const records = await queryMotion(realAt - MOTION_HISTORY_MS, Date.now())  // 6h history
    if (!records) return false
    noteLatestRecord(records)
    return stillThroughout(records, realAt)  // Core Motion: no non-still since fix
  }
  const { lastVerdict, lastVerdictAt } = store.getState()
  return lastVerdict === "still" && lastVerdictAt != null && lastVerdictAt <= realAt
}
```

**Drive Detection & Crash Alerts (tracker.ts:850-950):**

```typescript
// Android: classifier transition "drive" → service GPS + sensors
// iOS: ping finds moving vehicle in last 20min → beginDrive("motion")
async function beginDrive(why: string): Promise<void> {
  if (!sharingOn() || !crashDetectionWanted()) return
  store.setDriveSince(new Date().toISOString())
  driveStoodSince = null
  if (Platform.OS === "ios") {
    await Location.startLocationUpdatesAsync(BACKGROUND_LOCATION_TASK, driveOptions())
    await startMotionWatch()  // Core Motion live updates
  }
  startDriveSensors((event) => {  // Native module: accelerometer + gyro + barometer
    if (event.kind === "possibleImpact") raiseIncident(event)
  })
}

// Incident check: stop from road speed + stillness + deceleration
// Thresholds: INCIDENT_MIN_SPEED_MPS (35 km/h), INCIDENT_STILLNESS_SECONDS (5min),
// INCIDENT_SUDDEN_DECELERATION_MPS2 (4.5), gap ≤ 40s (120s if coarse)
```

**Upload Queue & Flush (tracker.ts:350-480):**

```typescript
// Chunked MMKV persistence (QUEUE_KEY.chunkId)
const MAX_QUEUE = 2000
const QUEUE_CHUNK_SIZE = 100

function pushFixes(fixes, lastFix) {
  // Append to tail chunk, create new if full
  // Trim head chunks if > MAX_QUEUE
  commitQueue(dirty, removed, lastFix)  // write chunks + index atomically
}

async function flush(): Promise<void> {
  // Single-flight with flushAgain flag
  while (queue.length > 0) {
    const batch = queue.slice(0, MAX_BATCH)  // 200
    const live = watchedNow()
    const result = await endpoints.locations.upload(batch, live ? {timeout:4s} : undefined)
    store.dequeue(batch)
    store.recordUpload(result.accepted)
    adoptWatch(result.watchedUntil, result.serverTime, sentAt)
    adoptPolicy(result.policy)  // minUpdateInterval, distanceFilter
    if (watchedNow()) tallyLive({sent: batch.length, accepted: result.accepted})
  }
  // Retry ladder: network/5xx/429 → backoff [30s, 60s, 120s...]
  // Live: [2s, 5s, 10s...], timeout 4s → 2 timeouts = network issue
}
```

### 4.3 Hearth-Motion Native Module (iOS + Android)

El módulo `hearth-motion` (`apps/mobile/modules/hearth-motion/`) es un **Expo native module** que proporciona:

| Función | iOS (Swift) | Android (Kotlin) |
|---------|-------------|------------------|
| **Motion Activity** | `CMMotionActivityManager` (live updates + 30s repeat for "still") | Activity Recognition API (transitions + scheduled samples) |
| **History Query** | `queryActivityStarting` (7-day Core Motion history) | Not available (Android relies on live classifier) |
| **Sensors (Crash)** | `CMMotionManager` (accel 50Hz, gyro 10Hz, baro 5Hz) batched @250ms | Same via native service, survives screen-off |
| **Background Refresh** | `UIApplication.backgroundRefreshStatus` | Not needed (foreground service) |
| **Low Power Mode** | `ProcessInfo.isLowPowerModeEnabled` | `PowerManager.isPowerSaveMode` |
| **Battery Optimization** | N/A | `requestIgnoreBatteryOptimizationsAsync`, `openVendorPowerManagerAsync` |
| **Tracker Transport** | N/A (uses expo-location + silent push) | Full native service: `watchAsync`, `setUploaderAsync`, `drainFixesAsync`, `drainEventsAsync` |

**iOS Key Implementation (HearthMotionModule.swift):**

```swift
// Activity updates: live while app runs, repeats "still" every 30s
manager.startActivityUpdates(to: .main) { activity in
  sendEvent("onMotionChange", ["activity": name(for: activity), "confidence": confidence(for: activity.confidence), "source": "sample"])
}
timer.schedule(deadline: .now() + 30, repeating: 30)  // only "still" repeated

// History query for stillness check (6h window)
manager.queryActivityStarting(from: from, to: to, to: .main) { activities, error in
  promise.resolve(activities.map { ["activity": name($0), "stationary": $0.stationary, "confidence": confidence($0.confidence), "t": $0.startDate.timeIntervalSince1970 * 1000] })
}

// Sensors: batched at 250ms, max 2000 pending, boot-epoch timestamped
motion.accelerometerUpdateInterval = 0.02  // 50Hz
motion.startAccelerometerUpdates(to: sensorQueue) { data in collect(at: data.timestamp, accelG: magnitude(data.acceleration)) }
batchTimer.schedule(deadline: .now() + 0.25, repeating: 0.25) { flush() }
```

**Android Key Capabilities (via type definitions):**

```typescript
// Native tracker transport (Android only):
watchAsync(seconds): Promise<boolean>        // Live window answered natively
setUploaderAsync(url, key): Promise<void>    // Upload endpoint + session key
drainFixesAsync(): Promise<NativeFix[]>      // Buffered fixes from service
drainEventsAsync(): Promise<NativeEvent[]>   // Motion transitions, push receipts, etc.
startBriefAsync(): Promise<boolean>          // One-shot foreground fix
stopBriefAsync(): Promise<void>
setTrackerStateAsync(state: TrackerState)    // sharing + crash detection flags
```

**Event Types (NativeEvent):**
- `transition` — activity change with timestamp
- `drive` / `drive over` — drive session start/end
- `service` — service started/refused/stopped
- `boot` — device reboot (not app update)
- `push` — FCM message received (kind, priority, latency)
- `exit` — `ApplicationExitInfo` reason
- `power` — battery saver/exempt/restricted/bucket state
- `uploaded` — upload result (sent, accepted, watchedUntil, policy)
- `wake` / `watch` — control channel events with native answers

### 4.4 Formatos/Protocolos

| Formato | Descripción | Ubicación |
|---------|-------------|-----------|
| **LocationFixInput** | Punto de ubicación crudo del teléfono | `packages/shared/src/types.ts:140` |
| **LocationBatchRequest** | `{points: LocationFixInput[]}` | `types.ts:160` |
| **LocationBatchResponse** | `{accepted, rejected, placeEvents, watchedUntil, policy}` | `types.ts:170` |
| **MemberPresence** | Proyección por círculo (precise/approx/paused) | `types.ts:200` |
| **WsServerMessage** | Union type: hello, location, presence, event, sos, nudge, control, pong | `types.ts:480` |
| **TrailFix** | `{lat, lon, recordedAt, accuracyMeters}` para Live trail | `types.ts:230` |

---

## 5. Protocolo/Comunicación — Realtime & Push — Detalle

### 5.1 Conexión WebSocket

```
Endpoint: wss://<server>/api/ws?token=<accessToken>
Auth: JWT en query string (no header, compatibilidad WS nativo)
Proto: JSON lines, tipos discriminados por `type`
```

**Mensajes Servidor → Cliente (WsServerMessage):**

| Tipo | Payload | Descripción |
|------|---------|-------------|
| `hello` | `{userId, serverTime}` | Bienvenida, sync clock |
| `subscribed` | `{circleIds[]}` | Confirmación suscripción |
| `location` | `{circleId, presence, fixes?}` | Fix individual + trail (Live) |
| `presence` | `{circleId, presences[]}` | Snapshot completo al suscribir |
| `event` | `{circleId, event: FeedEvent}` | Feed event (arrive, trip, etc.) |
| `sos` | `{circleId, alert: SosAlert}` | SOS raised/resolved |
| `nudge` | `{circleId, nudge: Nudge}` | Mensaje rápido "slow down" |
| `control` | `{command:"watch"|"wake", seconds?, ping?, ask?}` | Ask al tracker (background) |
| `pong` | `{serverTime}` | Respuesta a ping |
| `error` | `{message}` | Error de protocolo |

**Mensajes Cliente → Servidor (WsClientMessage):**

| Tipo | Payload |
|------|---------|
| `subscribe` | `{circleIds[]}` |
| `ping` | `{}` |
| `control` | `{ack?}` — declara canal de control / responde ask |

### 5.2 Control Channel (Server → Phone)

El servidor mantiene un **stamp** `user_presence.control_seen_at` actualizado por heartbeat del socket de control (cada 2min). Si el stamp es fresco (< 5min), el ask va por WS; si no, por silent push.

**Flujo `watch` (Live page):**
```
1. Viewer POST /watch {seconds}
2. Server holdWatch() → live_watches row + settleWindow()
3. pushForWatch() → sendControl({command:"watch", seconds})
4. sendControl():
   - Verifica control_seen_at fresco
   - Verifica no hay ask pendiente sin ack > 20s
   - Bus.publish(user:<id>, {type:"control", command:"watch", seconds, ask:<uuid>})
   - Espera ack 3s (CONTROL_ACK_MS)
5. Phone: tracker.enterWatched() → location session + arm timer
6. Phone: ack via WS {type:"control_ack", ask}
7. Server: ack recibido → true (socket), false → push fallback
```

**Flujo `wake` (Nudge/Ping):**
```
1. Server: sendControl({command:"wake", ping:true})
2. Phone: tracker.answerWake() → tracker.wakeFix()
3. wakeFix():
   - Si nativo responde → processNativeQueue()
   - Si stillSinceLastFix() → repeatLastFix() (sin GPS)
   - Si en drive con fix fresco (< 30s) → usa drive fix
   - Sino → reportNow("nudge", Balanced accuracy)
```

### 5.3 Push Notifications — Outbox & Drivers

**Drivers soportados:** `expo` (default, relay APNs/FCM), `ntfy` (self-hosted, alerts only), `webpush` (VAPID), `none` (no-op).

**Outbox Drain (push.ts:800-1000):**

```typescript
async function drainOutbox(db, driver, {batchSize=50, concurrency=8}) {
  // 1. claimDue(): SKIP LOCKED + advisory lock per user+groupKey
  //    Orden: sos channel > high priority > nextAttemptAt
  // 2. Filtros: former members, place news no longer shared,
  //    SOS resolved, offline overtaken, incidents overtaken
  // 3. Quiet hours: hold until end OR drop (per user setting)
  // 4. Fold departures into arrivals (same user+circle, different place)
  // 5. Word for readers (time zone, clock format, late suffix)
  // 6. Compose cards (Expo: collapseId iOS / tag Android)
  // 7. Deliver per lane (user+groupKey) with concurrency
  //    - Expo: silent TTL per type (watch/wake=300s, nudge=600s)
  //    - VISIBLE_TTL: self_offline=1h
  //    - Dead token (DeviceNotRegistered) → clear session.pushToken
  //    - Receipts (Expo) read after 30min → clear dead tokens
  // 8. Retry: BACKOFF [10,60,300,900,3600,21600]s
  //    SOS: SOS_BACKOFF [10,30,60,120,180]s, max 1h unresolved
  // 9. Return {processed, sent, failed, skipped, waiting}
}
```

**Payload Push (Expo):**

```json
{
  "to": "<expoPushToken>",
  "title": "Maya arrived at School",
  "body": "8:01 am, 2.4 km from Home",
  "data": {
    "type": "place_arrive",
    "placeId": "...",
    "userId": "...",
    "occurredAt": "2026-11-26T08:01:00.000Z",
    "wording": { "who": "Maya", "kind": "arrive", "place": "School", ... }
  },
  "sound": "default",
  "channelId": "alerts",
  "collapseId": "place:School:arrive",
  "_contentAvailable": true,
  "ttl": 300,
  "expiration": 1732615860
}
```

### 5.4 Notification Grouping (notification-groups.ts)

El sistema agrupa notificaciones por **hilo (thread)** y **categoría** para evitar spam:

| Grupo | Key | Título | Casos |
|-------|-----|--------|-------|
| **Outing** | `outing:{userId}` | Nombre persona | Places arrive/leave, trips, check-ins |
| **Messages** | `messages:{userId}` | Nombre persona | Nudges, location requests |
| **Phone** | `phone:{userId}` | "Teléfono de {name}" | Battery, silence/offline |

**Lógica de Threading (THREAD_GAP_MS = 2h, THREAD_LINES = 5):**

```typescript
// Card body: newest line full (600 chars), older clipped (100 chars)
function threadBody(lines: string[]): string {
  const [newest = "", ...older] = lines
  const shown = [clip(newest, 600), ...older.slice(0, 4).map(l => clip(l, 100))]
  let hidden = lines.length - shown.length
  const render = () => (hidden > 0 ? [...shown, `and ${hidden} earlier`] : shown).join("\n")
  while (shown.length > 1 && Buffer.byteLength(render()) > 3000) {  // Expo 4KB limit
    shown.pop()
    hidden += 1
  }
  return render()
}

// Replace key for APNs collapse (64 bytes max, SHA256 if longer)
function replaceKey(groupKey: string, thread: number): string {
  const key = `${groupKey}#${thread}`
  if (Buffer.byteLength(key) <= 64) return key
  return createHash("sha256").update(key).digest("base64url")
}

// Echo suppression: same line from different circle within 10min = same news
const SAME_NEWS_MS = 10 * 60 * 1000
```

### 5.5 Place News Wording (place-news.ts)

```typescript
// LATE_AFTER_MS = 2min → notifications delayed >2min say "at 8:31"
PLACE_NEWS_CATCH_UP_MS = 30 * 60 * 1000  // Uploads within 30min still "news"

interface Wording {
  who: string
  kind: "arrive" | "leave" | "stop"
  place: string | null
  journey: Journey | null  // from, meters, seconds
  at: string               // ISO timestamp
  lateAfter: string        // ISO = at + LATE_AFTER_MS
}

function wordPlaceNews(wording: Wording, reader: Reader, now: Date): {body, line} {
  const when = now > lateAfter ? happened(wording, reader, now) : ""
  if (kind === "arrive") {
    line = `Arrived at ${place}${when}${route}`
  } else if (kind === "leave") {
    line = `Left ${place}${when}`
  } else {
    line = `Stopped ${distance} from ${from}${when}`
  }
  return { body: `${who} ${line.toLowerCase()}`, line }
}

// Reader: units (metric/imperial), timeZone, clock (12h/24h)
// knownTimeZone() validates ICU knows the zone before using it
```

### 5.6 Outbox Visibility Filters (outbox-visibility.ts)

Filtrado **en el momento del envío** (no al encolar):

| Filtro | Lógica |
|--------|--------|
| **Former members** | `circleMembers` join → drop if recipient left circle |
| **Place news not shared** | Check `effectiveSharingState` at send time; drop `place_arrive/leave/speed_alert/trip_completed` if actor no longer shares precisely |
| **Offline overtaken** | `device_offline` event + `user_presence.heard_at > row.createdAt` → phone came back |
| **Incidents moved on** | `possible_incident` + newer fix > 300m from stop with accuracy ≤ 500m → person driving again |

---

## 6. Configuración y Seguridad

### 6.1 Config Stores

| Archivo | Descripción |
|---------|-------------|
| `server/src/env.ts` | Zod schema → `AppConfig` (JWT_SECRET, PUBLIC_URL, DB, S3, PUSH, etc.) |
| `server/src/db/schema.ts` | Drizzle schema: 20 tablas (users, circles, places, location_points, events, sessions, etc.) |
| `apps/mobile/app.config.ts` | Expo config dinámico: HEARTH_ALLOW_HTTP, HEARTH_APP_LINK_HOST, google-services.json |
| `.env.example` | Template con todas las variables requeridas |
| `docker-compose.yml` | Orquestación: postgres, api, minio |

### 6.2 Server Lib Utilities

| Archivo | Función |
|---------|---------|
| `cookies.ts` | `readCookie` (parses Cookie header), `serializeCookie` (HttpOnly, SameSite=Strict, Secure, Max-Age) |
| `email.ts` | Zod schema: trim, 3-254 chars, regex `@` + `.` validation |
| `ids.ts` | `inviteCode()` Crockford base32 (no I/L/O/U), `randomToken()` base64url, `sha256()`, `avatarColorFor(seed)` stable per user, `normalizeEmail()` |
| `password.ts` | **scrypt** (not argon2/bcrypt — no native bindings): N=32768, r=8, p=1, keyLength=64, maxmem=256MB. `hashPassword`/`verifyPassword` with timingSafeEqual. `validatePasswordStrength`: min 10, max 512, blocklist common. |
| `serialize.ts` | DB row → shared type mappers: `toPublicUser`, `toCurrentUser`, `toSessionSummary`, `toFeedEvent`, `toPlace`, `toTrip`, `toAdminUserSummary`, `toAdminCircleSummary`, `toAdminAuditEntry`, `toAdminOutboxEntry` |

### 6.3 Encryption/Secrets

| Secreto | Uso | Rotación |
|---------|-----|----------|
| `JWT_SECRET` | Firmar access/refresh tokens (HS256) | Manual via env |
| `ENCRYPTION_KEY` | AES-256-GCM para bus Redis envelopes | Derivada de JWT_SECRET via HKDF |
| `VAPID_PRIVATE_KEY` | WebPush | Manual |
| `EXPO_ACCESS_TOKEN` | Expo push relay | Expo project |
| `NTFY_TOKEN` | ntfy auth | ntfy server |
| `S3_SECRET_ACCESS_KEY` | MinIO/S3 avatars | Manual |
| `POSTGRES_PASSWORD` | DB | Manual |

**Token Rotation (server/src/plugins/auth.ts):**
- Access token: 15 min, JWT con `deviceId` claim
- Refresh token: 30 días, httpOnly cookie (portal) / keychain (mobile)
- Rotación: cada refresh rota access + refresh, invalida anterior
- `uploadKey` (Android): session-scoped, solo para `/locations/batch`, rota con refresh

### 6.4 Validation Policies

| Capa | Validación |
|------|------------|
| **API Input** | Zod schemas en cada route module (`locations.routes.ts`, `circles.routes.ts`, etc.) |
| **Location Ingest** | `normalize()` clamps a float32-safe ranges, rechaza NaN/Inf, backdate > 7d, future > 5min |
| **Geofence** | `judge()` half-error-circle clearance, `geofenceMaxAccuracyMeters` (default 500m) |
| **Database** | Drizzle types + NOT NULL, FK, unique indexes, CHECK constraints (migration 0001) |
| **WebSocket** | JWT verificado en `ws.routes.ts` al conectar, token en query string |

### 6.5 Permisos/Servicios (Mobile)

| Permiso | Propósito | Manejo |
|---------|-----------|--------|
| `ACCESS_FINE_LOCATION` | GPS preciso | Solicitado en checklist onboarding |
| `ACCESS_BACKGROUND_LOCATION` | Tracker background | Requerido para "always" |
| `ACTIVITY_RECOGNITION` | Motion classifier | Requerido para drive/crash |
| `FOREGROUND_SERVICE` (Android) | Tracker service persistente | Auto-start on boot |
| `BACKGROUND_FETCH` / `BGTaskScheduler` (iOS) | Sync background | 15min minimumInterval |
| `PUSH_NOTIFICATIONS` | Alerts + silent wake | Expo/ntfy/WebPush |
| `CAMERA` | Avatar + check-in photo | Solo cuando usuario elige |
| `CONTACTS` | **NO se usa** | Invites son códigos, no agenda |

---

## 7. UI / CLI / Entry Points

### 7.1 Mobile App Screens (50+)

| Pantalla | Archivo | Función |
|----------|---------|---------|
| **MapScreen** | `MapScreen.tsx` | Mapa familiar, dots, places, Live button |
| **LiveScreen** | `LiveScreen.tsx` | Fix/seg, speed, street, trail, directions |
| **PlacesScreen** | `PlacesScreen.tsx` | Lista places, miembros dentro, editor |
| **ActivityScreen** | `ActivityScreen.tsx` | Feed events (arrive, leave, trip, speed, battery) |
| **CircleScreen** | `CircleScreen.tsx` | Miembros, settings, invites, sharing modes |
| **MemberDetailScreen** | `MemberDetailScreen.tsx` | Perfil, trips, battery, motion, Live, nudge |
| **SosScreen** | `SosScreen.tsx` | Hold to raise, cancel, note, reason |
| **TripsScreen** | `TripsScreen.tsx` | Lista trips con distance, duration, max speed |
| **Settings Screens** | `*SettingsScreen.tsx` | Notificaciones, quiet hours, units, data export |

### 7.2 Key Screen Components

#### MapScreen (`MapScreen.tsx` ~600 líneas)

- **BottomSheet** (gorhom/bottom-sheet) con 4 snap points: collapsed (52px), resting (210px), 55%, 100%
- **Marker clustering**: `groupOverlapping()` agrupa markers por zoom (medio nivel), evita overlap
- **Minute ticker** global: `setMinuteTickerVisible()` sincronizado con `AppState` (solo foreground)
- **Circle switcher** en header con badge unread count
- **Banners** dinámicos: SOS activo, permisos faltantes, sharing off/paused
- **Optimización render**: `SheetRow` memoizado, `presenceByUser` Map, `presenceRef` para handlers estables
- **Map fit**: `fitBoundsFor()` con padding responsive, una vez por circle switch
- **MapLibre** texture view (Android), attribution posicionada sobre collapsed bar

#### LiveScreen (`LiveScreen.tsx` ~400 líneas)

- **Watch hold**: ask cada 60s (`WATCH_HOLD_MS`), spacing 10s (`ASK_SPACING_MS`) para evitar 429
- **Keep awake**: `expo-keep-awake` tag `hearth-live` solo mientras pantalla visible
- **Live trail**: `useLiveTrail` — merges socket fixes + fill gaps from server on pull-to-refresh
- **Liveness states**: `live` | `asking` | `unanswered` | `ended` con iconos y copy traducido
- **Follow mode**: `camera.easeTo()` 800ms linear, disable on user pan (`onRegionWillChange`)
- **Pull to refresh**: `ask(true)` + `fill()` con `RefreshControl`
- **Issues display**: `PresenceIssue[]` desde socket o watch response (unreachable, busy, no_device, etc.)

#### HearthMap (`HearthMap.tsx`)

- **Centralizado**: todos los mapas usan este wrapper → swap tile providers server-side
- **Style loading**: children render solo tras `onDidFinishLoadingStyle` (evita iOS marker drop)
- **PlaceLayers**: `circlesCollection()` GeoJSON → fill + outline layers con highlight
- **TrailLayer**: un LineString por tramo (no MultiLineString) → `line-progress` gradient funciona
- **TrailGapLayer**: tramos con huecos → dashed line (1, 2.5) para distinguir猜测 vs real

### 7.3 Admin Portal Pages

| Página | Path | Función |
|--------|------|---------|
| **Overview** | `/` | Stats, checks, phones state, notifications queue |
| **Accounts** | `/accounts` | User list, search, activate/deactivate, impersonate |
| **Circles** | `/circles` | Circle list, members, settings, delete |
| **Settings** | `/settings` | Server name, registration mode, max history retention |
| **Notifications** | `/notifications` | Outbox viewer, retry, prune |
| **Activity** | `/activity` | Global feed, filters |
| **Account** | `/account` | Admin own profile, password |

### 7.4 CLI / Scripts

| Comando | Archivo | Propósito |
|---------|---------|-----------|
| `pnpm install` | root | Instala workspace (shared, server, admin, mobile) |
| `pnpm --filter @hearth/server build` | server | Compila TS → `server/dist` |
| `pnpm --filter @hearth/admin build` | admin | Vite build → `apps/admin/dist` |
| `pnpm --filter @hearth/server migrate` | server | Ejecuta migraciones Drizzle |
| `pnpm --filter @hearth/server seed` | server | Seed admin user + demo data |
| `./deploy/install.sh` | deploy | One-command install (Caddy + Docker) |
| `expo start --dev-client` | mobile | Dev client con native modules |
| `eas build --profile production` | mobile | Build store binaries |

---

## 8. Testing, Build & Dependencies

### 8.1 Tests

| Proyecto | Framework | Comandos | Cobertura |
|----------|-----------|----------|-----------|
| **Server** | `node:test` (native) | `pnpm test` | Unit + integration (testcontainers) |
| **Admin** | Vitest + React Testing Library | `pnpm test` | Componentes, hooks, API client |
| **Mobile** | Jest + React Native Testing Library | `pnpm test` | Stores, services, hooks, utils |
| **Shared** | Vitest | `pnpm test` | Geo, speed, impact, battery utils |

**Patrones de test:**
- Server: `test/db` con PostgreSQL efímero, `test/fixtures` para seeds
- Mobile: MMKV mock, expo-location mock, realtime mock
- Admin: MSW para API mock, render hooks

### 8.2 Build Commands

```bash
# Root
pnpm install                    # Instala todo el workspace
pnpm build                      # Build server + admin (mobile no)
pnpm lint                       # ESLint (expo config) + Prettier
pnpm typecheck                  # tsc --noEmit en cada package

# Server
pnpm --filter @hearth/server build
pnpm --filter @hearth/server migrate
pnpm --filter @hearth/server test

# Admin
pnpm --filter @hearth/admin build
pnpm --filter @hearth/admin dev    # Vite dev server
pnpm --filter @hearth/admin test

# Mobile
pnpm --filter hearth-mobile start      # Expo dev client
pnpm --filter hearth-mobile android    # Run on Android
pnpm --filter hearth-mobile compile    # tsc --noEmit
pnpm --filter hearth-mobile depcruise  # Dependency cruiser
pnpm --filter hearth-mobile test
```

### 8.3 Dependencies — Tablas Clave

#### Server (Runtime)

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| `fastify` | ^5.x | Web framework |
| `@fastify/websocket` | ^11.x | WebSocket support |
| `drizzle-orm` | ^0.41 | Type-safe SQL |
| `postgres` | ^3.4 | Postgres driver |
| `ioredis` | ^5.x | Redis client (bus opcional) |
| `zod` | ^3.24 | Validation |
| `@node-rs/argon2` | ^2.0 | Password hashing |
| `jose` | ^5.x | JWT sign/verify |
| `web-push` | ^3.6 | VAPID WebPush |
| `expo-server-sdk` | ^4.x | Expo push (no usado, fetch directo) |
| `minio` | ^8.x | S3 client avatars |
| `pino` | ^9.x | Structured logging |

#### Server (Dev)

| Paquete | Versión |
|---------|---------|
| `typescript` | ~6.0 |
| `tsx` | ^4.23 |
| `@types/node` | ^22.x |
| `testcontainers` | ^10.x |

#### Mobile (Runtime)

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| `expo` | 58.0.22 | React Native framework |
| `react` | 19.3.0 | UI |
| `react-native` | 0.88.1 | Native bridge |
| `@tanstack/react-query` | ^5.105 | Server state cache |
| `zustand` | ^5.0 | Client state (stores) |
| `react-native-mmkv` | 3.3.3 | Persistencia chunked queue |
| `@maplibre/maplibre-react-native` | ^11.3 | Mapa vectorial |
| `@react-navigation/*` | ^7.x | Navegación |
| `i18next` | ^23.14 | i18n |
| `expo-location` | ~58.0 | Location API |
| `expo-notifications` | ~58.1 | Push notifications |
| `expo-task-manager` | ~58.0 | Background tasks |
| `expo-background-task` | ~58.0 | Background fetch |
| `expo-sensors` | ~58.0 | Accelerometer/gyro |
| `expo-secure-store` | ~58.0 | Keychain/Keystore tokens |

#### Mobile (Dev)

| Paquete | Versión |
|---------|---------|
| `typescript` | ~6.0 |
| `jest` | ~30.5 |
| `ts-jest` | ^29.4 |
| `eslint-config-expo` | ~58.0 |
| `dependency-cruiser` | ^18.7 |

#### Shared

| Paquete | Versión |
|---------|---------|
| `zod` | ^3.24 (peer) |
| `typescript` | ~6.0 |

### 8.4 Static Analysis

| Herramienta | Config | Alcance |
|-------------|--------|---------|
| **TypeScript** | `tsconfig.json` (strict: true) | Todos los packages |
| **ESLint** | `eslint.config.mjs` (expo) | Mobile, Admin |
| **Prettier** | `.prettierrc` | Todos |
| **Dependency Cruiser** | `.dependency-cruiser.js` | Mobile (architectura) |
| **Drizzle Kit** | `drizzle.config.ts` | Schema → migraciones |

---

## 9. Puntos Críticos de Arquitectura

| # | Área | Descripción | Riesgo | Mitigación |
|---|------|-------------|--------|------------|
| 1 | **Tracker Background** | Lógica compleja multi-plataforma (iOS/Android divergente) | Battery drain, misses, crashes | Extensive logging (`logTracker`), chunked queue persiste, health reporting |
| 2 | **Geofence Carrier Arbitration** | Multi-device decide quién mueve fences | Ping-pong arrive/leave | Displacement-based carrier, tie → null, membership per place |
| 3 | **Live Watch Window** | Segundo a segundo, multi-viewer, push fallback | Stale fixes, battery, race conditions | `watchedUntil` server-authoritative, control channel ack, native Android service |
| 4 | **Push Outbox Drain** | Concurrencia, retries, card folding, quiet hours | Duplicate notifications, lost alerts | Advisory lock per user+group, SKIP LOCKED, receipts clear dead tokens |
| 5 | **Realtime Bus (Redis)** | Multi-replica sync, envelope sealing | Forged positions, eavesdropping | AES-256-GCM con HKDF(JWT_SECRET), frame versioning |
| 6 | **Token Rotation + UploadKey** | Access 15m, refresh 30d, uploadKey Android-only | Session hijack, replay | DeviceId bound, rotation invalida anterior, uploadKey session-scoped |
| 7 | **Drive/Crash Detection** | Sensores + GPS + motion classifier | False positives, missed crashes | Conservative thresholds, cooldown 1h, "prompt to check" no claim |
| 8 | **Queue Persistence (MMKV)** | Chunked 100 fixes, max 2000, survive reinstall | Data loss, corruption | Atomic commit (chunks + index), sweep orphans on hydrate |
| 9 | **Self-Hosted TLS** | Reverse proxy required, HEARTH_ALLOW_HTTP dev-only | Cleartext in prod | App config blocks HTTP unless dev build + env var |
| 10 | **Database Migrations** | 18 migraciones, some data migrations | Downtime, data loss | `MIGRATE_ON_START=true` en Docker, backward-compatible adds |

---

## 10. Archivos de Referencia Absolutas (Tabla Funcionalidad | Path | Línea)

| Funcionalidad | Archivo | Línea Aprox |
|---------------|---------|-------------|
| **Server Entry** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\index.ts` | 1 |
| **Fastify App Setup** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\app.ts` | 1 |
| **Config Validation (Zod)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\env.ts` | 1 |
| **Auth Plugin (JWT + Device)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\plugins\auth.ts` | 1 |
| **Location Ingest** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\locations.ts` | 180 |
| **Geofence Batch Eval** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\geofence.ts` | 200 |
| **Place Judge Logic** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\geofence.ts` | 180 |
| **Carrier Arbitration** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\geofence.ts` | 140 |
| **Presence Projection** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\presence.ts` | 1 |
| **Realtime Bus (Memory/Redis)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\lib\bus.ts` | 1 |
| **Envelope Seal/Open** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\lib\bus.ts` | 70 |
| **Push Outbox Drain** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\push.ts` | 800 |
| **Push Drivers (Expo/Ntfy/WebPush)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\push.ts` | 200 |
| **Control Channel Send** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\control.ts` | 90 |
| **Watch Manager** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\watch.ts` | 30 |
| **SOS Handling** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\sos.ts` | 1 |
| **Trips Detection** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\trips.ts` | 1 |
| **Feed Events** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\feed.ts` | 1 |
| **DB Schema (Drizzle)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\db\schema.ts` | 1 |
| **Migrations** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\db\migrations\` | 18 files |
| **Mobile App Entry** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\app.tsx` | 1 |
| **Tracker (Core)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\location\tracker.ts` | 1 |
| **Tracker: Heartbeat** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\location\tracker.ts` | 720 |
| **Tracker: Stillness Reuse** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\location\tracker.ts` | 1000 |
| **Tracker: Drive Detection** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\location\tracker.ts` | 850 |
| **Tracker: Flush/Upload** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\location\tracker.ts` | 350 |
| **Tracker: Native Queue** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\location\tracker.ts` | 1200 |
| **Realtime Client (WS)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\realtime.ts` | 1 |
| **Auth Store (Zustand)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\stores\auth.ts` | 1 |
| **Tracking Store (MMKV)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\stores\tracking.ts` | 1 |
| **Queue Chunked Persistence** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\stores\tracking.ts` | 100 |
| **API Client + Endpoints** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\api\index.ts` | 1 |
| **Admin Portal API Client** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\admin\src\api.ts` | 1 |
| **Admin Router** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\admin\src\router.tsx` | 1 |
| **Shared Types** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\packages\shared\src\types.ts` | 1 |
| **Geo Utilities** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\packages\shared\src\geo.ts` | 1 |
| **Constants/DEFAULTS** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\packages\shared\src\constants.ts` | 1 |
| **Impact (Crash Thresholds)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\packages\shared\src\impact.ts` | 1 |
| **Speed Run Detection** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\packages\shared\src\speed.ts` | 1 |
| **Dockerfile (Multi-stage)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\Dockerfile` | 1 |
| **Docker Compose** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\docker-compose.yml` | 1 |
| **One-Command Install** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\deploy\install.sh` | 1 |
| **Web Landing Page** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\web\index.html` | 1 |
| **Cookies Utility** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\lib\cookies.ts` | 1 |
| **Email Validation** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\lib\email.ts` | 1 |
| **ID Generation** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\lib\ids.ts` | 1 |
| **Password Hashing (scrypt)** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\lib\password.ts` | 1 |
| **DB Serializers** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\lib\serialize.ts` | 1 |
| **Hearth-Motion iOS** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\modules\hearth-motion\ios\HearthMotionModule.swift` | 1 |
| **Hearth-Motion Types** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\modules\hearth-motion\index.ts` | 1 |
| **Mobile Queries Hooks** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\hooks\queries.ts` | 1 |
| **Realtime Down Hook** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\hooks\useRealtimeDown.ts` | 1 |
| **Live Trail Hook** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\hooks\useLiveTrail.ts` | 1 |
| **Presence Utils** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\utils\presence.ts` | 1 |
| **Notification Groups** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\notification-groups.ts` | 1 |
| **Place News Wording** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\place-news.ts` | 1 |
| **Outbox Visibility** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\outbox-visibility.ts` | 1 |
| **Notification Settings** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\server\src\services\notification-settings.ts` | 1 |
| **MapScreen** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\screens\MapScreen.tsx` | 1 |
| **LiveScreen** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\screens\LiveScreen.tsx` | 1 |
| **HearthMap Component** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\components\HearthMap.tsx` | 1 |
| **Drive Sensors** | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\app\services\location\driveSensors.ts` | 1 |

---

*Análisis generado con codebase-analyzer skill v7-phase methodology. Fecha: 2026-11-26*