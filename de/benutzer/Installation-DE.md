# Installation

> 🌐 [English](Installation) · **Deutsch**

## Voraussetzungen

| Komponente | Anforderung |
|---|---|
| Python | ≥ 3.9 |
| FFmpeg | Muss installiert und im `PATH` verfügbar sein |
| Betriebssystem | Windows, macOS, Linux (oder [Docker](Docker-DE)) |

FFmpeg ist zwingend erforderlich — ohne FFmpeg funktionieren Downloads nicht. Unter Windows lädt die App `mpv.exe` bei Bedarf automatisch herunter; FFmpeg kann z. B. über `winget install Gyan.FFmpeg` installiert werden.

Beim ersten Start lädt die App außerdem automatisch einen Patchright-Chromium-Browser herunter. Dieser wird für das Lösen von Captchas benötigt (siehe [Download-System](Download-System-DE)).

> [!WARNING]
> **NAS-Geräte (UGREEN, Synology):** Beide werden **unterstützt**, allerdings ist der Code **nicht** für diese beiden NAS-Plattformen **optimiert** (und wird es auch nicht) — mit **wiederkehrenden Problemen ist zu rechnen**. Wir helfen gerne bei der **Installation**, optimieren MediaForge aber nicht für UGREEN oder Synology. Für einen möglichst reibungslosen Betrieb [Docker](Docker-DE) auf einem normalen Linux-, Windows- oder macOS-Host verwenden.

## Python installieren

Falls `python --version` keine Version `3.9` oder neuer anzeigt, zuerst Python installieren:

- **Windows:** `winget install Python.Python.3.12` — oder von [python.org](https://www.python.org/downloads/) herunterladen und im Installer **„Add python.exe to PATH“** anhaken.
- **macOS:** `brew install python` (über [Homebrew](https://brew.sh/)) oder der Installer von [python.org](https://www.python.org/downloads/macos/).
- **Linux:** über den Paketmanager, z. B. `sudo apt install python3 python3-pip` (Debian/Ubuntu), `sudo dnf install python3 python3-pip` (Fedora) oder `sudo pacman -S python python-pip` (Arch).

Überprüfen:

```bash
python --version    # oder: python3 --version
pip --version       # oder: pip3 --version
```

> Wird `python` unter Windows direkt nach der Installation „nicht gefunden“, das Terminal schließen und neu öffnen, damit der aktualisierte `PATH` geladen wird. Unter macOS/Linux ggf. `python3` / `pip3` verwenden.

## Installation über pip (empfohlen)

```bash
# Letztes stabiles Release
pip install mediaforge

# Update auf die neueste Version
pip install --upgrade mediaforge
```

## Entwicklungsversion (models-Branch)

```bash
pip install --upgrade "mediaforge @ git+https://github.com/PD-Codes/MediaForge.git@main"
```

Dev-Installationen zeigen in der UI eine Version wie `2.5.3-dev+abc1234` (Basisversion + Commit-Hash). Der eingebaute Update-Checker vergleicht bei Dev-Installationen den Commit-Hash mit dem neuesten Commit des `models`-Branches, bei Release-Installationen die Versionsnummer mit dem neuesten GitHub-Release.

## Starten

```bash
# Standard: WebUI auf http://localhost:8080, Browser öffnet automatisch
mediaforge

# Eigener Port
mediaforge -wP 9090

# Für LAN, Docker oder Reverse Proxy auf allen Interfaces lauschen
mediaforge -wH 0.0.0.0

# Kombiniert
mediaforge -wH 0.0.0.0 -wP 9090
```

### Alle Start-Parameter

| Flag | Beschreibung |
|---|---|
| `-wP` / `--web-port` | Port der Web-UI (Standard: `8080`) |
| `-wH` / `--web-host` | Host/IP zum Binden (Standard: `127.0.0.1`) |
| `-wN` / `--no-browser` | Browser beim Start nicht automatisch öffnen |
| `-d` / `--debug` | Debug-Logging aktivieren |

Mehr gibt es nicht — alle weiteren Einstellungen werden in der WebUI vorgenommen ([Konfiguration](Konfiguration-DE)).

> **Hinweis zur Sicherheit:** Wird ein anderer Host als `127.0.0.1` gebunden, ist die UI aus dem Netzwerk erreichbar. Die Authentifizierung ist standardmäßig aktiv; trotzdem sollte die Instanz nicht ungeschützt ins Internet exponiert werden ([Authentifizierung](Authentifizierung-DE)).

## Docker

Für Container-Deployment siehe die eigene Seite [Docker](Docker-DE).

## Datenverzeichnis

Alle Konfigurationsdaten, die SQLite-Datenbank und Hilfsdateien liegen unter `~/.mediaforge/`:

| Datei | Zweck |
|---|---|
| `mediaforge.db` | SQLite-Datenbank (Settings, Queue, Benutzer, …) |
| `.flask_secret` | Geheimer Schlüssel für Sessions & Settings-Verschlüsselung |
| `mediaforge.pid` | Instanz-Lock (Warnung bei Doppelstart) |
| `vapid_keys.json` | Automatisch erzeugte Web-Push-Schlüssel |
| `keyword_ids.json` | TMDB-Keyword-Export (nur bei aktivierter erweiterter Suche) |

## Nächster Schritt

→ [Erste Schritte](Erste-Schritte-DE): Setup-Token, Admin-Konto und der erste Download.
