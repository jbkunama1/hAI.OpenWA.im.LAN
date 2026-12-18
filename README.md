<div align="center">

<img src="https://raw.githubusercontent.com/jbkunama1/hAI.OpenWA.im.LAN/main/logo_OPENWA.LAN.png" alt="hAI OpenWA im LAN Logo" width="400"/>

# 🤖 hAI · OpenWA im LAN
### *WhatsApp API Gateway — lokal, ohne Cloud, ohne Traefik*

<br/>

[![based on](https://img.shields.io/badge/based%20on-OpenWA-6366f1?style=for-the-badge&logo=github)](https://github.com/rmyndharis/OpenWA)
[![docker](https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![portainer](https://img.shields.io/badge/Portainer-Stack-13BEF9?style=for-the-badge&logo=portainer&logoColor=white)](https://portainer.io)
[![ghcr.io](https://img.shields.io/badge/ghcr.io-image%20available-2496ED?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jbkunama1/hAI.OpenWA.im.LAN/pkgs/container/openwa-api)
[![license](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

[![Buy me a coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/highfish)

<br/>

> 💡 **Ein Container, ein Port: Dashboard und API laufen zusammen. Konfiguration komplett über die Env-Variablen deines Portainer-Stacks.**

</div>

---

## 📋 Inhaltsverzeichnis

- [🤔 Warum dieser Guide?](#-warum-dieser-guide)
- [✅ Voraussetzungen](#-voraussetzungen)
- [⚡ Schnellstart mit ghcr.io](#-schnellstart-mit-ghcrio)
- [🧪 API testen und Dashboard öffnen](#-api-testen-und-dashboard-öffnen)
- [🌐 Reverse Proxy](#-reverse-proxy)
- [🔄 Updates](#-updates)
- [🔨 Eigenes Image bauen (optional)](#-eigenes-image-bauen-optional)
- [🐛 Bekannte Probleme & Lösungen](#-bekannte-probleme--lösungen)
- [🔌 Ports](#-ports)

---

## 🤔 Warum dieser Guide?

Das offizielle [OpenWA-Repo](https://github.com/rmyndharis/OpenWA) ist auf Production mit **Traefik** ausgelegt. Wer OpenWA auf einem Heimserver, NAS oder Pi betreiben will, braucht ein fertiges Image und einen schlanken Stack.

Das Upstream-Image enthält das Dashboard bereits und liefert es auf **demselben Port** wie die API aus (`2785`). Es gibt deshalb:

- **kein separates Dashboard-Image** und keinen zweiten Container,
- **kein `VITE_API_URL`** (Build-Zeit-Variable, wird nur für ein getrennt gehostetes Dashboard gebraucht),
- **keine zwei Subdomains** — ein Proxy Host reicht.

Die Images baut ein GitHub-Workflow dieses Repos und legt sie in der GitHub Container Registry ab. Dein Stack zieht sie wie jedes andere Image.

---

## ✅ Voraussetzungen

```
🖥️  Server mit Docker & Docker Compose
📦  Portainer (optional — die Compose-Datei läuft auch direkt)
🌐  Externes Docker-Netzwerk
```

Netzwerk anlegen (falls noch nicht vorhanden):

```bash
docker network create highfishNetwork
```

---

## ⚡ Schnellstart mit ghcr.io

### 1. Key erzeugen

```bash
openssl rand -hex 32
```

> 🔑 Der Key muss **mindestens 32 Zeichen** lang sein. OpenWA startet im Produktionsmodus nicht mit einem kürzeren Key oder einem Platzhalter wie `dev-master-key`. `openssl rand -hex 32` liefert 64 Zeichen.

### 2. Stack in Portainer anlegen

Stacks → **Add stack** → **Web editor** (YAML unten einfügen) oder **Repository** (`https://github.com/jbkunama1/hAI.OpenWA.im.LAN`, Compose path `docker-compose.ghcr.yml`).

Unter **Environment variables** trägst du ein (Vorlage: [`.env.example`](.env.example), per „Load variables from .env file" ladbar):

| Variable | Pflicht | Standard | Bedeutung |
|---|---|---|---|
| `API_MASTER_KEY` | ✅ | — | Master-Key für API und Dashboard-Login, **mindestens 32 Zeichen**. Der Stack startet nicht ohne, der Container nicht mit einem zu kurzen Key. |
| `CSP_UPGRADE_INSECURE_REQUESTS` | | `true` | Bei Zugriff über reines HTTP (`http://IP:2785`) auf `false` setzen, sonst bleibt das Dashboard leer. Hinter einem HTTPS-Proxy auf `true` lassen. |
| `AUTO_START_SESSIONS` | | `true` | Sessions nach einem Neustart automatisch wieder starten. Nur bei einer einzelnen Instanz sinnvoll. |
| `ENABLE_SWAGGER` | | `false` | `true` schaltet die Swagger-UI unter `/api/docs` und die OpenAPI-Beschreibung unter `/api/docs-json` frei. Sie zeigen das API-Schema ohne Anmeldung. |
| `SSRF_ALLOWED_HOSTS` | | leer | Hosts oder IPs im LAN, an die Webhooks gehen dürfen, kommagetrennt (z. B. `192.168.1.10,n8n`). Private Adressen blockiert OpenWA sonst. |
| `API_KEY_PEPPER` | | leer | Nur **vor dem allerersten Start** setzen. Später gesetzt oder geändert sperrt er alle vorhandenen Keys aus. |
| `OPENWA_PORT` | | `2785` | Host-Port für Dashboard und API |
| `OPENWA_TAG` | | `latest` | Image-Tag, z. B. `v0.40.0` oder ein `sha-…`-Tag zum Festpinnen |
| `LOG_LEVEL` | | `info` | Log-Level |

Der Inhalt von `docker-compose.ghcr.yml`:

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

## 🧪 API testen und Dashboard öffnen

```bash
# 🟢 Health Check (öffentlich — kein Key erforderlich)
curl -i http://DEINE_SERVER_IP:2785/api/health

# 🔐 Authentifizierter Endpoint (Key erforderlich)
curl -i http://DEINE_SERVER_IP:2785/api/health/detailed \
  -H "X-API-Key: DEIN_API_MASTER_KEY"
```

```
🖥️  Dashboard:  http://DEINE_SERVER_IP:2785/
📖  Swagger:    http://DEINE_SERVER_IP:2785/api/docs   (nur mit ENABLE_SWAGGER=true)
🔑  Login:      API_MASTER_KEY
```

Eine API-URL musst du im Dashboard nicht eintragen: Es spricht die API auf der eigenen Origin an.

> ⚠️ Rufst du das Dashboard direkt über `http://` auf, setze vorher `CSP_UPGRADE_INSECURE_REQUESTS=false` im Stack. Sonst stuft der Browser die Skripte auf `https://` hoch und die Seite bleibt leer.

### API nutzen

Jeder Aufruf braucht den Header `X-API-Key` mit deinem `API_MASTER_KEY`. Für Skripte, n8n oder Agenten legst du im Dashboard besser eigene Keys mit begrenzter Rolle oder Session an.

```bash
# Session anlegen
curl -X POST http://DEINE_SERVER_IP:2785/api/sessions \
  -H "Content-Type: application/json" -H "X-API-Key: DEIN_API_MASTER_KEY" \
  -d '{"name": "my-bot"}'

# Session starten und QR-Code holen (mit WhatsApp scannen)
curl -X POST http://DEINE_SERVER_IP:2785/api/sessions/{sessionId}/start \
  -H "X-API-Key: DEIN_API_MASTER_KEY"
curl http://DEINE_SERVER_IP:2785/api/sessions/{sessionId}/qr \
  -H "X-API-Key: DEIN_API_MASTER_KEY"

# Nachricht senden (chatId = Nummer mit Landesvorwahl, ohne + und führende 0, plus @c.us)
curl -X POST http://DEINE_SERVER_IP:2785/api/sessions/{sessionId}/messages/send-text \
  -H "Content-Type: application/json" -H "X-API-Key: DEIN_API_MASTER_KEY" \
  -d '{"chatId": "491701234567@c.us", "text": "Hallo von OpenWA!"}'
```

**Einrichtung in einem externen Tool** (z. B. Konnektor mit Verbindungstest):

| Feld | Wert |
|---|---|
| Basis-URL | `http://DEINE_SERVER_IP:2785/api` |
| Health-Check-Pfad | `/health` (öffentlich) oder `/health/detailed` (prüft zusätzlich den Key) |
| Authentifizierung | API-Key im Header `X-API-Key` |
| OpenAPI-URL (optional) | `http://DEINE_SERVER_IP:2785/api/docs-json`, nur mit `ENABLE_SWAGGER=true` |

> 🔔 Verwende eine **eigene Testnummer**, nicht deine Hauptnummer. OpenWA nutzt inoffizielle WhatsApp-Clients, ein Sperrrisiko besteht immer (siehe [Upstream-Hinweise](https://github.com/rmyndharis/OpenWA#%EF%B8%8F-before-you-connect-a-number--please-read)).

---

## 🌐 Reverse Proxy

Hinter dem Nginx Proxy Manager brauchst du **einen** Proxy Host:

| Feld | Wert |
|---|---|
| Domain | `openwa.deine-domain.tld` |
| Forward Hostname | `openwa` |
| Forward Port | `2785` |
| Websockets Support | ✅ an (Live-Updates im Dashboard laufen über Socket.IO) |
| SSL | Let's Encrypt / dein Zertifikat, HTTP→HTTPS erzwingen |

> 🔒 Das Dashboard meldet dich über ein Session-Cookie an (`HttpOnly; SameSite=Strict`, Upstream). Betreibe es deshalb über **HTTPS** und biete Dashboard und API unter **derselben Domain** an. `CSP_UPGRADE_INSECURE_REQUESTS` bleibt dann auf dem Standard `true`.

---

## 🔄 Updates

Im Portainer-Stack: **Update the stack** → **Re-pull image and redeploy**. Die Daten bleiben im Volume `openwa-data`.

Der Workflow `.github/workflows/docker-build-push.yml` prüft **täglich um 04:17 UTC**, ob OpenWA einen neuen Release veröffentlicht hat, und baut dann automatisch ein neues Image (amd64 und arm64). Es trägt die Tags `latest`, die Versionsnummer (z. B. `v0.40.0`) und `sha-…`. Dein Stack zieht es erst beim Re-pull. Manuell startest du den Workflow unter *Actions → Run workflow*, optional mit einem bestimmten Upstream-Tag.

Neue Versionen können Datenbank-Migrationen enthalten, ein Rollback ist dann heikel. Sichere vor einem Update das Volume `openwa-data`. Wer reproduzierbar bleiben will, setzt `OPENWA_TAG` auf eine feste Version (oder einen `sha-…`-Tag) und ändert sie bewusst.

---

## 🔨 Eigenes Image bauen (optional)

Nur nötig, wenn du ohne ghcr.io arbeiten willst. Den Build **nicht über Portainer** starten: Er dauert länger als das Proxy-Timeout (~100 s) und endet mit **Error 524**. Per SSH bauen:

```bash
docker build https://github.com/rmyndharis/OpenWA.git#v0.40.0 -t openwa-api:local
```

Danach im Stack `image: openwa-api:local` eintragen. Das Dashboard ist im Image enthalten, ein zweiter Build entfällt.

---

## 🐛 Bekannte Probleme & Lösungen

<details>
<summary>❌ <b>Dashboard bleibt leer, Container ist healthy</b></summary>

**Ursache:** Du rufst das Dashboard über reines HTTP auf. Im Produktionsmodus ist die Content-Security-Policy `upgrade-insecure-requests` standardmäßig an: Der Browser stuft die Skripte auf `https://` hoch, dort antwortet nichts, und die Seite bleibt leer. Im Log steht dazu eine Warnung („Dashboard: CSP upgrade-insecure-requests is ON …").

**Lösung:** Im Portainer-Stack `CSP_UPGRADE_INSECURE_REQUESTS=false` setzen, neu deployen und die Seite hart neu laden (Strg+F5). Oder das Dashboard über den Reverse Proxy mit HTTPS aufrufen und die Variable auf `true` lassen.
</details>

<details>
<summary>❌ <b>Container startet in Dauerschleife: „Refusing to start in production: insecure or default value for API_MASTER_KEY (below the 32-character minimum)"</b></summary>

**Ursache:** Der `API_MASTER_KEY` ist kürzer als 32 Zeichen oder ein Platzhalter (z. B. `dev-master-key`). OpenWA prüft das im Produktionsmodus beim Start und bricht ab, der Container startet daraufhin immer wieder neu.

**Lösung:** Einen neuen Key erzeugen und im Portainer-Stack als `API_MASTER_KEY` setzen, dann den Stack neu deployen:
```bash
openssl rand -hex 32
```
Das Volume `openwa-data` bleibt unverändert.
</details>

<details>
<summary>❌ <b>Stack startet nicht: „API_MASTER_KEY fehlt"</b></summary>

**Ursache:** Die Env-Variable ist im Portainer-Stack nicht gesetzt.

**Lösung:** Unter *Environment variables* `API_MASTER_KEY` anlegen (mindestens 32 Zeichen) und den Stack neu deployen.
</details>

<details>
<summary>❌ <b>401 Invalid API key</b></summary>

**Ursache:** `API_MASTER_KEY` ist leer, falsch oder der falsche Header wird verwendet.

**Lösung:**
```bash
# Key im laufenden Container prüfen
docker exec -it openwa env | grep API_MASTER_KEY

# Korrekter Header in curl:
curl -H "X-API-Key: DEIN_KEY" http://DEINE_SERVER_IP:2785/api/health/detailed
```
</details>

<details>
<summary>❌ <b>/api/docs oder /api/docs-json liefert 404</b></summary>

**Ursache:** Swagger ist im Produktionsmodus standardmäßig aus.

**Lösung:** `ENABLE_SWAGGER=true` im Stack setzen und neu deployen. Die Seite zeigt das API-Schema ohne Anmeldung, schalte sie nur in vertrauenswürdigen Netzen frei.
</details>

<details>
<summary>❌ <b>Verbindungstest eines Tools meldet 404 an der Basis-URL</b></summary>

**Ursache:** Unter `http://IP:2785/api` selbst gibt es keinen Endpunkt. Das Tool braucht einen Pfad zum Testen.

**Lösung:** Als Health-Check-Pfad `/health` (öffentlich) oder `/health/detailed` (mit `X-API-Key`) eintragen.
</details>

<details>
<summary>❌ <b>Webhook an eine LAN-Adresse wird abgelehnt</b></summary>

**Ursache:** OpenWA blockiert Webhook-Ziele in privaten Adressbereichen (SSRF-Schutz).

**Lösung:** Den Host in `SSRF_ALLOWED_HOSTS` eintragen, kommagetrennt (z. B. `192.168.1.10,n8n`), und den Stack neu deployen.
</details>

<details>
<summary>❌ <b>Sessions sind nach einem Neustart getrennt</b></summary>

**Ursache:** Upstream startet gespeicherte Sessions nur, wenn `AUTO_START_SESSIONS` an ist.

**Lösung:** In dieser Compose-Datei ist sie standardmäßig `true`. Prüfe, dass du sie im Stack nicht auf `false` gesetzt hast, und dass du die aktuelle Compose-Datei nutzt.
</details>

<details>
<summary>❌ <b>Dashboard-Login klappt nicht, obwohl der Key stimmt</b></summary>

**Ursache:** Der Browser speichert das Session-Cookie nicht. Das passiert bei einer Domain, die nicht zur API gehört, bei blockierten Drittanbieter-Cookies oder bei einem `Secure`-Cookie über reines HTTP (Upstream-FAQ).

**Lösung:** Dashboard und API über dieselbe Domain per **HTTPS** ausliefern (siehe Reverse Proxy).
</details>

<details>
<summary>❌ <b>Error 524 / Timeout beim Build in Portainer</b></summary>

**Ursache:** Cloudflare und andere Proxies trennen HTTP-Verbindungen nach ~100 Sekunden.

**Lösung:** Nicht in Portainer bauen. Das fertige ghcr.io-Image ziehen oder per SSH bauen (siehe oben).
</details>

<details>
<summary>❌ <b>Alter Stack mit <code>openwa-dashboard</code> (Port 8085)</b></summary>

**Ursache:** Frühere Versionen dieses Guides nutzten ein zweites Dashboard-Image.

**Lösung:** Stack auf die neue Compose-Datei umstellen, den Container `openwa-dashboard` und das Image `openwa-dashboard` entfernen. Das Volume `openwa-data` bleibt unverändert, Sessions und Daten bleiben erhalten. Der Cron-Job `/opt/openwa-update.sh` wird nicht mehr gebraucht.
</details>

---

## 🔌 Ports

| Service | Port | URL | Beschreibung |
|---|---|---|---|
| 🖥️ Dashboard | `2785` | `http://IP:2785/` | Web-UI |
| 🤖 API | `2785` | `http://IP:2785/api` | REST API |
| 📖 Swagger | `2785` | `http://IP:2785/api/docs` | Interaktive API-Doku (nur mit `ENABLE_SWAGGER=true`) |

---

## 🔗 Links

[![OpenWA Upstream](https://img.shields.io/badge/OpenWA-Upstream%20Repo-6366f1?style=flat-square&logo=github)](https://github.com/rmyndharis/OpenWA)
[![Issues](https://img.shields.io/badge/OpenWA-Issues-ef4444?style=flat-square&logo=github)](https://github.com/rmyndharis/OpenWA/issues)
[![Portainer Docs](https://img.shields.io/badge/Portainer-Dokumentation-13BEF9?style=flat-square&logo=portainer)](https://docs.portainer.io)
[![Docker Docs](https://img.shields.io/badge/Docker-Dokumentation-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com)

---

<div align="center">

**hAI · OpenWA im LAN** — Self-hosted, Open Source, kein Cloud-Zwang 🏠

<sub>Erstellt von <a href="https://github.com/jbkunama1">therealteacher</a> · Karlsruhe 🇩🇪 · <a href="README_EN.md">English version</a></sub>

</div>
