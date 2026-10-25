# Bibliothek

> 🌐 [English](Library) · **Deutsch**

Die Bibliothek (`/library`) zeigt alle heruntergeladenen Serien und Filme aus dem Download-Pfad und allen Custom Paths — als eine einzige, durchsuchbare Liste von Titeln (Staffel-/Episoden-Details stecken in jedem Titel selbst), inklusive Dateigrößen.

![Screenshot: Bibliothek](assets/bibliothek-uebersicht.png)

## Ansicht

- **Kachel- oder Listenansicht** — Umschalter in der Toolbar, beide zeigen dieselben Daten. Die Wahl wird **am Konto** gespeichert, zusammen mit der Anzahl Einträge pro Seite — die gewählte Ansicht folgt damit auf jeden Browser und jedes Gerät, statt bei jedem Besuch auf die Kachelansicht zurückzufallen.
- Jeder Titel trägt eine **Serie/Film**-Pille und, sofern mehr als ein Bibliothekspfad (Custom Path) existiert, eine kleine **Volume-Markierung**, die zeigt, aus welchem Pfad er stammt — Titel aus allen Pfaden/Sprachordnern erscheinen zusammen in einer Liste statt in getrennten Abschnitten. Auf dem Handy behält die Markierung ihre Beschriftung in der Listenansicht und im aufgeklappten Kopfbereich; nur in der Kachelansicht, wo der Platz fehlt, schrumpft sie auf ihr Symbol.
- Ein **„Neu“**-Flag markiert Titel, die in den letzten zwei Wochen auf die Platte gekommen sind.
- Klick auf eine Kachel/Zeile klappt Staffeln/Episoden **inline** direkt darunter auf — erneuter Klick (oder der Schließen-Button) klappt wieder zu. Es ist immer nur ein Titel gleichzeitig geöffnet.
- **Filter** nach Alle/Serien/Filme und **Sortierung** nach Name/Größe/Episodenzahl, in beiden Ansichten.
- Die Filterleiste enthält zusätzlich die **Platzhalter Manga und Musik** (mit „bald“-Badge). Diese beiden Medientypen werden noch nicht indexiert — ein Klick zeigt statt der Liste eine „Bald verfügbar“-Karte an; Suche, Sortierung und Ansichtswechsel sind dabei ausgeblendet, ein anderer Filter bringt die Bibliothek zurück.
- **Seitennavigation** — die Liste wird in Seiten unterteilt (10/20/50/100 Titel pro Seite, frei wählbar und für nächstes Mal gemerkt); ein Wechsel von Filter, Sortierung, Suche oder Seitengröße springt zurück auf Seite 1.

## eBooks

Der Filter **eBooks** zeigt die Bücher aus deinen Bibliothekspfaden. Bücher werden von einem eigenen
Scan-Durchgang erfasst, der rein von der Dateiendung ausgeht: **EPUB, MOBI, AZW3, AZW und PDF** zählen als
Buch, egal wo sie liegen — lose im Wurzelverzeichnis, in einem Autorenordner, in einem Calibre-Ordner
`Titel (id)` oder mehrere Ebenen tiefer in einem Download-Verzeichnis. `.KFX` wird ebenfalls erkannt und
aufgelistet, ist aber kopiergeschützt und wird als gesperrtes Format angezeigt statt versteckt — sonst sähe
ein Buch, das nur als KFX vorliegt, wie ein Scan-Fehler aus.

### Ein Buch, mehrere Dateien

Dasselbe Buch liegt meistens mehrfach vor. Calibre legt **pro Format einen eigenen Datensatz** an, ein Roman
als EPUB, MOBI, AZW3 und PDF ist also vier Ordner — fünf, wenn eine Datei einmal erneut importiert wurde —
und oft liegt dasselbe Buch zusätzlich lose im Wurzelverzeichnis, von vor dem Import. Daraus wird **ein
Eintrag** mit einem Badge pro Format (`EPUB`, `AZW3 ×2`, …).

Welche Dateien zusammengehören, wird über den gesamten Bibliothekspfad auf einmal entschieden, nicht pro
Ordner — Kopien in völlig verschiedenen Verzeichnissen werden also trotzdem zusammengeführt. Die Identität
kommt aus der ersten Quelle, die sie hergibt:

1. die `metadata.opf`, die Calibre neben das Buch schreibt (maßgeblich — Calibre **kürzt** den Dateinamen,
   den es anlegt, die Datei selbst trägt also oft einen abgeschnittenen Titel)
2. die Calibre-`metadata.db` im Wurzelverzeichnis des Pfads, falls vorhanden — strikt nur lesend geöffnet;
   daher liefert sie Reihe, Bandnummer, Schlagwörter und Beschreibungen, ohne deine Calibre-Bibliothek je zu
   sperren oder zu verändern
3. der Dateiname im üblichen Schema `Titel - Autor.ext`, ohne Amazon-ASIN-Suffixe und Release-Gruppen-Marker
4. der übergeordnete Ordner, aber nur als Autor-Rückfall und nur, wenn er wie eine Person aussieht —
   Sammelordner wie `Books` oder `IT Stuff` werden nie zu Autoren

Bücher verschiedener Autoren werden nie zusammengeführt, verschiedene Bände einer Reihe ebenso wenig.

### Die Detailansicht

Ein Klick auf ein Buch klappt es an Ort und Stelle auf und listet **jede Datei** hinter diesem einen Eintrag
mit Format, Größe und Ordner. Das ist Absicht: im Regal steht ein Buch, und hier ist der Beleg dafür —
inklusive der zwei identischen EPUBs, die ein Calibre-Import hinterlassen kann. **Es wird nie etwas
automatisch gelöscht**, und es gibt keine Aufräum-Aktion; die Liste ist dafür da, dass du selbst entscheidest.

**Cover** kommen aus dem Buch selbst. Ein EPUB trägt sein Cover in sich, MediaForge liest es im Hintergrund
heraus, verkleinert es und behält eine kleine Kopie — damit das Regal Bilder zeigt statt einer Wand grauer
Kacheln. Eine `cover.jpg` neben dem Buch gewinnt weiterhin, wenn es sie gibt: das ist das Bild, das du oder
Calibre bewusst gewählt habt.

Währenddessen zeigt die Regal-Kopfzeile **„Cover werden vorbereitet"** mit einem Zähler, und die wartenden
Karten tragen einen Spinner. Die Karten füllen sich an Ort und Stelle, es springt also nichts unter dir weg.
Das passiert einmal pro Datei — danach kommt das Cover aus dem Cache.

Zwei Formate bleiben ohne Cover, solange keine `cover.jpg` daneben liegt. **PDF**, weil das Zeichnen der
ersten Seite einen Renderer bräuchte, den der Server nicht hat, und der Leser das ohnehin im Browser macht;
und **MOBI/AZW3**, bis die Datei umgewandelt wurde — einmal öffnen genügt, danach ist das Cover da.

Ein Buch ganz ohne Cover bekommt eine aus dem Titel erzeugte Kachel, und ein Cover, das sich nicht laden
lässt, fällt auf dieselbe Kachel zurück statt ein kaputtes Bild zu zeigen.

Cover-Cache und Umwandlungs-Cache stehen unter **Einstellungen → Bibliothek → eBooks**, mit ihrer Größe neben
einem Knopf zum Leeren. Beide enthalten nur abgeleitete Daten: deine Buchdateien werden nie angefasst, und
alles darin wird bei Bedarf neu erzeugt. Sie sind von den Comic-Caches getrennt — das Leeren des einen lässt
den anderen unberührt.

### Ein Buch lesen

Ein Klick auf **Lesen** bei einer Datei in der Detailansicht öffnet das Buch in
einem Reader-Overlay — genauso, wie ein Film im Player statt in einem
Browser-Tab aufgeht.

- **PDF** und **EPUB** werden direkt gelesen. **MOBI, AZW3 und AZW** wandelt der
  Server beim ersten Öffnen in ein EPUB um — bei einem normalen Buch ein bis zwei
  Sekunden, danach gecacht, und der Reader zeigt, worauf er wartet. `.KFX` ist
  kopiergeschützt und lässt sich gar nicht öffnen.
- **DRM-geschützte Dateien** werden beim Scan erkannt (die Verschlüsselung steht
  im Datei-Header) und im Regal als **DRM-geschützt** markiert, statt bei jedem
  Öffnen erneut an der Umwandlung zu scheitern. Das betrifft vor allem
  Kindle-Käufe — erkennbar an der ASIN im Dateinamen, z. B.
  `Titel_B01EXUFAMA.azw3`. Herunterladen geht weiterhin, lesen im Reader nicht.
- **Bedienung**: Blättern mit den Pfeiltasten, <kbd>Bild&nbsp;auf</kbd>/<kbd>Bild&nbsp;ab</kbd>
  oder den Tippflächen am linken und rechten Seitenrand, <kbd>+</kbd>/<kbd>-</kbd>
  für die Schriftgröße, <kbd>F</kbd> für Vollbild, <kbd>Esc</kbd> zum Schließen.
- **Drei Lesefarben** — hell, sepia und dunkel — unabhängig vom App-Theme, denn
  nachts in einer dunklen App auf einer weißen Seite zu lesen ist eine eigene
  Art von Zumutung.
- **Inhalt und Lesezeichen** liegen in einem Panel, das über den Header aufgeht.
  Bei einem EPUB kommt die Kapitelliste aus der Navigation des Buchs; hat eine
  umgewandelte Kindle-Datei keine, ermittelt der Reader die Kapitel beim ersten
  Öffnen der Liste aus den Überschriften im Buch.
- **Lesezeichen** setzt du mit dem Lesezeichen-Button im Header oder mit
  <kbd>B</kbd>. Die Markierung am oberen Seitenrand zeigt auch dann noch, dass
  eine Seite gemerkt ist, wenn die Leisten ausgeblendet sind. Lesezeichen liegen
  auf deinem Konto und stehen mit dem Kapitel in der Liste.
- EPUB bietet zusätzlich die Wahl zwischen **Seiten** und **Scrollen**.
- **Typografie** — Schriftart, Schriftgröße, Zeilenabstand und Seitenbreite —
  wird ins Buch selbst geschrieben und gilt deshalb auch bei Verlagen, die eigene
  Schriften und Größen mitbringen.
- Schriftgröße, Schriftart, Abstand, Breite, Farben und Lesemodus liegen **auf
  deinem Konto**, die Einstellung vom Desktop gilt also auch auf dem Handy.

**Die Leseposition merkt sich MediaForge pro Buch, nicht pro Datei.** Fang einen
Roman als EPUB an, öffne später das PDF — du liest weiter, wo du warst. Das
funktioniert nur, weil die Bibliothek diese Dateien überhaupt als ein Buch
behandelt.

Die Position wird außerdem gespeichert, wenn du den Tab wechselst oder die App
schließt, nicht nur alle paar Sekunden beim Lesen. Den Index, aus dem
EPUB-Prozentangaben berechnet werden, baut der Reader einmal pro Datei und merkt
ihn sich im Browser — ein erneutes Öffnen liest das Buch nicht noch einmal durch.

## Automatische Aktualisierung

- Beim Start wird die Bibliothek einmal vollständig gescannt und in der DB gecacht.
- Ein **Datei-Watcher** (watchdog) überwacht alle Bibliothekspfade und scannt bei Änderungen automatisch nur den betroffenen Ordner neu.
- Über die UI kann jederzeit ein manueller **Refresh** ausgelöst werden.
- Verschieben, Umbenennen oder Löschen eines Titels über die UI scannt nur die betroffenen Bibliotheksorte neu, nicht die ganze Bibliothek.
- Bei aktivierter Sprachen-Trennung spiegelt die Volume-Markierung jedes Titels auch dessen Sprachordner wider.

## Dateiverwaltung (nur Admin)

| Aktion | Beschreibung |
|---|---|
| **Umbenennen** | Serien-Ordner und Dateien gemäß Namensvorlage umbenennen |
| **Verschieben** | Titel zwischen Bibliothekspfaden verschieben — mit Fortschrittsanzeige (kopierte Bytes / Gesamt) |
| **Löschen** | Episoden, Staffeln oder ganze Titel löschen |
| **Medien-Info** | Technische Details per ffprobe: Codec, Auflösung, Audio-/Untertitelspuren, Dauer, Bitrate |

## In-Browser-Player (Live-Transcode)

Jede Datei kann direkt im Browser abgespielt werden:

1. Beim Start einer Wiedergabe prüft die App die Datei per ffprobe und startet eine **HLS-Transcode-Session** (FFmpeg).
2. Als Encoder wird automatisch der beste verfügbare H.264-Encoder gewählt — Hardware (NVENC, VAAPI, VideoToolbox) vor Software (libx264). Auf der [Encoding](Encoding-DE)-Seite lässt sich die Erkennung einsehen und zurücksetzen.
3. Der Player unterstützt Suchen/Springen (die Session startet an der gewünschten Position).
4. **Fortschritts-Speicherung (pro Benutzer):** Die Abspielposition wird **pro Benutzer und Datei** gespeichert — während der Wiedergabe und zusätzlich in dem Moment, in dem du pausierst, den Tab wechselst oder den Player schließt. Beim erneuten Öffnen einer teilweise gesehenen Datei erscheint ein Dialog mit **Fortsetzen** (an der gespeicherten Position) oder **Von vorne**. Eine „Weiterschauen“-Pille in der Bibliothek zeigt den Prozentsatz.

Aus Sicherheitsgründen können nur Dateien innerhalb der konfigurierten Bibliothekspfade gestreamt werden; die Stream-URLs sind token-basiert und nur für die eigene Origin freigegeben.

> Neben **heruntergeladenen** Dateien können Episoden auch **direkt vom Provider gestreamt** werden (ohne vorher herunterzuladen), und ein **Gemeinsam-ansehen-Modus (Syncplay)** synchronisiert die Wiedergabe mit anderen — siehe [Web-UI → Wiedergabe & Streaming](Web-UI-DE#wiedergabe--streaming).

## Upscaling aus der Bibliothek

Einzelne Episoden, Staffeln oder ganze Titel können direkt aus der Bibliothek in die Upscale-Queue gelegt werden ([Anime4K-Upscaling](Anime4K-Upscaling-DE)).

## Zu Auto-Sync hinzufügen

Eine Serie lässt sich über die Aktion **„Zu Auto-Sync hinzufügen“** im Menü direkt zum [AutoSync](AutoSync-DE) hinzufügen. Da die Bibliothek nur Ordnernamen kennt, sucht die App den Titel zuerst auf **AniWorld** und **serienstream.to** und fährt nur fort, wenn er dort tatsächlich gefunden wird. Werden mehrere Quellen gefunden, wählst du über eine Auswahl, welche verwendet wird (jeder Treffer zeigt seine Quelle und einen Übereinstimmungswert). Anschließend öffnet sich der übliche AutoSync-Konfigurationsdialog (Sprache, Provider, Pfad, Episoden-Filter). Filme sind ausgenommen, da AutoSync episodenbasiert ist.

## Externe API

Der Bibliotheksbestand ist auch über die externe REST-API abrufbar (`/api/v1/library`, `/api/v1/library/series`, `/api/v1/library/movies`) — siehe [API-Referenz](API-Referenz-DE).
