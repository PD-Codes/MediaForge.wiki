# Datenbank

> 🌐 [English](Database) · **Deutsch**

SQLite-Datenbank unter **`~/.mediaforge/mediaforge.db`** — WAL-Modus, `synchronous=NORMAL` (unter WAL absturzsicher, kein fsync pro Commit), 16 MB Page-Cache, 30 s Busy-Timeout, Verbindungen werden pro Flask-Request gecacht. Ein PID-Lock (`~/.mediaforge/mediaforge.pid`) warnt, wenn zwei Instanzen dieselbe DB verwenden.

Alles steckt in `src/mediaforge/web/db.py` — Schema, Migrationen und die Zugriffs-Helfer. Die Tabellen unten sind der vollständige Bestand (28); pro Tabelle nennt diese Seite den Zweck plus die Spalten, die man wirklich kennen muss (Identität, Verweise, Überraschungen). Die komplette Spaltenliste steht im jeweiligen `CREATE TABLE` in `db.py` — der einzige Ort, der nicht veralten kann.

## Konten & Einstellungen

| Tabelle | Inhalt |
|---|---|
| `users` | Konten. `id` PK, `username` UNIQUE. `role` ist per CHECK auf `admin` / `user` / **`kids`** begrenzt (der eingeschränkte Kinder-Modus). `auth_method` (`local`/`oidc`), `sso_issuer` + `sso_subject` (eindeutiger Index, bei lokalen Konten NULL), `language` (`en`/`de`, vorbelegt aus `default_ui_language`). SSO-Konten speichern einen leeren `password_hash`. |
| `user_notification_prefs` | Benachrichtigungs-Einstellungen pro Benutzer als `(user_id, key)` → `value`. Deklariert `FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE` — was nie greift, siehe [Migrationen & die Foreign-Key-Falle](#migrationen--die-foreign-key-falle). |
| `user_ui_prefs` | Aussehen und persönliches Layout, ebenfalls `(user_id, key)` → `value`: Theme-Pack, Dark/Light, Akzentfarbe, die acht `ui_*`-Design-Schalter, Bibliotheks-Ansicht und Seitengröße, Startseiten-Filter und -Layout, eBook-Reader-Einstellungen. Bewusst **ohne** FK auf `users` (der Pseudo-Benutzer im No-Auth-Betrieb hat id 0 und keine Zeile). Keys stehen per Whitelist samt Validator in `db.USER_UI_PREF_KEYS`, für Module erweiterbar über `register_ui_pref_key()`. |
| `push_subscriptions` | Web-Push-Endpunkte. `endpoint` UNIQUE, `user_id` optional, dazu die Schlüssel `auth`/`p256dh`. Ebenfalls ohne FK. |
| `seerr_hidden` | Von einem Benutzer ausgeblendete Seerr-Anfragen. PK `(user_id, seerr_request_id)`, speichert Titel/Poster mit, damit die Liste ohne Seerr-Abfrage rendert. |
| `app_settings` | Key-Value-Store *aller* Instanz-Einstellungen — `key` PK, `value` TEXT. Hier liegen auch die Telemetrie-Keys (`telemetry_install_id`, `telemetry_consent_given`, `telemetry_consent_at`, `telemetry_enabled_keys`, `telemetry_device_secret`), der Modul-Store (`module_store_extra_urls`, `module_store_allow_unverified`), das aktive Theme-Pack (`theme_pack_active`), der Instanz-Standard für die Design-Schalter (`default_ui_toggles` — eine Komma-Liste von `ui_*`-Keys; **fehlend/NULL heißt „nie konfiguriert"** und behält den alten Fallback über `localStorage` pro Browser, ein leerer String heißt „ausdrücklich alles aus") sowie sämtliche Modul-Einstellungen unter dem Namensraum `module:<module_id>:<key>` (siehe `thirdparties/registry.py`, `module_setting_key()`). Sensible Werte werden verschlüsselt, s. u. |

## Downloads

| Tabelle | Inhalt |
|---|---|
| `download_queue` | Download-Aufträge. `id` PK, `episodes` (JSON-Liste), `total_episodes`, `language`, `provider`, `username`, `status` mit CHECK `queued/running/completed/partial/failed/cancelled`, `current_episode`/`current_url`, `errors` (JSON). Nachgerüstete Spalten, die man kennen sollte: `position` (manuelle Reihenfolge), `custom_path_id` (Zielpfad), `source` (`manual`/`sync`), `captcha_url`, `hidden` (aus der Warteschlangen-Oberfläche ausgeblendet, aber für die Statistik behalten), `average_speed_mbps` + `total_size_mb`, `format_id` und `source_provider` (nur Direct-Link-Jobs — der gewählte yt-dlp-Format-Selector und der erkannte Embed-Hoster), das `upscale`-Flag sowie `replace_paths` (JSON `{episode_url: [alte Dateipfade]}` für ein Sprach-Upgrade: der Worker löscht die gelisteten Dateien, sobald die bessere Fassung da ist). |
| `download_history` | Dauerhaftes Episoden-Protokoll, unabhängig von der Warteschlange: `queue_id` (loser Rückverweis, kein FK), Titel, Staffel/Episode, Sprache/Provider, `source`, `username`, `target_path`, `size_mb`, `avg_speed_mbps`, `duration_sec`, `status` (`completed`/`failed`/`cancelled`/`skipped`), `error` (Fehler- *oder* Skip-Grund), `started_at`/`finished_at` (UTC). |
| `custom_paths` | Benannte zusätzliche Download-Ziele. `default_sites` (Komma-Liste der Seiten, für die dieser Pfad vorausgewählt ist) und `media_kinds` (Komma-Liste von Medienart-Slugs — `video`, `book`, `comic`; `manga`/`music` existieren als Slug, haben aber noch keinen Scanner). Bestehende Zeilen wandern auf `video`, ein Ordner mit eBooks muss also einmal in den Einstellungen angehakt werden. |
| `language_groups` | Benannte Sprach-Prioritätsgruppen für Auto-Sync-Upgrades: `languages` (JSON-Liste, beste zuerst) und `delete_replaced` (ersetzte Datei nach dem Upgrade löschen). |
| `autosync_jobs` | Sync-Jobs: `series_url`, Sprache, Provider, `custom_path_id`, `enabled`, `on_hold`, `added_by`, `path_unavailable_action`, `episode_filter` (JSON: Staffel-/Episoden-Auswahl), `movie_custom_path_id` (eigener Pfad für Filme/Specials), `filter_dirty` (stille Baseline-Neuberechnung nach Filter-Änderung), `group_name` (optionale manuelle Gruppe), `cover_url` (für die Job-Karte gecachtes Poster), Zähler (`episodes_found`, `local_episodes_found`, `last_new_count`) und Fehler-/Retry-Stand (`last_error`, `retry_count`). |
| `favourites` | Serien-Lesezeichen. Die Identität ist **`UNIQUE(series_url, added_by)`** — dieselbe Serie kann einmal *pro Benutzer* gemerkt werden. Enthält neben Titel und Poster auch `media_type`, `provider` und `language`. |

## Verarbeitungs-Warteschlangen

| Tabelle | Inhalt |
|---|---|
| `upscale_queue` | Anime4K-Aufträge. `queue_item_id` verweist zurück auf die `download_queue`-Zeile, aus der der Job entstanden ist (NULL bei manuellen), `files` ist eine JSON-Liste für Mehrdatei-Einträge (`total_files`/`current_file_idx`), dazu `status`, `progress_pct`, `source`, `position`. |
| `encoding_queue` | FFmpeg-Neukodierungen, gleiche Form wie `upscale_queue` plus `upscale_after`: Der Download wollte zusätzlich ein Upscaling — statt beide Jobs nebeneinander einzureihen, reicht der Encoding-Worker die fertige Datei an das Upscaling weiter. |

Beide Warteschlangen arbeiten auf denselben Dateien und dürfen nie gleichzeitig an einer Datei laufen. Die Claim-Helfer (`claim_next_upscale_queued()` / `claim_next_encoding_queued()`, jeweils auf eigener Verbindung mit `BEGIN IMMEDIATE`) setzen das durch, indem sie Kandidaten überspringen, deren Pfade in der anderen Warteschlange belegt sind — mit einer bewussten Asymmetrie:

- Ein Upscale wird von einem **eingereihten oder laufenden** Encode zurückgehalten (Encoding kommt in der Kette Download → Encoding → Upscaling zuerst).
- Ein Encode wird nur von einem **laufenden** Upscale zurückgehalten.

Würden beide Seiten auf die eingereihten Zeilen der jeweils anderen warten, würde sich ein Eintrag, der in beiden Warteschlangen steht, für immer selbst blockieren. Beide springen dabei weiter, statt am Kopf der Warteschlange stehen zu bleiben.

## Bibliothek & Medien

| Tabelle | Inhalt |
|---|---|
| `library_cache` | Eine Zeile pro Scan-Ziel: `path_key` PK (`"default"` für den globalen Download-Pfad, sonst die `custom_paths.id` als String), `data` (JSON-Payload), `scanned_at`, `is_scanning`. Der Payload ist ein **Dict**, keine Liste: `titles` *oder* `lang_folders` (die Video-Seite — `lang_folders` enthält `{name, titles}`, wenn die Sprachtrennung aktiv ist, `titles` ist dann NULL), dazu `books`/`books_version` und `comics`/`comics_version` für den Buch- und Comic-Scanner sowie `label`, `custom_path_id` und `media_kinds`. Lesen immer über `lib_iter_cached_titles()`; iteriert man den Eintrag direkt, bekommt man die Schlüssel-Strings. |
| `media_ignored` | Fehlende Medien-Slots, die der Benutzer ignoriert. PK `(folder, slot)`, wobei `folder` der kleingeschriebene Serienordner ist und `slot` entweder `"S1E3"`, eine ganze Staffel `"S2"` oder der Platzhalter `"__all__"` für die komplette Serie. Ignorierte Slots werden abgezogen, bevor die Statistik eine Serie als unvollständig zählt. |
| `library_aliases` | Alle Namen, unter denen ein Bibliotheksordner rechtmäßig zu finden ist — damit „Vorhanden" auch dann funktioniert, wenn zwei Anbieter dieselbe Serie unterschiedlich nennen. `folder` TEXT PRIMARY KEY (kleingeschriebener Ordnername), `tmdb_id` TEXT, `media_type` TEXT, `aliases` TEXT (JSON-Array mit Titeln), `resolved_at` REAL. Geschrieben vom Hintergrund-Resolver in `web/library_aliases.py`, nie innerhalb eines Requests; eine Zeile mit leerem `aliases`-Array hält einen bestätigten Fehlschlag fest und wird nach 30 Tagen erneut versucht. Persistiert statt gecacht — unter welchen Namen ein Ordner zu finden ist, ist eine Tatsache über den Ordner und nichts mit TTL. |
| `mediascan_cache` | Plex/Jellyfin-Bestand (TMDB-/IMDB-/TVDB-IDs, Titel, Medientyp, `updated_at`). |
| `watch_progress` | Abspielposition für den Browser-Player. Die Identität ist **`UNIQUE(file_path, username)`**, nicht die Datei allein; `username` ist eine TEXT-Spalte (keine User-ID), weil eine No-Auth-Installation keine `users`-Zeile hat, auf die man zeigen könnte — `''` ist der gemeinsame Topf. `watched` kippt ab 95 %. |
| `reading_progress` | Dasselbe für den eBook-Reader, aber mit **`UNIQUE(book_key, username)`** — Schlüssel ist das *Buch*, nicht die Datei: Ein Buch liegt regelmäßig gleichzeitig als EPUB, MOBI und PDF vor (`web/books/identity.py`). Speichert `location` (CFI/Seite), `percent`, `finished`. |
| `reading_bookmarks` | Lesezeichen des Readers, `UNIQUE(book_key, username, location)`, mit `kind` (z. B. `epub`), `label` und `percent`. |

## Caches

| Tabelle | Inhalt |
|---|---|
| `tmdb_cache` | TMDB-Lookups: `cache_key` PK, `data_json`, `cached_at` (24 h TTL, stündliche Bereinigung). Ein Cache-Eintrag trägt jetzt zusätzlich eine `titles`-Liste (lokalisierter Titel, Titel in der Originalsprache und die Alternativtitel von TMDB) — der Details-Aufruf hängt `alternative_titles` an sein `append_to_response`, der Alias-Resolver kostet also keinen zusätzlichen Request. |
| `provider_cache` | Gleiche Form, aber mit Namensraum — PK `(namespace, cache_key)` — damit sich mehrere Provider (Crunchyroll, Fernsehserien.de, …) eine Tabelle für ihre Verfügbarkeits-/Pill-Abfragen teilen, ohne zu kollidieren. Persistent, damit das einen Neustart übersteht. |
| `browse_cache` | Browse-Listen (neue/beliebte Titel): `cache_key` PK, `data_json`, `cached_at`. |
| `calendar_media` | Kalender-Watcher — eine Zeile pro TMDB-Titel: `tmdb_id` UNIQUE, zweisprachiger Titel (`title`/`title_en`), `poster_path`, `last_updated`. |
| `calendar_episodes` | Kalender-Watcher — datierte Episoden/Releases, `media_id REFERENCES calendar_media(id) ON DELETE CASCADE` (deklariert, aber siehe FK-Hinweis unten), `UNIQUE(media_id, season, episode)`, Staffel/Episode bei Filmen NULL, zweisprachiger `name`/`name_en`, `air_date` (`YYYY-MM-DD`), `still_path`. |

## Monitoring & Dev Infos

| Tabelle | Inhalt |
|---|---|
| `uptime_heartbeats` | Eine Zeile pro Prüfung: `source`, `ts` (Unix-Sekunden), `status`, `response_ms`, `http_status`, `message`; Index auf `(source, ts)`. |
| `devinfo_posts` | Gecachte Beiträge des entfernten devInfo-Feeds. `id` ist die **`uid` des Servers (eine UUID)**, nicht dessen numerische id. Bei Beiträgen vom Typ `release` werden die Release-Notes (`release_tag`, `release_name`, `release_notes`, `release_url`, `release_published_at`) mitgespeichert, damit das Changelog auch bei nicht erreichbarem devInfo-Server rendert — und damit hier nie etwas direkt mit GitHub spricht. |
| `devinfo_read` | Gelesen-Status, mit derselben Post-ID als Schlüssel. Bewusst eine eigene Tabelle: Jede Abfragerunde ersetzt `devinfo_posts` komplett (DELETE + Neu-Insert), ein „gelesen"-Flag als Spalte dort wäre also alle fünf Minuten wieder weg. |

## Bewusst *keine* Tabellen

Danach im Schema zu suchen lohnt nicht:

- **SyncPlay-Räume** — rein im Speicher: `web/syncplay_rooms.py` hält `_rooms` und `_token_index` als Modul-Dicts hinter einem `RLock`. Räume und ihr Wiedergabestand sind nach einem Neustart absichtlich weg. (Die DB berührt das Modul nur, um in `download_history` die Herkunft einer Datei für die Telemetrie nachzuschlagen.)
- **Theme-Packs** — Dateien im Themes-Verzeichnis; gespeichert wird nur das aktive: als `app_settings`-Key `theme_pack_active` (Instanz-Standard) und als `user_ui_prefs`-Key `theme_pack` (Übersteuerung pro Benutzer). Die acht `ui_*`-Design-Schalter folgen derselben dreistufigen Kaskade: `user_ui_prefs` `ui_*` (Konto) → `app_settings` `default_ui_toggles` (Instanz-Standard) → der `localStorage`-Spiegel im Browser.
- **Startseiten-Feed & -Panels** — Registries, kein Speicher: `home_feed.py` / `home_panels.py` halten Modul-Dicts, die Module über `register_home_feed_source()` / `register_home_panel()` erweitern. Die Admin-Vorgaben sind `app_settings`-Keys (`home_rows_order`, `home_rows_hidden`, `home_cards_per_row`, `home_source_order`, `home_default_sources_off`/`_types_off`), die persönlichen Überschreibungen die `user_ui_prefs`-Keys `home_feed_filters`, `home_feed_layout` und `home_tab` (welcher der beiden Tabs — `""`/`dash`/`disc` — zuletzt offen war).

## Migrationen & die Foreign-Key-Falle

Migrationen laufen automatisch beim Start in den `init_*()`-Funktionen — es gibt kein Migrations-Framework und keinen Downgrade-Pfad. Fast alles ist ein `ALTER TABLE … ADD COLUMN` in try/except (ein „duplicate column"-Fehler heißt: Spalte ist schon da). Neue Spalten stehen zusätzlich im `CREATE TABLE`, damit eine frisch angelegte Tabelle dieselbe Form hat wie eine migrierte.

Drei Stellen brauchen mehr als ein `ADD COLUMN`, weil SQLite keine Constraints ändern kann:

- **`download_queue`** — einmal neu aufgebaut, um den `status`-CHECK um `partial` zu erweitern; die nachgerüsteten Spalten werden danach wieder ergänzt.
- **`users`, zweimal** — einmal zur Erweiterung des `role`-CHECK, ein zweites Mal, um `kids` aufzunehmen. Der Neuaufbau kopiert erst in eine Tabelle `users_new_kids`, prüft die Zeilenzahl und fasst das Original erst danach an; ein Absturz dazwischen hinterlässt nur eine verwaiste Tabelle. Schlägt er fehl, ist schlicht die Rolle `kids` nicht verfügbar, die Konten bleiben unangetastet.
- **`watch_progress`** — die alte Tabelle hatte ein UNIQUE nur auf `file_path`. Sie wird nach `watch_progress_legacy` umbenannt, pro Benutzer neu angelegt, und alle bestehenden Zeilen landen beim gemeinsamen Benutzer `''`.

**`PRAGMA foreign_keys` ist auf jeder Verbindung AUS** (`_configure_connection()`), und zwar mit Absicht. Die beiden deklarierten `ON DELETE CASCADE` — `user_notification_prefs → users` und `calendar_episodes → calendar_media` — greifen deshalb **nie**. Global einschalten würde den No-Auth-Betrieb zerlegen: Die `users`-Tabelle entsteht nur bei aktivierter Anmeldung, während No-Auth-Requests als Pseudo-Benutzer id 0 laufen und trotzdem Benachrichtigungs-Einstellungen speichern — das scheiterte dann an „no such table: main.users" bzw. an einer FK-Verletzung. Für das Einschalten müsste zuerst der FK auf `user_notification_prefs` fallen (wieder ein Tabellen-Neuaufbau).

Praktische Folge: **Aufräumen pro Benutzer passiert explizit.** `delete_user()` löscht vor dem Konto aus `user_notification_prefs`, `push_subscriptions` und `seerr_hidden` und ruft danach `clear_user_ui_prefs()`. Das ist keine doppelte Absicherung — SQLite vergibt User-IDs nach Wert erneut, ohne dieses Aufräumen erbt also das nächste Konto mit derselben id die Benachrichtigungs-Einstellungen, Push-Endpunkte und ausgeblendeten Anfragen des gelöschten. Jede neue benutzerbezogene Tabelle gehört in diese Liste.

## Verschlüsselte Einstellungen

Sensible `app_settings`-Werte werden mit **Fernet** verschlüsselt gespeichert (Präfix `enc:`); der Schlüssel wird aus dem Flask-Secret (`~/.mediaforge/.flask_secret`) abgeleitet. Die Kernliste ist `db.SENSITIVE_KEYS`:

`external_api_key`, `seerr_api_key`, `oidc_client_secret`, `cineinfo_tmdb_api_key`, `mediaplayer_apikey`, `mediascan_jf_apikey`, `notif_telegram_bot_token`, `notif_pushover_app_token`, `notif_discord_webhook_url`, `notif_ntfy_auth_token`, `notif_ntfy_password`, `pushover_user_key`, `crunchyroll_email`, `crunchyroll_password`, `crunchyroll_session_key`, `opensubtitles_api_key`, `opensubtitles_password`, `comicvine_api_key`, `home_kids_pin`, `telemetry_device_secret`.

Bestehende Klartext-Werte dieser Keys werden beim Start einmalig verschlüsselt.

Module erweitern die Liste zur Laufzeit über **`register_sensitive_keys(keys)`**, statt auf ein Core-Release zu warten: Jedes als `type="secret"` deklarierte `extra_settings`-Feld wird automatisch registriert, weitere Keys kann ein Modul über `MODULE_SENSITIVE_SETTINGS` benennen. Der Aufruf verschlüsselt gleich alles davon, was noch im Klartext liegt, und meldet zurück, wie viele Werte er umgestellt hat. Die Registrierung ist bewusst einseitig und kumulativ — ein Key wird nie wieder „nicht sensibel", und `get_setting()` entschlüsselt alles mit `enc:`-Präfix unabhängig von der Registrierung, damit der zurückgelassene Wert eines deinstallierten Moduls lesbar bleibt.

> **Backup-Hinweis:** `mediaforge.db` **und** `.flask_secret` immer zusammen sichern — ohne das Secret sind die verschlüsselten Settings nicht wiederherstellbar.

## Zugriffsmuster

- `get_setting(key, default)` / `set_setting(key, value)` / `delete_setting(key)` — zentrale Settings-API (ver-/entschlüsselt transparent); `get_json_setting()` / `set_json_setting()` für JSON-Werte.
- Queue-Claiming (`claim_next_queued`) nutzt eine eigene Verbindung mit atomarem `UPDATE … WHERE status='queued'`, damit nie zwei Worker denselben Auftrag greifen; die Upscale-/Encoding-Claims kommen mit dem oben beschriebenen wechselseitigen Ausschluss dazu.
- `get_encoding_ffmpeg_opts()` übersetzt die Encoding-Einstellungen in fertige FFmpeg-Argumente (inkl. Expert-Flag-Parser).

## Aufbau

Die Persistenzschicht ist das Paket `mediaforge/web/db/`, kein einzelnes Modul. Früher war es eine `db.py` mit 6939 Zeilen — die Datei, in der jede Suche am längsten dauerte, die die meisten Merge-Konflikte erzeugte und an der ein Fehler die ganze App mitnimmt. Nichts davon lag daran, dass der Code kompliziert wäre, sondern nur daran, dass alles in einer Datei wohnte.

Die Aufteilung erfolgt **nach Domäne und ist ein reines Verschieben**: Jede Funktion ist das, was sie war, in einer Datei, die nach der Tabellenfamilie benannt ist, die sie anfasst.

| Modul | Zuständig für |
|---|---|
| `_core` | Verbindungen, WAL-Pragmas, Instanz-Lock, Verschlüsselung von Geheimnissen |
| `users` | Konten, Rollen, SSO-Identitäten |
| `queue` | Die Download-Warteschlange |
| `paths` | Eigene Download-Pfade |
| `language_groups` | Die **Tabelle** der Fallback-Gruppen (das Vokabular liegt in `web/language_groups.py`) |
| `autosync` | Auto-Sync-Jobs |
| `history` | Episodenweiser Download-Verlauf und dessen Aufbewahrung |
| `stats` | Auswertungen über Warteschlange, Verlauf und Bibliothek |
| `favourites`, `seerr` | Favoriten, ausgeblendete Seerr-Anfragen |
| `library` | Scan-Cache und Ignorierliste |
| `settings` | `app_settings`, verschlüsselte Werte, Änderungs-Listener |
| `notifications`, `push`, `ui_prefs` | Tabellen der Benutzereinstellungen |
| `caches`, `browse_cache` | TMDB-/Provider-/Browse-Ergebniscaches |
| `calendar` | Tabellen des Kalender-Watchers |
| `upscale`, `encoding` | Die zwei Nachbearbeitungs-Warteschlangen |
| `misc` | Wiedergabe-/Lesefortschritt, Lesezeichen, UpTime-Heartbeats, Dev-Infos |

**Importiert wird aus `mediaforge.web.db`, nie aus einem Untermodul.** `db/__init__.py` exportiert alle rund 280 öffentlichen Namen weiter, damit jedes bestehende `from ..db import x` weiterläuft; in welcher Datei eine Funktion liegt, ist ein Interna — eine Funktion zwischen Domänen zu verschieben darf keine brechende Änderung sein.

Der Abhängigkeitsgraph der Untermodule ist ein **DAG** — `_core` unten, dann `ui_prefs` → `settings` → `users`, `push` → `notifications`, `encoding` → `upscale` — deshalb ist die Importreihenfolge in `__init__.py` stabil und es gibt keine verzögerten Importe, die einen Zyklus umgehen. `tests/test_db_package.py` sichert den DAG ab, die Vollständigkeit der Re-Exporte und dass kein Untermodul wieder über ~1200 Zeilen wächst.

> **Wissenswerte Falle:** `db/language_groups.py` und `web/language_groups.py` heißen gleich und liegen einen Punkt auseinander. Innerhalb des Pakets importiert `from .language_groups import ...` sich **selbst**; das Modul mit Präfix und Kettenauflösung ist `..language_groups`. Zwei Funktionen trugen genau diesen Fehler nach der Aufteilung und scheiterten beim ersten Aufruf.

## Schema-Migrationen

Seit `web/dbmigrate.py` sind Schemaänderungen **versioniert**. Eine Tabelle `schema_migrations` hält `(version, name, applied_at, app_version, baselined)` fest.

- Migrationen werden mit einer dauerhaften Nummer über den Dekorator `@migration(n, "name")` in `dbmigrate.py` registriert und laufen **einmalig beim Start, vor jedem `init_*_db()`**. Diese Reihenfolge trägt: `run_pending()` unterscheidet „frische Datenbank“ von „bestehende Datenbank“ anhand von Tabellen, die der alte Code angelegt hat. Ruft man es nach diesen Funktionen auf, sieht eine brandneue Datenbank alt aus und jede Migration wird als angewendet vermerkt, ohne zu laufen.
- Jede Migration läuft in **einer eigenen Transaktion**. Scheitert eine, bleibt jede frühere committet und die gescheiterte wird vollständig zurückgenommen — eine korrigierte Version setzt genau dort an. Eine gescheiterte Migration wird protokolliert, ist aber nicht fatal.
- Datenbanken, die älter als die Engine sind, werden bei `BASELINE_VERSION` (1) **baselined** — dem Schema, das der `init_*_db()`-Pfad erzeugt. Migrationen oberhalb der Baseline laufen immer, denn sie legen Tabellen an, die keine `init_*_db()`-Funktion kennt.
- Migrationsrümpfe dürfen nie `commit()` aufrufen (die Engine besitzt die Transaktion) und nie auf Modulebene aus `db.py` importieren (Zirkelbezug).

### Snapshots

`dbmigrate.snapshot()` schreibt eine in sich geschlossene Kopie nach `~/.mediaforge/db_snapshots/` — über die **Online-Backup-API von SQLite**, nicht per `shutil.copy`. Im WAL-Modus liegt ein Teil des committeten Zustands in der `-wal`-Datei; eine reine Dateikopie ergäbe eine gültige Datenbank, der still die neuesten Transaktionen fehlen.

Vor jeder ausstehenden Migration und vor jedem Zurückspielen wird automatisch ein Snapshot angelegt; automatische werden auf die zehn neuesten begrenzt, manuelle nie. `verify_snapshot()` öffnet schreibgeschützt und fährt `integrity_check` + `foreign_key_check` + Zeilenzahlen; `restore_snapshot()` verweigert den Dienst, wenn das nicht besteht, entfernt die `-wal`/`-shm`-Beidateien der laufenden DB (ein übriggebliebenes WAL würde Transaktionen einspielen, die der Snapshot bewusst nicht enthält) und verlangt danach einen Neustart.

Snapshot-IDs kommen aus einer HTTP-Route und sind damit nicht vertrauenswürdig: `_snapshot_path()` weist alles mit Trennzeichen oder `..` ab und prüft, dass das aufgelöste Elternverzeichnis das Snapshot-Verzeichnis ist.

## Tabellen aus der Migrations-Engine

| Tabelle | Migration | Zweck |
|---|---|---|
| `schema_migrations` | — | Versionsführung |
| `user_groups`, `user_group_members` | 2 | Berechtigungen + Bibliotheks-Bereich (siehe [Authentifizierung](Authentifizierung-DE)) |
| `download_rules` | 3 | Regel-Engine (`web/rules.py`) |
| `language_profiles`, `title_language_profile` | 4 | Sprachprofile pro Titel (`web/langprofiles.py`) |
| `maintenance_windows` | 5 | Zeitabhängige Worker-Grenzen (`web/maintenance.py`) |
| `worker_heartbeats` | 6 | Worker-Lebenszeichen (`web/worker_registry.py`) |
| `api_keys` | 7 | API-Schlüssel mit Scopes — gespeichert wird nur der Hash |

`user_group_members` hat **keinen** Fremdschlüssel auf `users`, aus demselben Grund wie `user_ui_prefs` (der Pseudo-Benutzer 0 im No-Auth-Betrieb). `delete_user()` räumt die Tabelle deshalb ausdrücklich — SQLite vergibt Benutzer-IDs wieder, und die *Rechte* eines gelöschten Kontos zu erben ist die schlimmste Variante dieses Fehlers.

`title_language_profile` deklariert `ON DELETE CASCADE`, die Kaskade greift aber nie, weil `PRAGMA foreign_keys` auf jeder Verbindung aus ist; `langprofiles.delete_profile()` löscht die Bindungen selbst.

## Die Audit-Datenbank

Das Audit-Log ist eine **eigene Datenbankdatei**, `~/.mediaforge/audit.db` (`web/audit.py`) — das Warum steht unter [Audit-Log](Audit-Log-DE). Sie ist auf Datenbankebene nur anhängbar (`BEFORE UPDATE`/`BEFORE DELETE`-Trigger), pro Zeile hash-verkettet und wird von einem Hintergrund-Thread aus einer begrenzten Warteschlange geschrieben, damit ein Audit-Eintrag den protokollierten Request weder verlangsamen noch scheitern lassen kann. Das Kürzen nach Aufbewahrungsfrist öffnet dafür ausdrücklich eine Torzeile, die der Lösch-Trigger prüft, und schließt sie in derselben Transaktion.
