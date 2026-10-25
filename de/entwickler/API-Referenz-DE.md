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
| GET | `/api/v1/autosync` | Auto-Sync-Jobs — alle Jobs aller Benutzer (das interne `/api/autosync` ist auf den Aufrufer gefiltert). Jeder Job trägt `running` (läuft gerade) und `queued` (wartet auf einen Platz für manuelle Syncs) |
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

Request-Bodys sind auf **16 MB** begrenzt; größere werden mit `413` und `{"error": "request body too large"}` abgewiesen, bevor sie gelesen werden. Einzige Ausnahme ist der Backup-Upload (`/api/backup/preview`, `/api/backup/import`) mit bis zu 129 MB (ein 64-MB-Backup, JSON-escaped). Antworten werden gzip-komprimiert, wenn der Client das annimmt.

### Suche & Browse

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/search/sources` | Alle Inhaltsquellen, die eine Stichwortsuche gerade erreichen kann: die eingebauten plus die, die installierte Module registriert haben (`search.register_search_source`), je `{id, label, adult, thirdparty, enabled, css_class, media_types}`, dazu die gespeicherte `order` und `hide_disabled_in_search`. Aus dieser Liste fächert die WebUI die Suche auf, baut die Chips unter dem Suchfeld und die Zeilen in Einstellungen → Quellen — eine Modulquelle braucht also keine Frontend-Änderung. 18+-Quellen fehlen in einer altersbeschränkten Sitzung vollständig. `media_types` ist eine Liste aus `"movies"`/`"series"`/`"adult"` — das, was ein Modul über `register_search_source(..., media_types=…)` deklariert hat, bzw. `BUILTIN_SOURCE_MEDIA_TYPES` aus `web/source_policy.py` bei eingebauten Quellen; ohne Angabe gelten Filme und Serien. Eine Abfrage, die schon weiß, was sie sucht (die „Streams finden"-Suche der Seerr-Seite), überspringt damit Quellen, die es gar nicht haben können. |
| POST | `/api/search` | `{keyword, site}` — `site` ist eine beliebige `id` aus `/api/search/sources` (eingebaut: `aniworld`, `sto`, `filmpalast`, `megakino`, `hanime`; oder die eines Moduls). Eine 18+-Quelle antwortet einer beschränkten Sitzung mit 403 `age_limited`. Eine unbekannte `site` — oder eine Quelle mit `searchable: false` (ein Modul, das nur einen Provider registriert hat, keine Suchfunktion) — liefert eine leere Trefferliste; sie wird nie stillschweigend mit den Treffern einer anderen Seite beantwortet. |
| GET | `/api/series` / `/api/seasons` / `/api/episodes` | Serien-/Staffel-/Episodendaten zu einer URL. `/api/episodes` liefert zusätzlich `locations`: wo die bereits heruntergeladenen Dateien dieser Staffel liegen, je Ordner als `{root_label, folder, episodes}`, größter zuerst. `root_label` ist der Name des Custom Paths (leer = globaler Download-Ordner); der absolute `path` ist nur für Admins enthalten. |
| GET | `/api/providers` | Verfügbare Hoster/Sprachen einer Episode, als `{Sprach-Label: [Hoster, ...]}`. Gebaut aus dem `provider_data` der Episode: Ein `(Audio, Subtitles)`-Tupel-Key wird über die Sprach-Maps in ein Label übersetzt, ein einfacher **String**-Key wird als das Label genommen, das er schon ist — ein Modul darf also `{"German Dub": {"VOE": url}}` schreiben, ohne die Enums anzufassen. |
| GET | `/api/new-animes`, `/api/popular-animes`, `/api/new-series`, `/api/popular-series`, `/api/new-movies`, `/api/random` | Browse-Listen |
| GET | `/api/home-feed?adult=0\|1&limit=30&pool=0\|1` | Die komplette neue Startseite in einer Antwort: Zeilen (`new`/`popular`/`movies`, über alle drei entdoppelt), die Quellenliste mit Aktiv-/Fehlerstatus und welche Quellen ausgefallen sind. Enthält von Modulen registrierte Quellen. Mit `pool=1` baut der Server einen Reservevorrat von bis zu `limit*4` Karten (harte Grenze 150) statt genau `limit`, und die Antwort trägt ein `limit`-Feld auf oberster Ebene, das sagt, wie viele davon der Client *anzeigen* soll. Ohne den Parameter bleibt das Verhalten unverändert — die Vorschau im Startseiten-Reiter verlässt sich darauf. |
| GET | `/api/home-feed/personal` | Die persönlichen Zeilen des angemeldeten Benutzers: `continue`, `watchlist`, `library`, `upcoming`. Jede liefert im Zweifel eine leere Liste statt eines Fehlers. |
| GET | `/api/home-feed/foryou[?refresh=1]` | Die Zeile „Könnte dir gefallen" samt Hero — die einzige Startseiten-Zeile aus Titeln, die die Bibliothek **nicht** enthält. Kandidaten sind TMDBs eigene `recommendations`, gelesen aus den bereits vorhandenen `tmdb_cache`-Einträgen der vorhandenen Titel, abzüglich allem, was schon da ist; `score` ist die Anzahl der Bibliothekstitel, die auf denselben Kandidaten zeigen, `vote_average` entscheidet Gleichstände. Antwort: `{configured, items, hero, generated_at, has_sources}`; ein Item ist `{tmdb_id, title, poster_url, vote_average, score, reason_seeds, genre, media_type}`, ein Hero-Eintrag zusätzlich `{overview, backdrop_url, genres, year, reason}`. Nur die obersten 5 (die Heroes) bekommen eine vollständige TMDB-Detailabfrage, 24 h gecacht. **Ohne TMDB-API-Key lautet die Antwort `{"configured": false}` und es geht nichts ins Netz** — die Oberfläche zeigt dann statt der Zeile einen Einrichtungshinweis. Das Ergebnis wird **6 h pro Konto** gemerkt; `?refresh=1` umgeht den Memo (der *Neu mischen*-Knopf). |
| GET | `/api/home-panels` | Die Knopfleiste der Startseite: ein Eintrag je Feld, das dieses Konto sehen darf, jeweils mit Zähler-Badge. Admin-Felder fehlen für Nicht-Admins. Enthält auch von Modulen registrierte Felder. |
| GET | `/api/home-panel/<id>` | Der Inhalt eines Feldes (Kennzahlen, Liste, Link). 403 bei einem Admin-Feld, 404 bei unbekanntem Feld; ein fehlgeschlagenes Feld antwortet 200 mit `error: true`. |
| GET | `/api/home-feed/sources` | Alle Quellen, die der Feed kennt (eingebaut + von Modulen registriert), plus das effektive Zeilen-Layout — ohne irgendetwas abzurufen. Grundlage für den Startseiten-Reiter. |
| GET | `/api/home-feed/row/<row>?adult=0\|1&limit=30&pool=0\|1` | Eine einzelne Entdecken-Zeile (`new`, `popular`, `movies`). Das ist, was die Startseite tatsächlich nutzt: eine langsame Quelle blockiert nicht mehr die ganze Seite, und Zeilen unterhalb des Falzes werden erst geladen, wenn man hinscrollt. Die zeilenübergreifende Entdopplung wandert dafür auf den Client. Nimmt dasselbe `pool=1` wie `/api/home-feed`, und die Startseite übergibt es: Eine Quelle in der Quellen-Auswahlliste abzuwählen verkürzt die Zeile dann nicht mehr — die Karten hinter dem Schnitt rücken nach. Die Startseite löst außerdem die CineInfo-/TMDB-Angaben der zurückgehaltenen Karten in Hintergrund-Stapeln auf, damit ein Filterwechsel fertige statt leerer Karten nachrücken lässt. |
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
| GET | `/api/queue` | Queue inkl. Fortschritt. Die Zeilen enthalten keine `episodes`-Liste mehr (dafür `total_episodes`/`current_episode`; `/api/v1/queue` liefert sie weiterhin). Die Antwort trägt ein `ETag`: Ein Poll mit `If-None-Match` bekommt ein leeres `304`, solange sich nichts geändert hat |
| GET | `/api/queue/badge` | Leichter Badge-Poll: `badge` (Anzahl aktiv), `queued`, `urls` (für Nicht-Admins nur eigene Serien), `running`, `ffmpeg_progress`, `paused`, dazu `encoding` und `upscale` (Anzahl wartend + laufend) — die Seitenleiste braucht so einen Poll statt drei. |
| POST | `/api/queue/pause` / `/api/queue/resume` | Globale Pause |
| POST | `/api/queue/<id>/cancel` / `restart` / `skip-episode` / `retry-episode` / `move` | Aktionen |
| DELETE | `/api/queue/<id>` / `/api/queue/completed` | Eintrag bzw. alle erledigten löschen |
| POST | `/api/autosync/<id>/dry-run` | Was der Job jetzt täte: Episoden online/lokal, was pro Sprache eingereiht würde, was übersprungen wurde. Schreibt nichts — weder Warteschlange noch Job-Zustand, auch nicht im Fehlerfall |
| POST | `/api/queue/bulk` | Eine Aktion (`cancel`/`remove`/`retry`/`top`/`bottom`) auf bis zu 500 IDs; jede ID wird einzeln in `succeeded`/`failed` gemeldet. `top`/`bottom` behalten die Reihenfolge der ausgewählten Einträge untereinander bei. `retry` verhält sich wie der einzelne Neustart: nur fehlgeschlagene/abgebrochene/fertige Einträge, und nur deren fehlgeschlagene Episoden, sofern welche vermerkt sind |

### AutoSync

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET/POST | `/api/autosync` | Jobs auflisten / anlegen *(Anlegen: Admin)*; Body u. a. `language`, `provider`, `custom_path_id`, `episode_filter` (JSON), `movie_custom_path_id` |
| POST | `/api/autosync/site-search` | Titel zu Kandidaten-Serien auf AniWorld/serienstream.to auflösen (für „Zu Auto-Sync hinzufügen“ in der Bibliothek); Body `{title}`, liefert `results[]` mit `site`, `site_label`, `title`, `url`, `score` |
| PUT/DELETE | `/api/autosync/<id>` | Ändern (auch `episode_filter`, `movie_custom_path_id`, `group_name`) / löschen *(Admin)* |
| POST | `/api/autosync/<id>/sync`, `/api/autosync/sync-all` | Sofort synchronisieren. Beide reihen den/die Job(s) für manuelle Syncs ein, die zu zweit gleichzeitig laufen. `/sync` antwortet mit `status: queued` oder `pending` (wartet bereits), 409 solange der Job läuft; `sync-all` liefert `started` (eingereiht) und `skipped` (läuft/wartet bereits) |
| GET | `/api/autosync/running` | IDs der gerade laufenden Jobs (`running`) und der auf einen Platz für manuelle Syncs wartenden (`queued`) |
| GET/POST | `/api/autosync/export`, `/api/autosync/import`, `/api/autosync/batch` | Sichern / Wiederherstellen / Mehrfach-Anlage. `batch`-Aktionen: `enable`, `disable`, `set_path`, `set_group` (+`group_name`), `remove_group`, `delete` |
| POST | `/api/autosync/group/rename` | Gruppe umbenennen; Body `{old, new}` — setzt `group_name` aller eigenen Jobs (Admin: aller) von `old` auf `new` |

### Kalender & Download-Verlauf

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/calendar` | Aggregierte Kalender-Events des Benutzers (AutoSync + optionale Seerr-/Mediathek-Überlagerungen). Liefert `events[]`, einen `watcher`-Statusblock (`active`, `is_scanning`, `last_sync`) und `meta` (`seerr_active`, `seerr_count`). Erfordert aktivierten Kalender + TMDB-Key. Sendet ein `ETag`; eine wiederholte Anfrage mit `If-None-Match` bekommt `304`. |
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
| GET/PUT | `/api/settings` | Allgemeine Einstellungen. Enthält `default_ui_toggles`: den Instanz-Standard für die acht Design-Schalter, eine Komma-Liste der `ui_*`-Keys, die eingeschaltet starten sollen (`ui_glow_effect`, `ui_header_color`, `ui_header_color_help`, `ui_skeleton_loader`, `ui_choose_border`, `ui_active_download_glow`, `ui_click_effect`, `ui_icon_move`). Gepflegt unter Einstellungen → Design → „Standard-Aussehen für neue Konten" → Erweiterte Einstellungen, an die Templates gereicht als `appearance_defaults.ui`. **Fehlend (null) ist nicht dasselbe wie leer**: null heißt, dass kein Admin das je konfiguriert hat, und behält den alten Fallback über `localStorage` pro Browser; ein leerer String heißt „ausdrücklich alles aus". |
| GET | `/api/settings/client` | **Jedes angemeldete Konto**, nicht nur Admins: die schreibgeschützte Teilmenge, die die Seiten brauchen — `lang_separation`, `language_groups`, `sync_language`, die `sync_*`-Zeitplanfelder, `cineinfo` (Anzeige-Schalter; `tmdb_api_key` nur als Boolean), `crunchyroll` / `fernsehserien` (`enabled`, `show_providers`, `locale`) und `sources` (Reihenfolge, Bereiche, aktiviert). Keine Geheimnisse. Statt `/api/settings` verwenden, das normalen Konten mit 403 antwortet |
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
| GET | `/api/library` / `/api/library/status` / `/api/library/watcher` | Bestand & Scan-Status. `/api/library/status?kind=video\|book\|comic` antwortet nur für die Speicherorte dieser Bibliothek — `{is_scanning, last_updated, watcher: {available, active, watched}}` — und ist das, was die Seiten während eines Scans abfragen; die vollständige `/api/library`-Liste holen sie erst wieder, wenn sich `last_updated` bewegt |
| POST | `/api/library/refresh` *(Admin)*, `/api/library/delete` *(Admin)*, `/api/library/rename` *(Admin)*, `/api/library/move` *(Admin)*, `/api/library/media_info` | Verwaltung |
| POST | `/api/stream/start` / `/api/stream/stop` | HLS-Transcode-Session starten/beenden (Bibliotheksdateien) |
| GET | `/api/stream/<token>/index.m3u8`, `/api/stream/<token>/segNNN.ts`, `/api/stream/<token>/status` | HLS-Auslieferung |
| POST | `/api/stream/start-source` | Episode direkt vom Provider per Transcode streamen; Body `{episode_url, provider, language, start_pos}` |
| POST | `/api/stream/start-proxy` / `/api/stream/close-proxy` | **Passthrough-Proxy**-Session für die native Provider-HLS starten/beenden (kein FFmpeg); liefert `{token, playlist_url, hls}` |
| GET | `/api/proxy/<token>/r/<b64url>` | Provider-Playlist (umgeschrieben) bzw. Segment/Key (durchgeleitet) proxen; leitet `Range` weiter. SSRF-geschützt (nur http/https, private/Loopback-Hosts blockiert) |
| POST/GET | `/api/progress/save`, `/api/progress/get`, `/api/progress/bulk` | Abspielfortschritt (**pro Benutzer**) |
| GET | `/api/downloaded-folders` | Die Ordnernamen der Mediathek, Grundlage der „Vorhanden"-Badges. Trägt zusätzlich `aliases`: eine `{loose_title_key: folder}`-Zuordnung aus `web/library_aliases.py`, damit der Browser auch einen Ordner erkennt, dessen Name mit dem Titel der Karte nichts gemeinsam hat. Leer, solange der Hintergrund-Resolver noch nicht aufgeholt hat (und ohne TMDB-Schlüssel immer leer) — der Client fällt dann auf den reinen Textvergleich zurück. Eingeschränkte Konten bekommen nur die Aliase der Ordner, die sie sehen dürfen. Sendet ein `ETag` (`304` bei `If-None-Match`). |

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
| GET | `/api/seerr/requests`; POST `…/approve`, `…/decline`, `…/hide` | Seerr-Anfragen. `&badge=1` (Badge in der Seitenleiste) akzeptiert eine bis zu 90 s alte Liste statt 8 s |
| GET | `/api/devinfos/status?posts=0` | Nur die Anzahl ungelesener Dev-Info-Beiträge (`{count}`) für das Badge in der Seitenleiste — ohne jeden Beitrag zu rendern |
| GET/POST | `/api/update-check` | Update-Prüfung. `{"force": true}` gilt nur für Admins und höchstens einmal pro Minute (GitHub erlaubt 60 Aufrufe ohne Anmeldung pro Stunde) |
| POST | `/api/veev/check` | Ob eine bei VeeV gehostete Episode gerade abspielbar ist: `{available}` und, wenn nicht, ein `reason` (`missing_url`, `resolve_failed`, `check_failed`, `unavailable`, `busy`) neben dem deutschen `error`-Text. Höchstens zwei Prüfungen laufen gleichzeitig (`busy` = 429); ein Ergebnis wird pro Episode 10 Minuten gemerkt, und eine zweite Anfrage zu einer Episode, die gerade geprüft wird, wartet auf diese Prüfung |
| GET | `/api/tmdb/details?id=<Zahl>&type=tv\|movie` | TMDB-Details für das Detail-Modal; `id` muss eine positive Zahl sein (sonst 400). Wird eine Stunde gecacht |
| GET/POST/DELETE | `/api/favourites` | Favoriten |
| GET/POST | `/api/user/preferences` | Aussehen pro Konto (`theme_pack`, `theme_mode`, `accent` sowie die acht `ui_*`-Design-Schalter) und Layout-Zustand pro Konto wie `home_tab` (`""`/`dash`/`disc` — welcher der beiden Startseiten-Tabs zuletzt offen war) — Keys serverseitig per Whitelist in `web/db/ui_prefs.py`, für Module über `db.register_ui_pref_key()` erweiterbar. Die Schalter kaskadieren jetzt über drei Ebenen wie Theme und Akzentfarbe: Konto (`user_ui_prefs` `ui_*`) → Instanz-Standard (`default_ui_toggles`) → `localStorage`-Spiegel |
| GET | `/api/themes`; PUT `/api/themes/active` *(Admin)* | Installierte Theme-Packs / Instanz-Standard |
| GET | `/api/stats` | Statistiken — akzeptiert `?days=` (1–365, Standard 30) für die Verlaufsreihen |
| GET | `/api/stats/trends` | Nur die Diagramm-Reihen für ein `?days=`-Fenster (ohne Bibliotheks-Scan) |
| GET | `/api/media/duplicates` | Eine Seite Duplikat-Gruppen: `?page=&per_page=` (1–100, Standard 20) `&q=` plus Gesamt-Kennzahlen |
| GET | `/api/history/summary` | Kennzahlen + 30-Tage-Reihen für die aktiven Verlauf-Filter |
| GET | `/api/history/facets` | Im Verlauf vorkommende Provider und Sprachen für die Filter-Auswahl |
| GET | `/api/media/incomplete` | Eine Seite unvollständiger bzw. ignorierter Serien: `?view=incomplete\|ignored&page=&per_page=&q=` |
| GET | `/api/stats/queue`, `/api/stats/sync`, `/api/stats/general` | Einzelne Statistik-Abschnitte |

### Health-Probes (ohne Authentifizierung)

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/healthz` | Lebenszeichen. `{"status": "ok"}`, solange der Prozess läuft |
| GET | `/readyz` | Bereitschaft. `200`, wenn die Datenbank antwortet, sonst `503` |

Beide sind bewusst vom Login ausgenommen (Docker-`HEALTHCHECK`, k8s-Probes und externe Monitore haben keine Sitzung) und geben **genau eine Statuszeichenkette zurück und sonst nichts** — keine Version, keine Worker-Namen, keinen Fehlertext. Die ausführliche Sicht liegt admin-geschützt unter `/api/ops/workers`.

### Betrieb *(alles Admin)*

Registriert von `web/routes/ops.py`. Jeder Endpunkt steht in `ADMIN_ONLY_OPS_ENDPOINTS` dieses Moduls, das `app.py` in `_admin_only` einmischt — das Set zu importieren statt abzutippen ist das, was verhindert, dass ein neuer Endpunkt registriert, aber ungeschützt ist (durch `tests/test_ops.py` abgesichert).

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/api/ops/audit` | Audit-Einträge; `?q=&category=&severity=&since=&until=&limit=&offset=` |
| GET | `/api/ops/audit/stats` | Summen, Zählung je Kategorie, verfügbare Kategorien/Schweregrade |
| GET | `/api/ops/audit/verify` | Hash-Kette nachrechnen; meldet die erste abweichende Zeile |
| GET | `/api/ops/audit/export` | CSV der gefilterten Ansicht |
| GET/POST | `/api/ops/groups` | Gruppen auflisten / anlegen |
| PUT/DELETE | `/api/ops/groups/<id>` | Gruppe ändern / löschen (eingebaute verweigern beides) |
| PUT | `/admin/api/users/<id>/groups` | Eigene Gruppenmitgliedschaft eines Benutzers setzen |
| GET | `/api/ops/schema` | Migrationsstatus + Snapshot-Liste |
| POST | `/api/ops/snapshots` | Manuellen Snapshot anlegen |
| GET | `/api/ops/snapshots/<id>/verify` | Schreibgeschützt öffnen und Rückspielbarkeit nachweisen |
| POST | `/api/ops/snapshots/<id>/restore` | Laufende Datenbank ersetzen (Neustart nötig) |
| DELETE | `/api/ops/snapshots/<id>` | Snapshot löschen |
| GET | `/api/ops/workers` | Worker-Herzschläge + Gesundheitsüberblick |
| GET/POST | `/api/ops/maintenance` | Auflisten (inkl. gerade aktiver Grenzen) / Fenster anlegen |
| PUT/DELETE | `/api/ops/maintenance/<id>` | Fenster ändern / löschen |
| GET | `/api/ops/diagnostics` | Bereinigtes Diagnosepaket (ZIP-Download) |
| GET | `/api/ops/profile/export` | Einstellungsprofil als reines JSON (ohne Geheimnisse, Positivliste) |
| POST | `/api/ops/profile/preview` | Hochgeladenes Profil prüfen und melden, was sich ändern würde |
| POST | `/api/ops/profile/import` | Profil übernehmen, optional auf `keys` beschränkt |
| GET/POST | `/api/ops/rules` | Auflisten (inkl. Feld-/Operator-/Aktionskatalog) / Regel anlegen |
| PUT/DELETE | `/api/ops/rules/<id>` | Regel ändern / löschen |
| POST | `/api/ops/rules/test` | Gespeicherte Regeln gegen einen gedachten Kontext auswerten |
| GET/POST | `/api/ops/language-profiles` | Auflisten (inkl. Bindungen) / Profil anlegen |
| PUT/DELETE | `/api/ops/language-profiles/<id>` | Profil ändern / löschen |
| POST | `/api/ops/language-profiles/bind` | Titel binden oder lösen (`profile_id: null` löst) |

Was diese Endpunkte tun, steht unter [Betrieb](Betrieb-DE), [Audit-Log](Audit-Log-DE) und [Regeln & Sprachen](Regeln-und-Sprachen-DE).

## Versionierung, Scopes und die Spezifikation

### Die Spezifikation wird erzeugt, nicht geschrieben

`GET /api/v1/openapi.json` beschreibt jeden Endpunkt, seine Pfadparameter und den benötigten Scope. Sie wird aus den tatsächlich registrierten Routen gebaut und kann daher nicht vom Code abweichen — eine Spezifikation, die getrennt von der Implementierung gepflegt wird, ist eine falsche Spezifikation.

Sie ist **ohne Schlüssel** lesbar, und das mit Absicht: Ein Client kann nicht wissen, welche Scopes er anfragen muss, bevor er die Spezifikation lesen kann, und das Dokument beschreibt Formen, keine Daten.

### Deprecation-Politik

Ein v1-Endpunkt wird nie entfernt und ändert nie brechend seine Form. Was sich ändern muss, erscheint unter einem neuen Pfad. Was ausläuft, antwortet mindestens eine Minor-Version lang mit einem `Deprecation`-Header, bevor es aus der Dokumentation verschwindet.

### API-Schlüssel mit Scopes

Der ursprüngliche `external_api_key` ist alles-oder-nichts: Was `/api/v1/status` lesen kann, liest auch die ganze Bibliothek und den Download-Verlauf. Ein Home-Assistant-Dashboard und ein Skript, das Downloads verwaltet, bekamen identische Zugangsdaten, und einen zu widerrufen hieß, beide zu widerrufen.

Ein **Schlüssel mit Scopes** (Einstellungen → API) trägt nur, was du auswählst:

| Scope | Öffnet |
|---|---|
| `status:read` | `/api/v1/status` |
| `queue:read` | Warteschlange, einzelner Eintrag, Upscale-Warteschlange |
| `library:read` | Bibliothek, Serien, Filme, MediaScan |
| `history:read` | Download-Verlauf |
| `stats:read` | Statistiken |
| `autosync:read` | Auto-Sync-Jobs |
| `uptime:read` | UpTime-Monitor |
| `update:read` | Update-Status |

Drei Eigenschaften sind wichtig:

* **Gehasht.** Gespeichert wird nur ein SHA-256. Der Klartext wird einmal beim Anlegen gezeigt und ist danach nicht wiederherstellbar — eine gestohlene Datenbank darf keine funktionierenden Zugangsdaten herausgeben. Genau deshalb konnte der alte Schlüssel nicht einfach eine Scopes-Spalte bekommen: Er liegt bewusst im Klartext, weil die Einstellungsseite ihn anzeigt.
* **Einzeln widerrufbar und befristbar.** Ein nicht lesbares Ablaufdatum gilt als abgelaufen statt ignoriert zu werden; die Alternative macht aus einem Tippfehler einen ewigen Schlüssel.
* **Unbekannte Scopes werden beim Speichern verworfen.** Ein Scope, den nichts prüft, sieht gewährt aus und tut nichts.

Ein authentifizierter Schlüssel ohne den nötigen Scope bekommt **403**, nicht 401. Die Zugangsdaten waren in Ordnung, die Berechtigung nicht — die beiden zu vermischen schickt Leute dazu, einen Schlüssel neu zu erzeugen, der nie das Problem war.

Der alte Schlüssel funktioniert weiter und gewährt alle Scopes. Jede bestehende Integration zu brechen, um Scopes einzuführen, wäre ein schlechter Tausch.

> **Nebenbei gefixt:** Die Login-Ausnahmeliste nannte sieben der dreizehn v1-Endpunkte von Hand. Die anderen sechs — autosync, uptime, update-status, mediascan, upscale, history — steckten in `login_required`, das `/api/`-Pfade mit einem nackten 401 beantwortet. Ein Aufrufer mit völlig gültigem API-Schlüssel bekam gesagt, sein Schlüssel sei falsch, und der naheliegende nächste Schritt (neu erzeugen) änderte nichts. Die Liste wird jetzt aus der Endpunkt→Scope-Zuordnung abgeleitet, damit ein neuer v1-Endpunkt nicht auf dieselbe Art kaputt geboren wird.
