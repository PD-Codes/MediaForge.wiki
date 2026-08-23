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
├── mirrors.py                 # Domain-Listen pro Seite + transparentes Host-Failover beim Ausgang
├── domain_resolver.py         # Ermittelt die aktive Domain von Seiten, die ihre wechseln (MegaKino)
├── search.py                  # Suche + Browse-Listen (neue/beliebte Animes & Serien)
├── extractors/
│   └── provider/              # Ein Modul pro Video-Hoster (voe.py, vidoza.py, …)
├── models/
│   ├── aniworld_to/           # Series / Season / Episode für aniworld.to
│   ├── s_to/                  # Series / Season / Episode für serienstream.to
│   ├── filmpalast_to/         # Episode (Film) für filmpalast.to
│   ├── megakino_to/           # Series / Season / Episode + Movie für megakino
│   ├── hanime_tv/             # Series / Season / Episode für hanime.tv (browserbasiert)
│   ├── direct_link/           # Direct Link: Probe, Resolver, Browser-Sniffing
│   └── common/                # Download-Logik: yt-dlp + FFmpeg, Fortschritt
├── playwright/
│   └── captcha.py             # Captcha-Erkennung & interaktive Lösung (Patchright-Chromium)
├── anime4k/                   # Upscaling (mpv/libplacebo) + mitgelieferte GLSL-Shader
└── web/
    ├── app.py                 # Flask-App: alle Routen, Worker, create_app()
    ├── auth.py                # Login, Setup, OIDC, Benutzerverwaltung, Rate-Limit
    ├── db/                    # SQLite-Zugriff, nach Domäne aufgeteilt (siehe Datenbank)
    ├── dbmigrate.py           # Versionierte Schema-Migrationen + Datenbank-Snapshots
    ├── audit.py               # Nur-Anhängen-Audit-Log in eigener audit.db
    ├── groups.py              # Berechtigungen + Bibliotheks-Bereich
    ├── rules.py               # Bedingte Download-Behandlung
    ├── langprofiles.py        # Sprach-Ausweichketten pro Titel
    ├── maintenance.py         # Zeitabhängige Worker-Grenzen
    ├── worker_registry.py     # Worker-Herzschläge
    ├── error_explain.py       # Rohfehler -> Ursache + nächster Schritt
    ├── diagnostics.py         # Bereinigtes Support-Paket
    ├── settings_profile.py    # Teilbarer Einstellungsexport ohne Geheimnisse
    ├── notifications.py       # Web Push, Telegram, Discord, Pushover, ntfy, WhatsApp
    ├── transcoder.py          # HLS-Live-Transcoding für den Browser-Player
    ├── library_watcher.py     # watchdog-basierte Bibliotheksüberwachung
    ├── library_aliases.py     # über TMDB aufgelöste Alternativnamen je Bibliotheksordner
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
| Encoding-Worker | Re-Encode-Aufträge abarbeiten; übergibt die noch nicht bearbeiteten Dateien an die Upscale-Warteschlange, wenn ein Eintrag scheitert | poll 4 s |
| Browse-Prefetch | Browse-Listen, Poster und TMDB-Daten vorwärmen | alle 15 min |
| Update-Checker | GitHub-Releases / models-Branch prüfen | alle 24 h |
| Auto-Update | Selbst-Update zum eingestellten Wochentag/Zeitpunkt ausführen, wenn aktiviert | poll 30 s |
| MediaScan-Scheduler | Plex/Jellyfin-Bestand neu laden | alle 24 h |
| TMDB-Keyword-Sync | Keyword-Export für erweiterte Suche laden | stündlich geprüft |
| TMDB-Cache-Eviction | Abgelaufene TMDB-/Provider-/Browse-Cache-Einträge löschen | stündlich |
| Bildcache-Aufräumung | Veraltete Einträge aus dem Image-Proxy-Cache entfernen; der Cache konvertierter eBooks läuft auf derselben Schleife mit | alle 24 h |
| Transcoder-Aufräumung | Untätige HLS-Sessions beenden, verwaiste Session-Verzeichnisse entfernen (startet beim Import von `transcoder.py`) | alle 60 s |
| UpTime-Monitor | Die konfigurierten Seiten prüfen und Heartbeats für das UpTime-Dashboard schreiben | Einstellung `uptime_interval`, Standard 300 s |
| devInfos-Monitor | Den devInfos-Server nach neuen Beiträgen abfragen (wartet, solange keine Server-URL gesetzt ist) | alle 300 s |
| Telemetrie-Client | Aufgelaufene Telemetrie-Events senden; ohne Einwilligung verlässt nichts das Gerät | warteschlangengesteuert |
| Kalender-Watcher | TMDB-Termindaten für AutoSync-/Seerr-/Mediathek-Titel (zweisprachig) in `calendar_media`/`calendar_episodes` cachen | Poll 10 s, 1 Titel/Zyklus |
| Library-Watcher | Dateisystem-Events → partielle Rescans der betroffenen Titelordner | ereignisgesteuert |
| Library-Auto-Rescan | Orte neu einlesen, deren Cache älter als das Rescan-Intervall ist — deckt ab, was der Watcher nicht sieht (Änderungen während MediaForge aus war, Netzlaufwerke) | Prüfung alle 15 min |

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
- **Domain-Failover** (`mirrors.py`): Jede Anfrage an eine bekannte Quellseite wird auf diejenige ihrer Domains umgeschrieben, die gerade erreichbar ist; der Gewinner wird 10 Minuten gemerkt. URLs außerhalb der Quellseiten (TMDB, Hoster, DoH) laufen unverändert durch. Nur `GLOBAL_SESSION` ist daran angeschlossen — eine eigene `niquests`-Session sieht nie einen Mirror.
- **Wechselnde Domains** (`domain_resolver.py`): Seiten, die neue Domains vergeben statt zwischen bekannten zu wechseln (MegaKino), bekommen ihre aktive Domain über `https://mediaforge.softarchiv.com/domains.json` ermittelt — im Speicher gecacht, in `app_settings` persistiert, im Hintergrund aktualisiert. Die Antwort wird in `mirrors.py` zum kanonischen Host dieser Seite; die mitgelieferten Domains bleiben dahinter stehen, damit gespeicherte URLs weiter aufgelöst werden. Lesen blockiert nie und lädt nie nach — `resolved_host()` läuft in `_load_mirrors()`, also auf dem Ausgangspfad. Opt-in pro Seite (`RESOLVABLE_SITES`), vor Verwendung validiert, abschaltbar mit `MEDIAFORGE_NO_DOMAIN_LOOKUP=1`.
- **curl_cffi** (Chrome-Impersonation) als Fallback/Ergänzung beim Auflösen von Hoster-Redirects (Cloudflare-Umgehung).
- Verfügbarkeitserkennung: `is_source_unavailable()` erkennt 404/410/451 sowie typische „Video gelöscht“-Marker im HTML.

## Sicherheit (Web-Schicht)

- Auth-Decorator-Wrapping: Alle Routen außer Auth/Static/v1-API erhalten automatisch `login_required`; eine definierte Liste (`_admin_only`) erhält `admin_required`.
- CSRF: Formulare über Flask-WTF; JSON-APIs sind exempt, dafür wird `Content-Type: application/json` für POST/PUT/DELETE erzwungen.
- SSRF-Schutz: Benutzerkonfigurierte Server-URLs (Jellyfin/Plex/Seerr) werden gegen Cloud-Metadata-Endpoints und Link-Local-Netze validiert.
- Security-Header inkl. CSP auf jeder Antwort.

## Erweiterungspunkte für Drittanbieter-Module

`register_thirdparty` (`web/thirdparties/registry.py`) registriert das Modul
selbst — Menüeintrag, Einstellungskarte, Dashboard-Widget, Aktivierungsschalter.
Darum herum liegen die Registries, mit denen ein Modul einzelne Teile der App
erweitert — jede über die eigene `item_id` des Moduls verknüpft, sodass
`unregister_module()` sie beim Deaktivieren/Deinstallieren automatisch mit
aufräumt:

| Registry-Funktion | Wo | Fügt hinzu |
|---|---|---|
| `register_thirdparty` | `web/thirdparties/registry.py` | Das Modul selbst: Menüeintrag, Einstellungskarte, Dashboard-Widget, `extra_settings`-Felder, Aktivierungsschalter. Die Karte landet unter **Modulmanager → Modul-Einstellungen**; nur `settings_host="notifications"`/`"monitoring"` bekommen zusätzlich einen eigenen Tab auf der jeweiligen Seite. Integrationen → Third Party ist nur noch für den Kern und rendert keine Modul-Karten |
| `register_provider` | `providers.py` | Die URL-Muster + Scraper-Klassen einer neuen Content-Quelle, geprüft von `resolve_provider()` nach jeder eingebauten Seite |
| `register_search_source` | `search.py` | Den Suchleisten-/`/api/search`-Handler für die `site`-Id einer neuen Content-Quelle. Optionales `media_types=` deklariert Filme/Serien/18+, damit eine Abfrage, die schon weiß, was sie sucht (die „Streams finden"-Suche bei Seerr), die Quelle überspringen kann; die Entsprechungen der eingebauten Quellen stehen in `web/source_policy.py` |
| `register_home_feed_source` | `home_feed.py` | Entdecken-Zeilen + Filter-Eintrag für eine neue Content-Quelle im Tab „Entdecken" der neuen Startseite (`/api/home-feed`) |
| `register_home_panel` | `home_panels.py` | Einen Knopf in der Panel-Leiste der Startseite, mit eigenem Panel und optionalem Zähler-Badge |
| `register_hoster` | `extractors/__init__.py` | Einen neuen Video-Hoster, das externe Gegenstück zu einer Datei in `extractors/provider/` |
| `register_site_mirrors` | `mirrors.py` | Eine Domain-Fallback-/Mirror-Liste für eine Content-Quelle, inkl. der Mirror-Bearbeitungskarte unter Settings → Sources, automatisch. Den primären Host über `mirrors.canonical_host(site_id)` auslesen (die Domain, mit der URLs aktuell gebaut werden), nicht über eine Konstante; `mirrors.shipped_canonical_host(site_id)` ist die registrierte. Beide unterscheiden sich nur bei einer Seite, deren Domain `domain_resolver.py` remote ermittelt — das ist Core-only und opt-in, also nie bei der eigenen Seite eines Moduls |
| `register_cineinfo_source` | `web/cineinfo/registry.py` | Eine Metadatenquelle neben TMDB |
| `register_subtitle_source` | `subtitle_sources.py` | Eine externe Untertitelquelle im Download-Pfad, neben der eingebauten OpenSubtitles-Abfrage |
| `register_monitor_site` | `web/uptime_monitor.py` | Eine UpTime-Dashboard-Karte + Heartbeat-Tracking für eine Content-Quelle |
| `register_notification_channel` | `web/thirdparties/registry.py` | Einen neuen Benachrichtigungskanal neben Telegram/Pushover/Discord/ntfy, ausgelöst von `web/notifications.py`s `notify_all()` |
| `register_event_hook` | `web/thirdparties/registry.py` | Eine Reaktion auf ein Lifecycle-Event (`on_completed`, `on_errors`, `on_autosync`, ...), ausgelöst an derselben Stelle |
| `register_background_worker` | `web/thirdparties/registry.py` | Einen Worker-Thread, der mit dem Modul startet und stoppt (und bei Einstellungsänderungen neu startet) |
| `register_backup_category` | `web/backup.py` | Die eigenen Tabellen des Moduls im Voll-/Auswahl-Backup |
| `register_sensitive_keys` | `web/db/settings.py` | Einstellungs-Keys, die verschlüsselt gespeichert werden |
| `register_ui_pref_key` | `web/db/ui_prefs.py` | Eine UI-Einstellung pro Benutzer, im Konto gespeichert (`user_ui_prefs`), gesichert über `/api/user/preferences` und in jede Seite als `window._USER_PREFS` gerendert — derselbe Mechanismus wie die Theme-/Dark-Light-/Akzent-Einstellungen des Kerns |

`register_restart_handler` (`web/restart.py`) existiert ebenfalls, gehört aber
**nicht** zu dieser API: Sie ist kerninterne Funktionalität und wird nur von
`web/app.py` aufgerufen.

Der vollständige Vertrag inkl. eines lauffähigen Beispiels pro Einstiegspunkt
steht unter [Modul-API](Modul-API-DE) und in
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
