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
- **Seitennavigation** — die Liste wird in Seiten unterteilt (10/20/50/100 Titel pro Seite, frei wählbar und für nächstes Mal gemerkt); ein Wechsel von Filter, Sortierung, Suche oder Seitengröße springt zurück auf Seite 1.

## Automatische Aktualisierung

- Beim Start wird die Bibliothek einmal vollständig gescannt und in der DB gecacht.
- Ein **Datei-Watcher** (watchdog) überwacht alle Bibliothekspfade und scannt bei Änderungen automatisch nur den betroffenen Ordner neu.
- Über die UI kann jederzeit ein manueller **Refresh** ausgelöst werden.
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
4. **Fortschritts-Speicherung (pro Benutzer):** Die Abspielposition wird **pro Benutzer und Datei** gespeichert. Beim erneuten Öffnen einer teilweise gesehenen Datei erscheint ein Dialog mit **Fortsetzen** (an der gespeicherten Position) oder **Von vorne**. Eine „Weiterschauen“-Pille in der Bibliothek zeigt den Prozentsatz.

Aus Sicherheitsgründen können nur Dateien innerhalb der konfigurierten Bibliothekspfade gestreamt werden; die Stream-URLs sind token-basiert und nur für die eigene Origin freigegeben.

> Neben **heruntergeladenen** Dateien können Episoden auch **direkt vom Provider gestreamt** werden (ohne vorher herunterzuladen), und ein **Gemeinsam-ansehen-Modus (Syncplay)** synchronisiert die Wiedergabe mit anderen — siehe [Web-UI → Wiedergabe & Streaming](Web-UI-DE#wiedergabe--streaming).

## Upscaling aus der Bibliothek

Einzelne Episoden, Staffeln oder ganze Titel können direkt aus der Bibliothek in die Upscale-Queue gelegt werden ([Anime4K-Upscaling](Anime4K-Upscaling-DE)).

## Zu Auto-Sync hinzufügen

Eine Serie lässt sich über die Aktion **„Zu Auto-Sync hinzufügen“** im Menü direkt zum [AutoSync](AutoSync-DE) hinzufügen. Da die Bibliothek nur Ordnernamen kennt, sucht die App den Titel zuerst auf **AniWorld** und **serienstream.to** und fährt nur fort, wenn er dort tatsächlich gefunden wird. Werden mehrere Quellen gefunden, wählst du über eine Auswahl, welche verwendet wird (jeder Treffer zeigt seine Quelle und einen Übereinstimmungswert). Anschließend öffnet sich der übliche AutoSync-Konfigurationsdialog (Sprache, Provider, Pfad, Episoden-Filter). Filme sind ausgenommen, da AutoSync episodenbasiert ist.

## Externe API

Der Bibliotheksbestand ist auch über die externe REST-API abrufbar (`/api/v1/library`, `/api/v1/library/series`, `/api/v1/library/movies`) — siehe [API-Referenz](API-Referenz-DE).
