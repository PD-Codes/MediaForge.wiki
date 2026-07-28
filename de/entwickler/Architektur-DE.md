# Architektur

> 🌐 [English](Architecture) · **Deutsch**

## Projektstruktur

```
src/mediaforge/
├── __main__.py / entry.py     # Einstieg: startet immer die WebUI
├── arguments.py               # CLI-Flags (-wP, -wH, -wN, -d)
├── config.py                  # Globale Konfiguration, HTTP-Session, Sprach-/URL-Patterns
├── env.py                     # Legacy-.env-Merge (nur falls Datei existiert)
├── logger.py                  # Logging-Setup
├── autodeps.py                # Auto-Download von Abhängigkeiten (Chromium, mpv, …)
├── providers.py               # Quellen-Registry (AniWorld, SerienStream, FilmPalast, MegaKino, hanime)
├── search.py                  # Suche + Browse-Listen (neue/beliebte Animes & Serien)
├── extractors/
│   └── provider/              # Ein Modul pro Video-Hoster (voe.py, vidoza.py, …)
├── models/
│   ├── aniworld_to/           # Series / Season / Episode für aniworld.to
│   ├── s_to/                  # Series / Season / Episode für serienstream.to
│   ├── filmpalast_to/         # Episode (Film) für filmpalast.to
│   └── common/                # Download-Logik: yt-dlp + FFmpeg, Fortschritt
├── playwright/
│   └── captcha.py             # Captcha-Erkennung & interaktive Lösung (Patchright-Chromium)
├── anime4k/                   # Upscaling (mpv/libplacebo) + mitgelieferte GLSL-Shader
└── web/
    ├── app.py                 # Flask-App: alle Routen, Worker, create_app()
    ├── auth.py                # Login, Setup, OIDC, Benutzerverwaltung, Rate-Limit
    ├── db.py                  # SQLite-Zugriff, Schema, Settings (inkl. Verschlüsselung)
    ├── notifications.py       # Web Push, Telegram, Discord, Pushover, ntfy, WhatsApp
    ├── transcoder.py          # HLS-Live-Transcoding für den Browser-Player
    ├── library_watcher.py     # watchdog-basierte Bibliotheksüberwachung
    ├── templates/             # Jinja2-Templates (eine Datei pro Seite)
    ├── static/                # CSS/JS (eine CSS/JS-Datei pro Seite) + PWA-Assets
    └── translations/          # Flask-Babel (de)
```

## Startablauf

1. `mediaforge` → `entry.mediaforge()`: Terminal-Titel, `ensure_patchright_chromium()` (lädt Chromium bei Bedarf), Argumente parsen.
2. `start_web_ui()` → `create_app()`:
   - Datenbank-Initialisierung (alle Tabellen, Migrationen)
   - Setup-Token-Generierung, falls kein Admin existiert
   - Einmalige `.env`-→-DB-Migration, dann Sync aller DB-Settings nach `os.environ`
   - DNS-Patch gemäß gespeicherter Einstellung
   - Start der Hintergrund-Worker (siehe unten)
3. Produktiv-Server: **Waitress** (16 Threads) mit sauberem Signal-Handling (Ctrl+C killt laufende FFmpeg-/Chromium-Subprozesse); im Debug-Modus Flask-Devserver.

## Hintergrund-Worker (Daemon-Threads)

| Worker | Aufgabe | Takt |
|---|---|---|
| Queue-Worker | Downloads sequenziell abarbeiten (mit Watchdog) | poll 3 s |
| AutoSync-Worker | Fällige Sync-Jobs ausführen | poll 10 s |
| Upscale-Worker | Anime4K-Aufträge abarbeiten | poll 4 s |
| Browse-Prefetch | Browse-Listen, Poster und TMDB-Daten vorwärmen | alle 15 min |
| Update-Checker | GitHub-Releases / models-Branch prüfen | alle 24 h |
| MediaScan-Scheduler | Plex/Jellyfin-Bestand neu laden | alle 24 h |
| TMDB-Keyword-Sync | Keyword-Export für erweiterte Suche laden | stündlich geprüft |
| TMDB-Cache-Eviction | Abgelaufene Cache-Einträge löschen | stündlich |
| Kalender-Watcher | TMDB-Termindaten für AutoSync-/Seerr-/Mediathek-Titel (zweisprachig) in `calendar_media`/`calendar_episodes` cachen | Poll 10 s, 1 Titel/Zyklus |
| Library-Watcher | Dateisystem-Events → partielle Rescans der betroffenen Titelordner | ereignisgesteuert |

### Library-Watcher vs. Statistiken

Früher hing beides an derselben Reaktion: Jedes Dateisystem-Event löste einen
kompletten Neu-Durchlauf des Bibliotheks-Roots aus (`iterdir` + `rglob` +
`stat` über jede Datei), direkt danach wurden die Statistiken komplett neu
berechnet. Bei einer großen Bibliothek hat das nach jedem fertigen Download die
Platte voll ausgelastet.

Die beiden Reaktionen sind jetzt getrennt:

* **Bibliothek** — `_lib_apply_partial()` leitet aus jedem geänderten Pfad den
  betroffenen Titelordner ab, liest nur diesen neu ein
  (`_lib_scan_base(..., only_folder=…)`, bzw. `only_loose=True` für Filmdateien
  direkt im Root) und ersetzt nur diese Einträge im Cache. Verschwundene Ordner
  werden entfernt. Ein Voll-Scan läuft nur noch als Fallback — wenn ein Pfad
  nicht zuordenbar ist, bei aktiver Sprachtrennung oder wenn noch kein
  brauchbarer Cache existiert.
* **Statistiken** — `_media_results()` rechnet träge beim Öffnen einer
  Statistik-Seite und höchstens einmal pro Minute
  (`_MEDIA_MEMO_MIN_INTERVAL`). Solange sich die Bibliothek laufend ändert,
  wird das vorherige Ergebnis ausgeliefert statt bei jedem Request neu zu
  rechnen.

Alle Worker sind über `_ensure_*`-Funktionen idempotent gestartet; im Flask-Debug-Modus nur im Reloader-Kindprozess (verhindert doppelte Downloads).

## Settings-System

Drei Schichten, die `create_app()` beim Start zusammenführt:

1. **DB (`app_settings`)** — führende Quelle, von der UI geschrieben (sensible Keys verschlüsselt, siehe [Datenbank](Datenbank-DE)).
2. **`os.environ`** — beim Start aus der DB befüllt (`_sync_db_settings_to_env`); ermöglicht, dass alter Code überall `os.environ.get("MEDIAFORGE_*")` nutzt.
3. **Legacy `.env`** — wird nur noch einmalig importiert (`_migrate_dotenv_to_db`, bewacht durch `env_migrated`-Flag).

## HTTP-Schicht

- **niquests** mit thread-lokalem Session-Pool (`GLOBAL_SESSION`), Standard-DNS über DoH (Google), per Einstellung umschaltbar (`rebuild_global_session`).
- **curl_cffi** (Chrome-Impersonation) als Fallback/Ergänzung beim Auflösen von Hoster-Redirects (Cloudflare-Umgehung).
- Verfügbarkeitserkennung: `is_source_unavailable()` erkennt 404/410/451 sowie typische „Video gelöscht“-Marker im HTML.

## Sicherheit (Web-Schicht)

- Auth-Decorator-Wrapping: Alle Routen außer Auth/Static/v1-API erhalten automatisch `login_required`; eine definierte Liste (`_admin_only`) erhält `admin_required`.
- CSRF: Formulare über Flask-WTF; JSON-APIs sind exempt, dafür wird `Content-Type: application/json` für POST/PUT/DELETE erzwungen.
- SSRF-Schutz: Benutzerkonfigurierte Server-URLs (Jellyfin/Plex/Seerr) werden gegen Cloud-Metadata-Endpoints und Link-Local-Netze validiert.
- Security-Header inkl. CSP auf jeder Antwort.

## Erweiterungspunkte für Drittanbieter-Module

Neben dem Settings-Karte/Sidebar-Plugin-System (`web/thirdparties/registry.py`,
vollständig dokumentiert in `.examples/thirdparties/README.md`) gibt es vier
Registries, mit denen ein Modul Teile der App erweitern kann, die älter sind
als dieses System — jede über die eigene `item_id` des Moduls verknüpft,
sodass `unregister_module()` sie beim Deaktivieren/Deinstallieren automatisch
mit aufräumt:

| Registry-Funktion | Wo | Fügt hinzu |
|---|---|---|
| `register_provider` | `providers.py` | Die URL-Muster + Scraper-Klassen einer neuen Content-Quelle, geprüft von `resolve_provider()` nach jeder eingebauten Seite |
| `register_search_source` | `search.py` | Den Suchleisten-/`/api/search`-Handler für die `site`-Id einer neuen Content-Quelle |
| `register_home_feed_source` | `home_feed.py` | Entdecken-Zeilen + Filter-Chip für eine neue Content-Quelle auf der neuen Startseite (`/api/home-feed`) |
| `register_hoster` | `extractors/__init__.py` | Einen neuen Video-Hoster, das externe Gegenstück zu einer Datei in `extractors/provider/` |
| `register_notification_channel` / `register_event_hook` | `web/thirdparties/registry.py` | Einen neuen Benachrichtigungskanal / eine Reaktion auf ein Lifecycle-Event (`on_completed`, `on_errors`, `on_autosync`, ...), beide ausgelöst von `web/notifications.py`s `notify_all()` |
| `register_site_mirrors` | `mirrors.py` | Eine Domain-Fallback-/Mirror-Liste für eine Content-Quelle, inkl. der Mirror-Bearbeitungskarte unter Settings → Sources, automatisch |
| `register_ui_pref_key` | `web/db.py` | Eine UI-Einstellung pro Benutzer, im Konto gespeichert (`user_ui_prefs`), gesichert über `/api/user/preferences` und in jede Seite als `window._USER_PREFS` gerendert — derselbe Mechanismus wie die Theme-/Dark-Light-/Akzent-Einstellungen des Kerns |
| `register_monitor_site` | `web/uptime_monitor.py` | Eine UpTime-Dashboard-Karte + Heartbeat-Tracking für eine Content-Quelle |

Der vollständige Vertrag inkl. Beispielen steht in den Abschnitten "Content
sources", "Hosters" und "Notification channels" / "Lifecycle event hooks" von
`.examples/thirdparties/README.md`.

## Datenfluss eines Downloads

```
UI (/api/download) ──> download_queue (SQLite)
                            │ claim_next_queued()
                            ▼
                      Queue-Worker
                            │ resolve_provider(url) → Episode-Klasse
                            ▼
                  episode.download()
                   │ provider_data → Extraktor (z. B. VOE) → Direktlink
                   │ ggf. Captcha (playwright/captcha.py, interaktiv via UI)
                   ▼
              yt-dlp + FFmpeg → .mkv gemäß Naming-Template
                            │
                            ▼
   Status (completed/partial/failed) → Notifications → Plex/Jellyfin-Refresh
                                          → optional Upscale-Queue
```
