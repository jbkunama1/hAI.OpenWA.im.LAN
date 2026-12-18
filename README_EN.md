<div align="center">

<img src="https://raw.githubusercontent.com/jbkunama1/hAI.OpenWA.im.LAN/main/logo_OPENWA.LAN.png" alt="hAI OpenWA im LAN Logo" width="400"/>

# 🤖 hAI · OpenWA in the LAN
### *WhatsApp API Gateway — self-hosted, no cloud, no Traefik*

<br/>

[![based on](https://img.shields.io/badge/based%20on-OpenWA-6366f1?style=for-the-badge&logo=github)](https://github.com/rmyndharis/OpenWA)
[![docker](https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![portainer](https://img.shields.io/badge/Portainer-Stack-13BEF9?style=for-the-badge&logo=portainer&logoColor=white)](https://portainer.io)
[![ghcr.io](https://img.shields.io/badge/ghcr.io-image%20available-2496ED?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jbkunama1/hAI.OpenWA.im.LAN/pkgs/container/openwa-api)
[![license](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

[![Buy me a coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/highfish)

<br/>

> 💡 **One container, one port: dashboard and API run together. Everything is configured through the env variables of your Portainer stack.**

</div>

---

## 📋 Table of Contents

- [🤔 Why this guide?](#-why-this-guide)
- [✅ Prerequisites](#-prerequisites)
- [⚡ Quick start with ghcr.io](#-quick-start-with-ghcrio)
- [🧪 Test the API and open the dashboard](#-test-the-api-and-open-the-dashboard)
- [🌐 Reverse proxy](#-reverse-proxy)
- [🔄 Updates](#-updates)
- [🔨 Build your own image (optional)](#-build-your-own-image-optional)
- [🐛 Known issues & solutions](#-known-issues--solutions)
- [🔌 Ports](#-ports)

---

## 🤔 Why this guide?

The official [OpenWA repo](https://github.com/rmyndharis/OpenWA) targets production with **Traefik**. Anyone running OpenWA on a home server, NAS or Pi needs a ready-made image and a lean stack.

The upstream image already contains the dashboard and serves it on the **same port** as the API (`2785`). That means:

- **no separate dashboard image** and no second container,
- **no `VITE_API_URL`** (a build-time variable, only needed for a dashboard hosted separately from the API),
- **no two subdomains** — a single proxy host is enough.

A GitHub workflow in this repo builds the image and publishes it to the GitHub Container Registry. Your stack pulls it like any other image.

---

## ✅ Prerequisites

```
🖥️  Server with Docker & Docker Compose
📦  Portainer (optional — the compose file also works standalone)
🌐  External Docker network
```

Create the network (if not already present):

```bash
docker network create highfishNetwork
```

---

## ⚡ Quick start with ghcr.io

### 1. Generate a key

```bash
openssl rand -hex 32
```

> 🔑 The key must be **at least 32 characters** long. In production mode OpenWA refuses to start with a shorter key or a placeholder such as `dev-master-key`. `openssl rand -hex 32` returns 64 characters.

### 2. Create the stack in Portainer

Stacks → **Add stack** → **Web editor** (paste the YAML below) or **Repository** (`https://github.com/jbkunama1/hAI.OpenWA.im.LAN`, compose path `docker-compose.ghcr.yml`).

Under **Environment variables** set (template: [`.env.example`](.env.example), loadable via "Load variables from .env file"):

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `API_MASTER_KEY` | ✅ | — | Master key for the API and dashboard login, **at least 32 characters**. The stack will not start without it, and the container will not start with a key that is too short. |
| `CSP_UPGRADE_INSECURE_REQUESTS` | | `true` | Set to `false` when you open the dashboard over plain HTTP (`http://IP:2785`), otherwise it stays blank. Leave it at `true` behind an HTTPS proxy. |
| `AUTO_START_SESSIONS` | | `true` | Start saved sessions again after a restart. Only sensible for a single instance. |
| `ENABLE_SWAGGER` | | `false` | `true` enables the Swagger UI at `/api/docs` and the OpenAPI description at `/api/docs-json`. Both show the API schema without sign-in. |
| `SSRF_ALLOWED_HOSTS` | | empty | Hosts or IPs in your LAN that webhooks may call, comma-separated (e.g. `192.168.1.10,n8n`). OpenWA blocks private addresses otherwise. |
| `API_KEY_PEPPER` | | empty | Set **only before the very first start**. Set or changed later, it locks out every existing key. |
| `OPENWA_PORT` | | `2785` | Host port for dashboard and API |
| `OPENWA_TAG` | | `latest` | Image tag, e.g. `v0.40.0` or a `sha-…` tag to pin a version |
| `LOG_LEVEL` | | `info` | Log level |

Contents of `docker-compose.ghcr.yml`:

```yaml
services:

  # OpenWA API inkl. Dashboard (gleicher Port, gleiche Origin)
  openwa-api:
    image: ghcr.io/jbkunama1/openwa-api:${OPENWA_TAG:-latest}
    container_name: openwa
    restart: unless-stopped
    ports:
      - "${OPENWA_PORT:-2785}:2785"
    environment:
      NODE_ENV: production
      PORT: 2785
      LOG_LEVEL: ${LOG_LEVEL:-info}
      API_MASTER_KEY: ${API_MASTER_KEY:?API_MASTER_KEY fehlt (mind. 32 Zeichen, z. B. openssl rand -hex 32)}
      CSP_UPGRADE_INSECURE_REQUESTS: ${CSP_UPGRADE_INSECURE_REQUESTS:-true}
      AUTO_START_SESSIONS: ${AUTO_START_SESSIONS:-true}
      ENABLE_SWAGGER: ${ENABLE_SWAGGER:-false}
      SSRF_ALLOWED_HOSTS: "${SSRF_ALLOWED_HOSTS:-}"
      API_KEY_PEPPER: "${API_KEY_PEPPER:-}"
      DATABASE_TYPE: sqlite
      DATABASE_NAME: /app/data/openwa.sqlite
      ENGINE_TYPE: whatsapp-web.js
      SESSION_DATA_PATH: /app/data/sessions
      PUPPETEER_HEADLESS: "true"
      PUPPETEER_ARGS: --no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage,--disable-gpu
      STORAGE_TYPE: local
      STORAGE_LOCAL_PATH: /app/data/media
      REDIS_ENABLED: "false"
      WEBHOOK_TIMEOUT: "10000"
      WEBHOOK_MAX_RETRIES: "3"
      WEBHOOK_RETRY_DELAY: "5000"
      RATE_LIMIT_TTL: "60"
      RATE_LIMIT_MAX: "100"
      PLUGINS_ENABLED: "true"
      PLUGINS_DIR: /app/data/plugins
    volumes:
      - openwa-data:/app/data
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:2785/api/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1))"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    networks:
      - highfishNetwork

volumes:
  openwa-data:
    driver: local

networks:
  highfishNetwork:
    external: true
```

---

## 🧪 Test the API and open the dashboard

```bash
# 🟢 Health check (public — no key required)
curl -i http://YOUR_SERVER_IP:2785/api/health

# 🔐 Authenticated endpoint (key required)
curl -i http://YOUR_SERVER_IP:2785/api/health/detailed \
  -H "X-API-Key: YOUR_API_MASTER_KEY"
```

```
🖥️  Dashboard:  http://YOUR_SERVER_IP:2785/
📖  Swagger:    http://YOUR_SERVER_IP:2785/api/docs   (only with ENABLE_SWAGGER=true)
🔑  Login:      API_MASTER_KEY
```

You do not need to enter an API URL in the dashboard: it talks to the API on its own origin.

> ⚠️ If you open the dashboard directly over `http://`, set `CSP_UPGRADE_INSECURE_REQUESTS=false` in the stack first. Otherwise the browser upgrades the scripts to `https://` and the page stays blank.

### Using the API

Every request needs the `X-API-Key` header with your `API_MASTER_KEY`. For scripts, n8n or agents, create separate keys with a limited role or session in the dashboard instead.

```bash
# Create a session
curl -X POST http://YOUR_SERVER_IP:2785/api/sessions \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_MASTER_KEY" \
  -d '{"name": "my-bot"}'

# Start the session and fetch the QR code (scan it with WhatsApp)
curl -X POST http://YOUR_SERVER_IP:2785/api/sessions/{sessionId}/start \
  -H "X-API-Key: YOUR_API_MASTER_KEY"
curl http://YOUR_SERVER_IP:2785/api/sessions/{sessionId}/qr \
  -H "X-API-Key: YOUR_API_MASTER_KEY"

# Send a message (chatId = number with country code, no + and no leading 0, plus @c.us)
curl -X POST http://YOUR_SERVER_IP:2785/api/sessions/{sessionId}/messages/send-text \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_MASTER_KEY" \
  -d '{"chatId": "491701234567@c.us", "text": "Hello from OpenWA!"}'
```

**Setup in an external tool** (e.g. a connector with a connection test):

| Field | Value |
|---|---|
| Base URL | `http://YOUR_SERVER_IP:2785/api` |
| Health check path | `/health` (public) or `/health/detailed` (also checks the key) |
| Authentication | API key in the `X-API-Key` header |
| OpenAPI URL (optional) | `http://YOUR_SERVER_IP:2785/api/docs-json`, only with `ENABLE_SWAGGER=true` |

> 🔔 Use a **dedicated test number**, not your main number. OpenWA uses unofficial WhatsApp clients, so there is always a risk of a ban (see the [upstream notes](https://github.com/rmyndharis/OpenWA#%EF%B8%8F-before-you-connect-a-number--please-read)).

---

## 🌐 Reverse proxy

Behind Nginx Proxy Manager you need **one** proxy host:

| Field | Value |
|---|---|
| Domain | `openwa.your-domain.tld` |
| Forward hostname | `openwa` |
| Forward port | `2785` |
| Websockets support | ✅ on (live updates in the dashboard use Socket.IO) |
| SSL | Let's Encrypt / your certificate, force HTTP→HTTPS |

> 🔒 The dashboard signs you in with a session cookie (`HttpOnly; SameSite=Strict`, upstream). Serve it over **HTTPS** and expose dashboard and API under the **same domain**. `CSP_UPGRADE_INSECURE_REQUESTS` then stays at its default `true`.

---

## 🔄 Updates

In the Portainer stack: **Update the stack** → **Re-pull image and redeploy**. Your data stays in the `openwa-data` volume.

The workflow `.github/workflows/docker-build-push.yml` checks **daily at 04:17 UTC** whether OpenWA has published a new release and then builds a new image automatically (amd64 and arm64). It carries the tags `latest`, the version number (e.g. `v0.40.0`) and `sha-…`. Your stack only pulls it on re-pull. Start the workflow manually under *Actions → Run workflow*, optionally with a specific upstream tag.

New versions can contain database migrations, which makes a rollback risky. Back up the `openwa-data` volume before updating. For reproducible deployments set `OPENWA_TAG` to a fixed version (or a `sha-…` tag) and change it deliberately.

---

## 🔨 Build your own image (optional)

Only needed if you want to work without ghcr.io. **Do not** start the build through Portainer: it takes longer than the proxy timeout (~100 s) and fails with **Error 524**. Build via SSH:

```bash
docker build https://github.com/rmyndharis/OpenWA.git#v0.40.0 -t openwa-api:local
```

Then set `image: openwa-api:local` in the stack. The dashboard is part of the image, so there is no second build.

---

## 🐛 Known issues & solutions

<details>
<summary>❌ <b>Dashboard stays blank, container is healthy</b></summary>

**Cause:** You open the dashboard over plain HTTP. In production mode the Content-Security-Policy `upgrade-insecure-requests` is on by default: the browser upgrades the scripts to `https://`, nothing answers there, and the page stays blank. The log shows a matching warning ("Dashboard: CSP upgrade-insecure-requests is ON …").

**Fix:** Set `CSP_UPGRADE_INSECURE_REQUESTS=false` in the Portainer stack, redeploy and hard-reload the page (Ctrl+F5). Or open the dashboard through the reverse proxy over HTTPS and leave the variable at `true`.
</details>

<details>
<summary>❌ <b>Container restarts in a loop: "Refusing to start in production: insecure or default value for API_MASTER_KEY (below the 32-character minimum)"</b></summary>

**Cause:** The `API_MASTER_KEY` is shorter than 32 characters or a placeholder (e.g. `dev-master-key`). OpenWA checks this at startup in production mode and exits, so the container keeps restarting.

**Fix:** Generate a new key, set it as `API_MASTER_KEY` in the Portainer stack and redeploy the stack:
```bash
openssl rand -hex 32
```
The `openwa-data` volume stays untouched.
</details>

<details>
<summary>❌ <b>Stack does not start: "API_MASTER_KEY fehlt"</b></summary>

**Cause:** The env variable is not set in the Portainer stack.

**Fix:** Add `API_MASTER_KEY` under *Environment variables* (at least 32 characters) and redeploy the stack.
</details>

<details>
<summary>❌ <b>401 Invalid API key</b></summary>

**Cause:** `API_MASTER_KEY` is empty, wrong, or the wrong header is used.

**Fix:**
```bash
# Check the key inside the running container
docker exec -it openwa env | grep API_MASTER_KEY

# Correct header in curl:
curl -H "X-API-Key: YOUR_KEY" http://YOUR_SERVER_IP:2785/api/health/detailed
```
</details>

<details>
<summary>❌ <b>/api/docs or /api/docs-json returns 404</b></summary>

**Cause:** Swagger is off by default in production mode.

**Fix:** Set `ENABLE_SWAGGER=true` in the stack and redeploy. The page shows the API schema without sign-in, so only enable it in trusted networks.
</details>

<details>
<summary>❌ <b>A tool's connection test reports 404 at the base URL</b></summary>

**Cause:** There is no endpoint at `http://IP:2785/api` itself. The tool needs a path to test.

**Fix:** Use `/health` (public) or `/health/detailed` (with `X-API-Key`) as the health check path.
</details>

<details>
<summary>❌ <b>A webhook to a LAN address is rejected</b></summary>

**Cause:** OpenWA blocks webhook targets in private address ranges (SSRF protection).

**Fix:** Add the host to `SSRF_ALLOWED_HOSTS`, comma-separated (e.g. `192.168.1.10,n8n`), and redeploy the stack.
</details>

<details>
<summary>❌ <b>Sessions are disconnected after a restart</b></summary>

**Cause:** Upstream only restarts saved sessions when `AUTO_START_SESSIONS` is on.

**Fix:** This compose file sets it to `true` by default. Check that you did not set it to `false` in the stack and that you use the current compose file.
</details>

<details>
<summary>❌ <b>Dashboard login fails although the key is correct</b></summary>

**Cause:** The browser does not store the session cookie. This happens with a domain that is not the API's site, with blocked third-party cookies, or with a `Secure` cookie over plain HTTP (upstream FAQ).

**Fix:** Serve dashboard and API under the same domain over **HTTPS** (see Reverse proxy).
</details>

<details>
<summary>❌ <b>Error 524 / timeout when building in Portainer</b></summary>

**Cause:** Cloudflare and other proxies drop HTTP connections after ~100 seconds.

**Fix:** Do not build in Portainer. Pull the prebuilt ghcr.io image or build via SSH (see above).
</details>

<details>
<summary>❌ <b>Old stack with <code>openwa-dashboard</code> (port 8085)</b></summary>

**Cause:** Earlier versions of this guide used a second dashboard image.

**Fix:** Switch the stack to the new compose file and remove the `openwa-dashboard` container and image. The `openwa-data` volume stays untouched, so sessions and data are preserved. The cron job `/opt/openwa-update.sh` is no longer needed.
</details>

---

## 🔌 Ports

| Service | Port | URL | Description |
|---|---|---|---|
| 🖥️ Dashboard | `2785` | `http://IP:2785/` | Web UI |
| 🤖 API | `2785` | `http://IP:2785/api` | REST API |
| 📖 Swagger | `2785` | `http://IP:2785/api/docs` | Interactive API docs (only with `ENABLE_SWAGGER=true`) |

---

## 🔗 Links

[![OpenWA Upstream](https://img.shields.io/badge/OpenWA-Upstream%20Repo-6366f1?style=flat-square&logo=github)](https://github.com/rmyndharis/OpenWA)
[![Issues](https://img.shields.io/badge/OpenWA-Issues-ef4444?style=flat-square&logo=github)](https://github.com/rmyndharis/OpenWA/issues)
[![Portainer Docs](https://img.shields.io/badge/Portainer-Documentation-13BEF9?style=flat-square&logo=portainer)](https://docs.portainer.io)
[![Docker Docs](https://img.shields.io/badge/Docker-Documentation-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com)

---

<div align="center">

**hAI · OpenWA in the LAN** — Self-hosted, open source, no cloud required 🏠

<sub>Created by <a href="https://github.com/jbkunama1">therealteacher</a> · Karlsruhe 🇩🇪 · <a href="README.md">Deutsche Version</a></sub>

</div>
