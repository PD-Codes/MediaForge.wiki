# Modul-API

> 🌐 [English](Module-API) · **Deutsch**

Alles, was ein Modul bei MediaForge registrieren kann, an einer Stelle. Die
vollständige Referenz — mit einem lauffähigen Beispielmodul je Einstiegspunkt —
steht in
[`.examples/thirdparties/README.md`](https://github.com/PD-Codes/MediaForge/blob/main/.examples/thirdparties/README.md)
im Repository; diese Seite ist die Übersicht dazu.

Ein Modul ist ein Ordner unter `web/thirdparties/<name>/` mit einer Funktion
`register(app)`. Alles Folgende wird von dort aufgerufen.

## Registrierungsfunktionen

| Funktion | Modul | Was sie hinzufügt |
|---|---|---|
| `register_thirdparty` | `web.thirdparties.registry` | Das Modul selbst: Menüeintrag, Einstellungskarte, Dashboard-Widget, `extra_settings`-Felder, Ein/Aus-Schalter. Siehe „Wo eine Einstellungskarte landet" unten |
| `register_provider` | `providers` | Eine Inhaltsquelle (Seite) mit eigenen Serien-/Staffel-/Episoden-Klassen |
| `register_search_source` | `search` | Eine zusätzliche Quelle für die globale Suche. Die Registrierung genügt: `GET /api/search/sources` listet sie, und die WebUI fächert jedes Stichwort auf genau diese Liste auf — die Quelle bekommt also ihren eigenen Ergebnisabschnitt, einen Chip unter dem Suchfeld und eine An/Aus-Zeile in Einstellungen → Quellen. `adult=True` stellt sie hinter die 18+-Bestätigung; `enabled_key=` nutzt einen Einstellungsschlüssel, den das Modul schon besitzt; `media_types=` deklariert, was die Seite überhaupt führt (siehe unten). Die `site_id` muss zu `[a-z0-9][a-z0-9_-]{1,39}` passen. Die `url` jedes Treffers muss von dem über `register_provider` registrierten `Provider` auflösbar sein — Treffer, die das nicht sind, werden verworfen (mit einer Warnung, die die Quelle nennt), statt als Karte zu erscheinen, die beim Klick fehlschlägt |
| `register_home_feed_source` | `home_feed` | Zeilen und einen Quellen-Eintrag im Tab **Entdecken** der neuen Startseite |
| `register_home_panel` | `home_panels` | Eine Karte auf dem Dashboard-Tab (oder einen Leisten-Knopf bei „Alles auf einer Seite"), mit optionalem Zähler-Badge |
| `register_hoster` | `extractors` | Einen Hoster/Extractor, der eine Embed-URL zu einem Stream auflöst |
| `register_site_mirrors` | `mirrors` | Mirror-Domains einer Seite, mit automatischem Failover. URLs gegen `mirrors.canonical_host(site_id)` bauen statt gegen eine Konstante — der Wert kommt aus einem 30-Sekunden-Cache und bleibt richtig, falls sich die primäre Domain der Seite je ändert; `mirrors.shipped_canonical_host(site_id)` ist die registrierte |
| `register_cineinfo_source` | `web.cineinfo.registry` | Eine Metadatenquelle neben TMDB |
| `register_subtitle_source` | `subtitle_sources` | Eine externe Untertitelquelle im Download-Pfad, neben der eingebauten OpenSubtitles-Abfrage |
| `register_monitor_site` | `web.uptime_monitor` | Eine Karte auf dem UpTime-Dashboard **und** eine Zeile im DNS-Test (beide lesen denselben `_MONITOR_SITES`-Eintrag) -- ein Aufruf deckt beides ab. `enabled_setting_default=False` übergeben, wenn der `enabled_setting_key` opt-in ist; Standard ist `True` (eine installierte Modul-Quelle ist an) |
| `register_image_hosts` | `web.routes.image_proxy` | Eigene Bild-CDN-Host(s)/Domain(s) auf der Allowlist des `/api/img`-Proxys -- erforderlich, damit eine vom Modul zurückgegebene `poster_url` überhaupt lädt, da der Proxy nur von erlaubten Hosts abruft |
| `register_notification_channel` | `web.thirdparties.registry` | Einen Benachrichtigungskanal neben Telegram/Pushover/Discord/ntfy |
| `register_event_hook` | `web.thirdparties.registry` | Einen Callback auf App-Ereignisse (Download fertig, Queue-Eintrag fehlgeschlagen, …) |
| `register_background_worker` | `web.thirdparties.registry` | Einen Worker-Thread, der mit dem Modul startet und stoppt |
| `register_backup_category` | `web.backup` | Eigene Daten im Voll-/Teil-Backup |
| `register_sensitive_keys` | `web.db` | Einstellungsschlüssel, die verschlüsselt gespeichert werden |
| `register_ui_pref_key` | `web.db` | Eine UI-Einstellung pro Benutzerkonto |

`register_restart_handler` (`web.restart`) gehört **nicht** zu dieser API — die
Funktion ist Core-intern und wird nur von `web/app.py` aufgerufen.

## Hilfsfunktionen

Keine Registrierungen — das sind Core-Dienste, die ein Modul aufruft. Alles
andere in `web/`, das mit einem Unterstrich beginnt, ist Core-intern und kann
sich jederzeit ändern; wer so etwas importieren möchte, fragt besser nach einer
öffentlichen Variante.

| Funktion | Modul | Zweck |
|---|---|---|
| `lookup_media` | `web.tmdb_cache` | Gecachte, ratenbegrenzte TMDB-Abfrage für einen Titel oder eine IMDB-ID |
| `is_tmdb_configured` | `web.tmdb_cache` | Ob überhaupt ein TMDB-API-Key hinterlegt ist |
| `get_setting` / `set_setting` | `web.db` | Eine einzelne Einstellung lesen/schreiben |
| `get_json_setting` / `set_json_setting` | `web.db` | Eine Listen- oder Dict-Einstellung lesen/schreiben |
| `tr` | `web.notifications` | DE/EN-Textauswahl (`tr(lang, de, en)`) für Texte, die ein Modul im Hintergrund-Thread baut, wo die Request-Sprache von Flask-Babel fehlt |
| `notif_lang` | `web.notifications` | Die UI-Sprache (`"de"` / `"en"`) eines Benutzernamens aus der DB — als `lang` an `tr` geben |
| `media_count_text` | `web.notifications` | Lokalisierter, korrekt gebeugter Name für den Job-Inhalt: `Film` / `1 Episode` / `12 Episoden` |
| `error_count_text` | `web.notifications` | Lokalisierte, korrekt gebeugte Fehleranzahl: `1 Fehler` / `3 Fehler` |
| `all_sources` / `all_source_ids` | `web.source_policy` | Alle aktuell existierenden Inhaltsquellen — **alle** Registries in einer Abfrage |

### Einen Core-View ohne Session erreichen (`mediaforge_raw_views`)

Jeder View wird beim Start mit `login_required` / `admin_required` umwickelt.
Ein Modul, das sich anders authentifiziert (API-Key, interne Weiterleitung),
kann einen Core-View also nicht direkt aufrufen. Statt die Originalfunktion aus
dem Closure des Decorators zu graben — was bricht, sobald der Core einen
zweiten Wrapper ergänzt — liest man den Schnappschuss, den der Core vor dem
Umwickeln veröffentlicht:

```python
raw = (app.extensions.get("mediaforge_raw_views", {}).get("api_download")
       or app.view_functions["api_download"])
```

Der Fallback gilt für eine App ohne Auth: dort wird nichts umwickelt, also
steht in `view_functions` ohnehin der rohe View. Schlüssel sind Endpoint-Namen.
Die Authentifizierung übernimmt dann das Modul selbst.

### Eine Abfrage über alle Quell-Registries (`all_source_ids`)

Der Core hält Quellen in mehreren Registries (Suche, Provider, Startseiten-
Feed). `search_sources()` sieht eine Quelle nicht, die nur
`register_home_feed_source()` aufgerufen hat — ein Modul bekam auf „gibt es
diese ID?" also eine vollständig wirkende, aber halbe Antwort. `all_sources()`
/ `all_source_ids()` in `web.source_policy` führen sie zusammen:

```python
from ...web.source_policy import all_source_ids

if source_id not in all_source_ids():
    ...
```

### Einem Core-View den Body übergeben (`payload=`)

`api_download(payload=None)` nimmt den Request-Body als Keyword-Argument. Wird
ein Dict übergeben, wird der HTTP-Body gar nicht gelesen — kein Mutieren des
geparsten Request-Bodys, der für den Rest des Requests geteilter Zustand ist.

### TMDB-Metadaten (`lookup_media`)

```python
from ...web.tmdb_cache import lookup_media

info = lookup_media("Dark", media_type="tv", require_confident=True)
if info:
    tmdb_id = info["tmdb_id"]
    plot    = info["overview"]
```

Liefert das Metadaten-Dict (`tmdb_id`, `media_type`, `title`, `overview`,
`genres`, `providers`, `fsk`, `vote_average`, `trailer_key`, `recommendations`,
`raw_details`) oder **`None`**, wenn TMDB nicht konfiguriert ist, nichts
gefunden wurde oder das Ergebnis herausgefiltert wurde. Es gibt keinen
`{"found": False}`-Fall, den man prüfen müsste.

- `media_type="movie"` / `"tv"` verlangt genau diese Art von Treffer.
- `require_confident=True` verlangt, dass der zurückgegebene Titel wirklich zum
  angefragten passt. Die TMDB-Suche antwortet auf fast jede Anfrage mit
  *irgendetwas* — also einschalten, sobald das Ergebnis **angezeigt** wird und
  nicht nur die ID benutzt wird.
- API-Key, Anbieterland und UI-Sprache werden automatisch aufgelöst.
  `cineinfo_tmdb_api_key` selbst auszulesen, ist nicht nötig.

Ergebnisse werden 24 h gecacht und prozessweit ratenbegrenzt; die Funktion in
einer Schleife aufzurufen, ist also in Ordnung. Sie macht blockierendes
Netzwerk-I/O — größere Mengen gehören in einen
`register_background_worker`, nicht in einen Request-Handler.

### Listen-/Dict-Einstellungen (`get_json_setting` / `set_json_setting`)

```python
from ...web.db import get_json_setting, set_json_setting

rooms = get_json_setting("module:my_mod:rooms", [])
rooms.append(name)
set_json_setting("module:my_mod:rooms", rooms)
```

`json.dumps`/`json.loads` rund um `set_setting` bitte nicht selbst bauen. Ein
fehlender, leerer, ungültiger oder falsch geformter Wert wird geloggt und
liefert den Standardwert zurück — eine kaputte Zeile liest sich damit als „nicht
gesetzt", statt mitten im Request eine Ausnahme zu werfen. Der Standardwert wird
kopiert, nie geteilt, und Umlaute bleiben lesbar gespeichert.

Jeder Einstellungsschlüssel wird für sich geschrieben — `set_setting` ist ein
Upsert auf genau einen Schlüssel, das Speichern eines Werts kann also nie einen
anderen leeren. Einen Sammel-Aufruf „alle meine Einstellungen schreiben" gibt es
bewusst nicht.

Den bereits gespeicherten Wert noch einmal zu schreiben, bewirkt nichts: Es wird
nichts geschrieben und kein Änderungs-Listener läuft. `on_settings_changed(app,
keys)` feuert deshalb nur bei echten Änderungen, und zwar einmal pro Schwung von
Schreibvorgängen (alles, was ein Speichern schreibt, kommt gemeinsam in `keys`
an); dein Hintergrund-Worker wird für diesen Schwung einmal neu gestartet.
Schlüssel, die mit `module:<MODULE_ID>:__` beginnen, sind die interne
Buchführung des Kerns (z. B. die installierte Version) und lösen den Hook nie
aus. Ein Worker, der seinen eigenen Fortschritt per `set_setting` in seinem
Namensraum ablegt, startet sich bei jeder Änderung weiterhin selbst neu — solchen
Zustand besser in `registry.module_data_dir()` ablegen oder den Worker mit
`restart_on_settings=False` registrieren.

## Untertitelquellen (`register_subtitle_source`)

Der Download-Pfad sammelt Untertitel in drei Durchgängen: die Fassungen von
yt-dlp, die Player-Konfiguration des Hosters und — nur für die Sprachen, die
dann noch fehlen — eine *externe* Abfrage. OpenSubtitles.com ist die eingebaute
Umsetzung dieses dritten Durchgangs; `register_subtitle_source` erlaubt es einem
Modul, seinen eigenen Dienst (einen privaten Server, einen Fansub-Index, eine
kostenpflichtige API) in denselben Schritt einzuhängen.

```python
from ....subtitle_sources import register_subtitle_source

def fetch(video_path, have_langs, meta):
    # have_langs: ISO-639-2/B-Tags, die die Datei bereits hat -- diese nie
    # erneut laden. meta: {"query", "season", "episode", "imdb_id",
    # "tmdb_id"}, jeder Wert moeglicherweise None. Zurueckgegeben werden die
    # geschriebenen Sidecar-Dateien, benannt als <Videoname>.<Sprache>.<Endung>;
    # der bestehende Mux-Pfad nimmt sie von dort auf.
    if "ger" in have_langs:
        return []
    return []

register_subtitle_source(MODULE_ID, "myservice", "My Subtitle Service", fetch)
```

- `item_id` ist die id, die das Modul bereits an `register_thirdparty()`
  übergeben hat. Die Registrierung wird darüber verwaltet, also entfernt
  `unregister_module()` sie automatisch, sobald das Modul deaktiviert oder
  deinstalliert wird; der Modulmanager führt die Fähigkeit als
  `subtitle_source` → „Untertitelquelle" auf.
- `source_id` darf weder mit einer eingebauten Quelle (`RESERVED_SOURCE_IDS =
  {"opensubtitles"}`) noch mit der Quelle eines anderen Moduls kollidieren —
  beides löst eine Ausnahme aus.
- `fetch` läuft im Queue-Worker **zwischen Download und ffmpeg-Mux** und hält
  damit genau diese Episode auf: ein paar HTTP-Anfragen mit kurzen Timeouts,
  mehr nicht. Die Funktion darf nicht werfen — Ausnahmen werden gefangen und
  geloggt, eine Quelle, die jedes Mal wirft, ist aber nur Ballast.
- Gegenstücke: `unregister_subtitle_source(item_id)`,
  `thirdparty_subtitle_source_ids()`, `iter_subtitle_sources()`.

Referenzmodul: **`.examples/thirdparties/example_subtitle_source/`**.

## Reine Film-Inhaltsquellen (`register_provider` ohne `series_cls`)

Eine Seite mit Einzelfilmen und ohne Serien-/Staffel-Konzept — die Form, die
FilmPalast und filmo.to haben — registriert **nur** ein Episoden-Muster und
eine Episoden-Klasse:

```python
register_provider("my_movies", Provider(
    name="MyMovies",
    episode_pattern=MY_MOVIE_PATTERN,   # die Filmseite selbst
    episode_cls=MyMovie,                # series_cls / season_cls bleiben None
))
```

MediaForge erkennt diese Form selbst (`providers.is_movie_only()`) und stellt
jeden Film als eine synthetische Staffel mit einer Episode dar:

| Route | Antwort für einen reinen Film-Provider |
|---|---|
| `GET /api/series` | Metadaten aus der `episode_cls`, mit `is_movie: true` |
| `GET /api/seasons` | Eine einzelne Staffel: `season_number: 1`, `episode_count: 1`, `is_single_movie: true` |
| `GET /api/episodes` | Der Film selbst als Episode 1 der Staffel 1 |

Auch die Download-Benachrichtigung nutzt für solche Einträge die Film-Formulierung.

Bis August 2026 kannten die drei Routen nur die fest verdrahteten eingebauten
Filmseiten, ein reiner Film-Provider aus einem Modul bekam von allen dreien
einen **500er** (`TypeError: 'NoneType' object is not callable`, Issue #29):
URL-Auflösung, Suche und Download-Queue liefen, aber kein Poster lud und das
Detail-Fenster ging nie auf. Am Modul muss dafür nichts geändert werden — das
Filmmodell braucht aber die Attribute, die diese Routen lesen:

| Attribut | Pflicht | Wofür |
|---|---|---|
| `title` *oder* `title_de` | ja | Titel im Suchergebnis und im Detail-Fenster |
| `image_url` (oder `poster_url`) | ja | Poster; ein mit `/` beginnender Pfad wird gegen die eigene Domain aufgelöst |
| `description`, `genres`, `release_year` | nein | Detail-Fenster, bleibt sonst leer |
| `imdb` | nein | IMDb-ID als TMDB-Suchschlüssel (zuverlässiger als ein Titelabgleich) |
| `available_languages` | nein | Sprachauswahl; ohne das gilt der Film als einsprachig deutsch, wie FilmPalast |
| `available_providers` | nein | Hosterliste, bevor `GET /api/providers` läuft |
| `provider_data` | ja | Die eigentliche Hoster-Auflösung — String-Sprachschlüssel sind erlaubt |

## Deklarieren, was die Suchquelle führt (`media_types`)

```python
register_search_source(
    item_id, site_id, search_fn,
    label=None, adult=False, enabled_key=None,
    media_types=None,          # z. B. ["movies"] oder ["series"]
)
```

`media_types` ist eine Liste aus beliebigen der Werte `"movies"`, `"series"` und
`"adult"`. Die Angabe ist optional; ohne sie gelten **Filme und Serien** — denn
eine Quelle, die aus einer Abfrage herausfällt, ist eine Quelle, die
stillschweigend nicht funktioniert, während eine Quelle, die nach einem
Medientyp gefragt wird, den sie nicht hat, einfach nichts zurückgibt.

Genutzt wird es überall dort, wo eine Abfrage schon weiß, was sie sucht, und
keine Anfrage an eine Quelle verschwenden soll, die es gar nicht haben kann.
Aktueller Fall ist die „Streams finden"-Suche auf der Seerr-Anfragenseite: Eine
Filmanfrage fragt nur Filmquellen, eine Serienanfrage nur Serienquellen. Die
Deklaration spart der eigenen Seite also eine Anfrage pro solcher Suche — das
normale Suchfeld fragt weiterhin jede aktive Quelle, denn ein Stichwort sagt
nichts darüber, was es ist.

Serverseitig stehen die Entsprechungen der eingebauten Quellen in
`BUILTIN_SOURCE_MEDIA_TYPES` in `web/source_policy.py`, und
`GET /api/search/sources` liefert `media_types` pro Quelle mit, damit ein Client
dieselbe Entscheidung treffen kann.

## Wo eine Einstellungskarte landet

`settings_host` wählt die Seite; **die Seite wählt den Platz.** `settings_tab`
ist ein Wunsch, den der Host überstimmen darf — angewendet bei der
Registrierung durch `registry._placed_tab()`, damit alles Nachgelagerte die
tatsächliche Platzierung sieht:

| `settings_host` | Karte landet | `settings_tab` |
|---|---|---|
| `"integrations"` (Standard) | **Modulmanager → Modul-Einstellungen** | Wird auf `"thirdparty"` normalisiert und gespeichert, rendert aber nichts mehr |
| `"settings"` | **Modulmanager → Modul-Einstellungen** | Wird ignoriert (die Seite gruppiert nach Host) |
| `"notifications"` | Ein eigener Tab **plus** die Liste der Modul-Einstellungen | Eine eingebaute Kanal-Id oder der blanke Standard wird zu `module_<item_id>`; eine eigene Id bleibt |
| `"monitoring"` | Ein eigener Tab **plus** die Liste der Modul-Einstellungen | Dieselbe Regel |

Der **Third-Party**-Tab der Integrationsseite rendert überhaupt keine
Modul-Karten mehr — er ist jetzt nur noch für die Integrationen, die MediaForge
selbst mitbringt (Crunchyroll, Fernsehserien.de, ComicVine …). Ein Modul wird im
Modulmanager installiert, aktualisiert und entfernt, also wird es dort auch
konfiguriert; zwei Seiten, die dieselben Werte bearbeiten, sind zwei Stellen zum
Nachsehen und eine zum Vergessen.

„Was haben meine Module dieser Seite hinzugefügt?" hat pro Seite genau eine
Antwort — und hört auf, eine zu sein, sobald sich ein Modul auf dem
CineInfo-Tab oder in Telegrams Panel verstecken kann. Ein Modul, das einen
eigenen Tab will, wählt einen Host, der ihm einen gibt, keine Tab-Id.

Jede Modul-Karte steht unter **Modulmanager → Modul-Einstellungen**, nach Host
gruppiert — bei `notifications`/`monitoring` zusätzlich zur Karte auf der
eigenen Seite. Keine Kopie: beide Stellen fahren über dieselbe
`/api/settings/thirdparty/<id>`-API.

Der Knopf „Modul öffnen" im Modulmanager folgt derselben Teilung: Er verlinkt
für die Hosts `integrations` und `settings` auf `/module-settings?open=<id>` und
nur für `notifications`/`monitoring` auf `<Seite>?open=<id>#<Tab>`.

## Secrets

Ein `"secret"`-Feld, ein Schlüssel in `MODULE_SENSITIVE_SETTINGS` und alles, was
an `register_sensitive_keys()` übergeben wird, liegt verschlüsselt in der
Datenbank, und die generische Settings-API liefert statt des Werts eine Maske
(`registry.SECRET_MASK`) — ein `PUT`, das die Maske zurückschickt, bedeutet
„unverändert". Das gilt für **jeden** Schlüssel, den MediaForge als sensibel
kennt, nicht nur für Felder mit `type="secret"`: ein als normales Textfeld
angezeigtes Secret wird ebenfalls maskiert. Im Modul selbst ändert sich nichts,
`get_setting()` entschlüsselt wie gewohnt. Wer einen solchen Wert auf einer
eigenen Seite ausgibt, sollte es genauso halten — ein gespeichertes Secret
gehört nie ins HTML.

## Frontend-Bausteine

Statt eigenem CSS besser das vorhandene Vokabular nutzen:

- **Formular-Elemente** (`forms.css`): `.chb-main` für Checkboxen, `.toggle`
  für Ein/Aus-Schalter, `.mf-segmented`, `.mf-multiselect`, `.mf-chip`.
- **Layout und Inhalt** (`mf_components.css`, global geladen): `.mf-search`,
  `.mf-toolbar`, `.mf-poster-grid`, `.mf-timeline`, `.mf-progress`,
  `.mf-empty`, `.mf-pagination-bar`.
- **Farben** (`variables.css`): niemals Hex-Werte hart schreiben. Status-Pills
  nutzen das Paar `--success` + `--success-bg` (analog `--warning`, `--error`,
  `--info`); beide Hälften sind je Theme definiert.
- **Multi-Select** (`mf_multiselect.js`, auf jeder Seite geladen):
  `data-mf-multiselect` an ein `.mf-multiselect`-Wurzelelement schreiben —
  Öffnen/Schließen, das Zusammenfassungs-Label im Trigger, Klick nach außen
  bzw. Escape und die Positionierung (wird in scrollenden Containern nicht
  abgeschnitten) laufen dann von selbst, ohne Init-Aufruf, also auch für
  später per JS gerendertes Markup. Den Text über `data-none-label` /
  `data-many-label` / `data-max-names` steuern und auf
  `mf-multiselect-change` / `mf-multiselect-close` am Wurzelelement lauschen
  (`detail: {values, labels}`, bubbelnd). Helfer:
  `window.mfMultiSelect.values()`, `.labels()`, `.refresh()`, `.open()`,
  `.close()`, `.closeAll()`.
- **Escaping** (`mf_escape.js`, auf jeder Seite geladen): `window.mfEscape()`
  für alles, was ins HTML geht — quote-sicher, deckt also auch Attribute ab —
  und `window.mfSafeUrl()` für `href`/`src`. Keinen eigenen Escaper schreiben.
- **Polling** (`mf_poll.js`): `window.mfPoll(fn, ms)` statt `setInterval`,
  damit der Timer pausiert, solange der Tab versteckt ist. Wird der Tab wieder
  sichtbar, läuft ein Poll nur dann sofort, wenn sein letzter Lauf mindestens
  ein Intervall zurückliegt.
- **Schwere Bibliotheken bei Bedarf** (`base.html`): hls.js, pdf.js und
  epub.js (samt JSZip) werden nicht mehr auf jeder Seite geladen.
  `window.mfLoadLib("hls" | "pdf" | "epub")` aufrufen — das liefert ein
  Promise, das erfüllt wird, sobald die Bibliothek bereitsteht (sofort, wenn sie
  schon geladen ist) — und danach `Hls`, `pdfjsLib` bzw. `ePub` verwenden.
- **Einstellungen für jedes Konto**: `GET /api/settings/client` liefert jedem
  angemeldeten Konto die schreibgeschützte Teilmenge der Einstellungen, die die
  Seiten brauchen (Sprachtrennung und -gruppen, Sync-Zeitplan,
  CineInfo-Anzeige, Crunchyroll/Fernsehserien, Quellen-Layout).
  `/api/settings` antwortet normalen Konten mit 403, eine Modulseite darf es
  also nicht lesen.
- **Request-Größe**: Bodys über 16 MB werden mit `413` abgewiesen, bevor sie
  gelesen werden. Ein Modul-Endpoint unter `/api/`, der mehr braucht, kann die
  Grenze für seine eigene Anfrage mit `request.max_content_length = <Bytes>`
  anheben, bevor er den Body liest.
- **Das geteilte Serien-/Detail-Modal** (`templates/shared_modals.html`): Ein
  schlichtes `{% include "shared_modals.html" %}` im eigenen Template genügt —
  die `<option>`-Werte für Sprache und Hoster (`lang_labels`,
  `sto_lang_labels`, `supported_providers`), die es braucht, kommen jetzt aus
  einem globalen Context-Processor, also ohne View-Argumente und ohne Änderung
  an der Route. Vorher übergaben vier Routen sie und alle anderen nicht — das
  ergab zwei leere Auswahlfelder, ohne irgendeinen Fehler.
  `supported_providers` wird pro Request gelesen, ein über `register_hoster()`
  ergänzter Hoster erscheint also ohne Neustart — auch in den Hoster-Auswahlen
  der Einstellungen und von Auto-Sync. Für in JS gebaute Selects enthält
  `window.MF_PROVIDERS` dieselbe Liste, und `window.mfSelectValue(select, value)`
  wählt einen gespeicherten Wert und ergänzt die Option, wenn sie fehlt (ein
  abgeschalteter Hoster), damit ein späteres Speichern nie einen leeren Wert
  schickt. Deaktivieren, Deinstallieren oder ein Live-Upgrade des Moduls
  entfernt Name, Host-Muster und Header des Hosters wieder, sodass sein nächstes
  `register(app)` ihn ohne Neustart neu registrieren kann.

## Übersetzungen

Modul-Templates verwenden `{{ _('...') }}` wie der Core; ein Modul bringt
seinen eigenen Katalog unter `<modul>/translations/<locale>/LC_MESSAGES/` mit.
Nach dem Bearbeiten einer `.po` muss `pybabel compile` laufen — ohne diesen
Schritt bleibt die Änderung zur Laufzeit wirkungslos.

## `register_home_panel` — eine Karte auf dem Dashboard-Tab

Jedes registrierte Panel wird eine eigene Karte im Tab **Dashboard**, neben
den eingebauten (Warteschlange, Aktivität, Mediathek und — für Admins —
Speicher und System). Die Übersicht besteht aus 2 oder 3 Spalten; jede Karte
wählt eine Spalte und eine Position darin. Das Panel eines Moduls startet in
der mittleren Spalte; das Konto kann es per Ziehen beliebig verschieben oder
über Einstellungen/Profil → Startseite → „Spalten" / „Kartenreihenfolge".
Beides ist eine Konto-Einstellung.

Auf dem Handy stapeln sich die Spalten zu einer, in der Reihenfolge Spalte 1
→ 2 → 3 — ein Modul-Panel braucht also nichts Mobil-Spezifisches.

> Zwei frühere Layouts wurden entfernt: das frei positionierbare Kartenraster
> (Beta) und die vier benannten Sektionen. An einem Modul ändert sich nichts —
> Paneldaten und die Registrierung unten sind unverändert.

Nur „Alles auf einer Seite" (Einstellungen → Startseite → „Startseiten-Tabs")
nutzt noch die Ein-Knopf-ein-Feld-Leiste, die dieser Abschnitt früher
beschrieb — siehe `static/home_panel_bar.js` für dieses ältere Layout, das
dieselbe `register_home_panel()`-Registrierung unten liest, ohne
Zusatzaufwand.

Ein Modul ergänzt seinen eigenen:

```python
from mediaforge.home_panels import register_home_panel

def my_panel():
    return {
        "stats": [{"label": "Wartet", "value": "3", "tone": "warn"}],
        "items": [{"title": "Irgendwas", "sub": "vor 2 Min.",
                   "percent": 40, "href": "/mymodule", "tone": "ok"}],
        "link":  {"href": "/mymodule", "label": "Öffnen"},
        "empty": "Nichts zu tun.",
    }

register_home_panel(
    item_id="mymodule",          # die id aus register_thirdparty()
    panel_id="mymodule",         # eindeutig; die eingebauten ids sind reserviert
    label="Mein Modul",
    view=my_panel,               # wird nur beim Öffnen aufgerufen
    badge=lambda: 3,             # OPTIONAL, läuft bei jedem Startseitenaufruf
    badge_label="{} Aufträge warten",  # OPTIONAL, der Tooltip zum Badge
    badge_suffix="",             # OPTIONAL, eine Einheit ("%", "GB"), max. 4 Zeichen
    badge_tone="info",           # OPTIONAL: info | err | level | muted
    admin_only=False,
    icon="M3 6h18M3 12h18",      # OPTIONAL, SVG-Pfaddaten für einen 24x24-Pfad
    multi=False,                 # OPTIONAL, erlaubt eine 2./3. Karte im Dashboard
)
```

Was man wissen sollte:

- **`multi` ist für Felder, deren Daten selbst variieren, nicht für mehr
  Platz.** Es gibt keine Konfiguration pro Instanz — `view` bekommt keine
  Argumente —, jede Karte deines Feldes zeigt also immer denselben Inhalt.
  Auf `False` (Standard) lassen, außer deine Daten sind ein Shuffle/eine
  Stichprobe, die tatsächlich zweimal auf demselben Board sehenswert ist.

- **Ein Badge ist eine *Art* von Zahl — `badge_tone` sagt welche.** `info`
  (Standard) ist eine To-do-Zahl, `err` heißt "etwas ist kaputt", `level`
  ist ein Prozentwert (ab 90 gelb, ab 95 rot; zusammen mit
  `badge_suffix="%"` verwenden), `muted` ist eine reine Gesamtzahl. Ohne
  Einheit liest man jedes Badge als "so viele Dinge warten auf mich" —
  bei einem Füllstand ist das falsch, und genau deshalb hatte der
  eingebaute Speicher-Knopf vorher gar kein Badge.
- **Ein Badge ohne `badge_label` ist ein Rätsel.** Der Text wird zum Tooltip
  des Knopfes und zu seinem zugänglichen Namen, `{}` wird durch die Zahl
  ersetzt. Der eingebaute System-Knopf kam ohne aus, und seine „58" wurde für
  eine Versionsnummer und für einen Fehlercode gehalten, bevor jemand
  herausfand, dass sie fehlgeschlagene Downloads zählt. Übersetzt schicken,
  wie `label`.
- **`view` ist faul, `badge` nicht.** Der Feldinhalt wird geholt, wenn der
  Nutzer das Feld öffnet, und danach alle 20 s aktualisiert (nur solange der
  Tab sichtbar ist). Das Badge läuft bei *jedem* Aufruf der Startseite für
  *jedes* registrierte Feld — also ein billiger COUNT, niemals ein
  Netzwerkaufruf.
- **Text, kein Markup.** Jeder String wird clientseitig escaped. Unbekannte
  Schlüssel fallen weg, `percent` wird auf 0–100 begrenzt, und `href` muss ein
  seiteninterner Pfad sein (`/library`); absolute oder protokollrelative URLs
  werden entfernt. Höchstens 12 Einträge und 6 Kennzahlen pro Feld.
- **`action` statt `href` für Modals.** Manches ist keine Seite: die
  Warteschlange ist ein Modal aus `base.html`, eine Route `/queue` gibt es
  nicht. `"action": "queue"` öffnet den Warteschlangen-Hub; die Liste der
  erlaubten Aktionen ist fest (`PANEL_ACTIONS`), ein Feld kann also keine
  eigene JS-Funktion benennen.
- **Deine Texte übersetzt du selbst.** Die eingebauten Felder schicken
  i18n-Schlüssel, die das Template auflöst; ein Modul schickt fertigen Text,
  weil der Core einen Text nicht übersetzen kann, den er nie gesehen hat.
- **`admin_only=True` wird serverseitig durchgesetzt**, in der Liste *und* in
  der Feld-Route — ein Nicht-Admin bekommt 403, nicht nur einen versteckten
  Knopf.
- **Ein Feld, das eine Ausnahme wirft, zerlegt die Seite nicht**: die Leiste
  funktioniert weiter, das Feld meldet sich als nicht verfügbar. Genauso bei
  einem Badge (zählt dann als 0).
- Das Aufräumen läuft über `item_id` automatisch — wird das Modul
  deaktiviert, verschwindet der Knopf.

Welches Feld zuletzt offen war, steht am Konto — die Startseite kommt so
zurück, wie man sie verlassen hat.
