# Download-Verlauf

> 🌐 [English](Download-History) · **Deutsch**

Der Download-Verlauf (`/history`) ist ein dauerhaftes, durchsuchbares Protokoll **jeder einzelnen Episode**, die heruntergeladen wurde — mit **Start- und Endzeit** sowie einer Detailansicht mit Geschwindigkeit, Zielpfad, „hinzugefügt von" u. v. m. Anders als die [Warteschlange](Download-System-DE) (die mit der Zeit geleert/ausgeblendet wird) bleibt der Verlauf dauerhaft erhalten.

![Screenshot: Download-Verlauf-Seite](assets/download-verlauf.png)

## Was aufgezeichnet wird

Pro Episode wird ein Eintrag geschrieben, sobald ein Download-Versuch abgeschlossen ist:

- Jeder Versuch wird mit einem Status gespeichert: **Fertig**, **Fehlgeschlagen** (mit Fehlertext), **Abgebrochen** (bei Abbruch die laufende plus alle ausstehenden Episoden des Jobs) oder **Übersprungen** (bereits vorhanden oder vom Nutzer übersprungen, mit Grund).
- Filme (FilmPalast, MegaKino) werden ebenfalls erfasst und mit **Film** statt `SxxExx` gekennzeichnet.
- Die Aufzeichnung läuft automatisch — es gibt keinen Schalter zum Aktivieren; sie ist immer an. Downloads, die **vor** Einführung der Funktion abgeschlossen wurden, werden naturgemäß nicht rückwirkend erfasst.

Jeder Eintrag enthält: Titel, Staffel/Episode, Start- & Endzeit, Dauer, Dateigröße, Ø-Geschwindigkeit, Provider, Sprache, Quelle (Manuell / AutoSync / Seerr), den hinzufügenden Benutzer und den Ziel-Dateipfad.

## Die Liste

Die Tabelle zeigt, neueste zuerst: **Auswahl · Titel · Episode · Start · Ende · Dauer · Größe · Status**.

| Bedienelement | Beschreibung |
|---|---|
| **Suche** | Nach Titel filtern (live, entprellt) |
| **Status-Tabs** | Alle · Fertig · Fehlgeschlagen · Abgebrochen · Übersprungen |
| **Quelle** | Filtern nach Manuell · AutoSync · Seerr |
| **Zeitraum** | Letzte 24 Std. · 7 Tage · 30 Tage · Gesamt |
| **Mehrfachauswahl** | Zeilen per Checkbox (auch „alle“) auswählen und gesammelt löschen |
| **Ergebnisse pro Seite** | 10 (Standard) · 20 · 50 · 100 — im Browser gemerkt |
| **Seiten-Navigation** | Vor/Zurück; ein Zähler zeigt die Gesamtzahl |
| **Export** | Aktuell gefilterte Ansicht als CSV exportieren (JSON über die API) |
| **Verlauf löschen** | Löscht die **aktuell gefilterte** Ansicht (z. B. nur Fehlgeschlagene); ohne aktiven Filter den gesamten Verlauf |

Pro-Benutzer-Sicht: normale Benutzer sehen nur ihre eigenen Downloads, **Admins sehen die aller**.

## Detailansicht

Ein Klick auf eine Zeile öffnet ein Modal mit allen gespeicherten Feldern:

- Titel, Episode, Status; bei Fehlern/Abbruch der **Fehlertext**, bei Übersprungen der **Grund**
- **Start**- und **Endzeit** (in UTC gespeichert, in deiner lokalen Zeit & Sprache angezeigt)
- **Dauer**, **Größe**, **Ø-Geschwindigkeit**
- **Provider**, **Sprache**, **Quelle**
- **Hinzugefügt von** (Benutzer)
- **Zielpfad** (vollständiger Dateipfad) und die Episoden-URL
- Bei **Fehlgeschlagen**/**Abgebrochen** ein **Erneut versuchen**-Button, der genau diese Episode wieder in die Queue legt
- Ein **Löschen**-Button entfernt nur diesen Eintrag

## Hinweise

- Zeitstempel werden als UTC gespeichert und clientseitig formatiert — sie passen also immer zu deiner lokalen Zeitzone und der gewählten UI-Sprache.
- Die Ø-Geschwindigkeit ergibt sich aus der heruntergeladenen Größe der Episode und deren eigener Start-/Endzeit.

## Automatische Aufbewahrung

In den [Einstellungen → Downloads](Konfiguration-DE) lässt sich festlegen, dass Verlaufseinträge nach einer bestimmten Zeit automatisch gelöscht werden (`Unbegrenzt`, 7/30/90/180/365 Tage; Standard **30 Tage**). Die Bereinigung läuft etwa stündlich im Hintergrund.

## Export

Über den **Export**-Button wird die aktuell gefilterte Ansicht als **CSV** heruntergeladen (Titel, Staffel/Episode, Status, Fehler, Sprache, Provider, Quelle, Größe, Ø-Speed, Dauer, Zeiten, Zielpfad, URL). Der API-Endpunkt `/api/history/export` unterstützt zusätzlich `format=json`.

## Siehe auch

- [Download-System](Download-System-DE) — die Live-Warteschlange, Status und Watchdog
- [Web-UI](Web-UI-DE) — Navigationsübersicht

## Was die Seite zeigt

Oben stehen Diagramme zur Aufteilung nach Status, Provider und Sprache für die **aktuell gefilterte** Menge. Ein Tagesverlauf fehlt hier bewusst — den zeichnet bereits die [Statistik](Web-UI-DE#statistiken)-Seite über einen wählbaren Zeitraum. Änderst du einen Filter, ziehen die Diagramme mit; sie beschreiben immer die gesamte gefilterte Menge, nie nur die sichtbare Seite.

## Filtern, Sortieren, Blättern

Nach Titel suchen, dann nach Status, Quelle, **Provider**, **Sprache** und Zeitraum eingrenzen. Die Provider- und Sprach-Auswahl wird aus deinem tatsächlichen Verlauf befüllt, bietet also nie einen Wert an, der nichts liefert. **Filter zurücksetzen** erscheint, sobald etwas gesetzt ist.

Ein Klick auf eine Spaltenüberschrift sortiert nach Titel, Endzeit, Dauer, Größe, Geschwindigkeit oder Status; ein zweiter Klick dreht die Richtung um. Sortieren, Filtern und Blättern passieren in der Datenbank — die Seite bleibt also schnell, egal wie lang der Verlauf wird.

Solange nach Datum sortiert wird, sind die Einträge **nach Tag gruppiert** — „Heute", „Gestern", dann das Datum — und jede Zeile zeigt nur die Uhrzeit. Bei jeder anderen Sortierung entfällt die Gruppierung (die Zeilen stehen dann nicht mehr in Tagesfolge) und es wird das vollständige Datum angezeigt.

## Details, Export und Aufräumen

Ein Klick auf eine Zeile öffnet die Details: eine Kennzahlenleiste (Status, Größe, Dauer, Ø-Geschwindigkeit), ggf. der Fehlergrund und gruppierte Abschnitte zu Download, Herkunft und Dateien. Zielpfad und Episoden-URL haben einen Kopier-Knopf. Fehlgeschlagene und abgebrochene Downloads lassen sich per **Erneut versuchen** wieder einreihen.

Über die Kontrollkästchen mehrere Zeilen auswählen und gemeinsam löschen. **Export** lädt die aktuelle Filterauswahl als CSV, und **Verlauf löschen** entfernt genau das, was die aktiven Filter beschreiben — ohne Filter also den gesamten Verlauf.

Auf dem Smartphone wird jede Zeile zu einer eigenen beschrifteten Karte, die Diagramme starten eingeklappt; ein Tipp auf den Titel öffnet sie.
