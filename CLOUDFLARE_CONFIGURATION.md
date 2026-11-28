# Cloudflare Tunnel Configuration — Hearth v1.3.5

> **Purpose:** Document the Cloudflare Tunnel setup for ntfy public access, including Worker for auth header injection, troubleshooting, and operational rules.
> **Date:** 2026-11-28
> **Project:** Hearth (fork: https://github.com/diegoalgg88/hearth)

---

## 🎯 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CLOUDFLARE TUNNEL FOR NTFY                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Mobile App (UnifiedPush)                                                 │
│        │                                                                    │
│        ▼                                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ Cloudflare Edge (ntfy.dg-development.com)                           │   │
│   │   ├── DNS: CNAME → hearth-tunnel.cfargotunnel.com                   │   │
│   │   ├── Worker: ntfy-auth-preserver (injects NTFY_TOKEN)              │   │
│   │   └── Proxy: HTTP/2 → Tunnel                                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│        │                                                                    │
│        ▼ (QUIC/HTTP2 over Cloudflare network)                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ cloudflared (dg-server)                                             │   │
│   │   ├── Tunnel: hearth-tunnel (2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97)  │   │
│   │   ├── Config: ~/.cloudflared/config.yml (ntfy-only, HTTP/2)         │   │
│   │   └── Ingress: ntfy.dg-development.com → http://localhost:8093      │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│        │                                                                    │
│        ▼ (localhost:8093)                                                  │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ ntfy container (binwiederhier/ntfy:v2.34.0)                         │   │
│   │   ├── Auth: token-based (NTFY_TOKEN)                                │   │
│   │   ├── Access: diegoalgg88 → hearth-* (read-write)                   │   │
│   │   └── Port: 80 (exposed as 8093 on host)                            │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📋 Prerequisites

| Requirement | Value |
|-------------|-------|
| **Domain** | `dg-development.com` (managed in Cloudflare) |
| **Zone ID** | `c6abe9bc7d440d09f62a4098a5d61b5b` |
| **Account ID** | `46f341cec22b9f0aab0d480a72d3e666` |
| **Tunnel Name** | `hearth-tunnel` |
| **Tunnel ID** | `2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97` |
| **Subdomain** | `ntfy.dg-development.com` |
| **Target Service** | `http://localhost:8093` (ntfy container port 80) |

---

## 🛠️ Setup Procedure

### 1. Local (Windows) — Create Tunnel & Configure

```powershell
# 1. Install cloudflared
winget install Cloudflare.cloudflared

# 2. Authenticate (opens browser)
cloudflared tunnel login

# 3. Create tunnel
cloudflared tunnel create hearth-tunnel
# → Credentials saved to ~/.cloudflared/<tunnel-id>.json

# 4. Create local config for server deployment
# File: C:\Users\DiegoGzz\.cloudflared\config-hearth-server.yml
tunnel: 2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97
credentials-file: C:\Users\DiegoGzz\.cloudflared\2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97.json
protocol: http2

ingress:
  - hostname: ntfy.dg-development.com
    service: http://localhost:8093
  - service: http_status:404
```

### 2. Route DNS (from local)

```powershell
cloudflared tunnel route dns hearth-tunnel ntfy.dg-development.com
# Creates CNAME: ntfy.dg-development.com → <tunnel-id>.cfargotunnel.com
```

### 3. Create Cloudflare Worker (ntfy-auth-preserver)

**Via Dashboard:** Workers & Pages → Create Worker → `ntfy-auth-preserver`

**Worker Code:**
```javascript
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);

    // Only handle ntfy subdomain
    if (url.hostname !== 'ntfy.dg-development.com') {
      return new Response('Not found', { status: 404 });
    }

    // Inject ntfy token from environment variable
    const headers = new Headers(request.headers);
    if (env.NTFY_TOKEN) {
      headers.set('Authorization', 'Bearer ' + env.NTFY_TOKEN);
    }

    // Forward to tunnel (same hostname resolves via tunnel)
    const tunnelUrl = new URL(request.url);
    tunnelUrl.hostname = 'ntfy.dg-development.com';

    const response = await fetch(tunnelUrl.toString(), {
      method: request.method,
      headers: headers,
      body: request.body,
      redirect: 'follow'
    });

    return response;
  }
};
```

**Worker Binding:**
- Variable: `NTFY_TOKEN`
- Type: Plain text
- Value: `tk_llrghwbn7ow6ljuxwzkmqumro6vu9`

**Worker Route:**
- Pattern: `ntfy.dg-development.com/*`
- Script: `ntfy-auth-preserver`

### 4. Deploy to Server (dg-server)

```bash
# 1. Copy credentials & config
scp ~/.cloudflared/2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97.json dg_develop@dg-server:~/.cloudflared/
scp config-hearth-server.yml dg_develop@dg-server:~/.cloudflared/config.yml

# 2. Install cloudflared on server (Ubuntu)
ssh dg_develop@dg-server "
  wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
  sudo dpkg -i cloudflared-linux-amd64.deb
"

# 3. Run tunnel (background)
ssh dg_develop@dg-server "
  pkill cloudflared 2>/dev/null; sleep 2
  nohup cloudflared tunnel run hearth-tunnel > ~/cloudflared.log 2>&1 &
  echo \$!
"

# 4. Verify
curl -s https://ntfy.dg-development.com/health | head -3
# Should return ntfy HTML
```

### 5. Configure ntfy (on server)

```bash
# 1. Create ntfy user & token
docker exec -i hearth-ntfy-1 ntfy user add diegoalgg88 <<< $'Sav230911\nSav230911'
docker exec hearth-ntfy-1 ntfy token add diegoalgg88
# → Returns token: tk_llrghwbn7ow6ljuxwzkmqumro6vu9

# 2. Grant topic access
docker exec hearth-ntfy-1 ntfy access diegoalgg88 'hearth-*' rw

# 3. Update .env
NTFY_TOKEN=tk_llrghwbn7ow6ljuxwzkmqumro6vu9
NTFY_BASE_URL=https://ntfy.dg-development.com

# 4. Restart API
docker compose up -d --force-recreate api
```

---

## 🔧 Configuration Files

### Server Config: `~/.cloudflared/config.yml`
```yaml
tunnel: 2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97
credentials-file: /home/dg_develop/.cloudflared/2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97.json
protocol: http2

ingress:
  - hostname: ntfy.dg-development.com
    service: http://localhost:8093
  - service: http_status:404
```

### Local Config (Windows): `C:\Users\DiegoGzz\.cloudflared\config-hearth-server.yml`
```yaml
tunnel: 2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97
credentials-file: C:\Users\DiegoGzz\.cloudflared\2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97.json
protocol: http2

ingress:
  - hostname: ntfy.dg-development.com
    service: http://localhost:8093
  - service: http_status:404
```

---

## ✅ Verification Checklist

| Check | Command | Expected |
|-------|---------|----------|
| DNS resolved | `dig ntfy.dg-development.com CNAME` | Points to `<tunnel-id>.cfargotunnel.com` |
| Tunnel connected | `cloudflared tunnel info hearth-tunnel` | Shows connections (dfw, phx, etc.) |
| Health endpoint | `curl -s https://ntfy.dg-development.com/health \| head -3` | Returns ntfy HTML |
| Worker injection | `curl -s -X POST https://ntfy.dg-development.com/test -H "Content-Type: application/json" -d '{"title":"test"}'` | `{"id":"...","topic":"test",...}` |
| Server info | `curl -s https://dg-server.tailc8b93e.ts.net/api/v1/server-info \| jq .ntfyBaseUrl` | `https://ntfy.dg-development.com` |

---

## 🚨 Troubleshooting

### Problem: `403 Forbidden` on ntfy push

**Symptoms:**
```json
{"code":40301,"http":403,"error":"forbidden"}
```

**Causes & Fixes:**

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| `Authorization` header stripped by Cloudflare | `curl -v` shows no `Authorization` in request to ntfy | Ensure Worker `ntfy-auth-preserver` has `NTFY_TOKEN` binding and route is active |
| Token expired/invalid | `docker exec hearth-ntfy-1 ntfy token list` shows no token | Regenerate: `docker exec hearth-ntfy-1 ntfy token add diegoalgg88` |
| Topic access denied | `docker exec hearth-ntfy-1 ntfy access` shows no `hearth-*` for user | Grant: `docker exec hearth-ntfy-1 ntfy access diegoalgg88 'hearth-*' rw` |
| Wrong token in Worker | Worker logs show wrong token | Update Worker binding `NTFY_TOKEN` in Cloudflare Dashboard |

### Problem: `502 Bad Gateway` / Tunnel not connecting

**Symptoms:**
- Cloudflare returns 502
- `cloudflared` logs show connection failures

**Causes & Fixes:**

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| cloudflared not running | `ps aux \| grep cloudflared` empty | Restart: `nohup cloudflared tunnel run hearth-tunnel > ~/cloudflared.log 2>&1 &` |
| Credentials mismatch | Logs show `failed to load credentials` | Verify `credentials-file` path in config.yml matches actual file |
| Protocol mismatch | Logs show QUIC errors | Force `protocol: http2` in config.yml |
| ntfy container down | `docker ps` shows ntfy exited | `docker compose up -d ntfy` |
| Port conflict | `netstat -tlnp \| grep 8093` shows nothing | Check `docker compose ps` and `docker-compose.ntfy.yml` port mapping |

### Problem: DNS not resolving / CNAME missing

**Fix:**
```bash
# Re-route DNS
cloudflared tunnel route dns hearth-tunnel ntfy.dg-development.com

# Verify
dig ntfy.dg-development.com CNAME
# Should return: <tunnel-id>.cfargotunnel.com
```

### Problem: Worker not executing / Route not matching

**Symptoms:**
- Requests bypass Worker (go directly to tunnel)
- 403 even with correct token

**Fix:**
1. Cloudflare Dashboard → Workers → `ntfy-auth-preserver` → Triggers
2. Verify route: `ntfy.dg-development.com/*` → Script: `ntfy-auth-preserver`
3. Check zone: `dg-development.com` (Zone ID: `c6abe9bc7d440d09f62a4098a5d61b5b`)

### Problem: POST body lost / `415 Unsupported Media Type`

**Root cause:** QUIC/HTTP3 body buffering in Cloudflare Tunnel

**Fix:** Force HTTP/2 in cloudflared config:
```yaml
protocol: http2
```

---

## 📋 Avoid / Never / Always Rules

### ❌ AVOID

| Rule | Reason |
|------|--------|
| **Don't use QUIC (`protocol: quic`)** | Breaks POST body forwarding; use `protocol: http2` |
| **Don't expose ntfy via Tailscale Funnel** | Funnel only supports one service per domain root; API already uses it |
| **Don't put `Authorization` in URL query** | Logs/URLs leak tokens; use header injection via Worker |
| **Don't use `NTFY_TOKEN=` in .env for Worker** | Worker needs binding in Cloudflare Dashboard, not .env |
| **Don't share tunnel with other services** | Keep tunnel dedicated to ntfy; API uses Tailscale |

### ❌ NEVER

| Rule | Reason |
|------|--------|
| **Never commit `.cloudflared/*.json` credentials** | Full tunnel access; add to `.gitignore` |
| **Never hardcode `NTFY_TOKEN` in Worker code** | Rotate via Dashboard binding; code is visible in logs |
| **Never use `http://` for ntfy public URL** | TLS required for UnifiedPush; Cloudflare provides TLS termination |
| **Never run cloudflared as root** | Run as `dg_develop` user; sudo only for install |
| **Never expose ntfy port 8093 directly to internet** | Always via Cloudflare Tunnel + Worker auth |

### ✅ ALWAYS

| Rule | Reason |
|------|--------|
| **Always use `protocol: http2` in cloudflared config** | Prevents POST body loss; reliable for ntfy API |
| **Always inject `NTFY_TOKEN` via Worker binding** | Cloudflare strips `Authorization` header at edge |
| **Always grant `hearth-*` read-write to ntfy user** | Per-device topics use prefix `hearth-<hash>` |
| **Always verify Worker route after deploy** | Route changes require manual update in Dashboard |
| **Always run `cloudflared tunnel route dns` after tunnel create** | Creates required CNAME record |
| **Always test push after config changes** | `curl -X POST https://ntfy.dg-development.com/test -d '{"title":"test"}'` |
| **Always restart API after .env changes** | `docker compose up -d --force-recreate api` |
| **Always use `protocol: http2` for ntfy tunnel** | QUIC breaks multipart/form-data and JSON POST bodies |

---

## 📁 File Inventory

| File | Location | Purpose |
|------|----------|---------|
| `config-hearth-server.yml` | `C:\Users\DiegoGzz\.cloudflared\` | Server deploy config |
| `2a08e1c1-c5d5-4102-8b8a-8fe8fe2eab97.json` | `C:\Users\DiegoGzz\.cloudflared\` \| `~/.cloudflared/` | Tunnel credentials |
| `config.yml` | `~/.cloudflared/` (server) | Active tunnel config |
| `ntfy-auth-preserver` | Cloudflare Dashboard → Workers | Auth header injection |
| `.env` | `/home/dg_develop/hearth/` | `NTFY_TOKEN`, `NTFY_BASE_URL` |
| `docker-compose.ntfy.yml` | `/home/dg_develop/hearth/` | ntfy service definition |

---

## 🔄 Maintenance

### Rotate ntfy Token (Quarterly)
```bash
# 1. Generate new token
docker exec hearth-ntfy-1 ntfy token add diegoalgg88
# → New token: tk_new...

# 2. Update Worker binding in Cloudflare Dashboard
# Workers → ntfy-auth-preserver �� Variables → NTFY_TOKEN = tk_new...

# 3. Update .env on server
sed -i 's|NTFY_TOKEN=.*|NTFY_TOKEN=tk_new...|' /home/dg_develop/hearth/.env

# 4. Restart API
docker compose up -d --force-recreate api
```

### Update cloudflared (Monthly)
```bash
# On server
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb
pkill cloudflared && sleep 2
nohup cloudflared tunnel run hearth-tunnel > ~/cloudflared.log 2>&1 &
```

### Verify Health (Daily cron)
```bash
#!/bin/bash
# /etc/cron.daily/hearth-health
curl -sf https://ntfy.dg-development.com/health > /dev/null || \
  systemctl restart cloudflared-hearth  # if using systemd
```

---

## 📚 References

| Resource | URL |
|----------|-----|
| Cloudflare Tunnel Docs | https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/ |
| cloudflared Config | https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/configure-tunnels/local-management/config-file/ |
| Cloudflare Workers | https://developers.cloudflare.com/workers/ |
| ntfy Auth | https://ntfy.sh/docs/publish/#authentication |
| ntfy Access Control | https://ntfy.sh/docs/access/ |

---

*Generated: 2026-11-28 | For Hearth self-hosted deployment*