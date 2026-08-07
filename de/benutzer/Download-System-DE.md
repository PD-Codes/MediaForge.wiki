# Download-System

> 🌐 [English](Download-System) · **Deutsch**

## Ablauf

1. Episoden werden über die UI (oder durch [AutoSync](AutoSync-DE) / Seerr) in die **Download-Queue** gestellt.
2. Ein **einzelner globaler Worker** verarbeitet die Queue sequenziell — ein Auftrag (mit beliebig vielen Episoden) nach dem anderen.
3. Pro Episode wird der passende Hoster-Extraktor aufgerufen, der Direktlink ermittelt und der Stream per **yt-dlp/FFmpeg** als `.mkv` gespeichert (Audio-/Untertitelspuren werden korrekt getaggt).
4. Nach Abschluss: [Benachrichtigungen](Benachrichtigungen-DE), optionaler Jellyfin/Plex-Library-Refresh, optionales [Anime4K-Upscaling](Anime4K-Upscaling-DE).

![Screenshot: Download-Queue](assets/download-queue.png)

## Status eines Queue-Eintrags

| Status | Bedeutung |
|---|---|
| `queued` | Wartet auf den Worker |
| `running` | Wird gerade heruntergeladen |
| `completed` | Alle Episoden erfolgreich |
| `partial` | Teilweise erfolgreich — mindestens eine Episode ok, mindestens eine fehlgeschlagen |
| `failed` | Alle Episoden fehlgeschlagen |
| `cancelled` | Vom Benutzer abgebrochen |

Nach einem App-Absturz werden `running`-Einträge beim Neustart automatisch auf `queued` zurückgesetzt (Crash-Recovery).

## Fehlerbehandlung & Watchdog

- **3 Versuche pro Episode** (2 s Pause dazwischen). Ist die gewünschte Sprache für eine Episode gar nicht verfügbar, wird ohne weitere Versuche eine verständliche Meldung gespeichert („Nicht verfügbar in: …“).
- **Watchdog:** Jeder Episoden-Download läuft in einem überwachten Thread. Hard-Timeout nach 30 min (`watchdog_hang_timeout`), Abbruch nach 60 min ohne Fortschritt (`watchdog_stall_timeout`) — ein hängender yt-dlp kann die Queue damit nicht dauerhaft blockieren.
- Fehlgeschlagene Episoden werden mit URL + Fehlertext am Eintrag gespeichert und sind in der UI einsehbar.

## Aktionen in der Queue

| Aktion | Beschreibung |
|---|---|
| **Pause / Fortsetzen** | Globale Pause; wird in der DB gespeichert und überlebt Neustarts. Die laufende Episode wird noch beendet |
| **Abbrechen** | Bricht den laufenden Auftrag sofort ab — killt den aktiven Subprozess, beendet einen ggf. laufenden Captcha-Browser und löscht die Teildateien (`.part`, Fragmente) des abgebrochenen Downloads |
| **Episode überspringen** | Überspringt nur die aktuell laufende Episode, ohne sie als Fehler zu werten |
| **Einzelne Episode wiederholen** | Bei `partial`/`failed`: nur eine fehlgeschlagene Episode erneut versuchen |
| **Neu starten** | Kompletten Eintrag erneut in die Queue stellen |
| **Verschieben** | Reihenfolge wartender Einträge ändern |
| **Erledigte löschen** | Alle abgeschlossenen Einträge entfernen |

## Captcha-Lösung in der WebUI

Stößt ein Extraktor auf eine Captcha-Seite (z. B. Cloudflare Turnstile), startet die App einen **unsichtbaren Patchright-Chromium** mit Stealth-Maßnahmen und integriertem Werbeblocker. Die Captcha-Ansicht wird als Live-Screenshot in die WebUI gestreamt; Klicks in der UI werden an den Browser weitergeleitet. Admins können jedes Captcha lösen, normale Benutzer nur das ihrer eigenen Downloads.

Unterstützt werden u. a. **Cloudflare Turnstile**, **reCAPTCHA-/hCaptcha-Checkboxen** (auch mehrere übereinander in einem Modal sowie gefälschte seiteneigene „Ich bin kein Roboter"-Checkboxen) und **ALTCHA**-Proof-of-Work-Widgets. Ein einzelnes Modal kann mehrere Challenge-Typen kombinieren und gilt erst als gelöst, wenn **alle** gelöst sind.

Im **Hintergrund-Modus** zieht der Solver niemals den Fenster-Fokus an sich; nur der sichtbare/manuelle Modus holt das Fenster in den Vordergrund.

Zur Fehlersuche spiegelt die Umgebungsvariable `MEDIAFORGE_CAPTCHA_DEBUG_LOG=1` die Konsolen-/Netzwerkfehler des Captcha-Browsers ins App-Log — gesprächig, nur für gezieltes Troubleshooting gedacht.

## Speicherort & Dateinamen

- **Basis:** Download-Pfad aus den Einstellungen (Standard `~/Downloads`) oder ein **Custom Path** pro Auftrag.
- **Sprachen-Trennung** (optional): pro Sprache ein Unterordner — `german-dub`, `english-sub`, `german-sub`, `english-dub`, `english-dub-german-sub`.
- **Namensvorlage:** standardmäßig `{title} ({year}) [imdbid-{imdbid}]/Season {season}/{title} S{season}E{episode}.mkv` ([Konfiguration](Konfiguration-DE)).

## Untertitel

**Standardmäßig aktiv** (*Einstellungen → Downloads → Untertitel → Untertitel herunterladen*, `dl_subtitles`, siehe [Konfiguration](Konfiguration-DE#untertitel)).

Ist die Option aktiv, fordert yt-dlp jede Untertitel-Fassung an, die die Quelle anbietet (`writesubtitles`, `subtitleslangs: ["all"]`). Automatisch erzeugte Untertitel (ASR) werden bewusst **nicht** geladen (`writeautomaticsub` bleibt aus) — sie sind maschinell geratener Text und keine Untertitel der Quelle selbst.

Die von yt-dlp geschriebenen Sidecar-Dateien werden anschließend als **Soft-Sub-Spuren** in die fertige `.mkv` gemuxt, nach SubRip konvertiert (`-c:s srt`) und jeweils mit ihrem ISO-639-2/B-Sprachcode getaggt — so listet Jellyfin/Plex sie auf und du kannst sie auch wieder abschalten.

- **Sprachcodes werden normalisiert:** `de`, `de-DE`, `ger` und `deu` werden alle zu `deu`; Dubletten werden zu einer einzigen Spur zusammengefasst; unbekannte Codes werden zu `und`.
- **Begrenzt auf 12 Untertitelspuren** (`MAX_SUBTITLE_TRACKS`) — einzelne Quellen bewerben 40+ maschinell übersetzte Fassungen. Das Erreichen des Limits wird geloggt.
- **Läuft zuletzt:** Das Muxen ist der allerletzte Schritt, bevor die Datei an ihr Ziel verschoben wird — bewusst **nach** einem etwaigen Upscale-Durchlauf, denn das Upscaling kodiert mit einem reinen Video-Mapping neu und würde die Untertitel sonst wieder entfernen.
- **Fehler sind bewusst nicht fatal:** Schlägt das Muxen der Untertitel fehl, bleibt das Video unverändert erhalten und es wird nur eine Warnung geloggt. Eine verlorene Untertitelspur lässt einen Download nie scheitern.
- **Drei Durchgänge, der günstigste zuerst:** die Fassungen, die yt-dlp im Stream findet, danach die Spuren, die der Hoster außerhalb des Streams in seiner Player-Konfiguration mitliefert, und zuletzt — nur wenn du es einschaltest — eine externe Abfrage bei OpenSubtitles.com. Jeder Durchgang wird nur nach den Sprachen gefragt, die nach dem vorherigen noch fehlen; nichts wird doppelt geladen.

### OpenSubtitles.com (optional)

**Standardmäßig aus** (*Einstellungen → Integrationen → Third Party → OpenSubtitles*, siehe [Konfiguration](Konfiguration-DE#opensubtitles)). Die Abfrage ist der **letzte** Schritt der Untertitel-Kette und wird immer nur nach den Sprachen gefragt, die die fertige Datei **noch nicht** hat — eine Episode, die bereits deutsche und englische Untertitel mitgebracht hat, kostet also nichts und verbraucht kein Tageskontingent.

- **Zuordnung:** zuerst per `moviehash` (Dateigröße plus die ersten und letzten 64 KiB). Der Hash identifiziert das exakte Release und damit Untertitel, die wirklich synchron sind. Findet er nichts, wird per Titelsuche gesucht (`query` mit Staffel-/Episodennummer bzw. der IMDb-/TMDB-ID, sofern MediaForge sie kennt). Die Treffer werden zuerst nach Hash-Treffer, dann nach Download-Zahl sortiert.
- **Ergebnis:** Jeder Untertitel wird als `<Name>.<Sprache>.srt` neben das Video geschrieben und über den normalen Weg als getaggte Soft-Sub-Spur in die `.mkv` gemuxt — nicht von einem Untertitel des Hosters zu unterscheiden.
- **Nie fatal:** Ein fehlender Key, ein fehlgeschlagener Login, ein Netzwerkfehler oder ein leeres Ergebnis erzeugen nur eine Logzeile. Nichts davon kann einen Download scheitern lassen.
- **Konto & Kontingent:** Benötigt werden ein API-Key (opensubtitles.com → *Consumers*) *und* ein Benutzer-Login, denn Downloads sind kontogebunden. Das Login-Token wird pro Prozess gecacht (~23 h) und folgt dem VIP-Host, den die Login-Antwort zurückgibt. Das verbleibende Tageskontingent wird aus jeder Download-Antwort gelesen; ist es aufgebraucht (oder antwortet die API mit HTTP 406), werden weitere Abfragen bis zum Zurücksetzen übersprungen, statt die API weiter zu belasten.

Module können **eigene** externe Untertitelquellen in denselben Schritt einhängen — siehe [Modul-API](Modul-API-DE#untertitelquellen-register_subtitle_source).

> **Nicht zu verwechseln mit den „Sub“-Sprachoptionen.** Das betrifft nur Quellen, die **echte Untertitelspuren** ausliefern. Die Sprachoptionen **German Sub** / **English Sub** sind etwas anderes: Sie wählen eine Videofassung mit **ins Bild eingebrannten** Untertiteln, die sich nicht abschalten lassen.

## Duplikat-Behandlung

Zwei optionale Prüfungen, die nur greifen, wenn die Episode **bereits auf der Platte liegt**. Beide sind **standardmäßig aus** (*Einstellungen → Downloads → Duplikat-Behandlung*, siehe [Konfiguration](Konfiguration-DE#duplikat-behandlung)).

- **Bei besserer Qualität ersetzen** (`dl_quality_upgrade`): Enthält die vorhandene Datei bereits alle gewünschten Spuren, wird der Hoster-Stream per `ffprobe` geprüft (nur Header, es werden keine Daten geladen; maximal 25 s) und mit der Datei auf der Platte verglichen. „Besser“ heißt: Videohöhe um mehr als 32 px größer oder gleiche Höhe bei mindestens 20 % höherer Bitrate. Ist Auflösung oder Bitrate auf einer der beiden Seiten unbekannt, gilt der Stream **nicht** als besser und die vorhandene Datei bleibt erhalten — bewusst konservativ. Ist er besser, wird die Episode erneut geladen und die alte Datei vollständig ersetzt; zusätzliche Audiospuren der alten Datei bleiben dabei **nicht** erhalten. Kostet eine zusätzliche `ffprobe`-Anfrage pro bereits vorhandener Episode.
- **Weitere Sprachen in die vorhandene Datei mischen** (`dl_audio_track_merge`): Mit aktivierter Sprachen-Trennung (oder `{language}` in der Namensvorlage) landete eine zweite Sprache bisher als separate, nahezu doppelte Datei, weil der Auftrag nur seinen eigenen Zielpfad betrachtet hat. Mit dieser Option wird dieselbe Episode in den benachbarten Sprachordnern (`german-dub`, `english-sub`, `german-sub`, `english-dub`, `english-dub-german-sub`, `japanese-dub`) und im eigenen Episodenordner gesucht — erkannt am Marker `S01E01` / `1x01` bzw. bei Filmen am exakten Dateinamen. Die neue Audiospur wird dann in diese vorhandene Datei gemuxt (`ffmpeg -c copy`), statt eine neue anzulegen. Die Qualitäts-Prüfung wird für ein solches Merge-Ziel bewusst übersprungen, damit Spuren anderer Sprachen nie verloren gehen.

Größenerfassung, der Jellyfin-NFO-Hook und der Encoding-Hook nach dem Download arbeiten auf der tatsächlichen Zieldatei — auch dann, wenn in eine bestehende Datei gemischt wurde.

## Speicherplatz-Prüfung

Vor jedem Auftrag prüft der Worker den freien Platz am Zielpfad. Unterschreitet er das konfigurierte Minimum (`notif_disk_space_min_gb`, Standard 5 GB, `0` = deaktiviert), wird eine Warnung verschickt (max. 1×/Stunde) — der Download startet trotzdem.

## Statistiken

Pro Auftrag werden Durchschnittsgeschwindigkeit (MB/s) und Gesamtgröße erfasst; aggregierte Werte gibt es auf der Statistik-Seite (`/stats`).


## Warum ist das fehlgeschlagen?

Ein fehlgeschlagener Warteschlangeneintrag zeigt nicht mehr nur einen Traceback. Der Rohfehler wird einer von rund zwanzig **Ursachen** zugeordnet, und die Warteschlange zeigt zuerst die Ursache und einen konkreten nächsten Schritt; der Originaltext steht einen Klick darunter — den braucht ein Fehlerbericht.

Abgedeckt sind Speicherplatz- und Rechteprobleme, Captcha und Drosselung, tote Hoster, fehlende Episoden oder Sprachen, DNS-/TLS-/Timeout-/Verbindungsfehler, die internen Watchdogs und ffmpeg. Was auf kein bekanntes Muster passt, wird als **unbekannt** mit dem Rohtext und ohne Ratschlag gemeldet — eine falsche Erklärung schickt einen dazu, das Falsche zu reparieren, und das ist schlimmer als gar keine.

Fehler werden **nach Ursache gruppiert und gezählt**. Ein Zwölf-Episoden-Job, der zwölfmal scheiterte, scheiterte fast immer aus einem Grund; ihn einmal zu nennen ist der Unterschied zwischen einem Eintrag, den jemand liest, und einem, an dem man vorbeiscrollt.

Die Zusammenfassung sagt außerdem, ob ein erneuter Versuch **überhaupt** lohnt. Ein Job, der zur Hälfte „kein Speicherplatz“ ist, wird durch Wiederholen nicht besser — deshalb wird das dann nicht als naheliegender nächster Schritt angeboten.

## Sammelaktionen

Mehrere Einträge auswählen und eine Aktion auf alle anwenden: **abbrechen**, **entfernen**, **erneut versuchen**, **nach oben**, **nach unten**.

Jede ID wird einzeln verarbeitet und einzeln zurückgemeldet. Eine Auswahl von zwanzig, bei der ein Eintrag schon weg war, darf die anderen neunzehn nicht scheitern lassen — und „hat nicht geklappt“ ohne zu sagen, bei welchem, ist genau der Grund, warum man Sammelaktionen misstraut.

Ein Kinderkonto darf **erneut versuchen** nicht nutzen, aus demselben Grund, aus dem es überhaupt keinen Download starten darf (siehe [Authentifizierung](Authentifizierung-DE)). Die übrigen Aktionen haben dieselbe Stellung wie die Einzelknöpfe, die sie bündeln.
