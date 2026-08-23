# Konfiguration

> 🌐 [English](Configuration) · **Deutsch**

Alle Einstellungen werden **in der WebUI** vorgenommen und in der SQLite-Datenbank gespeichert (`app_settings`-Tabelle). Eine `.env`-Datei wird **nicht mehr benötigt**.

> **Migration:** Existiert noch ein altes `~/.mediaforge/.env`, werden dessen Werte beim ersten Start **einmalig** in die Datenbank importiert (vorhandene DB-Werte werden nicht überschrieben) und die Datei anschließend in `.env.imported` umbenannt. Danach wird sie nicht mehr gelesen und kann somit nie mehr still überschreiben, was du in der WebUI eingestellt hast. Deine ursprünglichen Werte bleiben in der umbenannten Datei lesbar; löschen kannst du sie, wann du möchtest.
>
> Werte in dieser Datei, für die es keine WebUI-Entsprechung gibt (siehe Tabelle am Ende dieser Seite), lassen sich nicht importieren. Sie werden beim Start ins Log geschrieben — setze sie als echte Umgebungsvariablen, falls du sie weiterhin brauchst.

Beim Start schreibt die App alle gespeicherten DB-Settings zusätzlich in die Prozess-Umgebung (`MEDIAFORGE_*`), sodass intern beide Wege identisch funktionieren. Umgebungsvariablen sind weiterhin nützlich für die **Erstkonfiguration per Docker** — von der UI gespeicherte Werte haben Vorrang.

![Screenshot: Einstellungsseite](assets/konfiguration-settings.png)
![Screenshot: Einstellungsseite](assets/konfiguration-settings2.png)

## Allgemeine Einstellungen (Settings-Seite, nur Admin)

| Einstellung | DB-Key | Env-Variable | Standard | Beschreibung |
|---|---|---|---|---|
| Download-Pfad | `download_path` | `MEDIAFORGE_DOWNLOAD_PATH` | `~/Downloads` | Basisordner für alle Downloads |
| Sprachen-Trennung | `lang_separation` | `MEDIAFORGE_LANG_SEPARATION` | `0` | Pro Sprache ein Unterordner (`german-dub`, `english-sub`, …) |
| English Sub deaktivieren | `disable_english_sub` | `MEDIAFORGE_DISABLE_ENGLISH_SUB` | `0` | Blendet English Sub aus (relevant für „All Languages“-Sync) |
| FilmPalast-Unterordner | `filmpalast_movie_subfolder` | `FILMPALAST_MOVIE_SUBFOLDER` | `0` | Filme in eigenen Unterordner legen |
| Standard-Sprache | `download_language` | `MEDIAFORGE_LANGUAGE` | `German Dub` | Vorauswahl beim Download |
| Standard-Provider | `download_provider` | `MEDIAFORGE_PROVIDER` | `VOE` | Vorauswahl beim Download |
| Namensvorlage | `naming_template` | `MEDIAFORGE_NAMING_TEMPLATE` | siehe unten | Dateinamen-Schema |
| AniWorld: Absolute Episodennummern | `aniworld_absolute_episodes` | `MEDIAFORGE_ANIWORLD_ABSOLUTE_EPISODES` | `0` | Benennt AniWorld-Dateien nach der durchgehenden Zählung der Serie statt nach der Staffelnummer — siehe unten |
| Web-Base-URL | `web_base_url` | `MEDIAFORGE_WEB_BASE_URL` | leer | Öffentliche URL hinter Reverse Proxy (aktiviert u. a. Secure-Cookies bei `https://`) |
| Medien-Statistik | `media_stats_enabled` | `MEDIAFORGE_MEDIA_STATS_ENABLED` | `0` | Fügt der Statistikseite eine Kategorie **Media** hinzu (Film-/Serien-/Episodenzahlen aus der Mediathek) |
| Debug-Modus | `debug_mode` | `MEDIAFORGE_DEBUG_MODE` | `0` | Ausführliches Logging — wirkt **live, ohne Neustart** (Ein und Aus). Beim Start mit `--debug` ist der Schalter fest aktiviert und ausgegraut (mit Hinweis). |
| Web-Konsole | `web_console` | `MEDIAFORGE_WEB_CONSOLE` | `0` | Zeigt eine schreibgeschützte, SSH-artige Konsole der Live-Ausgabe der App/FFmpeg direkt auf der Einstellungsseite (nur Admin) |

### Namensvorlage (Naming Template)

Standard:

```
{title} ({year}) [imdbid-{imdbid}]/Season {season}/{title} S{season}E{episode}.mkv
```

Verfügbare Platzhalter: `{title}`, `{year}`, `{imdbid}`, `{season}`, `{episode}`. Das Schema ist Jellyfin-/Plex-kompatibel (Ordner pro Serie, `Season XX`-Unterordner, `SxxExx`-Dateinamen).

### AniWorld: Absolute Episodennummern

AniWorld teilt lang laufende Serien (One Piece, Detective Conan, …) in seiteneigene Staffeln auf, während die Serie selbst durchgehend gezählt wird. Diese absolute Nummer hängt die Seite hinten an den Episodentitel:

```
Folge 2 | Das Versprechen - A Promise Between Men! Luffy and the Whale Vow to Meet Again! [Episode 063]
```

Ohne die Option ist `{episode}` die Nummer innerhalb der Staffel, die Datei heißt also `S02E002`. Mit der Option wird die Nummer aus der `[Episode NNN]`-Markierung verwendet, die Datei heißt also `S02E063`.

**Die Staffel bleibt bewusst unangetastet.** Es ändert sich nur `{episode}`; die Episode bleibt in der Staffel, in der AniWorld sie führt.

Details:

* **Nur AniWorld.** s.to, MegaKino, FilmPalast, filmo.to, 9anime, Aniwaves und hanime haben keine solche Markierung und bleiben unverändert.
* Episoden **ohne** Markierung behalten ihre Nummer innerhalb der Staffel — eine Staffel kann also gemischt sein, wenn AniWorld nur einen Teil markiert.
* **Filme/Specials** (`/filme`) werden nie umnummeriert.
* Gilt **nur für neue Downloads**. Bereits vorhandene Dateien werden nicht umbenannt; wird die Option mitten in einer Mediathek aktiviert, liegen beide Schemata nebeneinander — **doppelt geladen wird deswegen nichts**: Eine Episode gilt unter *beiden* Namen als vorhanden. Das „Bereits heruntergeladen“-Kennzeichen im Download-Dialog, die Skip-Prüfung im Auto-Sync und das Aufräumen alter Dateien beim Sprach-Upgrade prüfen beide Namen, eine vollständige Serie bleibt also im Moment des Umschaltens vollständig. Neue Downloads bekommen ab dann den neuen Namen.
* **Episoden-Filter** im Auto-Sync verwenden weiterhin die Nummern, die AniWorld in seiner Liste anzeigt (`Staffel 2 / Folge 1`), nicht die absoluten.

### Vorhandenes erkennen, egal über welche Quelle du kommst

Ein Ordner auf der Platte ist nach dem Anbieter benannt, der den Titel **zuerst** heruntergeladen hat. Kam man über einen zweiten Anbieter, der dieselbe Serie als `<Titel>: <Romaji-Untertitel>` schreibt, fand die Prüfung deshalb nichts und meldete den Titel als fehlend — denn geprüft wurde schlicht, ob der Ordnername mit dem Titel beginnt.

Der Abgleich ignoriert jetzt **Satzzeichen, Leerzeichen und Groß-/Kleinschreibung** und läuft in **beide Richtungen**, derselbe Titel wird also erkannt, egal über welche Quelle du gekommen bist. Das gilt für das Badge **„Vorhanden"** auf einer Karte, die Häkchen an den einzelnen Episoden und die Zeile *„Bereits gespeichert in &lt;Ordner&gt;"* im Download-Dialog sowie für die Skip-Prüfung im Auto-Sync.

Eine Grenze bleibt beim Textvergleich selbst: Ein **sehr kurzer** Ordnername passt nur in Vorwärtsrichtung — ein Ordner `Naruto` kann *Naruto Shippuden* also nicht für sich beanspruchen.

#### Titel, die keinen Buchstaben teilen

String-Akrobatik endet dort, wo zwei Anbieter schlicht verschiedene Namen verwenden. *Kyoukaisen-jou no Horizon* und *Horizon in the Middle of Nowhere* sind dieselbe Serie und haben nichts Vergleichbares gemeinsam — ein Ordner, der nach dem ersten Anbieter benannt ist, war vom zweiten aus nie zu finden.

MediaForge rät deshalb nicht mehr, sondern schlägt nach. Jeder Bibliotheksordner wird einmal im Hintergrund gegen **TMDB** aufgelöst, und jeder Name, unter dem die Serie bekannt ist, wird neben dem Ordner vermerkt: der lokalisierte Titel, der Titel in der Originalsprache und die Liste der Alternativtitel von TMDB. Ab dann fragen das Badge **„Vorhanden"**, die Häkchen an den einzelnen Episoden, die Zeile *„Bereits gespeichert in &lt;Ordner&gt;"* und die Skip-Prüfung im Auto-Sync diese Liste zusätzlich zum Textvergleich ab.

Was das praktisch bedeutet:

* **Es braucht einen TMDB-API-Schlüssel** (**Einstellungen → Integrationen → CineInfo**). Ohne einen wird nichts nachgeschlagen und es gilt allein der Textvergleich — genau wie vorher, nichts wird schlechter.
* **Es füllt sich nach und nach.** Ein Stapel von **25 Ordnern alle 15 Minuten**, beginnend eine Minute nach dem Start — eine große Mediathek braucht beim ersten Durchlauf also eine Weile. Bis ein Ordner aufgelöst ist, verhält er sich wie eh und je.
* **Nur ein sicherer Treffer liefert Namen.** Ein unscharfer TMDB-Treffer wird bewusst verworfen: Ein falsches „Vorhanden" würde stillschweigend einen Download verhindern, den man eigentlich wollte — schlimmer als das Problem, das hier gelöst wird.
* Ein Ordner, den **TMDB nicht kennt**, wird erst nach **30 Tagen** erneut geprüft, nicht bei jedem Durchlauf.
* Einträge für Ordner, die es **nicht mehr gibt**, werden automatisch entfernt — ein umbenannter oder gelöschter Ordner beansprucht also keine Titel mehr.

### Voreinstellungen: Jellyfin-Standards setzen / Standardwerte setzen

Zwei Buttons unter **Einstellungen → Downloads → Voreinstellungen**. Beide schreiben dieselben fünf Einstellungen in einem Request — welcher zuletzt gedrückt wurde, beschreibt den Zustand also vollständig; eine halb angewendete Mischung kann nicht entstehen. Keiner von beiden benennt etwas Vorhandenes um.

Vor dem Schreiben zeigt ein Dialog, was sich ändert, und stellt genau eine Frage: **Ordner- und Namensstruktur ebenfalls setzen** oder die eigene behalten. Die Namensvorlage ist das einzige Feld der Voreinstellung, das Geschmackssache statt Richtigkeit ist — man kann die Jellyfin-Nummerierung wollen, ohne ein Layout aufzugeben, um das die Mediathek gewachsen ist. Ohne Haken wird die Namensvorlage einfach nicht mitgeschickt, die anderen vier Einstellungen greifen trotzdem. Stimmt die aktuelle Vorlage schon mit der Voreinstellung überein, gibt es nichts zu entscheiden und die Frage entfällt.

| Einstellung | Standardwerte | Jellyfin-Standards |
|---|---|---|
| `naming_template` | `{title} ({year}) [imdbid-{imdbid}]/Season {season}/{title} S{season}E{episode}.mkv` | `{title}/{title} - S{season}E{episode} - ({language}).mkv` |
| `aniworld_absolute_episodes` | `0` | `1` |
| `lang_separation` | `0` | `0` |
| `disable_english_sub` | `0` | `0` |
| `movie_subfolder` | `0` | `1` |

Warum der Jellyfin-Satz so aussieht:

* **Kein Staffel-Unterordner** — stattdessen ein Ordner pro Serie.
* **Absolute Episodennummern an**, damit im Dateinamen die Nummer steht, unter der die Episode außerhalb von AniWorld bekannt ist.
* **Keine Sprachordner.** Sie zerlegen eine Serie in mehrere Mediathek-Einträge — die Sprache steht stattdessen im Dateinamen, so liegen zwei Sprachfassungen derselben Episode nebeneinander in einem Ordner.
* **Haken am Sprach-Suffix.** Jellyfin liest alles hinter dem `SxxExx`-Marker als *Episodentitel*, dort steht dann `(German Dub)`. Eine Jellyfin-NFO überschreibt das mit dem echten Titel — für richtige Episodentitel unter **Einstellungen → Integrationen** einen TMDB-Key hinterlegen.
* **Film-Unterordner an** — das erwartet Jellyfins Film-Scanner.

Wird die Sprachen-Trennung dabei ausgeschaltet, während noch Auto-Sync-Jobs eine Sprachgruppe nutzen, meldet das Backend das; die Warnung erscheint als Toast.

## Untertitel (Einstellungen → Downloads)

Lädt die Untertitel, die eine Quelle anbietet, und mischt sie als umschaltbare Spuren in die fertige Datei. **Standardmäßig aktiv**; Details unter [Download-System](Download-System-DE#untertitel).

| Einstellung | DB-Key | Umgebungsvariable | Standard | Beschreibung |
|---|---|---|---|---|
| Untertitel herunterladen | `dl_subtitles` | `MEDIAFORGE_DL_SUBTITLES` | `1` | Fordert von yt-dlp jede Untertitel-Fassung der Quelle an und mischt sie als Soft-Sub-Spuren nach SubRip konvertiert (`-c:s srt`) in die `.mkv`, getaggt mit ihrem ISO-639-2/B-Sprachcode. Automatisch erzeugte Untertitel (ASR) werden nie geladen; Sprachcodes werden normalisiert (`de`/`de-DE`/`ger`/`deu` → `deu`, unbekannt → `und`, Dubletten zusammengefasst) und maximal 12 Spuren behalten. Läuft nach einem etwaigen Upscale-Durchlauf; schlägt das Muxen fehl, wird nur gewarnt und das Video bleibt unverändert. Umfasst die Fassungen des Streams sowie die Player-Konfiguration des Hosters; die externe OpenSubtitles-Abfrage weiter unten ist davon getrennt und standardmäßig aus |

Betroffen sind nur Quellen, die **echte Untertitelspuren** ausliefern. Die Sprachoptionen **German Sub** / **English Sub** sind etwas anderes — sie wählen eine Videofassung mit **ins Bild eingebrannten** Untertiteln, die sich nicht abschalten lässt.

## OpenSubtitles (Einstellungen → Integrationen → Third Party)

Eine optionale externe Untertitelsuche, die als **letzter** Schritt der Untertitel-Kette läuft — und nur für die Sprachen, die der fertigen Datei noch fehlen. **Standardmäßig aus**; Details unter [Download-System](Download-System-DE#opensubtitlescom-optional).

Erforderlich sind ein API-Key von opensubtitles.com → *Consumers* **und** ein Benutzer-Login, denn Downloads sind kontogebunden. Nur für Admins: **Verbindung testen** auf der Karte prüft Key und Login, ohne etwas herunterzuladen.

| Einstellung | DB-Key | Standard | Beschreibung |
|---|---|---|---|
| OpenSubtitles aktivieren | `opensubtitles_enabled` | `0` | Hauptschalter. Aus heißt: Die Abfrage läuft nie |
| API-Key | `opensubtitles_api_key` | — | Consumer-API-Key von opensubtitles.com. Verschlüsselt gespeichert |
| Benutzername | `opensubtitles_username` | — | Dein opensubtitles.com-Konto |
| Passwort | `opensubtitles_password` | — | Passwort dieses Kontos. Verschlüsselt gespeichert |
| Sprachen | `opensubtitles_languages` | `de,en` | Kommagetrennte OpenSubtitles-/ISO-639-1-Codes, nach denen gesucht wird. Sprachen, die die Datei schon hat, werden übersprungen |
| Hörgeschädigte | `opensubtitles_hearing_impaired` | `exclude` | `include`, `exclude` oder `only` — wie SDH-/HI-Untertitel behandelt werden |

Geheimnisse verlassen den Server nie: Die Settings-API meldet nur, *ob* Key bzw. Passwort hinterlegt sind (`has_api_key`, `has_password`), und ein Speichern mit leerem Feld behält den gespeicherten Wert. API: `GET`/`PUT /api/settings/opensubtitles` und `POST /api/settings/opensubtitles/test` (nur Admin).

## Duplikat-Behandlung (Einstellungen → Downloads)

Zwei optionale Prüfungen, die nur greifen, wenn die Episode **bereits auf der Platte liegt**. Beide sind standardmäßig aus; Details unter [Download-System](Download-System-DE#duplikat-behandlung).

| Einstellung | DB-Key | Umgebungsvariable | Standard | Beschreibung |
|---|---|---|---|---|
| Bei besserer Qualität ersetzen | `dl_quality_upgrade` | `MEDIAFORGE_DL_QUALITY_UPGRADE` | `0` | Prüft den Hoster-Stream per `ffprobe` und lädt nur neu, wenn er besser ist als die Datei auf der Platte (Höhe um mehr als 32 px größer oder gleiche Höhe bei mindestens 20 % höherer Bitrate). Unbekannte Auflösung/Bitrate gilt als *nicht* besser. Die alte Datei wird vollständig ersetzt — zusätzliche Audiospuren bleiben nicht erhalten |
| Weitere Sprachen in die vorhandene Datei mischen | `dl_audio_track_merge` | `MEDIAFORGE_DL_AUDIO_TRACK_MERGE` | `0` | Sucht dieselbe Episode in den benachbarten Sprachordnern und mischt die neue Audiospur in diese Datei (`ffmpeg -c copy`), statt eine zweite, nahezu doppelte Datei anzulegen. Sinnvoll mit Sprachen-Trennung oder `{language}` in der Namensvorlage |

## Design (Einstellungen → Design)

Das Aussehen ist **zweistufig**: Ein Admin legt unter **Standard für neue
Konten** fest, womit ein *neu angelegtes* Konto startet, und jedes Konto kann
danach alles davon auf seiner eigenen Profilseite ändern. Eine Änderung der
Vorgabe berührt nie ein Konto, das schon selbst gewählt hat. Theme-Pakete
funktionieren genauso und stehen unter
[Theme-Pakete](Theme-Packs-DE#theme-auswählen).

Der Block **Erweiterte Einstellungen** dieser Karte enthält dieselben acht
zusätzlichen Design-Optionen, die auf der Profilseite jedes Benutzers sitzen.
Vorher hatten diese acht überhaupt keinen Instanz-Standard: Theme und
Akzentfarbe fielen von Konto → Instanz → eingebaut zurück, die Schalter gingen
dagegen direkt vom Konto auf einen browserlokalen Wert — jedes neue Konto
startete also mit allen acht aus, egal wie die Instanz eingerichtet war.

| Einstellung | DB-Key | Standard | Beschreibung |
|---|---|---|---|
| Standard-Thememodus | `default_theme_mode` | `dark` | `dark` oder `light` für ein neues Konto |
| Standard-Akzentfarbe | `default_accent` | leer | `#rrggbb`; leer bedeutet die eingebaute Akzentfarbe von MediaForge |
| Standard-Design-Schalter | `default_ui_toggles` | nicht gesetzt | Kommagetrennte Liste der acht zusätzlichen Design-Optionen, mit denen ein neues Konto startet — `ui_glow_effect` (Leuchteffekt), `ui_header_color` (Kopfzeilenfarbe), `ui_header_color_help` (abgeschwächte Kopfzeile), `ui_skeleton_loader` (Skeleton-Loader), `ui_choose_border` (Auswahl-Hervorhebung), `ui_active_download_glow` (Download-Hervorhebung), `ui_click_effect` (Knopfdruck-Animation), `ui_icon_move` (Icon-Animationen). Unbekannte Schlüssel werden beim Speichern verworfen. Ein **leerer** Wert ist eine echte Einstellung — „der Admin hat alle acht ausgeschaltet" — und nicht dasselbe wie ein nie geschriebener Schlüssel; genau diese Unterscheidung lässt das Aussehen einer bestehenden Installation beim Upgrade unverändert |
| Standard-UI-Sprache | `default_ui_language` | `en` | Sprache, mit der ein neues Konto startet ([Web-UI](Web-UI-DE)) |

## Startseite (Einstellungen → Startseite)

Zwei Ebenen. Jeder Benutzer stellt seine eigene Startseite ein; ein Admin legt
zusätzlich fest, womit ein Konto startet. Die Wahl eines Benutzers
überschreibt nur die Teile, die er tatsächlich geändert hat — siehe
[Web-UI](Web-UI-DE#einstellungen--startseite).

| Einstellung | DB-Key | Geltung | Standard | Beschreibung |
|---|---|---|---|---|
| Neue Startseite | `new_home_enabled` | Instanz | `0` | Die optionale Startseite, die dieser Reiter konfiguriert. Nur der STANDARD: ein Konto, das selbst gewählt hat (`new_home` in seinen UI-Einstellungen: leer = folgt diesem Wert, `0` = klassisch, `1` = neu), behält seine eigene Wahl |
| Layout-Banner beantwortet | `new_home_promo_done` | Konto | leer | `1`, sobald das Konto den Banner „Teste die neue Startseite" weggeklickt oder einmal umgeschaltet hat. Wird vom Banner gesetzt, nie von einem Admin |
| Zeilenreihenfolge | `home_rows_order` | Instanz | `new,popular,movies,watchlist,upcoming,continue,library` | Reihenfolge für Konten, die sie nie geändert haben |
| Ausgeblendete Zeilen | `home_rows_hidden` | Instanz | leer | Zeilen, die ein neues Konto nicht sieht — und nicht bezahlt: eine ausgeblendete Zeile wird gar nicht erst geholt |
| Karten pro Zeile | `home_cards_per_row` | Instanz | `30` | Eines von 10/20/30/40/60 |
| Quellen standardmäßig aus | `home_default_sources_off` | Instanz | leer | Chips, die zunächst aus sind (ein Startpunkt, keine Sperre — zum echten Entfernen die Quelle unter *Quellen* abschalten) |
| Arten standardmäßig aus | `home_default_types_off` | Instanz | `adult` | Dasselbe für die Art-Chips |
| Persönliches Layout | `home_feed_layout` | Konto (`user_ui_prefs`) | leer | `o:<Reihenfolge>;h:<versteckt>;n:<Karten>` — nur die geänderten Teile |
| Persönliche Filter | `home_feed_filters` | Konto (`user_ui_prefs`) | leer | `s:<Quellen aus>;t:<Arten aus>` |

## Quellen (Startseite & Suche)

Die eingebauten Quellen — **AniWorld** (Anime), **SerienStream** (Serien), **FilmPalast** (Filme), **MegaKino** (Filme & Serien), **filmo.to** (Filme), **9anime** und **Aniwaves** (Anime, nur Englisch, beide standardmäßig aus) sowie **hanime** (Erwachsene / 18+, standardmäßig aus) — lassen sich auf der Settings-Seite sortieren und ein-/ausschalten. Alle Optionen werden **global** in der Datenbank gespeichert und sind **nur für Admins** verfügbar. Sie haben keine Umgebungsvariable (nur DB).

### Reihenfolge & Bereiche (Einstellungen → Quellen)

Unter *Einstellungen → Quellen → Reihenfolge der Quellen* legst du fest, in welcher Reihenfolge die Quellen auf der Startseite erscheinen — entweder per **Ziehen** der Zeilen oder über die **Hoch/Runter-Pfeile**. Für AniWorld und SerienStream kannst du zusätzlich:

- die Bereiche **Neu** und **Beliebt** unabhängig voneinander ein- oder ausschalten und
- wählen, ob **Neu** oder **Beliebt** zuerst angezeigt wird.

Sind beide Bereiche einer Quelle ausgeschaltet, wird ihr gesamter Block auf der Startseite ausgeblendet. MegaKino (Neu/Beliebt × Filme/Serien) und hanime (Neu/Trending) lassen sich genauso sortieren und ein-/ausschalten.

### Quellen aktivieren / deaktivieren (Einstellungen → Quellen)

Im Tab **Quellen** schaltest du jede Quelle einzeln an oder aus. Eine deaktivierte Quelle wird auf der Startseite nicht mehr geladen oder angezeigt. Die Option *„Deaktivierte Quellen auch aus den Suchergebnissen ausblenden"* entfernt deaktivierte Quellen zusätzlich aus der Suche.

| Einstellung | DB-Key | Standard | Beschreibung |
|---|---|---|---|
| Reihenfolge der Quellen | `home_source_order` | `aniworld,sto,filmpalast,megakino,filmo,nineanime,aniwaves,hanime` | Reihenfolge der Quellen-Blöcke auf der Startseite |
| Bereichsreihenfolge (AniWorld) | `home_section_order_aniworld` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (SerienStream) | `home_section_order_sto` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (filmo.to) | `home_section_order_filmo` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (9anime) | `home_section_order_nineanime` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (Aniwaves) | `home_section_order_aniwaves` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (MegaKino) | `home_section_order_megakino` | `new_movies,popular_movies,new_series,popular_series` | Reihenfolge der vier MegaKino-Bereiche |
| Bereichsreihenfolge (hanime) | `home_section_order_hanime` | `new,trending` | Reihenfolge der hanime-Bereiche |
| Neu anzeigen (AniWorld) | `source_show_new_aniworld` | `1` | Bereich „Neue Animes" ein-/ausblenden |
| Beliebt anzeigen (AniWorld) | `source_show_popular_aniworld` | `1` | Bereich „Beliebte Animes" ein-/ausblenden |
| Neu anzeigen (SerienStream) | `source_show_new_sto` | `1` | Bereich „Neue Serien" ein-/ausblenden |
| Beliebt anzeigen (SerienStream) | `source_show_popular_sto` | `1` | Bereich „Beliebte Serien" ein-/ausblenden |
| Neue Filme anzeigen (MegaKino) | `source_show_new_movies_megakino` | `1` | MegaKino-Bereich „Neue Filme" ein-/ausblenden |
| Beliebte Filme anzeigen (MegaKino) | `source_show_popular_movies_megakino` | `1` | MegaKino-Bereich „Beliebte Filme" ein-/ausblenden |
| Neue Serien anzeigen (MegaKino) | `source_show_new_series_megakino` | `1` | MegaKino-Bereich „Neue Serien" ein-/ausblenden |
| Beliebte Serien anzeigen (MegaKino) | `source_show_popular_series_megakino` | `1` | MegaKino-Bereich „Beliebte Serien" ein-/ausblenden |
| Neu anzeigen (filmo.to) | `source_show_new_filmo` | `1` | filmo.to-Bereich „Neue Filme" ein-/ausblenden |
| Beliebt anzeigen (filmo.to) | `source_show_popular_filmo` | `1` | filmo.to-Bereich „Beliebte Filme" ein-/ausblenden |
| Neu anzeigen (9anime) | `source_show_new_nineanime` | `1` | 9anime-Bereich „Neue Animes" ein-/ausblenden |
| Beliebt anzeigen (9anime) | `source_show_popular_nineanime` | `1` | 9anime-Bereich „Beliebte Animes" ein-/ausblenden |
| Neu anzeigen (Aniwaves) | `source_show_new_aniwaves` | `1` | Aniwaves-Bereich „Neue Animes" ein-/ausblenden |
| Beliebt anzeigen (Aniwaves) | `source_show_popular_aniwaves` | `1` | Aniwaves-Bereich „Beliebte Animes" ein-/ausblenden |
| Neu anzeigen (hanime) | `source_show_new_hanime` | `1` | hanime-Bereich „Neu" ein-/ausblenden |
| Trending anzeigen (hanime) | `source_show_trending_hanime` | `1` | hanime-Bereich „Trending" ein-/ausblenden |
| AniWorld aktiv | `source_enabled_aniworld` | `1` | AniWorld auf der Startseite anzeigen/laden |
| SerienStream aktiv | `source_enabled_sto` | `1` | SerienStream auf der Startseite anzeigen/laden |
| FilmPalast aktiv | `source_enabled_filmpalast` | `1` | FilmPalast auf der Startseite anzeigen/laden |
| MegaKino aktiv | `source_enabled_megakino` | `1` | MegaKino auf der Startseite anzeigen/laden |
| filmo.to aktiv | `source_enabled_filmo` | `1` | filmo.to auf der Startseite anzeigen/laden |
| 9anime aktiv | `source_enabled_nineanime` | `0` | 9anime anzeigen/laden — **nur Englisch**, standardmäßig aus; Aktivierung erfordert KEINE Altersbestätigung |
| Aniwaves aktiv | `source_enabled_aniwaves` | `0` | Aniwaves anzeigen/laden — **nur Englisch**, standardmäßig aus; Aktivierung erfordert KEINE Altersbestätigung |
| hanime aktiv | `source_enabled_hanime` | `0` | hanime (18+) anzeigen/laden — standardmäßig aus, Aktivierung erfordert Altersbestätigung |
| Deaktivierte aus Suche ausblenden | `sources_hide_in_search` | `0` | Deaktivierte Quellen auch in Suchergebnissen überspringen |

### Domain-Fallback (Mirrors)

Quellseiten ziehen um. Mal kommt nur eine zweite Domain für dieselbe Seite dazu (`s.to` antwortet auch als `serienstream.to`), mal ist die aktuelle bei einem deutschen Provider DNS-gesperrt, mal gibt die Seite die Domain ganz auf.

MediaForge deckt alle drei Fälle an einer Stelle ab: **Settings → Sources → „Domain-Fallback (Mirrors)"**. Jede Seite hat eine geordnete Liste austauschbarer Domains; umgeschrieben wird ausschließlich die ausgehende HTTP-Anfrage auf diejenige, die gerade erreichbar ist. Alles Sichtbare — Favoriten, Warteschlange, Download-Verlauf, Links in der Oberfläche — funktioniert weiter, weil die alten Domains in der Liste bleiben und die Seite weiterhin identifizieren.

| Einstellung | DB-Key | Standard | Beschreibung |
|---|---|---|---|
| Mirror-Liste pro Seite | `site_mirrors_<site>` | siehe unten | Kommagetrennte Domains, primäre zuerst. In der Oberfläche eine pro Zeile |
| Domains automatisch ermitteln | `domain_resolver_enabled` | `1` | Aktuelle Domain über den Domain-Feed ermitteln (siehe unten) |

Mitgelieferte Listen: `aniworld.to, aniworld.cc, 186.2.175.111` · `s.to, serienstream.to, 186.2.175.5` · je ein Eintrag für `filmpalast.to`, `filmo.to`, `9anime.or.at`, `aniwaves.ru`, `hanime.tv`. **Für MegaKino wird gar keine mitgeliefert** — siehe unten. Eine IP-Adresse wird mit der Domain der Seite als `Host`-Header aufgerufen, weil das Zertifikat des Origins eine nackte IP nie abdeckt. Eine nicht-primäre Domain wird 10 Minuten lang verwendet, danach wird die primäre erneut probiert.

**Wechselnde Domains.** Eine fest hinterlegte Liste hilft nur gegen Domains, die jemand bereits kennt. MegaKino wechselt aber nicht zwischen bekannten Domains, sondern vergibt immer neue — `megakino.to` → `megakino14.com` → `megakino16.com` → … — keine mitgelieferte Liste kann die aktuelle also je enthalten. Für solche Seiten fragt MediaForge einen kleinen eigenen Endpunkt, `https://mediaforge.softarchiv.com/domains.json`, der die aktive Domain nachhält:

```json
{"megakino": {"final_url": "https://megakino16.com",
              "last_check": "2026-08-23T10:33:51.699325"}}
```

Die Antwort wird zur primären Domain dieser Seite; die Mirror-Karte zeigt sie mit dem Hinweis **automatisch** und dem Zeitpunkt der letzten Prüfung. Eine mitgelieferte Domain als Rückfallebene gibt es bewusst nicht: jeder ins Release geschriebene Name ist bei der nächsten Rotation falsch, also ist der Feed die einzige Quelle und ein selbst eingetragener Mirror die einzige Alternative. Was dabei ausdrücklich *nicht* passiert:

- Keine andere Seite ist betroffen. Ermittelt werden nur ausdrücklich freigeschaltete Seiten — aktuell allein MegaKino; alle übrigen richten sich vollständig nach den Listen oben.
- Dem Endpunkt wird nicht blind gefolgt. Eine Domain wird nur übernommen, wenn sie ein öffentlicher Hostname ist, der den Namen der Seite weiterhin trägt; eine IP-Adresse, `localhost`, eine interne Domain oder ein fremder Host wird abgelehnt und protokolliert.
- Nichts wird blockiert. Die Abfrage läuft im Hintergrund (etwa alle sechs Stunden) und das Ergebnis wird gespeichert — ein Neustart ohne Internet oder ein ausgefallener Endpunkt verwendet einfach die zuletzt bekannte Domain weiter.

**Domains automatisch ermitteln** ausschalten, um nur die selbst gepflegten Listen zu verwenden. `MEDIAFORGE_NO_DOMAIN_LOOKUP=1` schaltet es für die gesamte Installation ab, unabhängig von diesem Schalter, und `MEGAKINO_BASE_URL` legt MegaKino auf einen festen Origin fest.

## AutoSync-Einstellungen

| Einstellung | DB-Key | Standard | Werte |
|---|---|---|---|
| Sync-Intervall | `sync_schedule` | `0` (aus) | `1min`, `30min`, `1h`, `2h`, `4h`, `8h`, `12h`, `16h`, `24h` |
| Zeitplan-Modus | `sync_mode` | `interval` | `interval` oder `weekly` (Wochenplan) |
| Wochentage (Wochenplan) | `sync_days` | `0,1,2,3,4,5,6` | Komma-Liste, `0`=Mo … `6`=So |
| Uhrzeiten (Wochenplan) | `sync_times` | `06:00` | Komma-Liste `HH:MM`, eine oder mehrere |
| Sync-Sprache | `sync_language` | `German Dub` | Alle Sprachen + `All Languages` |
| Sync-Provider | `sync_provider` | `VOE` | Aktive Provider |
| Pfad nicht erreichbar | `sync_path_unavailable_action` | `skip` | `skip` oder `hold` |
| Fehler-Wiederholungen | `sync_error_retries` | `0` | 0–10 |
| Wiederholungs-Abstand | `sync_error_retry_time` | `5min` | `0min`–`5min` |
| Adaptiver Auto-Sync | `sync_adaptive_enabled` | `0` | `0` / `1` |
| ↳ Pausieren nach | `sync_adaptive_pause_after` | `4w` | `2w`–`8w` (Wochen ohne neue Episode) |
| ↳ Erneut prüfen (Wert) | `sync_adaptive_retry_value` | `2` | `2`–`12` |
| ↳ Erneut prüfen (Einheit) | `sync_adaptive_retry_unit` | `days` | `days`, `weeks`, `months` |

Im **Wochenplan**-Modus ersetzen `sync_days` + `sync_times` das feste Intervall; ein Job läuft dann an den gewählten Wochentagen zu jeder gesetzten Uhrzeit (Nachhol-Lauf, falls die App zur Uhrzeit aus war). Details zur Funktionsweise: [AutoSync](AutoSync-DE).

![Screenshot: Auto-Sync](assets/settings-autosync.png)

## Download-Verlauf

| Einstellung | DB-Key | Standard | Werte |
|---|---|---|---|
| Aufbewahrung | `history_retention_days` | `30` | `0` (unbegrenzt), `7`, `30`, `90`, `180`, `365` (Tage) |

Verlaufseinträge, die älter als der gewählte Zeitraum sind, werden automatisch gelöscht (Bereinigung läuft etwa stündlich im Hintergrund). Details: [Download-Verlauf](Download-Verlauf-DE).

![Screenshot: Download-Verlauf](assets/settings-download3.png)

## Custom Paths (zusätzliche Download-Ziele)

Unter *Einstellungen* können benannte Zusatzpfade angelegt werden (z. B. ein NAS-Mount). Beim Download und bei AutoSync-Jobs kann dann pro Auftrag ein Custom Path gewählt werden. Pfade, die von Queue-Einträgen oder Sync-Jobs verwendet werden, lassen sich nicht löschen.

Welcher dieser Pfade bei einem **neu eingerichteten AutoSync** vorausgewählt ist, wird unter *Einstellungen → AutoSync → Standard-Pfad* gewählt. Die Liste enthält als ersten Eintrag den globalen **Download-Pfad (Standard)**, danach alle Custom Paths. Beim **Bearbeiten** eines bestehenden Jobs bleibt immer dessen eigener Pfad ausgewählt — eine Änderung hier verschiebt also nie bereits laufende Jobs. Wird der gewählte Pfad gelöscht, fällt die Einstellung auf den Download-Pfad zurück.

![Screenshot: Custom Paths](assets/settings-download2.png)

## DNS-Einstellungen

Falls die Streaming-Seiten vom eigenen ISP-DNS blockiert werden, kann ein alternativer Resolver gewählt werden — wirkt sofort, ohne Neustart:

| Modus | Server |
|---|---|
| `system` | Betriebssystem-DNS (Standard) |
| `cloudflare` | 1.1.1.1 (DoH) |
| `google` | 8.8.8.8 (DoH) |
| `quad9` | 9.9.9.9 (DoH) |
| `custom` | Eigene Server-IP |

Die Umstellung wirkt auf zwei Ebenen: HTTP-Anfragen der App nutzen DNS-over-HTTPS (niquests), und `socket.getaddrinfo` wird gepatcht, damit auch Subprozesse wie FFmpeg den gewählten Server verwenden. Kann der gewählte Resolver einen Host **gar nicht** auflösen, wird genau diese Anfrage einmal über den Resolver des Betriebssystems wiederholt und eine Warnung mit dem Hostnamen ins Log geschrieben — ein blockierter oder gefilterter DoH-Anbieter legt damit keine Quellen-Seite mehr komplett lahm. Ein eingebauter **DNS-Test** prüft alle Quellen-Seiten (aniworld.to, serienstream.to, filmpalast.to, megakino.to, filmo.to, 9anime.or.at, aniwaves.ru, hanime.tv). Er prüft nicht nur die Erreichbarkeit, sondern ob die **echte Seite** antwortet: aufgelöste IPs werden mit ihrem CDN-Anbieter beschriftet (z. B. Cloudflare), und eine ISP-/CUII-**Sperrseite wird als solche erkannt**, statt als erreichbar zu gelten. Dieselbe Prüfung treibt das [UpTime-Monitoring](Integrationen-DE#uptime-überwachung) an.

![Screenshot: DNS](assets/settings-network.png)

## Syncplay

Konfiguriert einen [Syncplay](https://syncplay.pl)-Server für die **Gemeinsam-ansehen**-Funktion im Player ([Web-UI → Wiedergabe & Streaming](Web-UI-DE#gemeinsam-ansehen-syncplay)). Der Server betreibt pro Zuschauer einen echten Syncplay-Client, daher synchronisiert die Wiedergabe auch mit Desktop-Nutzern (mpv/VLC).

| Einstellung | DB-Schlüssel | Env-Variable | Standard | Beschreibung |
|---|---|---|---|---|
| Serveradresse | `syncplay_server` | `MEDIAFORGE_SYNCPLAY_SERVER` | leer | Hostname des Syncplay-Servers (Funktion ist ausgeblendet, wenn leer) |
| Port | `syncplay_port` | `MEDIAFORGE_SYNCPLAY_PORT` | `8999` | Port des Syncplay-Servers |
| TLS verwenden | `syncplay_tls` | `MEDIAFORGE_SYNCPLAY_TLS` | `0` | Verbindung über TLS |
| Server-Passwort | `syncplay_password` | `MEDIAFORGE_SYNCPLAY_PASSWORD` | leer | Optionales Server-Passwort |

![Screenshot: Syncplay](assets/konfiguration-settings2.png)

## Automatische Updates (Selbst-Update)

Unter *Einstellungen → Updates* kann sich die App selbst aktualisieren und den Release-Kanal wechseln. Der 24-h-Update-Check zeigt nur einen Hinweis; dies ist die eigentliche Installations-Seite.

| Einstellung | DB-Schlüssel | Standard | Beschreibung |
|---|---|---|---|
| Auto-Update | `auto_update_enabled` | `0` | Verfügbares Update automatisch installieren |
| Wochentage | `auto_update_days` | `0,1,2,3,4,5,6` | Kommaliste, `0`=Mo … `6`=So |
| Uhrzeit | `auto_update_time` | `03:00` | `HH:MM` — wann die geplante Installation läuft |

Wenn aktiviert, wird ein verfügbares Update automatisch zur gewählten Uhrzeit an den gewählten Wochentagen installiert; die App startet sich selbst neu, laufende Downloads werden danach fortgesetzt.

**Release-Kanal (stabil ↔ dev):** Du kannst zwischen der **stabilen** Version und dem **dev**-Kanal wechseln (neueste Commits aus dem `models`-Branch — kann instabil sein). Beim Wechsel wird die gewählte Version sofort installiert.

**Welche Installationen können sich selbst aktualisieren:** `pip` (Release & Dev) und `pipx`-Installationen unterstützen Selbst-Update und Kanalwechsel. **Docker**, eingefrorene (PyInstaller) und unbekannte Installationen können sich nicht selbst aktualisieren — die UI zeigt stattdessen einen Hinweis (Docker über dein Image/Compose aktualisieren, siehe [Docker](Docker-DE)).

![Screenshot: Updates](assets/settings-updates.png)

## Watchdog (hängende Downloads)

| Einstellung | DB-Key / Env | Standard | Beschreibung |
|---|---|---|---|
| Hard-Timeout | `watchdog_hang_timeout` / `MEDIAFORGE_HANG_TIMEOUT` | `0` (aus) | Absolute Obergrenze für einen einzelnen Episoden-Download. Standardmäßig aus — ein langer Download ist kein Hänger, dafür ist der Stall-Timeout zuständig |
| Stall-Timeout | `watchdog_stall_timeout` / `MEDIAFORGE_STALL_TIMEOUT` | `3600` s | Abbruch, wenn so lange kein Fortschritt |

## Telemetrie

Telemetrie ist **Opt-in** und an eine Einwilligung gebunden: Ein Dialog beim ersten Start fragt nach der Zustimmung — **ohne Einwilligung wird nichts gesendet**. Die Zustimmung ist gestuft:

- **Stufe 1** — Absturzberichte, Systeminfos und eine anonyme Installations-ID
- **Stufe 2** — Feature-Nutzungs-Flags (welche Features überhaupt genutzt werden, dazu welche der eingebauten Quellen-Seiten du nutzt — ein Schalter, hanime ausgenommen)
- **Stufe 3** — Detail-Statistiken zur Feature-Nutzung

Die Installations-ID ist eine **zufällige UUID** ohne Bezug zu dir oder deinem System; sie lässt sich jederzeit über **„Identität zurücksetzen"** neu erzeugen — dabei wird auch das unten beschriebene Geräte-Geheimnis verworfen, der Schnitt ist also ein sauberer.

Seit **1.4.2** meldet sich jede Installation einmalig beim Server an und bekommt ein eigenes Geräte-Geheimnis; jede Telemetrie-Anfrage wird damit signiert (HMAC-SHA256 über die Anfrage, mit Zeitstempel und Einmal-Nonce). Das Geheimnis liegt verschlüsselt und wird nie in der Oberfläche angezeigt. Vorher genügte die Installations-ID allein, um einen Export oder eine Löschung zu beantragen — wer sie zufällig sah, etwa auf einem Screenshot oder in einem Support-Log, konnte über deine Daten verfügen. Am Umfang der Übertragung ändert sich nichts, nur daran, wer danach fragen darf.

### Deine Netzwerkadresse

Keine der Stufen oben überträgt deine IP-Adresse — die App sendet überhaupt keine Adresse. Deine Verbindung hat aber eine, und der Server, zu dem sie aufgebaut wird, sieht sie. Wird ein Telemetrie-Paket angenommen, speichert der Server die Adresse, von der es kam: als zuletzt bekannte Adresse am Datensatz deiner Installation und an jedem Eingangs-Eintrag. Zusammen ergibt das eine kurze Liste „diese Installation hat sich von diesen Adressen aus verbunden, zwischen diesen Daten".

Automatisch wird daraus nichts abgeleitet. Beim Eintreffen deiner Daten findet keine Standort- oder Anbieter-Abfrage statt; eine Administratorin kann per Knopfdruck einen Dienst nach einer Adresse fragen — eine ausdrückliche Handlung, nie automatisch. Ist kein solcher Dienst konfiguriert, verlässt keine Adresse jemals den Server.

Die Adresse liegt auf derselben Zugriffsstufe wie die Wiedergabe-Historie: Nur die Rolle, die ohnehin Daten je Installation einsehen darf, sieht sie — nicht die Personen, die Absturzberichte sichten — und auf den Betriebsansichten des eingehenden Verkehrs taucht sie nicht auf. Sie wird **standardmäßig nach 30 Tagen gelöscht**, ist **Teil deines Datenexports** und wird bei einer **Löschanfrage** mit allem anderen entfernt. Betreiber können die Speicherung mit `TELEMETRY_STORE_CLIENT_IP=false` ganz abschalten.

Adressen *abgelehnter* Anfragen — falscher Projektschlüssel, ungültige Signatur, Fluten — sind eine andere Sache: bis zu 90 Tage als Missbrauchsschutz gespeichert, keiner Installation zugeordnet und in niemandes Export enthalten.

### Was unabhängig von der Telemetrie abgerufen wird

MediaForge ruft beim Start und danach alle fünf Minuten den **Dev-Infos-Feed** vom selben Server ab — unabhängig davon, ob Telemetrie eingeschaltet ist. Das ist der Changelog samt Statusmeldungen, den du in der Seitenleiste und als Banner auf der Startseite siehst. Es ist ein einfaches `GET`: **keine Installations-ID, keine andere Kennung**, nichts über deine Bibliothek, deine Einstellungen oder deine Downloads. Bewusst nicht abschaltbar — über den Feed erreicht dich eine Breaking Change oder eine Störungsmeldung.

Gut zu wissen, weil es von außen verwirrend aussieht: Auch mit ausgeschalteter Telemetrie tauchen im Firewall-Log weiterhin Verbindungen zum Telemetrie-Server auf. Das ist dieser Feed (und, nur solange die Seite offen ist, der Katalog des Modul-Stores) — keine Telemetrie.

## Bibliotheks-Scan

MediaForge scannt die Mediathek nicht mehr bei jedem Start komplett neu. Ein vollständiger Scan einer großen Mediathek dauert Minuten und liefert fast immer dasselbe Ergebnis, und im laufenden Betrieb erkennt der Datei-Watcher Änderungen ohnehin sofort.

Stattdessen wird ein Speicherort neu gescannt, **sobald sein zwischengespeicherter Scan älter ist als das eingestellte Intervall** — einstellbar unter **Einstellungen → Mediathek → „Automatischer Bibliotheks-Scan"** (Aus, 6 h, 12 h, 24 h, 2 Tage, 7 Tage; Standard 24 h). Geprüft wird beim Start und danach alle 15 Minuten, sodass auch Dateien erfasst werden, die hinzugekommen sind während MediaForge geschlossen war, oder Änderungen auf einer Netzwerkfreigabe, deren Ereignisse den Watcher nie erreichen.

Zwei Dinge passieren unabhängig vom Intervall: Speicherorte, die **noch nie** gescannt wurden (frische Installation oder ein neu angelegter Custom Path), werden immer eingelesen, damit die Bibliotheks-Seite nie leer bleibt — und der Aktualisieren-Knopf auf der Bibliotheks-Seite scannt jederzeit auf Zuruf.

**Scan-Intensität** (im selben Einstellungsblock) legt fest, wie viele `ffprobe`-Prozesse parallel laufen. Dateien, deren Name bereits `1080p` enthält, kosten nichts; alle anderen müssen geöffnet werden. Der Standard richtet sich nach der CPU-Kernzahl; auf schnellem lokalem NVMe-Speicher kannst du ihn hochsetzen, damit ein großer Erst-Scan in einem Durchlauf fertig wird — das Laufwerk ist dabei entsprechend ausgelastet — und auf einem Netzlaufwerk heruntersetzen, wo mehr Prozesse vor allem die Zeitüberschreitungen vervielfachen. Unabhängig davon hört ein Scan nach zwei Minuten Prüfzeit auf und macht wenige Minuten später weiter, kehrt also immer zurück.

Ein Speicherort, der zum Scan-Zeitpunkt nicht erreichbar ist — etwa ein ausgeschaltetes NAS — behält seinen vorherigen Scan, statt als leer zwischengespeichert zu werden, und wird bei der nächsten Prüfung erneut versucht.

Der Scan ist außerdem begrenzt. Dateien, deren Name keine Auflösung verrät, müssen mit `ffprobe` geöffnet werden; bei einer großen Mediathek auf einer langsamen oder hakeligen Netzwerkfreigabe waren das zehntausende Aufrufe, was wie ein hängender Scan aussah. Ein Durchlauf prüft jetzt höchstens einige tausend Dateien und höchstens zwei Minuten lang — der Rest folgt beim nächsten Scan, und Ergebnisse (auch „aus dieser Datei ist nichts zu holen") werden gemerkt, sodass jeder Durchlauf vorankommt. Gleichzeitige Scans werden zudem serialisiert: Ein Scan, der angefordert wird während bereits einer läuft, wird übersprungen statt obendrauf gepackt.

## Nur per Umgebungsvariable

Einige Optionen existieren ausschließlich als Env-Variable (relevant v. a. für Docker):

| Variable | Beschreibung |
|---|---|
| `MEDIAFORGE_WEB_ADMIN_USER` / `MEDIAFORGE_WEB_ADMIN_PASS` | Admin-Konto beim ersten Start automatisch anlegen |
| `MEDIAFORGE_HTTPS` | `1` = Secure-Cookies erzwingen (hinter TLS-Proxy) |
| `MEDIAFORGE_TRUSTED_PROXIES` | Anzahl der Reverse-Proxies vor MediaForge (meist `1`, Standard `0` = aus). Nur damit werden `X-Forwarded-For`/`-Proto` ausgewertet: das Login-Limit zählt dann pro echtem Client statt alle hinter dem Proxy in einen Topf zu werfen, und HTTPS wird ohne `MEDIAFORGE_HTTPS` erkannt. Bei direkt erreichbarem MediaForge auf `0` lassen — sonst könnte jeder Client seine eigene Adresse fälschen. |
| `MEDIAFORGE_REDIS_URL` | Redis als Storage für das Login-Rate-Limit (sonst In-Memory) |
| `MEDIAFORGE_VAPID_PRIVATE_KEY` / `MEDIAFORGE_VAPID_PUBLIC_KEY` / `MEDIAFORGE_VAPID_CLAIMS_EMAIL` | Eigene Web-Push-Schlüssel (sonst automatisch generiert) |
| `MEDIAFORGE_INSTALL_FOLDER` | Ablageort für automatisch geladene Binaries (Standard `~/.mediaforge`) |
| `MEDIAFORGE_SHOW_TLS_WARNINGS` | `1` = zeigt urllib3s `InsecureRequestWarning` wieder an. Standardmäßig unterdrückt: MediaForge überspringt die Zertifikatsprüfung nur bei einem ausdrücklich konfigurierten IP-Mirror, und manche Sicherheitssuiten lösen die Warnung fälschlich bei jeder Anfrage aus. |
| `MEDIAFORGE_CAPTCHA_DEBUG_LOG` | `1` = spiegelt die Konsolen-/Netzwerkfehler des Captcha-Browsers ins App-Log (gesprächig, nur zur Fehlersuche) |
| `MEDIAFORGE_NO_DOMAIN_LOOKUP` | `1` = die aktuelle Domain einer Quelle wird nie remote ermittelt. Harter Notschalter: übersteuert den Schalter *Domains automatisch ermitteln* unter Settings → Sources, es gelten dann nur die dort konfigurierten Mirror-Listen. Siehe [Domain-Fallback](#domain-fallback-mirrors) |
| `MEDIAFORGE_DOMAINS_URL` | Alternativer Domain-Feed, für einen Fork oder einen selbst gehosteten Endpunkt (Standard `https://mediaforge.softarchiv.com/domains.json`). Muss `https://` sein — ein reiner HTTP-Wert wird ignoriert und der Standard verwendet |
| `MEGAKINO_BASE_URL` | Legt MegaKino auf einen festen Origin fest, z. B. `https://megakino16.com`. Hat Vorrang vor der Domain-Ermittlung — nur setzen, wenn die aktuelle Domain bekannt ist und nicht ermittelt werden soll |
| `MEDIAFORGE_WEB_AUTH` | `1` = Login erzwingen, auch wenn noch kein Admin angelegt wurde |
| `MEDIAFORGE_USER_AGENT` | User-Agent für das Stream-Proxying (Standard `Mozilla/5.0`) |
| `MEDIAFORGE_CONCURRENT_FRAGMENTS` | Parallele HLS-/DASH-Fragmente pro Download (Standard `8`) |
| `MEDIAFORGE_HANG_TIMEOUT` / `MEDIAFORGE_STALL_TIMEOUT` | Watchdog-Schwellen in Sekunden (Standard `0` = aus / `3600`) |
| `MEDIAFORGE_BROWSER_PROFILE` / `MEDIAFORGE_NO_PERSISTENT_PROFILE` | Profilpfad des Captcha-Browsers / persistentes Profil abschalten |
| `MEDIAFORGE_DISCORD_WEBHOOK` | Discord-Webhook als Fallback, wenn in der WebUI keiner konfiguriert ist |
| `MEDIAFORGE_VIDEO_CODEC` | Codec fürs Reencoding im CLI: `copy`, `h264`, `h265`, `av1` (die WebUI hat eigene Encoding-Einstellungen) |
| `MEDIAFORGE_ANISKIP`, `MEDIAFORGE_USE_IINA`, `MEDIAFORGE_RANDOM_ANIME`, `MEDIAFORGE_USE_STO_SEARCH` | Verhaltens-Schalter, nur fürs CLI |
| `MEDIAFORGE_SYNCPLAY_HOST` / `MEDIAFORGE_SYNCPLAY_ROOM` / `MEDIAFORGE_SYNCPLAY_USERNAME` / `MEDIAFORGE_SYNCPLAY_PASSWORD` | Syncplay-Vorgaben für CLI-Läufe |
| `MEDIAFORGE_DOCKER` | Wird vom offiziellen Image gesetzt und kennzeichnet eine Container-Installation |
| `MEDIAFORGE_SYNC_MODE` / `MEDIAFORGE_SYNC_SCHEDULE` / `MEDIAFORGE_SYNC_TIMES` / `MEDIAFORGE_SYNC_DAYS` | Auto-Sync-Takt: `interval` oder `weekly`; Intervall in Stunden; Uhrzeiten als `06:00,18:00`; Tage als `0,1,2,3,4,5,6` (Mo–So). Die WebUI schreibt dieselben Schlüssel. |
| `MEDIAFORGE_SYNC_LANGUAGE` / `MEDIAFORGE_SYNC_PROVIDER` | Standardsprache und -hoster für Jobs ohne explizite Auswahl (z. B. `German Dub` / `VOE`) |
| `MEDIAFORGE_SYNC_ERROR_RETRIES` / `MEDIAFORGE_SYNC_ERROR_RETRY_TIME` | Wie oft ein fehlgeschlagener Auto-Sync-Job wiederholt wird und wie lange dazwischen gewartet wird (`5min`, `15min`, `1h`, …) |
| `MEDIAFORGE_SYNC_PATH_UNAVAILABLE_ACTION` | Verhalten, wenn der Zielpfad eines Jobs fehlt: `skip` oder `pause` |
| `MEDIAFORGE_SYNC_ADAPTIVE_ENABLED` / `MEDIAFORGE_SYNC_ADAPTIVE_PAUSE_AFTER` / `MEDIAFORGE_SYNC_ADAPTIVE_RETRY_UNIT` / `MEDIAFORGE_SYNC_ADAPTIVE_RETRY_VALUE` | Adaptiver Auto-Sync: Jobs ohne Neuigkeiten seit `_PAUSE_AFTER` (z. B. `4w`) wechseln in ein größeres Prüfintervall, bis wieder etwas erscheint |
| `MEDIAFORGE_DOWNLOAD_WINDOW_ENABLED` / `MEDIAFORGE_DOWNLOAD_WINDOW_START` / `MEDIAFORGE_DOWNLOAD_WINDOW_END` | Nur innerhalb eines Zeitfensters herunterladen (z. B. `01:00` bis `07:00`); außerhalb wartet die Warteschlange |
| `MEDIAFORGE_DOWNLOAD_RATE_LIMIT` | Bandbreitenlimit in KiB/s für die Download-Warteschlange (`0` = unbegrenzt) |
| `MEDIAFORGE_HISTORY_RETENTION_DAYS` | Wie lange abgeschlossene Downloads im Verlauf bleiben (Standard `30`) |
| `MEDIAFORGE_MOVIE_SUBFOLDER` / `MEGAKINO_MOVIE_SUBFOLDER` | Unterordner für Filme unterhalb des Download-Verzeichnisses |
| `MEDIAFORGE_CAPTCHA_TIMEOUT` | Sekunden, die auf die Lösung eines Captchas gewartet wird, bevor der Versuch abbricht |
| `MEDIAFORGE_PERSISTENT_PROFILE` / `MEDIAFORGE_NO_ADBLOCK` / `MEDIAFORGE_SPOOF_WEBGL` | Captcha-Browser: Profil zwischen Läufen behalten, Werbeblocker abschalten, WebGL-Fingerprint verschleiern |
| `MEDIAFORGE_NEW_HOME_ENABLED` | `1` = neues Startseiten-Layout |
| `MEDIAFORGE_DEBUG_FORCED` | `1` = Debug-Logging erzwingen, unabhängig von der Einstellung in der WebUI |
| `MEDIAFORGE_CONFIG_DIR` | Datenverzeichnis (Datenbank, Secret Key, Bildcache). Standard `~/.mediaforge` — setzen, um eine zweite Instanz oder einen Testlauf gegen ein Scratch-Verzeichnis zu fahren |
| `MEGAKINO_BASE_URL` / `HANIME_BASE_URL` / `HANIME_API_BASE` / `HANIME_SEARCH_URL` | Basisadressen der beiden Seiten, falls eine Domain umzieht. `HANIME_SEARCH_URL` wechselt am häufigsten — der frühere Host (`search.htv-services.com`) wurde komplett abgeschaltet. Der Bild-Proxy leitet die erlaubten Poster-Hosts aus der Domain dieser URL ab; zeigt sie auf ein neues Backend, ist dessen CDN damit ebenfalls freigegeben. |

Diese werden aus der **echten Prozess-Umgebung** gelesen (Docker `-e`, `docker-compose` `environment:`, ein Shell-Export, eine systemd-Unit) — *nicht* aus einer `.env`-Datei, die keine Konfigurationsquelle mehr ist. Die alten `ANIWORLD_*`-Namen funktionieren für alle Variablen oben weiterhin als Fallback.

Alles andere liegt in der Datenbank und gehört in die WebUI: ein dort gesetzter Wert gewinnt gegen die Umgebung, weil die Datenbank bei jedem Start zurück in die Prozess-Umgebung geschrieben wird.

Weitere Einstellungsbereiche haben eigene Seiten: [Authentifizierung](Authentifizierung-DE) (SSO/OIDC), [Benachrichtigungen](Benachrichtigungen-DE), [Integrationen](Integrationen-DE) (Jellyfin/Plex/Seerr/MediaScan/CineInfo), [Encoding](Encoding-DE) und [Anime4K-Upscaling](Anime4K-Upscaling-DE).

**Speziell MegaKino.** Die Seite ist von ihrer JSON-API auf DataLife Engine umgezogen, und das URL-Schema hat sich mitgeändert:

```
alt   https://megakino.to/watch/<slug>/<24-Hex-ID>
neu   https://megakino16.com/<kategorie>/<id>-<slug>.html
```

Die alten Seiten existieren nicht mehr und werden nicht weitergeleitet. MegaKino-Einträge, die bereits in Favoriten, Download-Warteschlange, Verlauf oder Auto-Sync liegen, zeigen also auf Seiten, die es nicht mehr gibt. Sie werden **automatisch neu aufgelöst**: Nach dem Update sucht ein Hintergrunddurchlauf jeden Titel über die seiteneigene Suche und schreibt die gespeicherte URL um. Er läuft in Schüben nach dem Start, blockiert die App nie und macht beim nächsten Start dort weiter, wo er aufgehört hat. Ein Titel, der sich nicht zweifelsfrei wiederfinden lässt, bleibt **unangetastet** statt geraten zu werden — er wird im Log benannt und kann von Hand neu angelegt werden.

Das Kategorie-Segment (`/films/`, `/serials/`, aber auch `/crime/`, `/action/`, …) wechselt je Titel und hat keine Bedeutung; stabil ist nur die numerische ID.

<<<<<<< HEAD
=======
> 🌐 [English](Configuration) · **Deutsch**

Alle Einstellungen werden **in der WebUI** vorgenommen und in der SQLite-Datenbank gespeichert (`app_settings`-Tabelle). Eine `.env`-Datei wird **nicht mehr benötigt**.

> **Migration:** Existiert noch ein altes `~/.mediaforge/.env`, werden dessen Werte beim ersten Start **einmalig** in die Datenbank importiert (vorhandene DB-Werte werden nicht überschrieben) und die Datei anschließend in `.env.imported` umbenannt. Danach wird sie nicht mehr gelesen und kann somit nie mehr still überschreiben, was du in der WebUI eingestellt hast. Deine ursprünglichen Werte bleiben in der umbenannten Datei lesbar; löschen kannst du sie, wann du möchtest.
>
> Werte in dieser Datei, für die es keine WebUI-Entsprechung gibt (siehe Tabelle am Ende dieser Seite), lassen sich nicht importieren. Sie werden beim Start ins Log geschrieben — setze sie als echte Umgebungsvariablen, falls du sie weiterhin brauchst.

Beim Start schreibt die App alle gespeicherten DB-Settings zusätzlich in die Prozess-Umgebung (`MEDIAFORGE_*`), sodass intern beide Wege identisch funktionieren. Umgebungsvariablen sind weiterhin nützlich für die **Erstkonfiguration per Docker** — von der UI gespeicherte Werte haben Vorrang.

![Screenshot: Einstellungsseite](assets/konfiguration-settings.png)
![Screenshot: Einstellungsseite](assets/konfiguration-settings2.png)

## Allgemeine Einstellungen (Settings-Seite, nur Admin)

| Einstellung | DB-Key | Env-Variable | Standard | Beschreibung |
|---|---|---|---|---|
| Download-Pfad | `download_path` | `MEDIAFORGE_DOWNLOAD_PATH` | `~/Downloads` | Basisordner für alle Downloads |
| Sprachen-Trennung | `lang_separation` | `MEDIAFORGE_LANG_SEPARATION` | `0` | Pro Sprache ein Unterordner (`german-dub`, `english-sub`, …) |
| English Sub deaktivieren | `disable_english_sub` | `MEDIAFORGE_DISABLE_ENGLISH_SUB` | `0` | Blendet English Sub aus (relevant für „All Languages“-Sync) |
| FilmPalast-Unterordner | `filmpalast_movie_subfolder` | `FILMPALAST_MOVIE_SUBFOLDER` | `0` | Filme in eigenen Unterordner legen |
| Standard-Sprache | `download_language` | `MEDIAFORGE_LANGUAGE` | `German Dub` | Vorauswahl beim Download |
| Standard-Provider | `download_provider` | `MEDIAFORGE_PROVIDER` | `VOE` | Vorauswahl beim Download |
| Namensvorlage | `naming_template` | `MEDIAFORGE_NAMING_TEMPLATE` | siehe unten | Dateinamen-Schema |
| AniWorld: Absolute Episodennummern | `aniworld_absolute_episodes` | `MEDIAFORGE_ANIWORLD_ABSOLUTE_EPISODES` | `0` | Benennt AniWorld-Dateien nach der durchgehenden Zählung der Serie statt nach der Staffelnummer — siehe unten |
| Web-Base-URL | `web_base_url` | `MEDIAFORGE_WEB_BASE_URL` | leer | Öffentliche URL hinter Reverse Proxy (aktiviert u. a. Secure-Cookies bei `https://`) |
| Medien-Statistik | `media_stats_enabled` | `MEDIAFORGE_MEDIA_STATS_ENABLED` | `0` | Fügt der Statistikseite eine Kategorie **Media** hinzu (Film-/Serien-/Episodenzahlen aus der Mediathek) |
| Debug-Modus | `debug_mode` | `MEDIAFORGE_DEBUG_MODE` | `0` | Ausführliches Logging — wirkt **live, ohne Neustart** (Ein und Aus). Beim Start mit `--debug` ist der Schalter fest aktiviert und ausgegraut (mit Hinweis). |
| Web-Konsole | `web_console` | `MEDIAFORGE_WEB_CONSOLE` | `0` | Zeigt eine schreibgeschützte, SSH-artige Konsole der Live-Ausgabe der App/FFmpeg direkt auf der Einstellungsseite (nur Admin) |

### Namensvorlage (Naming Template)

Standard:

```
{title} ({year}) [imdbid-{imdbid}]/Season {season}/{title} S{season}E{episode}.mkv
```

Verfügbare Platzhalter: `{title}`, `{year}`, `{imdbid}`, `{season}`, `{episode}`. Das Schema ist Jellyfin-/Plex-kompatibel (Ordner pro Serie, `Season XX`-Unterordner, `SxxExx`-Dateinamen).

### AniWorld: Absolute Episodennummern

AniWorld teilt lang laufende Serien (One Piece, Detective Conan, …) in seiteneigene Staffeln auf, während die Serie selbst durchgehend gezählt wird. Diese absolute Nummer hängt die Seite hinten an den Episodentitel:

```
Folge 2 | Das Versprechen - A Promise Between Men! Luffy and the Whale Vow to Meet Again! [Episode 063]
```

Ohne die Option ist `{episode}` die Nummer innerhalb der Staffel, die Datei heißt also `S02E002`. Mit der Option wird die Nummer aus der `[Episode NNN]`-Markierung verwendet, die Datei heißt also `S02E063`.

**Die Staffel bleibt bewusst unangetastet.** Es ändert sich nur `{episode}`; die Episode bleibt in der Staffel, in der AniWorld sie führt.

Details:

* **Nur AniWorld.** s.to, MegaKino, FilmPalast, filmo.to, 9anime, Aniwaves und hanime haben keine solche Markierung und bleiben unverändert.
* Episoden **ohne** Markierung behalten ihre Nummer innerhalb der Staffel — eine Staffel kann also gemischt sein, wenn AniWorld nur einen Teil markiert.
* **Filme/Specials** (`/filme`) werden nie umnummeriert.
* Gilt **nur für neue Downloads**. Bereits vorhandene Dateien werden nicht umbenannt; wird die Option mitten in einer Mediathek aktiviert, liegen beide Schemata nebeneinander — **doppelt geladen wird deswegen nichts**: Eine Episode gilt unter *beiden* Namen als vorhanden. Das „Bereits heruntergeladen“-Kennzeichen im Download-Dialog, die Skip-Prüfung im Auto-Sync und das Aufräumen alter Dateien beim Sprach-Upgrade prüfen beide Namen, eine vollständige Serie bleibt also im Moment des Umschaltens vollständig. Neue Downloads bekommen ab dann den neuen Namen.
* **Episoden-Filter** im Auto-Sync verwenden weiterhin die Nummern, die AniWorld in seiner Liste anzeigt (`Staffel 2 / Folge 1`), nicht die absoluten.

### Vorhandenes erkennen, egal über welche Quelle du kommst

Ein Ordner auf der Platte ist nach dem Anbieter benannt, der den Titel **zuerst** heruntergeladen hat. Kam man über einen zweiten Anbieter, der dieselbe Serie als `<Titel>: <Romaji-Untertitel>` schreibt, fand die Prüfung deshalb nichts und meldete den Titel als fehlend — denn geprüft wurde schlicht, ob der Ordnername mit dem Titel beginnt.

Der Abgleich ignoriert jetzt **Satzzeichen, Leerzeichen und Groß-/Kleinschreibung** und läuft in **beide Richtungen**, derselbe Titel wird also erkannt, egal über welche Quelle du gekommen bist. Das gilt für das Badge **„Vorhanden"** auf einer Karte, die Häkchen an den einzelnen Episoden und die Zeile *„Bereits gespeichert in &lt;Ordner&gt;"* im Download-Dialog sowie für die Skip-Prüfung im Auto-Sync.

Eine Grenze bleibt beim Textvergleich selbst: Ein **sehr kurzer** Ordnername passt nur in Vorwärtsrichtung — ein Ordner `Naruto` kann *Naruto Shippuden* also nicht für sich beanspruchen.

#### Titel, die keinen Buchstaben teilen

String-Akrobatik endet dort, wo zwei Anbieter schlicht verschiedene Namen verwenden. *Kyoukaisen-jou no Horizon* und *Horizon in the Middle of Nowhere* sind dieselbe Serie und haben nichts Vergleichbares gemeinsam — ein Ordner, der nach dem ersten Anbieter benannt ist, war vom zweiten aus nie zu finden.

MediaForge rät deshalb nicht mehr, sondern schlägt nach. Jeder Bibliotheksordner wird einmal im Hintergrund gegen **TMDB** aufgelöst, und jeder Name, unter dem die Serie bekannt ist, wird neben dem Ordner vermerkt: der lokalisierte Titel, der Titel in der Originalsprache und die Liste der Alternativtitel von TMDB. Ab dann fragen das Badge **„Vorhanden"**, die Häkchen an den einzelnen Episoden, die Zeile *„Bereits gespeichert in &lt;Ordner&gt;"* und die Skip-Prüfung im Auto-Sync diese Liste zusätzlich zum Textvergleich ab.

Was das praktisch bedeutet:

* **Es braucht einen TMDB-API-Schlüssel** (**Einstellungen → Integrationen → CineInfo**). Ohne einen wird nichts nachgeschlagen und es gilt allein der Textvergleich — genau wie vorher, nichts wird schlechter.
* **Es füllt sich nach und nach.** Ein Stapel von **25 Ordnern alle 15 Minuten**, beginnend eine Minute nach dem Start — eine große Mediathek braucht beim ersten Durchlauf also eine Weile. Bis ein Ordner aufgelöst ist, verhält er sich wie eh und je.
* **Nur ein sicherer Treffer liefert Namen.** Ein unscharfer TMDB-Treffer wird bewusst verworfen: Ein falsches „Vorhanden" würde stillschweigend einen Download verhindern, den man eigentlich wollte — schlimmer als das Problem, das hier gelöst wird.
* Ein Ordner, den **TMDB nicht kennt**, wird erst nach **30 Tagen** erneut geprüft, nicht bei jedem Durchlauf.
* Einträge für Ordner, die es **nicht mehr gibt**, werden automatisch entfernt — ein umbenannter oder gelöschter Ordner beansprucht also keine Titel mehr.

### Voreinstellungen: Jellyfin-Standards setzen / Standardwerte setzen

Zwei Buttons unter **Einstellungen → Downloads → Voreinstellungen**. Beide schreiben dieselben fünf Einstellungen in einem Request — welcher zuletzt gedrückt wurde, beschreibt den Zustand also vollständig; eine halb angewendete Mischung kann nicht entstehen. Keiner von beiden benennt etwas Vorhandenes um.

Vor dem Schreiben zeigt ein Dialog, was sich ändert, und stellt genau eine Frage: **Ordner- und Namensstruktur ebenfalls setzen** oder die eigene behalten. Die Namensvorlage ist das einzige Feld der Voreinstellung, das Geschmackssache statt Richtigkeit ist — man kann die Jellyfin-Nummerierung wollen, ohne ein Layout aufzugeben, um das die Mediathek gewachsen ist. Ohne Haken wird die Namensvorlage einfach nicht mitgeschickt, die anderen vier Einstellungen greifen trotzdem. Stimmt die aktuelle Vorlage schon mit der Voreinstellung überein, gibt es nichts zu entscheiden und die Frage entfällt.

| Einstellung | Standardwerte | Jellyfin-Standards |
|---|---|---|
| `naming_template` | `{title} ({year}) [imdbid-{imdbid}]/Season {season}/{title} S{season}E{episode}.mkv` | `{title}/{title} - S{season}E{episode} - ({language}).mkv` |
| `aniworld_absolute_episodes` | `0` | `1` |
| `lang_separation` | `0` | `0` |
| `disable_english_sub` | `0` | `0` |
| `movie_subfolder` | `0` | `1` |

Warum der Jellyfin-Satz so aussieht:

* **Kein Staffel-Unterordner** — stattdessen ein Ordner pro Serie.
* **Absolute Episodennummern an**, damit im Dateinamen die Nummer steht, unter der die Episode außerhalb von AniWorld bekannt ist.
* **Keine Sprachordner.** Sie zerlegen eine Serie in mehrere Mediathek-Einträge — die Sprache steht stattdessen im Dateinamen, so liegen zwei Sprachfassungen derselben Episode nebeneinander in einem Ordner.
* **Haken am Sprach-Suffix.** Jellyfin liest alles hinter dem `SxxExx`-Marker als *Episodentitel*, dort steht dann `(German Dub)`. Eine Jellyfin-NFO überschreibt das mit dem echten Titel — für richtige Episodentitel unter **Einstellungen → Integrationen** einen TMDB-Key hinterlegen.
* **Film-Unterordner an** — das erwartet Jellyfins Film-Scanner.

Wird die Sprachen-Trennung dabei ausgeschaltet, während noch Auto-Sync-Jobs eine Sprachgruppe nutzen, meldet das Backend das; die Warnung erscheint als Toast.

## Untertitel (Einstellungen → Downloads)

Lädt die Untertitel, die eine Quelle anbietet, und mischt sie als umschaltbare Spuren in die fertige Datei. **Standardmäßig aktiv**; Details unter [Download-System](Download-System-DE#untertitel).

| Einstellung | DB-Key | Umgebungsvariable | Standard | Beschreibung |
|---|---|---|---|---|
| Untertitel herunterladen | `dl_subtitles` | `MEDIAFORGE_DL_SUBTITLES` | `1` | Fordert von yt-dlp jede Untertitel-Fassung der Quelle an und mischt sie als Soft-Sub-Spuren nach SubRip konvertiert (`-c:s srt`) in die `.mkv`, getaggt mit ihrem ISO-639-2/B-Sprachcode. Automatisch erzeugte Untertitel (ASR) werden nie geladen; Sprachcodes werden normalisiert (`de`/`de-DE`/`ger`/`deu` → `deu`, unbekannt → `und`, Dubletten zusammengefasst) und maximal 12 Spuren behalten. Läuft nach einem etwaigen Upscale-Durchlauf; schlägt das Muxen fehl, wird nur gewarnt und das Video bleibt unverändert. Umfasst die Fassungen des Streams sowie die Player-Konfiguration des Hosters; die externe OpenSubtitles-Abfrage weiter unten ist davon getrennt und standardmäßig aus |

Betroffen sind nur Quellen, die **echte Untertitelspuren** ausliefern. Die Sprachoptionen **German Sub** / **English Sub** sind etwas anderes — sie wählen eine Videofassung mit **ins Bild eingebrannten** Untertiteln, die sich nicht abschalten lässt.

## OpenSubtitles (Einstellungen → Integrationen → Third Party)

Eine optionale externe Untertitelsuche, die als **letzter** Schritt der Untertitel-Kette läuft — und nur für die Sprachen, die der fertigen Datei noch fehlen. **Standardmäßig aus**; Details unter [Download-System](Download-System-DE#opensubtitlescom-optional).

Erforderlich sind ein API-Key von opensubtitles.com → *Consumers* **und** ein Benutzer-Login, denn Downloads sind kontogebunden. Nur für Admins: **Verbindung testen** auf der Karte prüft Key und Login, ohne etwas herunterzuladen.

| Einstellung | DB-Key | Standard | Beschreibung |
|---|---|---|---|
| OpenSubtitles aktivieren | `opensubtitles_enabled` | `0` | Hauptschalter. Aus heißt: Die Abfrage läuft nie |
| API-Key | `opensubtitles_api_key` | — | Consumer-API-Key von opensubtitles.com. Verschlüsselt gespeichert |
| Benutzername | `opensubtitles_username` | — | Dein opensubtitles.com-Konto |
| Passwort | `opensubtitles_password` | — | Passwort dieses Kontos. Verschlüsselt gespeichert |
| Sprachen | `opensubtitles_languages` | `de,en` | Kommagetrennte OpenSubtitles-/ISO-639-1-Codes, nach denen gesucht wird. Sprachen, die die Datei schon hat, werden übersprungen |
| Hörgeschädigte | `opensubtitles_hearing_impaired` | `exclude` | `include`, `exclude` oder `only` — wie SDH-/HI-Untertitel behandelt werden |

Geheimnisse verlassen den Server nie: Die Settings-API meldet nur, *ob* Key bzw. Passwort hinterlegt sind (`has_api_key`, `has_password`), und ein Speichern mit leerem Feld behält den gespeicherten Wert. API: `GET`/`PUT /api/settings/opensubtitles` und `POST /api/settings/opensubtitles/test` (nur Admin).

## Duplikat-Behandlung (Einstellungen → Downloads)

Zwei optionale Prüfungen, die nur greifen, wenn die Episode **bereits auf der Platte liegt**. Beide sind standardmäßig aus; Details unter [Download-System](Download-System-DE#duplikat-behandlung).

| Einstellung | DB-Key | Umgebungsvariable | Standard | Beschreibung |
|---|---|---|---|---|
| Bei besserer Qualität ersetzen | `dl_quality_upgrade` | `MEDIAFORGE_DL_QUALITY_UPGRADE` | `0` | Prüft den Hoster-Stream per `ffprobe` und lädt nur neu, wenn er besser ist als die Datei auf der Platte (Höhe um mehr als 32 px größer oder gleiche Höhe bei mindestens 20 % höherer Bitrate). Unbekannte Auflösung/Bitrate gilt als *nicht* besser. Die alte Datei wird vollständig ersetzt — zusätzliche Audiospuren bleiben nicht erhalten |
| Weitere Sprachen in die vorhandene Datei mischen | `dl_audio_track_merge` | `MEDIAFORGE_DL_AUDIO_TRACK_MERGE` | `0` | Sucht dieselbe Episode in den benachbarten Sprachordnern und mischt die neue Audiospur in diese Datei (`ffmpeg -c copy`), statt eine zweite, nahezu doppelte Datei anzulegen. Sinnvoll mit Sprachen-Trennung oder `{language}` in der Namensvorlage |

## Design (Einstellungen → Design)

Das Aussehen ist **zweistufig**: Ein Admin legt unter **Standard für neue
Konten** fest, womit ein *neu angelegtes* Konto startet, und jedes Konto kann
danach alles davon auf seiner eigenen Profilseite ändern. Eine Änderung der
Vorgabe berührt nie ein Konto, das schon selbst gewählt hat. Theme-Pakete
funktionieren genauso und stehen unter
[Theme-Pakete](Theme-Packs-DE#theme-auswählen).

Der Block **Erweiterte Einstellungen** dieser Karte enthält dieselben acht
zusätzlichen Design-Optionen, die auf der Profilseite jedes Benutzers sitzen.
Vorher hatten diese acht überhaupt keinen Instanz-Standard: Theme und
Akzentfarbe fielen von Konto → Instanz → eingebaut zurück, die Schalter gingen
dagegen direkt vom Konto auf einen browserlokalen Wert — jedes neue Konto
startete also mit allen acht aus, egal wie die Instanz eingerichtet war.

| Einstellung | DB-Key | Standard | Beschreibung |
|---|---|---|---|
| Standard-Thememodus | `default_theme_mode` | `dark` | `dark` oder `light` für ein neues Konto |
| Standard-Akzentfarbe | `default_accent` | leer | `#rrggbb`; leer bedeutet die eingebaute Akzentfarbe von MediaForge |
| Standard-Design-Schalter | `default_ui_toggles` | nicht gesetzt | Kommagetrennte Liste der acht zusätzlichen Design-Optionen, mit denen ein neues Konto startet — `ui_glow_effect` (Leuchteffekt), `ui_header_color` (Kopfzeilenfarbe), `ui_header_color_help` (abgeschwächte Kopfzeile), `ui_skeleton_loader` (Skeleton-Loader), `ui_choose_border` (Auswahl-Hervorhebung), `ui_active_download_glow` (Download-Hervorhebung), `ui_click_effect` (Knopfdruck-Animation), `ui_icon_move` (Icon-Animationen). Unbekannte Schlüssel werden beim Speichern verworfen. Ein **leerer** Wert ist eine echte Einstellung — „der Admin hat alle acht ausgeschaltet" — und nicht dasselbe wie ein nie geschriebener Schlüssel; genau diese Unterscheidung lässt das Aussehen einer bestehenden Installation beim Upgrade unverändert |
| Standard-UI-Sprache | `default_ui_language` | `en` | Sprache, mit der ein neues Konto startet ([Web-UI](Web-UI-DE)) |

## Startseite (Einstellungen → Startseite)

Zwei Ebenen. Jeder Benutzer stellt seine eigene Startseite ein; ein Admin legt
zusätzlich fest, womit ein Konto startet. Die Wahl eines Benutzers
überschreibt nur die Teile, die er tatsächlich geändert hat — siehe
[Web-UI](Web-UI-DE#einstellungen--startseite).

| Einstellung | DB-Key | Geltung | Standard | Beschreibung |
|---|---|---|---|---|
| Neue Startseite | `new_home_enabled` | Instanz | `0` | Die optionale Startseite, die dieser Reiter konfiguriert. Nur der STANDARD: ein Konto, das selbst gewählt hat (`new_home` in seinen UI-Einstellungen: leer = folgt diesem Wert, `0` = klassisch, `1` = neu), behält seine eigene Wahl |
| Layout-Banner beantwortet | `new_home_promo_done` | Konto | leer | `1`, sobald das Konto den Banner „Teste die neue Startseite" weggeklickt oder einmal umgeschaltet hat. Wird vom Banner gesetzt, nie von einem Admin |
| Zeilenreihenfolge | `home_rows_order` | Instanz | `new,popular,movies,watchlist,upcoming,continue,library` | Reihenfolge für Konten, die sie nie geändert haben |
| Ausgeblendete Zeilen | `home_rows_hidden` | Instanz | leer | Zeilen, die ein neues Konto nicht sieht — und nicht bezahlt: eine ausgeblendete Zeile wird gar nicht erst geholt |
| Karten pro Zeile | `home_cards_per_row` | Instanz | `30` | Eines von 10/20/30/40/60 |
| Quellen standardmäßig aus | `home_default_sources_off` | Instanz | leer | Chips, die zunächst aus sind (ein Startpunkt, keine Sperre — zum echten Entfernen die Quelle unter *Quellen* abschalten) |
| Arten standardmäßig aus | `home_default_types_off` | Instanz | `adult` | Dasselbe für die Art-Chips |
| Persönliches Layout | `home_feed_layout` | Konto (`user_ui_prefs`) | leer | `o:<Reihenfolge>;h:<versteckt>;n:<Karten>` — nur die geänderten Teile |
| Persönliche Filter | `home_feed_filters` | Konto (`user_ui_prefs`) | leer | `s:<Quellen aus>;t:<Arten aus>` |
| Offener Startseiten-Tab | `home_tab` | Konto (`user_ui_prefs`) | leer | Welcher der beiden Tabs der neuen Startseite zuletzt offen war — leer (Standard folgen), `dash` oder `disc`. Wird vom Tab-Umschalter gesetzt, nie von einem Admin |

## Quellen (Startseite & Suche)

Die eingebauten Quellen — **AniWorld** (Anime), **SerienStream** (Serien), **FilmPalast** (Filme), **MegaKino** (Filme & Serien), **filmo.to** (Filme), **9anime** und **Aniwaves** (Anime, nur Englisch, beide standardmäßig aus) sowie **hanime** (Erwachsene / 18+, standardmäßig aus) — lassen sich auf der Settings-Seite sortieren und ein-/ausschalten. Alle Optionen werden **global** in der Datenbank gespeichert und sind **nur für Admins** verfügbar. Sie haben keine Umgebungsvariable (nur DB).

### Reihenfolge & Bereiche (Einstellungen → Quellen)

Unter *Einstellungen → Quellen → Reihenfolge der Quellen* legst du fest, in welcher Reihenfolge die Quellen auf der Startseite erscheinen — entweder per **Ziehen** der Zeilen oder über die **Hoch/Runter-Pfeile**. Für AniWorld und SerienStream kannst du zusätzlich:

- die Bereiche **Neu** und **Beliebt** unabhängig voneinander ein- oder ausschalten und
- wählen, ob **Neu** oder **Beliebt** zuerst angezeigt wird.

Sind beide Bereiche einer Quelle ausgeschaltet, wird ihr gesamter Block auf der Startseite ausgeblendet. MegaKino (Neu/Beliebt × Filme/Serien) und hanime (Neu/Trending) lassen sich genauso sortieren und ein-/ausschalten.

### Quellen aktivieren / deaktivieren (Einstellungen → Quellen)

Im Tab **Quellen** schaltest du jede Quelle einzeln an oder aus. Eine deaktivierte Quelle wird auf der Startseite nicht mehr geladen oder angezeigt. Die Option *„Deaktivierte Quellen auch aus den Suchergebnissen ausblenden"* entfernt deaktivierte Quellen zusätzlich aus der Suche.

| Einstellung | DB-Key | Standard | Beschreibung |
|---|---|---|---|
| Reihenfolge der Quellen | `home_source_order` | `aniworld,sto,filmpalast,megakino,filmo,nineanime,aniwaves,hanime` | Reihenfolge der Quellen-Blöcke auf der Startseite |
| Bereichsreihenfolge (AniWorld) | `home_section_order_aniworld` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (SerienStream) | `home_section_order_sto` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (filmo.to) | `home_section_order_filmo` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (9anime) | `home_section_order_nineanime` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (Aniwaves) | `home_section_order_aniwaves` | `new,popular` | Ob Neu oder Beliebt zuerst kommt |
| Bereichsreihenfolge (MegaKino) | `home_section_order_megakino` | `new_movies,popular_movies,new_series,popular_series` | Reihenfolge der vier MegaKino-Bereiche |
| Bereichsreihenfolge (hanime) | `home_section_order_hanime` | `new,trending` | Reihenfolge der hanime-Bereiche |
| Neu anzeigen (AniWorld) | `source_show_new_aniworld` | `1` | Bereich „Neue Animes" ein-/ausblenden |
| Beliebt anzeigen (AniWorld) | `source_show_popular_aniworld` | `1` | Bereich „Beliebte Animes" ein-/ausblenden |
| Neu anzeigen (SerienStream) | `source_show_new_sto` | `1` | Bereich „Neue Serien" ein-/ausblenden |
| Beliebt anzeigen (SerienStream) | `source_show_popular_sto` | `1` | Bereich „Beliebte Serien" ein-/ausblenden |
| Neue Filme anzeigen (MegaKino) | `source_show_new_movies_megakino` | `1` | MegaKino-Bereich „Neue Filme" ein-/ausblenden |
| Beliebte Filme anzeigen (MegaKino) | `source_show_popular_movies_megakino` | `1` | MegaKino-Bereich „Beliebte Filme" ein-/ausblenden |
| Neue Serien anzeigen (MegaKino) | `source_show_new_series_megakino` | `1` | MegaKino-Bereich „Neue Serien" ein-/ausblenden |
| Beliebte Serien anzeigen (MegaKino) | `source_show_popular_series_megakino` | `1` | MegaKino-Bereich „Beliebte Serien" ein-/ausblenden |
| Neu anzeigen (filmo.to) | `source_show_new_filmo` | `1` | filmo.to-Bereich „Neue Filme" ein-/ausblenden |
| Beliebt anzeigen (filmo.to) | `source_show_popular_filmo` | `1` | filmo.to-Bereich „Beliebte Filme" ein-/ausblenden |
| Neu anzeigen (9anime) | `source_show_new_nineanime` | `1` | 9anime-Bereich „Neue Animes" ein-/ausblenden |
| Beliebt anzeigen (9anime) | `source_show_popular_nineanime` | `1` | 9anime-Bereich „Beliebte Animes" ein-/ausblenden |
| Neu anzeigen (Aniwaves) | `source_show_new_aniwaves` | `1` | Aniwaves-Bereich „Neue Animes" ein-/ausblenden |
| Beliebt anzeigen (Aniwaves) | `source_show_popular_aniwaves` | `1` | Aniwaves-Bereich „Beliebte Animes" ein-/ausblenden |
| Neu anzeigen (hanime) | `source_show_new_hanime` | `1` | hanime-Bereich „Neu" ein-/ausblenden |
| Trending anzeigen (hanime) | `source_show_trending_hanime` | `1` | hanime-Bereich „Trending" ein-/ausblenden |
| AniWorld aktiv | `source_enabled_aniworld` | `1` | AniWorld auf der Startseite anzeigen/laden |
| SerienStream aktiv | `source_enabled_sto` | `1` | SerienStream auf der Startseite anzeigen/laden |
| FilmPalast aktiv | `source_enabled_filmpalast` | `1` | FilmPalast auf der Startseite anzeigen/laden |
| MegaKino aktiv | `source_enabled_megakino` | `1` | MegaKino auf der Startseite anzeigen/laden |
| filmo.to aktiv | `source_enabled_filmo` | `1` | filmo.to auf der Startseite anzeigen/laden |
| 9anime aktiv | `source_enabled_nineanime` | `0` | 9anime anzeigen/laden — **nur Englisch**, standardmäßig aus; Aktivierung erfordert KEINE Altersbestätigung |
| Aniwaves aktiv | `source_enabled_aniwaves` | `0` | Aniwaves anzeigen/laden — **nur Englisch**, standardmäßig aus; Aktivierung erfordert KEINE Altersbestätigung |
| hanime aktiv | `source_enabled_hanime` | `0` | hanime (18+) anzeigen/laden — standardmäßig aus, Aktivierung erfordert Altersbestätigung |
| Deaktivierte aus Suche ausblenden | `sources_hide_in_search` | `0` | Deaktivierte Quellen auch in Suchergebnissen überspringen |

## AutoSync-Einstellungen

| Einstellung | DB-Key | Standard | Werte |
|---|---|---|---|
| Sync-Intervall | `sync_schedule` | `0` (aus) | `1min`, `30min`, `1h`, `2h`, `4h`, `8h`, `12h`, `16h`, `24h` |
| Zeitplan-Modus | `sync_mode` | `interval` | `interval` oder `weekly` (Wochenplan) |
| Wochentage (Wochenplan) | `sync_days` | `0,1,2,3,4,5,6` | Komma-Liste, `0`=Mo … `6`=So |
| Uhrzeiten (Wochenplan) | `sync_times` | `06:00` | Komma-Liste `HH:MM`, eine oder mehrere |
| Sync-Sprache | `sync_language` | `German Dub` | Alle Sprachen + `All Languages` |
| Sync-Provider | `sync_provider` | `VOE` | Aktive Provider |
| Pfad nicht erreichbar | `sync_path_unavailable_action` | `skip` | `skip` oder `hold` |
| Fehler-Wiederholungen | `sync_error_retries` | `0` | 0–10 |
| Wiederholungs-Abstand | `sync_error_retry_time` | `5min` | `0min`–`5min` |
| Adaptiver Auto-Sync | `sync_adaptive_enabled` | `0` | `0` / `1` |
| ↳ Pausieren nach | `sync_adaptive_pause_after` | `4w` | `2w`–`8w` (Wochen ohne neue Episode) |
| ↳ Erneut prüfen (Wert) | `sync_adaptive_retry_value` | `2` | `2`–`12` |
| ↳ Erneut prüfen (Einheit) | `sync_adaptive_retry_unit` | `days` | `days`, `weeks`, `months` |

Im **Wochenplan**-Modus ersetzen `sync_days` + `sync_times` das feste Intervall; ein Job läuft dann an den gewählten Wochentagen zu jeder gesetzten Uhrzeit (Nachhol-Lauf, falls die App zur Uhrzeit aus war). Details zur Funktionsweise: [AutoSync](AutoSync-DE).

![Screenshot: Auto-Sync](assets/settings-autosync.png)

## Download-Verlauf

| Einstellung | DB-Key | Standard | Werte |
|---|---|---|---|
| Aufbewahrung | `history_retention_days` | `30` | `0` (unbegrenzt), `7`, `30`, `90`, `180`, `365` (Tage) |

Verlaufseinträge, die älter als der gewählte Zeitraum sind, werden automatisch gelöscht (Bereinigung läuft etwa stündlich im Hintergrund). Details: [Download-Verlauf](Download-Verlauf-DE).

![Screenshot: Download-Verlauf](assets/settings-download3.png)

## Custom Paths (zusätzliche Download-Ziele)

Unter *Einstellungen* können benannte Zusatzpfade angelegt werden (z. B. ein NAS-Mount). Beim Download und bei AutoSync-Jobs kann dann pro Auftrag ein Custom Path gewählt werden. Pfade, die von Queue-Einträgen oder Sync-Jobs verwendet werden, lassen sich nicht löschen.

Welcher dieser Pfade bei einem **neu eingerichteten AutoSync** vorausgewählt ist, wird unter *Einstellungen → AutoSync → Standard-Pfad* gewählt. Die Liste enthält als ersten Eintrag den globalen **Download-Pfad (Standard)**, danach alle Custom Paths. Beim **Bearbeiten** eines bestehenden Jobs bleibt immer dessen eigener Pfad ausgewählt — eine Änderung hier verschiebt also nie bereits laufende Jobs. Wird der gewählte Pfad gelöscht, fällt die Einstellung auf den Download-Pfad zurück.

![Screenshot: Custom Paths](assets/settings-download2.png)

## DNS-Einstellungen

Falls die Streaming-Seiten vom eigenen ISP-DNS blockiert werden, kann ein alternativer Resolver gewählt werden — wirkt sofort, ohne Neustart:

| Modus | Server |
|---|---|
| `system` | Betriebssystem-DNS (Standard) |
| `cloudflare` | 1.1.1.1 (DoH) |
| `google` | 8.8.8.8 (DoH) |
| `quad9` | 9.9.9.9 (DoH) |
| `custom` | Eigene Server-IP |

Die Umstellung wirkt auf zwei Ebenen: HTTP-Anfragen der App nutzen DNS-over-HTTPS (niquests), und `socket.getaddrinfo` wird gepatcht, damit auch Subprozesse wie FFmpeg den gewählten Server verwenden. Kann der gewählte Resolver einen Host **gar nicht** auflösen, wird genau diese Anfrage einmal über den Resolver des Betriebssystems wiederholt und eine Warnung mit dem Hostnamen ins Log geschrieben — ein blockierter oder gefilterter DoH-Anbieter legt damit keine Quellen-Seite mehr komplett lahm. Ein eingebauter **DNS-Test** prüft alle Quellen-Seiten (aniworld.to, serienstream.to, filmpalast.to, megakino.to, filmo.to, 9anime.or.at, aniwaves.ru, hanime.tv). Er prüft nicht nur die Erreichbarkeit, sondern ob die **echte Seite** antwortet: aufgelöste IPs werden mit ihrem CDN-Anbieter beschriftet (z. B. Cloudflare), und eine ISP-/CUII-**Sperrseite wird als solche erkannt**, statt als erreichbar zu gelten. Dieselbe Prüfung treibt das [UpTime-Monitoring](Integrationen-DE#uptime-überwachung) an.

![Screenshot: DNS](assets/settings-network.png)

## Syncplay

Konfiguriert einen [Syncplay](https://syncplay.pl)-Server für die **Gemeinsam-ansehen**-Funktion im Player ([Web-UI → Wiedergabe & Streaming](Web-UI-DE#gemeinsam-ansehen-syncplay)). Der Server betreibt pro Zuschauer einen echten Syncplay-Client, daher synchronisiert die Wiedergabe auch mit Desktop-Nutzern (mpv/VLC).

| Einstellung | DB-Schlüssel | Env-Variable | Standard | Beschreibung |
|---|---|---|---|---|
| Serveradresse | `syncplay_server` | `MEDIAFORGE_SYNCPLAY_SERVER` | leer | Hostname des Syncplay-Servers (Funktion ist ausgeblendet, wenn leer) |
| Port | `syncplay_port` | `MEDIAFORGE_SYNCPLAY_PORT` | `8999` | Port des Syncplay-Servers |
| TLS verwenden | `syncplay_tls` | `MEDIAFORGE_SYNCPLAY_TLS` | `0` | Verbindung über TLS |
| Server-Passwort | `syncplay_password` | `MEDIAFORGE_SYNCPLAY_PASSWORD` | leer | Optionales Server-Passwort |

![Screenshot: Syncplay](assets/konfiguration-settings2.png)

## Automatische Updates (Selbst-Update)

Unter *Einstellungen → Updates* kann sich die App selbst aktualisieren und den Release-Kanal wechseln. Der 24-h-Update-Check zeigt nur einen Hinweis; dies ist die eigentliche Installations-Seite.

| Einstellung | DB-Schlüssel | Standard | Beschreibung |
|---|---|---|---|
| Auto-Update | `auto_update_enabled` | `0` | Verfügbares Update automatisch installieren |
| Wochentage | `auto_update_days` | `0,1,2,3,4,5,6` | Kommaliste, `0`=Mo … `6`=So |
| Uhrzeit | `auto_update_time` | `03:00` | `HH:MM` — wann die geplante Installation läuft |

Wenn aktiviert, wird ein verfügbares Update automatisch zur gewählten Uhrzeit an den gewählten Wochentagen installiert; die App startet sich selbst neu, laufende Downloads werden danach fortgesetzt.

**Release-Kanal (stabil ↔ dev):** Du kannst zwischen der **stabilen** Version und dem **dev**-Kanal wechseln (neueste Commits aus dem `models`-Branch — kann instabil sein). Beim Wechsel wird die gewählte Version sofort installiert.

**Welche Installationen können sich selbst aktualisieren:** `pip` (Release & Dev) und `pipx`-Installationen unterstützen Selbst-Update und Kanalwechsel. **Docker**, eingefrorene (PyInstaller) und unbekannte Installationen können sich nicht selbst aktualisieren — die UI zeigt stattdessen einen Hinweis (Docker über dein Image/Compose aktualisieren, siehe [Docker](Docker-DE)).

![Screenshot: Updates](assets/settings-updates.png)

## Watchdog (hängende Downloads)

| Einstellung | DB-Key / Env | Standard | Beschreibung |
|---|---|---|---|
| Hard-Timeout | `watchdog_hang_timeout` / `MEDIAFORGE_HANG_TIMEOUT` | `0` (aus) | Absolute Obergrenze für einen einzelnen Episoden-Download. Standardmäßig aus — ein langer Download ist kein Hänger, dafür ist der Stall-Timeout zuständig |
| Stall-Timeout | `watchdog_stall_timeout` / `MEDIAFORGE_STALL_TIMEOUT` | `3600` s | Abbruch, wenn so lange kein Fortschritt |

## Telemetrie

Telemetrie ist **Opt-in** und an eine Einwilligung gebunden: Ein Dialog beim ersten Start fragt nach der Zustimmung — **ohne Einwilligung wird nichts gesendet**. Die Zustimmung ist gestuft:

- **Stufe 1** — Absturzberichte, Systeminfos und eine anonyme Installations-ID
- **Stufe 2** — Feature-Nutzungs-Flags (welche Features überhaupt genutzt werden, dazu welche der eingebauten Quellen-Seiten du nutzt — ein Schalter, hanime ausgenommen)
- **Stufe 3** — Detail-Statistiken zur Feature-Nutzung

Die Installations-ID ist eine **zufällige UUID** ohne Bezug zu dir oder deinem System; sie lässt sich jederzeit über **„Identität zurücksetzen"** neu erzeugen — dabei wird auch das unten beschriebene Geräte-Geheimnis verworfen, der Schnitt ist also ein sauberer.

Seit **1.4.2** meldet sich jede Installation einmalig beim Server an und bekommt ein eigenes Geräte-Geheimnis; jede Telemetrie-Anfrage wird damit signiert (HMAC-SHA256 über die Anfrage, mit Zeitstempel und Einmal-Nonce). Das Geheimnis liegt verschlüsselt und wird nie in der Oberfläche angezeigt. Vorher genügte die Installations-ID allein, um einen Export oder eine Löschung zu beantragen — wer sie zufällig sah, etwa auf einem Screenshot oder in einem Support-Log, konnte über deine Daten verfügen. Am Umfang der Übertragung ändert sich nichts, nur daran, wer danach fragen darf.

### Deine Netzwerkadresse

Keine der Stufen oben überträgt deine IP-Adresse — die App sendet überhaupt keine Adresse. Deine Verbindung hat aber eine, und der Server, zu dem sie aufgebaut wird, sieht sie. Wird ein Telemetrie-Paket angenommen, speichert der Server die Adresse, von der es kam: als zuletzt bekannte Adresse am Datensatz deiner Installation und an jedem Eingangs-Eintrag. Zusammen ergibt das eine kurze Liste „diese Installation hat sich von diesen Adressen aus verbunden, zwischen diesen Daten".

Automatisch wird daraus nichts abgeleitet. Beim Eintreffen deiner Daten findet keine Standort- oder Anbieter-Abfrage statt; eine Administratorin kann per Knopfdruck einen Dienst nach einer Adresse fragen — eine ausdrückliche Handlung, nie automatisch. Ist kein solcher Dienst konfiguriert, verlässt keine Adresse jemals den Server.

Die Adresse liegt auf derselben Zugriffsstufe wie die Wiedergabe-Historie: Nur die Rolle, die ohnehin Daten je Installation einsehen darf, sieht sie — nicht die Personen, die Absturzberichte sichten — und auf den Betriebsansichten des eingehenden Verkehrs taucht sie nicht auf. Sie wird **standardmäßig nach 30 Tagen gelöscht**, ist **Teil deines Datenexports** und wird bei einer **Löschanfrage** mit allem anderen entfernt. Betreiber können die Speicherung mit `TELEMETRY_STORE_CLIENT_IP=false` ganz abschalten.

Adressen *abgelehnter* Anfragen — falscher Projektschlüssel, ungültige Signatur, Fluten — sind eine andere Sache: bis zu 90 Tage als Missbrauchsschutz gespeichert, keiner Installation zugeordnet und in niemandes Export enthalten.

### Was unabhängig von der Telemetrie abgerufen wird

MediaForge ruft beim Start und danach alle fünf Minuten den **Dev-Infos-Feed** vom selben Server ab — unabhängig davon, ob Telemetrie eingeschaltet ist. Das ist der Changelog samt Statusmeldungen, den du in der Seitenleiste und als Banner auf der Startseite siehst. Es ist ein einfaches `GET`: **keine Installations-ID, keine andere Kennung**, nichts über deine Bibliothek, deine Einstellungen oder deine Downloads. Bewusst nicht abschaltbar — über den Feed erreicht dich eine Breaking Change oder eine Störungsmeldung.

Gut zu wissen, weil es von außen verwirrend aussieht: Auch mit ausgeschalteter Telemetrie tauchen im Firewall-Log weiterhin Verbindungen zum Telemetrie-Server auf. Das ist dieser Feed (und, nur solange die Seite offen ist, der Katalog des Modul-Stores) — keine Telemetrie.

## Bibliotheks-Scan

MediaForge scannt die Mediathek nicht mehr bei jedem Start komplett neu. Ein vollständiger Scan einer großen Mediathek dauert Minuten und liefert fast immer dasselbe Ergebnis, und im laufenden Betrieb erkennt der Datei-Watcher Änderungen ohnehin sofort.

Stattdessen wird ein Speicherort neu gescannt, **sobald sein zwischengespeicherter Scan älter ist als das eingestellte Intervall** — einstellbar unter **Einstellungen → Mediathek → „Automatischer Bibliotheks-Scan"** (Aus, 6 h, 12 h, 24 h, 2 Tage, 7 Tage; Standard 24 h). Geprüft wird beim Start und danach alle 15 Minuten, sodass auch Dateien erfasst werden, die hinzugekommen sind während MediaForge geschlossen war, oder Änderungen auf einer Netzwerkfreigabe, deren Ereignisse den Watcher nie erreichen.

Zwei Dinge passieren unabhängig vom Intervall: Speicherorte, die **noch nie** gescannt wurden (frische Installation oder ein neu angelegter Custom Path), werden immer eingelesen, damit die Bibliotheks-Seite nie leer bleibt — und der Aktualisieren-Knopf auf der Bibliotheks-Seite scannt jederzeit auf Zuruf.

**Scan-Intensität** (im selben Einstellungsblock) legt fest, wie viele `ffprobe`-Prozesse parallel laufen. Dateien, deren Name bereits `1080p` enthält, kosten nichts; alle anderen müssen geöffnet werden. Der Standard richtet sich nach der CPU-Kernzahl; auf schnellem lokalem NVMe-Speicher kannst du ihn hochsetzen, damit ein großer Erst-Scan in einem Durchlauf fertig wird — das Laufwerk ist dabei entsprechend ausgelastet — und auf einem Netzlaufwerk heruntersetzen, wo mehr Prozesse vor allem die Zeitüberschreitungen vervielfachen. Unabhängig davon hört ein Scan nach zwei Minuten Prüfzeit auf und macht wenige Minuten später weiter, kehrt also immer zurück.

Ein Speicherort, der zum Scan-Zeitpunkt nicht erreichbar ist — etwa ein ausgeschaltetes NAS — behält seinen vorherigen Scan, statt als leer zwischengespeichert zu werden, und wird bei der nächsten Prüfung erneut versucht.

Der Scan ist außerdem begrenzt. Dateien, deren Name keine Auflösung verrät, müssen mit `ffprobe` geöffnet werden; bei einer großen Mediathek auf einer langsamen oder hakeligen Netzwerkfreigabe waren das zehntausende Aufrufe, was wie ein hängender Scan aussah. Ein Durchlauf prüft jetzt höchstens einige tausend Dateien und höchstens zwei Minuten lang — der Rest folgt beim nächsten Scan, und Ergebnisse (auch „aus dieser Datei ist nichts zu holen") werden gemerkt, sodass jeder Durchlauf vorankommt. Gleichzeitige Scans werden zudem serialisiert: Ein Scan, der angefordert wird während bereits einer läuft, wird übersprungen statt obendrauf gepackt.

## Nur per Umgebungsvariable

Einige Optionen existieren ausschließlich als Env-Variable (relevant v. a. für Docker):

| Variable | Beschreibung |
|---|---|
| `MEDIAFORGE_WEB_ADMIN_USER` / `MEDIAFORGE_WEB_ADMIN_PASS` | Admin-Konto beim ersten Start automatisch anlegen |
| `MEDIAFORGE_HTTPS` | `1` = Secure-Cookies erzwingen (hinter TLS-Proxy) |
| `MEDIAFORGE_TRUSTED_PROXIES` | Anzahl der Reverse-Proxies vor MediaForge (meist `1`, Standard `0` = aus). Nur damit werden `X-Forwarded-For`/`-Proto` ausgewertet: das Login-Limit zählt dann pro echtem Client statt alle hinter dem Proxy in einen Topf zu werfen, und HTTPS wird ohne `MEDIAFORGE_HTTPS` erkannt. Bei direkt erreichbarem MediaForge auf `0` lassen — sonst könnte jeder Client seine eigene Adresse fälschen. |
| `MEDIAFORGE_REDIS_URL` | Redis als Storage für das Login-Rate-Limit (sonst In-Memory) |
| `MEDIAFORGE_VAPID_PRIVATE_KEY` / `MEDIAFORGE_VAPID_PUBLIC_KEY` / `MEDIAFORGE_VAPID_CLAIMS_EMAIL` | Eigene Web-Push-Schlüssel (sonst automatisch generiert) |
| `MEDIAFORGE_INSTALL_FOLDER` | Ablageort für automatisch geladene Binaries (Standard `~/.mediaforge`) |
| `MEDIAFORGE_SHOW_TLS_WARNINGS` | `1` = zeigt urllib3s `InsecureRequestWarning` wieder an. Standardmäßig unterdrückt: MediaForge überspringt die Zertifikatsprüfung nur bei einem ausdrücklich konfigurierten IP-Mirror, und manche Sicherheitssuiten lösen die Warnung fälschlich bei jeder Anfrage aus. |
| `MEDIAFORGE_CAPTCHA_DEBUG_LOG` | `1` = spiegelt die Konsolen-/Netzwerkfehler des Captcha-Browsers ins App-Log (gesprächig, nur zur Fehlersuche) |
| `MEDIAFORGE_WEB_AUTH` | `1` = Login erzwingen, auch wenn noch kein Admin angelegt wurde |
| `MEDIAFORGE_USER_AGENT` | User-Agent für das Stream-Proxying (Standard `Mozilla/5.0`) |
| `MEDIAFORGE_CONCURRENT_FRAGMENTS` | Parallele HLS-/DASH-Fragmente pro Download (Standard `8`) |
| `MEDIAFORGE_HANG_TIMEOUT` / `MEDIAFORGE_STALL_TIMEOUT` | Watchdog-Schwellen in Sekunden (Standard `0` = aus / `3600`) |
| `MEDIAFORGE_BROWSER_PROFILE` / `MEDIAFORGE_NO_PERSISTENT_PROFILE` | Profilpfad des Captcha-Browsers / persistentes Profil abschalten |
| `MEDIAFORGE_DISCORD_WEBHOOK` | Discord-Webhook als Fallback, wenn in der WebUI keiner konfiguriert ist |
| `MEDIAFORGE_VIDEO_CODEC` | Codec fürs Reencoding im CLI: `copy`, `h264`, `h265`, `av1` (die WebUI hat eigene Encoding-Einstellungen) |
| `MEDIAFORGE_ANISKIP`, `MEDIAFORGE_USE_IINA`, `MEDIAFORGE_RANDOM_ANIME`, `MEDIAFORGE_USE_STO_SEARCH` | Verhaltens-Schalter, nur fürs CLI |
| `MEDIAFORGE_SYNCPLAY_HOST` / `MEDIAFORGE_SYNCPLAY_ROOM` / `MEDIAFORGE_SYNCPLAY_USERNAME` / `MEDIAFORGE_SYNCPLAY_PASSWORD` | Syncplay-Vorgaben für CLI-Läufe |
| `MEDIAFORGE_DOCKER` | Wird vom offiziellen Image gesetzt und kennzeichnet eine Container-Installation |
| `MEDIAFORGE_SYNC_MODE` / `MEDIAFORGE_SYNC_SCHEDULE` / `MEDIAFORGE_SYNC_TIMES` / `MEDIAFORGE_SYNC_DAYS` | Auto-Sync-Takt: `interval` oder `weekly`; Intervall in Stunden; Uhrzeiten als `06:00,18:00`; Tage als `0,1,2,3,4,5,6` (Mo–So). Die WebUI schreibt dieselben Schlüssel. |
| `MEDIAFORGE_SYNC_LANGUAGE` / `MEDIAFORGE_SYNC_PROVIDER` | Standardsprache und -hoster für Jobs ohne explizite Auswahl (z. B. `German Dub` / `VOE`) |
| `MEDIAFORGE_SYNC_ERROR_RETRIES` / `MEDIAFORGE_SYNC_ERROR_RETRY_TIME` | Wie oft ein fehlgeschlagener Auto-Sync-Job wiederholt wird und wie lange dazwischen gewartet wird (`5min`, `15min`, `1h`, …) |
| `MEDIAFORGE_SYNC_PATH_UNAVAILABLE_ACTION` | Verhalten, wenn der Zielpfad eines Jobs fehlt: `skip` oder `pause` |
| `MEDIAFORGE_SYNC_ADAPTIVE_ENABLED` / `MEDIAFORGE_SYNC_ADAPTIVE_PAUSE_AFTER` / `MEDIAFORGE_SYNC_ADAPTIVE_RETRY_UNIT` / `MEDIAFORGE_SYNC_ADAPTIVE_RETRY_VALUE` | Adaptiver Auto-Sync: Jobs ohne Neuigkeiten seit `_PAUSE_AFTER` (z. B. `4w`) wechseln in ein größeres Prüfintervall, bis wieder etwas erscheint |
| `MEDIAFORGE_DOWNLOAD_WINDOW_ENABLED` / `MEDIAFORGE_DOWNLOAD_WINDOW_START` / `MEDIAFORGE_DOWNLOAD_WINDOW_END` | Nur innerhalb eines Zeitfensters herunterladen (z. B. `01:00` bis `07:00`); außerhalb wartet die Warteschlange |
| `MEDIAFORGE_DOWNLOAD_RATE_LIMIT` | Bandbreitenlimit in KiB/s für die Download-Warteschlange (`0` = unbegrenzt) |
| `MEDIAFORGE_HISTORY_RETENTION_DAYS` | Wie lange abgeschlossene Downloads im Verlauf bleiben (Standard `30`) |
| `MEDIAFORGE_MOVIE_SUBFOLDER` / `MEGAKINO_MOVIE_SUBFOLDER` | Unterordner für Filme unterhalb des Download-Verzeichnisses |
| `MEDIAFORGE_CAPTCHA_TIMEOUT` | Sekunden, die auf die Lösung eines Captchas gewartet wird, bevor der Versuch abbricht |
| `MEDIAFORGE_PERSISTENT_PROFILE` / `MEDIAFORGE_NO_ADBLOCK` / `MEDIAFORGE_SPOOF_WEBGL` | Captcha-Browser: Profil zwischen Läufen behalten, Werbeblocker abschalten, WebGL-Fingerprint verschleiern |
| `MEDIAFORGE_NEW_HOME_ENABLED` | `1` = neues Startseiten-Layout |
| `MEDIAFORGE_DEBUG_FORCED` | `1` = Debug-Logging erzwingen, unabhängig von der Einstellung in der WebUI |
| `MEDIAFORGE_CONFIG_DIR` | Datenverzeichnis (Datenbank, Secret Key, Bildcache). Standard `~/.mediaforge` — setzen, um eine zweite Instanz oder einen Testlauf gegen ein Scratch-Verzeichnis zu fahren |
| `MEGAKINO_BASE_URL` / `HANIME_BASE_URL` / `HANIME_API_BASE` / `HANIME_SEARCH_URL` | Basisadressen der beiden Seiten, falls eine Domain umzieht. `HANIME_SEARCH_URL` wechselt am häufigsten — der frühere Host (`search.htv-services.com`) wurde komplett abgeschaltet. Der Bild-Proxy leitet die erlaubten Poster-Hosts aus der Domain dieser URL ab; zeigt sie auf ein neues Backend, ist dessen CDN damit ebenfalls freigegeben. |

Diese werden aus der **echten Prozess-Umgebung** gelesen (Docker `-e`, `docker-compose` `environment:`, ein Shell-Export, eine systemd-Unit) — *nicht* aus einer `.env`-Datei, die keine Konfigurationsquelle mehr ist. Die alten `ANIWORLD_*`-Namen funktionieren für alle Variablen oben weiterhin als Fallback.

Alles andere liegt in der Datenbank und gehört in die WebUI: ein dort gesetzter Wert gewinnt gegen die Umgebung, weil die Datenbank bei jedem Start zurück in die Prozess-Umgebung geschrieben wird.

Weitere Einstellungsbereiche haben eigene Seiten: [Authentifizierung](Authentifizierung-DE) (SSO/OIDC), [Benachrichtigungen](Benachrichtigungen-DE), [Integrationen](Integrationen-DE) (Jellyfin/Plex/Seerr/MediaScan/CineInfo), [Encoding](Encoding-DE) und [Anime4K-Upscaling](Anime4K-Upscaling-DE).
>>>>>>> d71d62e2fe9e47176aa2db5874fb1bc43a790545
