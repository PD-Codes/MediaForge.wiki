# Docker

> 🌐 [English](Docker) · **Deutsch**

Offizielles Image: **`ghcr.io/pd-codes/mediaforge:latest`** (Debian-basiert, inkl. FFmpeg, mpv, Xvfb und Patchright-Chromium für Captchas).

> [!WARNING]
> **NAS-Geräte (UGREEN, Synology):** Beide werden **unterstützt**, allerdings ist der Code **nicht** für diese beiden NAS-Plattformen **optimiert** (und wird es auch nicht) — mit **wiederkehrenden Problemen ist zu rechnen** (Docker-Rechte, Speicher-/DSM-Eigenheiten, der Captcha-Browser). Wir helfen gerne bei der **Installation**, optimieren MediaForge aber nicht für UGREEN oder Synology. Für einen möglichst reibungslosen Betrieb einen normalen Linux-, Windows- oder macOS-Docker-Host verwenden.

## docker-compose (empfohlen)

```yaml
services:
  mediaforge:
    container_name: mediaforge
    image: ghcr.io/pd-codes/mediaforge:latest
    ports:
      - "8080:8080"
    volumes:
      - ./Downloads:/app/Downloads          # Downloads auf dem Host
      - mediaforge-data:/home/mediaforge/.mediaforge  # Konfiguration & Datenbank
      - mediaforge-tmp:/tmp/mediaforge      # Arbeitsverzeichnis (siehe Hinweis unten)
    # Sicherheits-Härtung
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp:mode=1777,size=512m
      - /run:size=64m
    restart: unless-stopped

volumes:
  mediaforge-data:
  mediaforge-tmp:
```

> **Warum das zusätzliche `mediaforge-tmp`-Volume:** Das `/tmp`-tmpfs liegt im RAM, bleibt deshalb bewusst klein (512 MB) und enthält nur Kleinkram — Logdatei, Sockets, den Fallback für das Captcha-Browserprofil. Alles, was mehrere Gigabyte groß werden kann, wird stattdessen nach `/tmp/mediaforge` geschrieben: die Zwischendateien von yt-dlp/ffmpeg beim Download und Encoden sowie die HLS-Segmente des Players, die bei einem spulbaren Stream bis zum Sitzungsende die Segmente des kompletten Titels vorhalten (bis zu 8 gleichzeitige Sitzungen). Ohne das Volume landet all das im tmpfs, füllt den RAM und reißt neben dem Download auch Logging und Captcha-Browser mit. Plane für das Volume die größte Downloaddatei plus etwa die Quellgröße je gleichzeitigem Zuschauer ein.

> **Wichtig:** `./Downloads` vor dem ersten Start anlegen (`mkdir -p Downloads`) — sonst erstellt Docker den Ordner als `root` und es kommt zu Berechtigungsfehlern (der Container läuft als unprivilegierter Benutzer `mediaforge`).

## Ersteinrichtung

Beim ersten Start erscheint der **Setup-Token im Container-Log**:

```bash
docker compose logs -f mediaforge
# → http://<HostIP>:8080/setup?token=<token> öffnen
```

Alternativ das Admin-Konto direkt per Umgebungsvariablen anlegen (überspringt die Setup-Seite):

```yaml
    environment:
      MEDIAFORGE_WEB_ADMIN_USER: "admin"
      MEDIAFORGE_WEB_ADMIN_PASS: "changeme"
```

## Optionale Umgebungsvariablen

Alle Einstellungen sind über die WebUI konfigurierbar und werden in der Datenbank gespeichert (Volume `mediaforge-data`). Env-Variablen sind nur für die Erstkonfiguration/Automation nützlich:

```yaml
    environment:
      # SSO / OIDC (siehe Authentifizierung)
      MEDIAFORGE_WEB_SSO: "1"
      MEDIAFORGE_WEB_FORCE_SSO: "1"
      MEDIAFORGE_OIDC_ISSUER_URL: "https://keycloak.example.com/realms/myrealm"
      MEDIAFORGE_OIDC_CLIENT_ID: "mediaforge"
      MEDIAFORGE_OIDC_CLIENT_SECRET: "secret"
      # Reverse Proxy
      MEDIAFORGE_WEB_BASE_URL: "https://mediaforge.example.com"
```

## Technische Details

- Der Container startet `mediaforge -wP 8080 -wN -wH 0.0.0.0` hinter einem **Xvfb**-Display (`:99`) — nötig, damit der Captcha-Browser auch headless eine „echte“ Anzeige hat.
- Zeitzone/Locale sind auf `Europe/Berlin` / `de_DE.UTF-8` voreingestellt (per `TZ`/`LANG` überschreibbar) — realistische Werte verbessern die Captcha-Erfolgsrate.
- **Healthcheck** eingebaut: prüft alle 30 s, ob die WebUI antwortet.
- Download-Pfad im Container: `/app/Downloads` (per `MEDIAFORGE_DOWNLOAD_PATH` vorbelegt).

## Reverse Proxy (nginx, Traefik, …)

1. `MEDIAFORGE_WEB_BASE_URL` auf die öffentliche `https://`-URL setzen (oder in der UI unter Einstellungen) — damit werden korrekte absolute URLs erzeugt und Secure-Cookies aktiviert.
2. Beim OIDC-Provider `https://<domain>/oidc/callback` als Redirect-URI eintragen.
3. WebSocket-Support ist nicht nötig; normale HTTP-Proxy-Konfiguration reicht.

## Über ein VPN routen (Gluetun)

Manche Nutzer leiten den gesamten Traffic von MediaForge durch einen [Gluetun](https://github.com/qdm12/gluetun)-VPN-Container. MediaForge tritt dabei dem Netzwerk-Namespace von Gluetun bei und erbt dessen Kill-Switch — bricht der Tunnel ab, hat auch MediaForge keinen Internetzugriff mehr. Eine fertige Datei für beide Varianten liegt im Repository: **[`docker-compose.gluetun.yaml`](https://github.com/PD-Codes/MediaForge/blob/main/docker-compose.gluetun.yaml)**.

Für beide Varianten gelten dieselben zwei Regeln — und genau die sind die üblichen Stolpersteine:

1. **Der Port wird auf dem Gluetun-Container veröffentlicht, nicht auf `mediaforge`.** Ein Container, der dem Namespace eines anderen beitritt, darf kein eigenes `ports:` haben — Compose bricht sonst mit *„conflicting options: port publishing and the container type network mode"* ab. Also `8080` auf **gluetun** veröffentlichen.
2. **`FIREWALL_OUTBOUND_SUBNETS` muss dein LAN-Subnetz enthalten** (z. B. `192.168.1.0/24`). Sonst verwirft Gluetuns Firewall die Antwortpakete und die WebUI bleibt aus dem lokalen Netz unerreichbar — obwohl der Container läuft.

> Beim Start loggt MediaForge zusätzlich einen Hinweis, wenn es einen VPN-Namespace erkennt (ein `wg0`/`tun0`-artiges Interface), und erinnert an die Port- und Firewall-Subnetz-Einstellung — sichtbar via `docker compose logs mediaforge`. Das Image selbst muss nicht angepasst werden — der eingebaute Healthcheck (`http://localhost:8080/`) funktioniert weiterhin, weil `localhost` auf den geteilten Namespace zeigt.

### An ein bestehendes Gluetun anhängen (empfohlen)

Der häufigste Fall: Gluetun läuft bereits (in einem anderen Stack oder standalone) und du willst MediaForge nur darüber routen. Per Containername mit `network_mode: "container:gluetun"` anhängen — **keinen** zweiten `gluetun`-Service anlegen.

1. Am **bestehenden** gluetun-Container den MediaForge-Port veröffentlichen und dein LAN-Subnetz erlauben, dann gluetun neu erstellen:

   ```yaml
       ports:
         - "8080:8080"
       environment:
         FIREWALL_OUTBOUND_SUBNETS: "192.168.1.0/24"
   ```

2. MediaForge eigenständig starten und dem gluetun-Namespace per Name beitreten (`gluetun` durch den tatsächlichen Containernamen ersetzen). `container:<name>` referenziert einen Container auch über Compose-Projekte hinweg, hat aber **kein `depends_on`-Ordering** — wird gluetun neu erstellt, muss MediaForge danach neu gestartet werden, damit es dem neuen Namespace wieder beitritt.

   ```yaml
   services:
     mediaforge:
       container_name: mediaforge
       image: ghcr.io/pd-codes/mediaforge:latest
       network_mode: "container:gluetun"
       volumes:
         - ./Downloads:/app/Downloads
         - mediaforge-data:/home/mediaforge/.mediaforge
         - mediaforge-tmp:/tmp/mediaforge
       cap_drop:
         - ALL
       security_opt:
         - no-new-privileges:true
       read_only: true
       tmpfs:
         - /run:size=128m
         - /tmp:size=256m
       restart: unless-stopped

   volumes:
     mediaforge-data:
     mediaforge-tmp:
   ```

### Kompletter Stack (Gluetun + MediaForge zusammen)

Du betreibst Gluetun noch nicht? Lass Compose beide in einer Datei verwalten. Hier referenziert MediaForge den gluetun-**Service** mit `network_mode: "service:gluetun"` (funktioniert nur innerhalb derselben Datei) und kann per `depends_on: condition: service_healthy` auf ihn warten. Die `VPN_*` / `WIREGUARD_*`-Werte für deinen Anbieter eintragen — die genauen Variablennamen unterscheiden sich je Anbieter und sind im [Gluetun-Wiki](https://github.com/qdm12/gluetun-wiki) dokumentiert.

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    ports:
      - "8080:8080"                          # MediaForge-WebUI — wird HIER veröffentlicht
    environment:
      VPN_SERVICE_PROVIDER: "custom"
      VPN_TYPE: "wireguard"
      WIREGUARD_PRIVATE_KEY: "<dein-private-key>"
      WIREGUARD_ADDRESSES: "10.0.0.2/32"
      FIREWALL_OUTBOUND_SUBNETS: "192.168.1.0/24"   # dein LAN-Subnetz — ERFORDERLICH
      TZ: "Europe/Berlin"
    restart: unless-stopped

  mediaforge:
    container_name: mediaforge
    image: ghcr.io/pd-codes/mediaforge:latest
    network_mode: "service:gluetun"          # hier KEIN "ports:"!
    depends_on:
      gluetun:
        condition: service_healthy
    volumes:
      - ./Downloads:/app/Downloads
      - mediaforge-data:/home/mediaforge/.mediaforge
      - mediaforge-tmp:/tmp/mediaforge
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /run:size=128m
      - /tmp:size=256m
    restart: unless-stopped

volumes:
  mediaforge-data:
  mediaforge-tmp:
```

In [`docker-compose.gluetun.yaml`](https://github.com/PD-Codes/MediaForge/blob/main/docker-compose.gluetun.yaml) ist das Anhängen standardmäßig aktiv; dieser komplette Stack ist Option B am Ende.

## Update

```bash
docker compose pull
docker compose up -d
```

Konfiguration und Queue bleiben dank des `mediaforge-data`-Volumes erhalten.
