# AutoSync

> 🌐 [English](AutoSync) · **Deutsch**

AutoSync hält Serien automatisch aktuell: In einem konfigurierbaren Intervall prüft die App, ob neue Episoden online verfügbar sind und ob lokal Episoden fehlen — fehlende werden automatisch in die [Download-Queue](Download-System-DE) gestellt.

![Screenshot: AutoSync-Seite](assets/autosync-seite.png)

## Job anlegen

Auf der AutoSync-Seite (`/autosync`) wird pro Serie ein Job angelegt mit:

| Feld | Beschreibung |
|---|---|
| Serien-URL | aniworld.to- oder serienstream.to-Serie |
| Sprache | Eine Sprache oder **All Languages** (lädt jede verfügbare Sprache; `English Sub` kann global ausgeschlossen werden) |
| Provider | Hoster für die Downloads |
| Custom Path | Optionales eigenes Download-Ziel |
| Aktiviert | Jobs lassen sich einzeln pausieren |
| Episoden-Filter | Optionale Auswahl, welche Staffeln/Episoden synchronisiert werden (siehe unten) |
| Filme/Specials | Optional die „Filme“-Sammlung mitsynchronisieren — mit eigenem Download-Pfad |
| Pfad-nicht-erreichbar-Aktion | `skip` oder `hold` (pro Job, überschreibt die globale Einstellung) |

Ein Job wird über die **Suchseite** angelegt: im Serien-Dialog öffnet der Button **„Auto-Sync einrichten“** den Konfigurationsdialog (Sprache, Provider, Pfad, Episoden-Filter). Der Pfad ist dabei mit dem unter *Einstellungen → AutoSync → Standard-Pfad* gewählten Ordner vorbelegt; beim Bearbeiten eines bestehenden Jobs bleibt dessen eigener Pfad stehen. Bestehende Jobs lassen sich auf der AutoSync-Seite über **Bearbeiten** anpassen.

Ein Job lässt sich auch direkt aus der **[Bibliothek](Bibliothek-DE)** anlegen: Die Aktion **„Zu Auto-Sync hinzufügen“** sucht den Titel zuerst auf AniWorld und serienstream.to — so werden nur Titel hinzugefügt, die tatsächlich auf einer Seite existieren. Werden mehrere Quellen gefunden, wählst du aus, welche verwendet wird; danach öffnet sich derselbe Konfigurationsdialog. Siehe [Zu Auto-Sync hinzufügen](Bibliothek-DE#zu-auto-sync-hinzufügen).

Der **Zeitplan** (Intervall oder Wochenplan) gilt global für alle Jobs und wird in den [Einstellungen](Konfiguration-DE) gesetzt — siehe [Zeitplan](#zeitplan-intervall-oder-wochenplan). Der Worker prüft alle 10 Sekunden, welche Jobs fällig sind; Änderungen wirken sofort.

## Episoden-Filter (pro Job)

Standardmäßig synchronisiert ein Job **alle** Staffeln. Über den Filter im Einrichten-/Bearbeiten-Dialog steuerst du pro Job genau, was geladen wird. Zwei Modi:

- **Alles synchronisieren** — alle Staffeln und Episoden, inklusive künftiger. Keine Auswahl nötig (die Staffelliste wird in diesem Modus ausgeblendet).
- **Nur Ausgewähltes** — die Staffeln der Serie werden geladen und sind aufklappbar; pro Staffel wählst du per Klick einzelne Episoden als Chips an/ab. Das Häkchen an der Staffel = ganze Staffel inkl. künftiger Folgen; eine Teilauswahl wird als Bereich gespeichert (z. B. `1-12`). Nicht angehakte Staffeln werden nicht gesynct, neue Staffeln bleiben außen vor, bis du sie freischaltest.

**aniworld vs. serienstream.to:** Die Auswahl basiert auf der echten Staffelliste der Serie — du musst die Unterschiede der Seiten nicht kennen. Auf serienstream.to erscheinen Specials als `Staffel 0` in der Liste; auf aniworld liegen Filme/OVAs in einer eigenen **„Filme/Specials“**-Sammlung.

**Filme/Specials** haben einen eigenen Schalter (kein Episoden-Filter) und einen **separaten Download-Pfad**, sodass Serie und Filme in getrennten Ordnern landen können. FilmPalast-Filme sind davon nicht betroffen.

> Beim Speichern eines geänderten Filters startet sofort ein Sync-Lauf, damit die Zähler auf der Karte stimmen und fehlende, im Filter enthaltene Episoden direkt geladen werden. Bereits heruntergeladene Dateien werden nie gelöscht — der Filter steuert nur, was künftig neu geladen wird.

## Zeitplan: Intervall oder Wochenplan

Der Zeitplan ist global und wird in den [Einstellungen → Auto-Sync](Konfiguration-DE) gesetzt. Zwei Modi:

- **Intervall** — fester Abstand (`1min` bis `24h`). Jeder Job wird `letzte Prüfung + Intervall` ausgeführt.
- **Wochenplan** — anklickbare **Wochentage** (Mo–So) und eine oder mehrere **Uhrzeiten**. Ein Job läuft an gewählten Tagen einmal pro Uhrzeit-Slot. War die App zur Uhrzeit aus, wird der Lauf beim nächsten Start nachgeholt. Zeitbasis ist die lokale Serverzeit.

Die „Nächste Prüfung“ auf der Job-Karte zeigt je nach Modus den nächsten Slot bzw. Intervall-Zeitpunkt — befindet sich ein Job im Adaptiven-Auto-Sync-Pausemodus (siehe unten), zeigt sie stattdessen das breitere Wiederholungs-Intervall. Statt einer Uhrzeit kann dort auch stehen:

- **Läuft gerade** — der Job wird in diesem Moment synchronisiert.
- **In Warteschlange** — der Job wartet nach *Jetzt synchronisieren* / *Alle synchronisieren* auf einen freien Platz (siehe [Aktionen](#aktionen)).
- **Fällig** — der Zeitpunkt ist erreicht; der Hintergrund-Worker arbeitet fällige Jobs nacheinander ab, die am längsten überfälligen zuerst.
- **Wenn Pfad erreichbar** — der Job pausiert, weil sein Custom Path offline ist (siehe unten).

Die Seite aktualisiert diese Zustände selbst (alle paar Sekunden, solange etwas läuft, sonst alle 15 Sekunden, solange der Tab sichtbar ist).

## Adaptiver Auto-Sync (Intervall-Modus)

Damit lange abgeschlossene Serien nicht so oft geprüft werden wie aktuell laufende, kann ein Job sich automatisch verlangsamen. Findet ein Job über den eingestellten Zeitraum **keine neue Episode** (*Pausieren nach*, 2–8 Wochen), geht er in den **Pausemodus**: Statt des normalen Intervalls wird er nur noch im breiteren **Erneut-prüfen**-Intervall geprüft (z. B. alle 2 Tage, Wochen oder Monate). Sobald wieder eine neue Episode erscheint, kehrt der Job von selbst in den normalen Zyklus zurück.

- Gilt nur im **Intervall**-Modus (Wochenpläne laufen auf festen Slots).
- Jobs im Pausemodus zeigen auf der Karte die Status-Pille **„In Adaptive Auto-Sync“**, und ihre **„Nächste Prüfung“** zeigt das breitere Wiederholungs-Intervall.
- Konfiguriert in den [Einstellungen → Auto-Sync](Konfiguration-DE): *Adaptiver Auto-Sync* (an/aus), *Pausieren nach* (Wochen) und *Erneut prüfen* (Wert + Einheit: **Tage, Wochen oder Monate**).

## Gruppen, Ansicht & Suche

Bei vielen Sync-Jobs hilft die Gruppierung, den Überblick zu behalten. Oben auf der AutoSync-Seite stehen drei Steuerungen:

- **Ansicht** (Dropdown): wechselt zwischen **Alle**, der festen Gruppe **Adaptiver Auto-Sync** und jeder selbst erstellten Gruppe. In **Alle** werden alle Jobs angezeigt **außer** den vom Adaptiven Auto-Sync erfassten. In **Adaptiver Auto-Sync** stehen genau diese erfassten Jobs. Wählst du eine eigene Gruppe, siehst du nur deren Jobs.
- **Auto-Gruppierung** (Dropdown): teilt die Liste automatisch in einklappbare Abschnitte nach **Pfad**, **Sprache**, **Provider** oder **Nutzer**. Solange aktiv, ersetzt sie die Ansichts-Auswahl; auf **Aus** stellen, um zur normalen Ansicht zurückzukehren.
- **Suche**: filtert die aktuelle Ansicht live nach dem **Serien-Namen**.

Die zuletzt gewählte Ansicht, der Auto-Gruppierungs-Modus und eingeklappte Abschnitte werden im Browser gemerkt.

**Erfasste Jobs in eigenen Gruppen:** Ist ein Job einer eigenen Gruppe zugeordnet und gerät er gleichzeitig in den Adaptiven-Auto-Sync-Pausemodus, erscheint er **ausgegraut** in seiner Gruppe — und parallel in der Gruppe **Adaptiver Auto-Sync**. So bleibt sichtbar, wohin er gehört, ohne die normale Übersicht (**Alle**) zu überladen.

### Gruppen verwalten

Eine Gruppe ist ein frei wählbarer Name, der einem Job zugewiesen wird (ein Job gehört zu höchstens einer Gruppe).

- **Pro Job:** im **Bearbeiten**-Dialog das Feld **Gruppe** ausfüllen (vorhandene Namen werden vorgeschlagen). Leer lassen = keine Gruppe.
- **Per Bulk:** mehrere Jobs über die Karten-Checkboxen auswählen, dann in der Bulk-Leiste einen Gruppennamen eintippen und **Gruppe setzen** — oder **Aus Gruppe entfernen**.
- **Umbenennen:** in der Gruppenansicht über das Stift-Symbol oben; alle Jobs der Gruppe wandern auf den neuen Namen.
- Eine Gruppe entsteht, sobald ihr ein Job zugewiesen wird, und verschwindet automatisch, wenn kein Job mehr darin ist.

## So funktioniert ein Sync-Durchlauf

**Phase 1 — Online-Bestand:** Alle Staffeln der Serie werden abgerufen und die im Job-Filter enthaltenen Episoden gezählt (die „Filme“-Sammlung nur, wenn aktiviert). Die Zahl wird mit dem letzten Lauf verglichen, um neue Folgen zu erkennen. Die Episoden-Zähler auf der Karte (lokal / online) zeigen ebenfalls nur den eingestellten Filter-Umfang.

**Phase 2 — Lokaler Abgleich pro Sprache:** Die Download-Ordner (Standardpfad + alle Custom Paths, bei aktivierter Sprachen-Trennung der jeweilige Sprachordner) werden nach Dateien mit `SxxExx`-Muster durchsucht. Für jede online vorhandene, lokal fehlende Episode wird zusätzlich geprüft, ob die Ziel-Sprache beim Hoster wirklich verfügbar ist — erst dann wird sie in die Queue gestellt. So entstehen keine „Sprache nicht verfügbar“-Fehler in der Queue. Diese Prüfung kostet eine Anfrage pro Episode und wird deshalb nur für tatsächlich fehlende Episoden gemacht: Eine Serie, die schon vollständig auf der Platte liegt, kostet pro Lauf nur die Serien- und Staffelseiten. Filme/Specials werden — falls aktiviert — separat und mit ihrem eigenen Pfad in die Queue gestellt.

Läuft für die Serie bereits ein Download in derselben Sprache, wird der Job in diesem Durchlauf übersprungen.

## Custom Path nicht erreichbar (NAS offline)

Hat ein Job einen Custom Path und ist dieser nicht erreichbar:

- **`skip`** (Standard): Der Durchlauf wird übersprungen und als Fehler vermerkt; nächster Versuch im nächsten Intervall.
- **`hold`**: Der Job wird **pausiert** (Status „on hold“) und eine Benachrichtigung verschickt. Der Pfad wird etwa einmal pro Minute erneut geprüft; sobald er wieder erreichbar ist, wird der Job automatisch fortgesetzt (mit Benachrichtigung).

## Fehler & Wiederholungen

- **Netzwerkfehler** (Timeouts, DNS, Verbindungsabbrüche) gelten als vorübergehend: kein Fehler-Zähler, Wiederholung im nächsten Intervall.
- **Andere Fehler** erhöhen den Retry-Zähler. Mit `sync_error_retries` (0–10) und `sync_error_retry_time` (0–5 min) wird der Job nach Fehlern in kürzerem Abstand erneut versucht. Optional werden Fehler-Benachrichtigungen erst gesendet, wenn alle Wiederholungen fehlgeschlagen sind.
- **Seitenweite Probleme** (geändertes Seiten-Layout / nicht dekodierbare Antwort) öffnen ein gemeinsames **5-Minuten-Backoff-Fenster**: Alle AutoSync-Jobs, die in dieses Fenster fallen, werden ohne Abruf übersprungen, und nur der **erste** Job, der das Problem erkannt hat, sendet eine einzige Fehler-Benachrichtigung — so erzeugt ein Schwung fälliger Jobs keine Flut doppelter Meldungen.
- **Gewöhnliche vorübergehende Fehler** (z. B. HTTP 503 / Wartungsarbeiten) werden einfach im nächsten Zyklus erneut versucht; die Fehlermeldung ist ein schlichter Satz wie *„aniworld.to ist down oder in Wartung (HTTP 503)"*.

## Aktionen

| Aktion | Beschreibung |
|---|---|
| **Jetzt synchronisieren** | Einzelnen Job sofort ausführen (bei laufendem *Alle synchronisieren* reiht er sich ein) |
| **Alle synchronisieren** | Alle aktiven Jobs einreihen; sie laufen **zu zweit gleichzeitig** statt alle auf einmal, damit eine lange Liste die Seite nicht auf einen Schlag belastet |
| **Export / Import** | Alle Jobs als JSON sichern bzw. wiederherstellen |
| **Batch-Hinzufügen** | Mehrere Serien-URLs auf einmal anlegen |
| **Gruppe setzen / entfernen** | Ausgewählte Jobs (Bulk) einer Gruppe zuweisen oder daraus entfernen |
| **Suche & Ansicht** | Jobs nach Namen filtern und zwischen Alle / Adaptiver Auto-Sync / Gruppen umschalten bzw. automatisch gruppieren |

## Benachrichtigungen

AutoSync löst die Events `on_autosync` (neue Folgen werden geladen), `on_sync_error`, `on_sync_hold` und `on_sync_resume` aus — konfigurierbar pro Dienst und Benutzer ([Benachrichtigungen](Benachrichtigungen-DE)).

## Testlauf

**Testlauf** auf einer Job-Karte beantwortet „was würde dieser Job tun, wenn er jetzt liefe?" — und tut nichts davon.

Das Ergebnis zeigt, wie viele Episoden online existieren, wie viele schon auf der Platte liegen, und pro Sprache genau, was eingereiht würde (mit einer Stichprobe der Episoden und einer Anzahl). Was übersprungen wird, weil es schon in der Warteschlange steht, steht separat dabei — mit Grund.

Es geht um die Zahl. Ein Job, der wegen eines Filter-Tippfehlers gleich 200 Episoden einreihen würde, sagt das **vorher** — das ist der eine Moment, in dem es billig zu korrigieren ist.

Geschrieben wird nichts. Weder in die Warteschlange noch — und das ist der leicht zu übersehende Teil — in den Job selbst: `last_check`, `episodes_found`, das „neue Episoden"-Abzeichen und der Wiederholungszähler bleiben unangetastet. Eine Vorschau, die das zurücksetzt, hat genau das verändert, was sie beschreiben sollte, und der nächste echte Lauf fände nichts Neues mehr.

Dasselbe gilt, wenn die Vorschau **scheitert**: Ein nicht erreichbarer Anbieter setzt beim Testlauf kein `last_error`, verbraucht keinen Wiederholungsversuch und löst keine Fehlerbenachrichtigung für einen Lauf aus, den es nie gab.

Der Testlauf läuft synchron und kann daher ein paar Sekunden dauern, solange der Anbieter abgefragt wird. Eine Vorschau, deren Ergebnis man abfragen muss, benutzt niemand.
