# API-Referenz

> 🌐 [English](API-Reference) · **Deutsch**

Es gibt zwei API-Ebenen:

1. **Externe REST-API (`/api/v1/...`)** — für Skripte, Dashboards (z. B. Homepage/Homarr) und Drittsysteme. Authentifizierung per API-Key, kein Login nötig.
2. **Interne API (`/api/...`)** — wird von der WebUI verwendet, Session-basiert (Login erforderlich, teils Admin). Sie ist kein stabiler Vertrag, die wichtigsten Endpoints sind unten dennoch dokumentiert.

## Externe API v1

### Authentifizierung

API-Key im Header **`X-Api-Key`** mitsenden. Der Key wird beim ersten Start automatisch generiert und ist in *Einstellungen → API* einsehbar (dort auch neu generierbar).

```bash
curl -H "X-Api-Key: <key>" http://localhost:8080/api/v1/status
```

Fehlender/falscher Key → `401 Unauthorized`.

### Endpoints

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/v1/status` | Gesamtstatus: Version, Pause-Status, Queue-Zähler nach Status, aktuell laufender Download inkl. Live-Fortschritt (`episode_progress`: percent, phase, speed, bandwidth; `overall_progress_percent`) |
| GET | `/api/v1/queue` | Alle Queue-Einträge; Filter: `?status=queued|running|completed|partial|failed|cancelled` |
| GET | `/api/v1/queue/<id>` | Einzelner Queue-Eintrag (404 wenn unbekannt) |
| GET | `/api/v1/library` | Komplette Bibliothek (alle Pfade, Titel, Staffeln, Episoden, Größen) |
| GET | `/api/v1/library/series` | Nur Serien |
| GET | `/api/v1/library/movies` | Nur Filme |
| GET | `/api/v1/stats` | Download-Gesamtstatistiken |
| GET | `/api/v1/autosync` | Auto-Sync-Jobs — alle Jobs aller Benutzer (das interne `/api/autosync` ist auf den Aufrufer gefiltert) |
| GET | `/api/v1/history` | Download-Verlauf — alle Benutzer; Filter: `?status=`, `?limit=`, `?offset=` |
| GET | `/api/v1/upscale` | Upscale-Warteschlange: Einträge, Badge-Zähler und Fortschritt des laufenden Jobs |
| GET | `/api/v1/mediascan` | MediaScan (Plex/Jellyfin-Import): Lauf-Status und Anzahl der zwischengespeicherten Titel |
| GET | `/api/v1/uptime` | UpTime-Monitor: aktueller Status, Verfügbarkeit in % und mittlere Antwortzeit je Quelle |
| GET | `/api/v1/update-status` | Selbst-Update: Fortschritt eines laufenden Updates oder der Ruhezustand |

### Beispiel: Status

```json
{
  "version": "2.5.3",
  "paused": false,
  "queue": {"total": 12, "queued": 2, "running": 1, "completed": 8, "failed": 1, "cancelled": 0},
  "currently_running": {
    "id": 42, "title": "…", "current_episode": 3, "total_episodes": 12,
    "episode_progress": {"percent": 57, "phase": "download", "speed": "2.1x", "bandwidth": "8.4 MB/s", "active": true},
    "overall_progress_percent": 29
  }
}
```

## Interne API (Auswahl)

Alle internen Endpoints erfordern eine eingeloggte Session; POST/PUT/DELETE verlangen `Content-Type: application/json`. Mit *(Admin)* markierte zusätzlich die Admin-Rolle.

### Suche & Browse

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/search/sources` | Alle Inhaltsquellen, die eine Stichwortsuche gerade erreichen kann: die eingebauten plus die, die installierte Module registriert haben (`search.register_search_source`), je `{id, label, adult, thirdparty, enabled, css_class}`, dazu die gespeicherte `order` und `hide_disabled_in_search`. Aus dieser Liste fächert die WebUI die Suche auf, baut die Chips unter dem Suchfeld und die Zeilen in Einstellungen → Quellen — eine Modulquelle braucht also keine Frontend-Änderung. 18+-Quellen fehlen in einer altersbeschränkten Sitzung vollständig. |
| POST | `/api/search` | `{keyword, site}` — `site` ist eine beliebige `id` aus `/api/search/sources` (eingebaut: `aniworld`, `sto`, `filmpalast`, `megakino`, `hanime`; oder die eines Moduls). Eine 18+-Quelle antwortet einer beschränkten Sitzung mit 403 `age_limited`. |
| GET | `/api/series` / `/api/seasons` / `/api/episodes` | Serien-/Staffel-/Episodendaten zu einer URL. `/api/episodes` liefert zusätzlich `locations`: wo die bereits heruntergeladenen Dateien dieser Staffel liegen, je Ordner als `{root_label, folder, episodes}`, größter zuerst. `root_label` ist der Name des Custom Paths (leer = globaler Download-Ordner); der absolute `path` ist nur für Admins enthalten. |
| GET | `/api/providers` | Verfügbare Hoster/Sprachen einer Episode |
| GET | `/api/new-animes`, `/api/popular-animes`, `/api/new-series`, `/api/popular-series`, `/api/new-movies`, `/api/random` | Browse-Listen |
| GET | `/api/home-feed?adult=0\|1&limit=30` | Die komplette neue Startseite in einer Antwort: Zeilen (`new`/`popular`/`movies`, über alle drei entdoppelt), die Quellenliste mit Aktiv-/Fehlerstatus und welche Quellen ausgefallen sind. Enthält von Modulen registrierte Quellen. |
| GET | `/api/home-feed/personal` | Die persönlichen Zeilen des angemeldeten Benutzers: `continue`, `watchlist`, `library`, `upcoming`. Jede liefert im Zweifel eine leere Liste statt eines Fehlers. |
| GET | `/api/home-panels` | Die Knopfleiste der Startseite: ein Eintrag je Feld, das dieses Konto sehen darf, jeweils mit Zähler-Badge. Admin-Felder fehlen für Nicht-Admins. Enthält auch von Modulen registrierte Felder. |
| GET | `/api/home-panel/<id>` | Der Inhalt eines Feldes (Kennzahlen, Liste, Link). 403 bei einem Admin-Feld, 404 bei unbekanntem Feld; ein fehlgeschlagenes Feld antwortet 200 mit `error: true`. |
| GET | `/api/home-feed/sources` | Alle Quellen, die der Feed kennt (eingebaut + von Modulen registriert), plus das effektive Zeilen-Layout — ohne irgendetwas abzurufen. Grundlage für den Startseiten-Reiter. |
| GET | `/api/home-feed/row/<row>?adult=0\|1&limit=30` | Eine einzelne Entdecken-Zeile (`new`, `popular`, `movies`). Das ist, was die Startseite tatsächlich nutzt: eine langsame Quelle blockiert nicht mehr die ganze Seite, und Zeilen unterhalb des Falzes werden erst geladen, wenn man hinscrollt. Die zeilenübergreifende Entdopplung wandert dafür auf den Client. |
| GET | `/api/mediaplayer/users` | Die Benutzerliste des konfigurierten Jellyfin-/Plex-Servers für die Profilauswahl. Nur Namen. `{configured, server, users, linked}`. |
| GET | `/api/mediaplayer/image?path=…` | Bild-Proxy für den Medienserver, damit der Browser weder dessen Adresse noch dessen Token braucht. Nur serverrelative Pfade. |
| GET | `/api/home/wrapped?period=YYYY-MM` | Die Monatsrückblick-Karte: `watched` (vom verknüpften Jellyfin-/Plex-Benutzer, fehlt ohne Verknüpfung) und `downloaded` (immer MediaForges eigene Historie). |
| GET | `/api/home/onboarding` | Was dieser Instanz noch fehlt (Quellen, TMDB-Key, Bibliotheks-Scan, Module, Medienserver-Verknüpfung). Admin-Schritte entfallen für normale Konten. |
| GET | `/api/home/suggest?q=…` | Sofortvorschläge für die Suche, gruppiert in `library` und `watchlist`. Nur lokale Nachschlagevorgänge — kein Provider-Scrape pro Tastenanschlag. |
| POST | `/api/home/mode` | Aktiven Startseiten-Modus wechseln: `{mode, max_fsk, pin}`. Die Altersgrenze zu senken ist immer erlaubt; sie anzuheben braucht die Kindermodus-PIN, sofern eine gesetzt ist. Durchgesetzt wird die Grenze serverseitig im Feed, nie im Browser. |

### Queue

| Methode | Pfad | Beschreibung |
|---|---|---|
| POST | `/api/download` | Download-Auftrag anlegen |
| GET | `/api/queue` | Queue inkl. Fortschritt |
| POST | `/api/queue/pause` / `/api/queue/resume` | Globale Pause |
| POST | `/api/queue/<id>/cancel` / `restart` / `skip-episode` / `retry-episode` / `move` | Aktionen |
| DELETE | `/api/queue/<id>` / `/api/queue/completed` | Eintrag bzw. alle erledigten löschen |

### AutoSync

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET/POST | `/api/autosync` | Jobs auflisten / anlegen *(Anlegen: Admin)*; Body u. a. `language`, `provider`, `custom_path_id`, `episode_filter` (JSON), `movie_custom_path_id` |
| POST | `/api/autosync/site-search` | Titel zu Kandidaten-Serien auf AniWorld/serienstream.to auflösen (für „Zu Auto-Sync hinzufügen“ in der Bibliothek); Body `{title}`, liefert `results[]` mit `site`, `site_label`, `title`, `url`, `score` |
| PUT/DELETE | `/api/autosync/<id>` | Ändern (auch `episode_filter`, `movie_custom_path_id`, `group_name`) / löschen *(Admin)* |
| POST | `/api/autosync/<id>/sync`, `/api/autosync/sync-all` | Sofort synchronisieren |
| GET/POST | `/api/autosync/export`, `/api/autosync/import`, `/api/autosync/batch` | Sichern / Wiederherstellen / Mehrfach-Anlage. `batch`-Aktionen: `enable`, `disable`, `set_path`, `set_group` (+`group_name`), `remove_group`, `delete` |
| POST | `/api/autosync/group/rename` | Gruppe umbenennen; Body `{old, new}` — setzt `group_name` aller eigenen Jobs (Admin: aller) von `old` auf `new` |

### Kalender & Download-Verlauf

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/calendar` | Aggregierte Kalender-Events des Benutzers (AutoSync + optionale Seerr-/Mediathek-Überlagerungen). Liefert `events[]`, einen `watcher`-Statusblock (`active`, `is_scanning`, `last_sync`) und `meta` (`seerr_active`, `seerr_count`). Erfordert aktivierten Kalender + TMDB-Key. |
| GET | `/api/history` | Download-Verlauf; Query: `?search=`, `?status=all\|completed\|failed\|cancelled\|skipped`, `?source=all\|manual\|autosync\|seerr`, `?range=all\|1d\|7d\|30d`, `?limit=` (max 200), `?offset=`. Benutzer sehen eigene Einträge, Admins alle. Liefert `entries[]` + `total`. |
| GET | `/api/history/<id>` | Einzelner Verlaufseintrag (403, wenn nicht eigener und kein Admin) |
| GET | `/api/history/export` | Gefilterte Ansicht exportieren; `?format=csv\|json` plus dieselben Filter wie `/api/history` |
| POST | `/api/history/<id>/retry` | Fehlgeschlagene/abgebrochene Episode erneut einreihen |
| DELETE | `/api/history/<id>` | Einzelnen Eintrag löschen |
| POST | `/api/history/delete` | Mehrere Einträge löschen (Body `{ids: [...]}`) |
| POST | `/api/history/clear` | Verlauf leeren; Body kann `status`/`source`/`range`/`search` enthalten → nur gefilterte Teilmenge wird gelöscht (sonst alles; eigene Einträge, Admins alle) |

### Einstellungen *(Admin)*

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET/PUT | `/api/settings` | Allgemeine Einstellungen |
| GET/PUT | `/api/settings/sso`, `/api/settings/cineinfo`, `/api/settings/mediaplayer`, `/api/settings/mediascan`, `/api/settings/seerr`, `/api/settings/crunchyroll`, `/api/settings/dns` | Teilbereiche |
| GET/POST | `/api/settings/api-key`, `/api/settings/api-key/regenerate` | Externer API-Key |
| GET/POST | `/api/encoding/settings`, `/api/encoding/detect-hw` | Encoding |
| GET/POST | `/api/upscale/settings`, … | Upscaling (Settings lesen ist für alle erlaubt) |

### Crunchyroll

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET/PUT | `/api/settings/crunchyroll` | Einstellungen laden/speichern (Passwort nur schreibend; `clear_password: true` vergisst es) |
| POST | `/api/settings/crunchyroll/test` | Login prüfen → `{ok, mode, profile, premium}` |
| GET | `/api/settings/crunchyroll/profiles` | Konto-Profile für die Auswahl auflisten |
| GET | `/api/crunchyroll/availability?title=…` | Ob ein Titel auf Crunchyroll ist (Provider-Pill; 24 h Cache) |

Basiert auf `web/crunchyroll_service.py` — ein thread-sicherer Client-Cache (6 h Re-Login-TTL, verschlüsselte Session-Token-Datei, fehlertolerant) auf dem gebündelten Client `vendor/crunchyroll_api.py`. Der anonyme Modus braucht kein Konto; Watchlist/Profil und Premium-Prüfung erfordern einen Login. Der Kalender nutzt `get_simulcast_titles()` / `get_watchlist_titles()` (Crunchyroll weiß *welche* Anime; TMDB liefert die Termine). Videostreams sind DRM-geschützt und werden nie heruntergeladen.

### Bibliothek & Player

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/library` / `/api/library/status` / `/api/library/watcher` | Bestand & Scan-Status |
| POST | `/api/library/refresh` *(Admin)*, `/api/library/delete` *(Admin)*, `/api/library/rename` *(Admin)*, `/api/library/move` *(Admin)*, `/api/library/media_info` | Verwaltung |
| POST | `/api/stream/start` / `/api/stream/stop` | HLS-Transcode-Session starten/beenden (Bibliotheksdateien) |
| GET | `/api/stream/<token>/index.m3u8`, `/api/stream/<token>/segNNN.ts`, `/api/stream/<token>/status` | HLS-Auslieferung |
| POST | `/api/stream/start-source` | Episode direkt vom Provider per Transcode streamen; Body `{episode_url, provider, language, start_pos}` |
| POST | `/api/stream/start-proxy` / `/api/stream/close-proxy` | **Passthrough-Proxy**-Session für die native Provider-HLS starten/beenden (kein FFmpeg); liefert `{token, playlist_url, hls}` |
| GET | `/api/proxy/<token>/r/<b64url>` | Provider-Playlist (umgeschrieben) bzw. Segment/Key (durchgeleitet) proxen; leitet `Range` weiter. SSRF-geschützt (nur http/https, private/Loopback-Hosts blockiert) |
| POST/GET | `/api/progress/save`, `/api/progress/get`, `/api/progress/bulk` | Abspielfortschritt (**pro Benutzer**) |

### Syncplay & Web-Konsole

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/syncplay/config` | Ob ein Syncplay-Server konfiguriert ist |
| POST | `/api/syncplay/join` / `/api/syncplay/leave` | Raum betreten/verlassen (Server öffnet einen echten Syncplay-Client); Body `{room, username?}` |
| POST | `/api/syncplay/control` / `/api/syncplay/report` | Play/Pause/Seek senden; aktuelle Position melden (Heartbeat) |
| GET | `/api/syncplay/poll` | Maßgebliche Status-Events + Raum-Nutzerliste abfragen (`?session_id=&after=`) |
| GET | `/api/console` *(Admin)* | Schreibgeschützter Live-Konsolenpuffer; `?after=<seq>` für inkrementelles Polling (nur wenn Web-Konsole aktiviert) |

### Sonstiges

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/captcha/<queue_id>/screenshot` / `status`; POST `/api/captcha/<queue_id>/click` | Interaktive Captcha-Lösung |
| GET/POST | `/api/notif/settings`, `/api/notif/user-settings`, `/api/notif/admin-settings`, `/api/notif/test` | Benachrichtigungen |
| GET | `/api/seerr/requests`; POST `…/approve`, `…/decline`, `…/hide` | Seerr-Anfragen |
| GET/POST | `/api/update-check` | Update-Prüfung |
| GET/POST/DELETE | `/api/favourites` | Favoriten |
| GET/POST | `/api/user/preferences` | Aussehen pro Konto (`theme_pack`, `theme_mode`, `accent`) — Keys serverseitig per Whitelist, für Module über `db.register_ui_pref_key()` erweiterbar |
| GET | `/api/themes`; PUT `/api/themes/active` *(Admin)* | Installierte Theme-Packs / Instanz-Standard |
| GET | `/api/stats` | Statistiken — akzeptiert `?days=` (1–365, Standard 30) für die Verlaufsreihen |
| GET | `/api/stats/trends` | Nur die Diagramm-Reihen für ein `?days=`-Fenster (ohne Bibliotheks-Scan) |
| GET | `/api/media/duplicates` | Eine Seite Duplikat-Gruppen: `?page=&per_page=` (1–100, Standard 20) `&q=` plus Gesamt-Kennzahlen |
| GET | `/api/history/summary` | Kennzahlen + 30-Tage-Reihen für die aktiven Verlauf-Filter |
| GET | `/api/history/facets` | Im Verlauf vorkommende Provider und Sprachen für die Filter-Auswahl |
| GET | `/api/media/incomplete` | Eine Seite unvollständiger bzw. ignorierter Serien: `?view=incomplete\|ignored&page=&per_page=&q=` |
| GET | `/api/stats/queue`, `/api/stats/sync`, `/api/stats/general` | Einzelne Statistik-Abschnitte |
