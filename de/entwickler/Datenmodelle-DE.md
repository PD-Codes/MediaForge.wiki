# Datenmodelle

> 🌐 [English](Data-Models) · **Deutsch**

## Quellen-Registry (`providers.py`)

Jede Streaming-Quelle ist als `Provider`-Dataclass registriert: URL-Patterns (Serie/Staffel/Episode) plus die zugehörigen Modellklassen.

| Quelle | series_cls | season_cls | episode_cls |
|---|---|---|---|
| AniWorld | `AniworldSeries` | `AniworldSeason` | `AniworldEpisode` |
| SerienStream (serienstream.to) | `SerienstreamSeries` | `SerienstreamSeason` | `SerienstreamEpisode` |
| FilmPalast | — | — | `FilmPalastEpisode` (Filme haben keine Staffel-Struktur) |
| MegaKino (Serie) | `MegakinoSeries` | `MegakinoSeason` | `MegakinoEpisode` (ein Post = eine Staffel; synthetische `…?episode=N`-URLs) |
| MegaKino (Film) | — | — | `MegakinoMovie` |
| hanime (18+) | `HanimeSeries` | `HanimeSeason` | `HanimeEpisode` (Franchise = Serie; synthetische `…?ep=N`-URLs; per Browser aufgelöste AES-128-HLS) |

`resolve_provider(url)` normalisiert die URL (z. B. `/serie/stream/<slug>` → `/serie/<slug>`, Trailing-Slash) und liefert den passenden Provider — oder wirft `ValueError("Unsupported URL")`.

```python
from mediaforge.providers import resolve_provider

prov = resolve_provider("https://aniworld.to/anime/stream/one-piece")
series = prov.series_cls(url="https://aniworld.to/anime/stream/one-piece")
```

## Series

Lazy-ladende Properties (HTML wird erst beim ersten Zugriff geholt und gecacht):

`title`, `title_cleaned`, `description`, `genres`, `release_year`, `poster_url`, `directors`, `actors`, `producer`, `country`, `age_rating`, `rating`, `imdb` (IMDB-ID), `mal_id` (nur AniWorld), `has_movies`, `seasons`, `season_count`.

> Hinweis Poster-URLs: Manche serienstream.to-Serien verwenden im Poster-Pfad eine Hash-ID statt des Serien-Slugs — die Extraktion ist entsprechend generalisiert.

## Season

`AniworldSeason(url, series=None)` — Properties u. a. `season_number`, `episodes`, `are_movies` (AniWorld-„Filme“-Staffel, wird z. B. von AutoSync übersprungen).

## Episode

Kernklasse für Downloads:

```python
ep = prov.episode_cls(
    url="https://aniworld.to/anime/stream/x/staffel-1/episode-1",
    selected_language="German Dub",
    selected_provider="VOE",
    selected_path="/pfad/optional",   # optional
)
ep.download(cancel_event=event)        # blockiert; bricht bei gesetztem Event ab
```

- **`provider_data`** (Property): Mapping `(Audio, Subtitles) → {Hoster → Embed-URL}` — Grundlage für Sprachprüfungen (z. B. in AutoSync) und die Hoster-Auswahl. Die Episodenklasse eines Moduls darf stattdessen einen **einfachen String** als Key verwenden (`"German Dub" → {Hoster → Embed-URL}`); `/api/providers` nimmt so einen Key als das Label, das er schon ist.
- **`download()`**: Extraktor aufrufen → Direktlink → yt-dlp/FFmpeg → Zieldatei gemäß `MEDIAFORGE_NAMING_TEMPLATE`; setzt Sprach-Tags (`deu`/`eng`/`jpn`) auf Audio-/Subtitle-Spuren. Der Pfad der fertigen Datei liegt danach in `_episode_path`.
- Fortschritt wird global über `models/common/common.get_ffmpeg_progress()` veröffentlicht (Phase `download` = yt-dlp, `ffmpeg` = Muxing) — die Queue-UI und `/api/v1/status` lesen daraus.

## Sprachsystem (`config.py`)

Site-Sprach-Keys werden auf semantische Enums gemappt:

| Key | Label (aniworld) | Audio | Untertitel |
|---|---|---|---|
| 1 | German Dub | GERMAN | — |
| 2 | English Sub | JAPANESE | ENGLISH |
| 3 | German Sub | JAPANESE | GERMAN |
| 4 | English Dub | ENGLISH | — |

serienstream.to nutzt dieselben Keys mit eigenen Labels (1 = German Dub, 2 = English Dub, 3 = English Dub mit German Sub). Hilfs-Maps: `LANG_KEY_MAP`, `LANG_LABELS`, `LANG_CODE_MAP` (ISO-639-2 für FFmpeg-Tags) und die Inversen.

## URL-Patterns

In `config.py` als kompilierte Regexe definiert (`MEDIAFORGE_SERIES_PATTERN`, `…_SEASON_…`, `…_EPISODE_…`, analog `SERIENSTREAM_*`, plus `FILMPALAST_EPISODE_PATTERN` in `providers.py`). AniWorld-Episode-URLs decken auch Filme ab (`/filme/film-N`).

## Audio-/Subtitles-Enums

Die `Audio`-/`Subtitles`-Enums, auf die sich diese Seite stützt, sind **kein** gemeinsames Paar. `models/s_to/episode.py` definiert eigene (`Audio.GERMAN` / `ENGLISH` / `JAPANESE`, `Subtitles.NONE` / `GERMAN`), bewusst getrennt von denen in `config.py`, die AniWorld nutzt — s.to bietet eine Kombination „English Audio + German Sub“, die AniWorlds `LANG_KEY_MAP` so nicht abbildet.

Weil es zwei verschiedene Enum-Klassen sind, unterscheidet `download()` in `models/common/common.py` die beiden über `hasattr(self, "_normalize_language")` und nicht über `isinstance`.

## `episode_number` vs. `file_episode_number`

Ein echter Vertrag, über den man leicht stolpert: **`episode_number` ist das, was die Seite anzeigt und wonach Filter gehen; `file_episode_number` ist das, was gegen Dateien auf der Platte gematcht wird.**

Grund ist AniWorlds absolute Episodennummerierung (Option `aniworld_absolute_episodes`): Eine Episode mit dem Titelmarker `… [Episode 062]` bleibt in der Staffel, in der AniWorld sie listet, wird aber als `S02E062` statt `S02E002` geschrieben.

- `episode_number` — die staffelrelative Nummer aus der URL. Anzeige, Filter, alles Benutzersichtbare.
- `absolute_episode_number` — aus dem `[Episode NNN]`-Titelmarker geparst, sonst `None`. Nur AniWorld.
- `file_episode_number` — die Nummer, aus der Ordnerpfad und Dateiname gebaut werden. Gleich `episode_number`, außer die absolute Nummerierung ist an **und** diese Episode trägt tatsächlich einen Marker. Filme (`/filme`) werden nie umnummeriert.
- `file_number_candidates` — jedes `(Staffel, Episode)`-Paar, das eine Datei zu dieser Episode tragen kann, das aktuelle Schema zuerst. Für „habe ich das schon?“ — sonst sähe nach dem Umschalten der Option eine vorhandene Bibliothek leer aus und die ganze Serie würde ein zweites Mal unter dem anderen Schema geladen.

Alle drei liegen in `models/aniworld_to/episode.py`. **Kein anderer Provider hat sie** — s.to-, MegaKino-, FilmPalast- und hanime-Episoden kennen nur `episode_number`. Jede Aufrufstelle muss deshalb `getattr(ep, "file_episode_number", ep.episode_number)` bzw. `getattr(ep, "file_number_candidates", ((season, ep.episode_number),))` verwenden. Tatsächliche Konsumenten heute: der Pfad-/Dateinamen-Aufbau in `models/aniworld_to/episode.py`, die Skip-Prüfung in `web/autosync_worker.py` und der OpenSubtitles-Metadaten-Builder in `models/common/common.py`.

## `models/common/`

Die site-unabhängigen Teile, die sich alle Episodenmodelle teilen. `models/common/__init__.py` re-exportiert `ProviderData`, `check_downloaded`, `clean_title`, `loose_title_key`, `titles_match` sowie die gemeinsamen Episoden-Aktionen `download()` / `watch()` / `syncplay()` aus `common.py`.

### `loose_title_key()` / `titles_match()` — gehört dieser Ordner zu diesem Titel?

Zwei Helfer in `common.py` für die eine Frage, die jedes „Schon heruntergeladen"-Abzeichen stellt: Gehört dieser Ordner auf der Platte zu dieser Karte?

- `loose_title_key(title)` reduziert einen Titel auf seine Buchstaben und Ziffern, kleingeschrieben — keine Leerzeichen, keine Satzzeichen, keine Bindestriche.
- `titles_match(folder_name, title)` vergleicht die beiden losen Keys **in beide Richtungen**: Der Ordner-Key darf mit dem Titel-Key beginnen, oder der Titel-Key mit dem Ordner-Key. Die Gegenrichtung verlangt zusätzlich, dass der Ordner-Key mindestens 10 Zeichen lang ist — so kann ein Ordner `Naruto` nicht `Naruto Shippuden` für sich beanspruchen.

Vier Aufrufstellen machten das vorher per Hand als `folder.name.lower().startswith(provider_title)`. Genau deshalb erschien ein Häkchen beim einen Provider und beim anderen nicht: Ein Serienordner ist nach dem Provider benannt, der ihn **zuerst** heruntergeladen hat, jede andere Schreibweise desselben Titels ging also daneben. `static/app.js` enthält den JS-Zwilling (`_looseTitleKey` + `_looseFolderHolds`), damit die Abzeichen im Browser mit dem Backend übereinstimmen.

Bewusst außerhalb des Anspruchs: Titel ohne gemeinsames Präfix. `Attack on Titan` und `Shingeki no Kyojin` sind dieselbe Serie und werden hier nicht zusammenfinden — dafür braucht es eine Id, keine String-Akrobatik. Genau die liefert `web/library_aliases.py` (siehe unten); `titles_match()` bleibt eine reine String-Funktion, beide werden nebeneinander befragt.

### `web/library_aliases.py` — unter welchen Namen ein Ordner zu finden ist

Wo `titles_match()` endet, wird die Verbindung nachgeschlagen statt geraten. Jeder Bibliotheksordner wird **einmal** im Hintergrund gegen TMDB aufgelöst; der lokalisierte Titel, der Titel in der Originalsprache und die `alternative_titles` von TMDB landen in der Tabelle `library_aliases` (siehe [Datenbank](Datenbank-DE)).

| Funktion | Zweck |
|---|---|
| `alias_index()` | `{loose_title_key: folder}` über alles bisher Aufgelöste — ein SQL-Read, gebaut für Aufrufer, die viele Titel auf einmal fragen. |
| `folder_holds_title(folder_name, title, index=None)` | Das alias-bewusste Gegenstück zu `titles_match()`: Gehört *dieser* Titel zu *diesem* Ordner? |
| `folder_for_title(title, index=None)` | Welcher Ordner (falls einer) diesen Titel hält. |
| `resolve_pending(limit=RESOLVE_BATCH)` | Ein Stapel noch nicht aufgelöster Ordner; liefert zurück, wie viele geschrieben wurden. |
| `start_alias_resolver()` | Startet die Hintergrundschleife. |

Konstanten: `RESOLVE_INTERVAL` 900 s, `RESOLVE_BATCH` 25, `RETRY_MISS_AFTER` 30 Tage.

Vier Entscheidungen, die man behalten sollte:

- **Persistiert, nicht gecacht.** `tmdb_cache` ist nach dem fragenden Titel geschlüsselt und läuft nach 24 h ab — richtig für „welche Bewertung hat diese Karte", nutzlos für eine Tatsache über einen Ordner.
- **Nie innerhalb eines Requests aufgelöst.** In `GET /api/downloaded-folders` würde das den ersten Startseiten-Aufruf einer großen Mediathek zu einer Wartezeit von Minuten machen. Die Route liefert, was schon aufgelöst ist; für den Rest antwortet der Textvergleich wie bisher.
- **Nur sichere Treffer.** Ein unscharfer TMDB-Treffer steuert keine Namen bei. Ein falscher Alias erzeugt ein falsches „Vorhanden" und unterdrückt damit stillschweigend einen gewollten Download — schlechter als der Fehltreffer, den er beheben würde.
- **Kein API-Schlüssel, keine Arbeit.** Ohne CineInfo/TMDB tut das Modul gar nichts und meldet nichts.

### `ProviderData`

Die Klasse hinter dem oben dokumentierten `provider_data`-Mapping. Sie kapselt `dict[(Audio, Subtitles)][Hoster] -> URL` und verhält sich wie ein Dictionary: `get((audio, subs))` liefert `{}` für einen unbekannten Key, `__getitem__` wirft. `__str__` rendert einen lesbaren Block („German audio + English subtitles / - VOE -> …“) — das, was die CLI ausgibt.

**String-Keys sind erlaubt.** `/api/providers` versteht beide Key-Formen: Ein `(Audio, Subtitles)`-Tupel wird über die Sprach-Maps in ein Label übersetzt, ein einfacher String-Key wird als das Label genommen, das er schon ist. Ein Modul darf die Enums also komplett auslassen und `{"German Dub": {"VOE": url}}` schreiben — genau das, was `.examples/thirdparties/README.md` und `example_content_source/source.py` immer schon dokumentiert haben. Vorher fiel ein String-Key stillschweigend weg und das Serien-Modal des Moduls öffnete mit leeren Sprach- und Hoster-Auswahlen. Eingebaute Tupel-Keys bleiben unverändert.

### `dupecheck.py` — Duplikat-Behandlung

Zwei Opt-in-Prüfungen, die laufen, wenn die Episode schon auf der Platte liegt. Beide standardmäßig **aus**.

- **`dl_quality_upgrade`** — die Formate der Quelle werden aufgezählt (yt-dlp, nur Metadaten, es wird nichts geladen) und mit der Datei auf der Platte verglichen. Bewusst über yt-dlp und **nicht** über ffprobe: Die aufgelöste Stream-URL ist meist eine HLS-*Master*-Playlist, und ffprobe meldet die Variante, auf die diese Playlist voreingestellt ist, während der Download selbst `bestvideo+bestaudio/best` nimmt. Nur eine echt höhere Videohöhe (`HEIGHT_TOLERANCE` 32 px) oder eine spürbar höhere Bitrate bei gleicher Höhe (`BITRATE_MARGIN` 0,20) zählt als besser; alles Unbekannte zählt als *nicht* besser. `is_better_quality()`, `explain()`.
- **`dl_audio_track_merge`** — die Episode existiert in einer anderen Sprache und der aktuelle Job ist eine andere. Mit Sprachtrennung (oder `{language}` im Namensschema) liegt diese Datei in einem anderen Ordner unter anderem Namen, der Mux-Pfad sah sie also nie und schrieb ein Beinahe-Duplikat. `find_existing_variant()` schließt die Lücke, indem es dieselbe Episode über die Geschwister-Sprachordner auflöst — gematcht wird über ein `S01E01`-/`1x01`-Token, nicht über den vollen Namen.

### Die Untertitel-Kette

`_gather_subtitles()` in `models/common/common.py` durchläuft drei Stufen, die günstigste zuerst — damit die drei Download-Zweige (voll / nur Audio / nur Video) nicht auseinanderdriften:

1. **yt-dlp-Sidecars** (`subtitles.py`) — jede Untertitelvariante, die der Stream selbst anbietet, wird neben das Video geschrieben und als getaggte Soft-Sub-Spur in die .mkv gemuxt. Einstellung `dl_subtitles`, standardmäßig **an**; gedeckelt auf `MAX_SUBTITLE_TRACKS` (12). `writeautomaticsub` bleibt bewusst aus — ASR-Captions sind nicht die Untertitel der Quelle.
2. **Die Player-Konfiguration des Hosters** (`fetch_hoster_subtitles()`) — Spuren, die ein Extraktor außerhalb des Streams meldet.
3. **OpenSubtitles.com** (`opensubtitles.py`) — extern, standardmäßig aus (`opensubtitles_enabled` plus Zugangsdaten), und nur für Sprachen, die nach 1 und 2 noch fehlen. Zuerst `moviehash` (Größe + erste/letzte 64 KiB — identifiziert das exakte Release, damit stimmt das Timing), danach Titel + `season_number`/`episode_number`. Das Tageskontingent wird prozessweit gecacht, und die URL aus der `/download`-Antwort wird gegen `_ALLOWED_DOWNLOAD_HOSTS` und ausschließlich https geprüft, damit eine gefälschte Antwort nicht zur SSRF wird.

Nichts in dieser Kette darf werfen: Ein fehlender Untertitel ist ein kosmetischer Verlust, das Video ist das Ergebnis. Sprachcodes werden auf ISO 639-2/B normalisiert (`normalize_lang()`, damit eine `ger`- und eine `deu`-Spur nicht zwei Sprachen sind).

Stufe 3 ist erweiterbar. `subtitle_sources.py` (Core, ohne `mediaforge.web`-Import) bietet `register_subtitle_source(item_id, source_id, label, fetch)` / `unregister_subtitle_source(item_id)`; `fetch(video_path, have_langs, meta) -> [Path, …]` darf eine Sprache aus `have_langs` **nie** erneut holen und liefert Sidecars mit dem Namen `<Video-Stem>.<lang>.<ext>`. `opensubtitles` ist eine reservierte `source_id`. Registrierungen hängen an der `item_id`, sodass `unregister_module()` in `web/thirdparties/registry.py` sie beim Deaktivieren eines Moduls wieder entfernt.

## `models/direct_link/` — der Direct-Link-Pfad

Ein Direktlink hat keine Serien-/Staffel-/Hoster-/Dub-Sub-Struktur, die abgeglichen werden müsste: Der Benutzer fügt eine rohe Stream-URL ein (typischerweise eine `.m3u8`-Master-Playlist, aber alles, was yt-dlp kann, funktioniert), wählt eine der geprobten Qualitätsvarianten und gibt dem Job einen Dateinamen. Dieser Pfad umgeht `resolve_provider()` daher komplett — `web/queue_worker.py` verzweigt auf `item.get("provider") == "Direct"` und konstruiert die Klasse direkt.

### `episode.py` — `DirectLinkEpisode`

`DirectLinkEpisode(url, title, selected_path=None, format_id=None, source_provider=None)`. Die Klasse existiert nur, um die kleine Schnittstelle zu erfüllen, die die Dispatch-Schleife des Queue-Workers von einem „Episoden“-Objekt erwartet (`.download(cancel_event=…)`, `._episode_path`, `title_cleaned`) — so bleiben Retry-, Watchdog- und History-Mechanik unverändert nutzbar. Ausgabe ist immer `<Ordner>/<title_cleaned>.mkv`; `format_id` fällt auf `bestvideo+bestaudio/best` zurück.

`download()` **führt die Erkennung immer neu aus**, statt das zur Probe-Zeit Aufgelöste wiederzuverwenden — viele Embed-Hoster geben kurzlebige, signierte CDN-URLs aus, die ablaufen, während der Job noch in der Warteschlange steht. Der erste Versuch darf den 10-Minuten-Resolve-Cache nutzen, ein Retry erzwingt eine frische Auflösung.

### `resolver.py`

Die Schicht „welche Hoster können wir selbst auflösen“. Die Hoster-Liste wird zur Laufzeit abgeleitet, nicht hart kodiert: Jeder Name aus `_HOSTER_DOMAINS` in `models/megakino_to/scraper.py` bleibt genau dann erhalten, wenn `extractors/provider/` einen echten (nicht Stub-)Extraktor dafür hat — `_extractor_implemented()` probiert ihn mit leerer URL an und wirft alles raus, was `NotImplementedError` wirft. `fast_providers()` liefert sie in der vom Benutzer konfigurierten Reihenfolge (Einstellungen → Hoster-Reihenfolge).

`FAST_PROVIDERS` ist eine Instanz von **`_FastProviderSet`**, einer lebenden Sicht auf `fast_providers()` statt des früheren hart kodierten Sets — vorhandene `name in FAST_PROVIDERS`-Prüfungen funktionieren weiter, greifen aber neu aktivierte Hoster ohne Neustart auf.

`resolve_stream_for_provider(name, url, timeout=12)` ruft den Extraktor dieses Hosters auf und liefert `(stream_url, headers)`; die Header kommen aus `PROVIDER_HEADERS_D` plus `DIRECT_LINK_USER_AGENT` (ein Desktop-Chrome-UA — manche CDNs weisen yt-dlps Standard rundweg ab).

### `probe.py`

`discover_and_resolve(url, timeout=12, use_cache=True)` ist die komplette Pipeline, identisch genutzt vom Probe-Schritt und von der erneuten Auflösung zur Download-Zeit. In dieser Reihenfolge, wobei jede Stufe *alle* ihre Kandidaten durchprobiert (ein Link, der nur wie ein unterstützter Hoster aussieht, ist oft ein toter Mirror):

1. *url* selbst, wenn sie bereits ein bekannter Embed-Hoster-Link ist (`detect_fast_provider()`).
2. `find_candidate_urls_in_page()` — ein statischer HTML-Scan nach eingebetteten Hoster-Links (iframe/href sowie URLs in Inline-`<script>`-JSON, nachdem `\/` entschärft wurde), sortiert nach der Hoster-Reihenfolge des Benutzers. Einen Link, den eine Seite erst per klickgetriebenem AJAX-Aufruf preisgibt, findet er nicht.
3. `browser_sniff.sniff_media_url()` — letzte Instanz.

Zurück kommt immer `(provider_name_oder_None, stream_url, headers)`; bei komplettem Fehlschlag `(None, url, {"User-Agent": …})`, damit der Aufrufer die URL noch an yt-dlps generische Extraktion geben kann.

> **SSRF-Sperre.** Direct Link holt, probet und rendert notfalls headless jede URL, die ein angemeldeter Benutzer einfügt. `assert_safe_url()` weist deshalb Nicht-http(s)-Schemata und private/Loopback-/Metadaten-Adressen ab und wirft **`UnsafeUrlError`** (Unterklasse von `ValueError`). Es nutzt `is_safe_url()` aus `web/stream_proxy.py` — dieselbe Prüfung wie der HLS-Proxy — lazy importiert, damit die Modellschicht keine Import-Zeit-Abhängigkeit zum Web-Paket bekommt. Geprüft werden die eingefügte URL, jeder Redirect-Hop (Redirects werden manuell verfolgt, bis `MAX_PAGE_REDIRECTS`, sodass jeder Hop *vor* dem Abruf geprüft wird), jeder Kandidat aus der Seite und die Stream-URL, die der Hoster am Ende zurückgibt.

`probe_direct_link_formats(url)` ist der nur lesende „was steckt da drin“-Schritt hinter dem Format-Auswahl-Modal: Er liefert `{"title", "provider", "formats"}`, wobei `formats[0]` immer der sichere Standard `bestvideo+bestaudio/best` ist und der Rest ein Eintrag pro Auflösung (höchste Bitrate gewinnt), mit angehängtem `+bestaudio` bei reinen Video-HLS-Renditionen.

### `browser_sniff.py`

Site-unabhängiger Fallback: die Seite in einem Headless-Browser rendern (patchright; fehlt es, kommt `None` zurück), den Netzwerkverkehr beobachten und die erste `.m3u8`-/`.mp4`-Anfrage zurückgeben, die kein offensichtliches Werbe-Rauschen ist. Die Wiedergabe wird mit ein paar Klicks in die Mitte angestoßen, weil viele Player die echte Medienanfrage erst nach einem Klick absetzen (Autoplay blockiert oder ein „Click to play“-Overlay). Die zurückgegebenen Header tragen einen `Referer` der Ursprungsseite. Wird nur zuletzt versucht — ein Browserstart kostet Sekunden.

## Bücher / eBooks (`web/books/`)

Bücher bekommen einen eigenen Indexlauf und liegen unter einem **separaten `books`-Schlüssel** im Library-Cache, neben `titles`. Genau darum geht es bei der Trennung: Nichts aus der Video-Pipeline — Scan, Statistik, Kalender, Auto-Sync, Upscaling — kann von einem Bucheintrag erreicht werden. Weil `set_library_cache()` die ganze Zeile ersetzt, muss ein reiner Video-Teilupdate `books` / `books_version` ausdrücklich mitschleppen, sonst leert sich das Regal stillschweigend bis zum nächsten Vollscan.

Der Video-Scanner in `routes/library.py` ist **positionsbasiert** (ein Verzeichnis unter dem Bibliotheks-Root ist ein Titel; eine Datei zählt nur, wenn ihr Name einen `SxxExx`-Marker trägt). Beides überlebt ein Calibre-Layout nicht, wo der oberste Ordner der *Autor* ist und das Buch eine Ebene tiefer in `Titel (id)/` liegt. Der Buch-Scan ist deshalb **endungsgetrieben**: Jede Datei unter der Basis, in beliebiger Tiefe, deren Endung ein Buchformat ist, ist ein Kandidat. Wo sie liegt, *informiert* nur die Metadaten; es entscheidet nie, ob sie zählt.

- **`scanner.py`** — `scan_books(base)`. Läuft den Baum ab, baut Kandidaten, merged sie und erzeugt die Bucheinträge, die die API liefert. Öffnet nie ein EPUB/MOBI/PDF; gelesen werden das Dateisystem plus `metadata.opf` und Calibres `metadata.db`, sofern vorhanden. Einträge tragen `key`, `title`, `sort_title`, `authors`, `series`/`series_index`, `language`, `isbn`, `published`, `publisher`, `rating`, `description`, `tags`, `cover_path`, `formats`, `total_size`, `added_at`, `media_kind: "book"`. Das Scan-Ergebnis ist über `BOOKS_FORMAT_VERSION` versioniert.
- **`identity.py`** — reine String-Logik (kein Dateisystem, keine DB), die entscheidet, **welche Dateien dasselbe Buch sind**. Dieser Teil muss stimmen: zu eifrig, und zwei Bücher fallen zu einer Karte zusammen; zu zaghaft, und derselbe Roman taucht fünfmal auf — was nicht hypothetisch ist, denn Calibre legt einen Datensatz *pro Format* an, also sind EPUB + MOBI + AZW3 + PDF vier Ordner mit vier `metadata.opf`, plus die lose Kopie im Bibliotheks-Root. `normalize()`, `clean_title()`, `split_filename()` (Stem → Titel/Autor), `split_series()`, `group_key(title, author)` und `merge_groups(candidates)`.
- **`opf.py`** — `parse_opf()` für Calibres `metadata.opf`-Sidecar. Die besten Metadaten, ohne das Buch zu öffnen, und sie tragen den *ungekürzten* Titel, den der Dateiname nicht hat. Auf 512 KB gedeckelt gegen XML-Bomben.
- **`calibre_db.py`** — `load_catalogue()` / `lookup()` gegen `metadata.db`, strikt nur lesend geöffnet (`file:…?mode=ro&immutable=1`, also keine `-wal`/`-shm`-Sidecars und kein Lock, über das Calibre stolpern könnte). Jeder Fehler ist weich. Autoritativ für Serie/Tags/Bewertung/Beschreibung, überschreibt aber nie einen Titel oder Autor, der schon aus der Datei selbst aufgelöst wurde.
- **`covers.py`** — wo das Coverbild pro Format steckt: das im Package-Dokument benannte EPUB-Cover (EPUB 3 `properties="cover-image"` und EPUB 2 `<meta name="cover">`), MOBI/AZW3/AZW über das konvertierte EPUB, ein Sidecar-`cover.jpg` — und bei PDF nichts. Cache und Verkleinerung liegen in `web/covercache.py`, gemeinsam mit dem Comic-Regal.
- **`convert.py`** — kein Browser rendert Mobipocket, also fragt der Reader ein EPUB an und der Server erzeugt eines mit dem `mobi`-Paket (GPL-3.0). Gecacht über `(Pfad, mtime, Größe)` unter dem Konfigurationsverzeichnis; neben das Buch des Benutzers wird nie etwas geschrieben — genau das lässt eine schreibgeschützt eingebundene Bibliothek funktionieren.

**Worin sich eine Buch-Identität von einem Video-Titel unterscheidet.** Ein Video-Titel wird über die Position identifiziert (Ordner unter dem Root) und über Staffel-/Episodennummern adressiert. Ein Buch wird über `normalize(title)|normalize(author)` identifiziert — bewusst pfadunabhängig, damit derselbe Roman lose im Root und in `Autor/Titel (1234)/` zu einem Eintrag verschmilzt. Die Formate werden zu einer `formats`-Liste an diesem einen Eintrag (je mit `path`, `size`, `readable`, `drm`) statt zu getrennten Einträgen, und Einträge ohne Autor bekommen einen eigenen Namensraum, damit sie später angehängt werden können, statt mit einem gleichnamigen Buch eines anderen Autors zwangsverschmolzen zu werden.

## Die Registry aus einem Modul erweitern

Drittanbieter-Module können zur Laufzeit eine eigene Inhaltsquelle registrieren — `register_provider(item_id, provider)` / `unregister_provider(item_id)` in `providers.py`, mit derselben `Provider`-Dataclass wie oben auf dieser Seite beschrieben. Registrierungen hängen an der `item_id` des Moduls und werden bei der Deinstallation aufgeräumt.

Details, die vollständige Registry-Liste und die Regeln, an die sich ein Modul halten muss, stehen in der [Modul-API](Modul-API-DE) — hier bewusst nicht wiederholt.
