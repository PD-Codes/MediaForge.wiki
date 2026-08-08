# SyncPlay — Gemeinsam schauen

> 🌐 [English](SyncPlay) · **Deutsch**

Mit SyncPlay schauen mehrere Personen dieselbe Serie oder denselben Film **perfekt synchron** — Handy, Tablet und PC. Alle verbinden sich mit **derselben Instanz** der App; es ist **kein Drittanbieter-Server** beteiligt. Eingeladene Gäste können per Link **ohne Konto** beitreten.

## SyncPlay aktivieren

Öffne die **Integrationen**-Seite (`/integrations`) → Tab **SyncPlay** → schalte **SyncPlay aktivieren** ein. Die Seite lädt neu und links in der Seitenleiste erscheint ein **SyncPlay**-Eintrag. Mehr ist nicht nötig — es gibt keine Server-Adresse einzustellen, denn diese Instanz *ist* der Server.

## Räume

Öffne **SyncPlay** über die Seitenleiste (`/syncplay`).

- **Erstellen oder beitreten:** **Raumname** und **Anzeigename** eingeben (für Gäste ist der Name Pflicht), dann *Raum betreten*.
- **Aktive Räume:** die Lobby listet alle offenen Räume mit **was gerade läuft** und **wie viele Leute aktiv** sind. Beitreten mit einem Klick. Eingeloggte Owner können einen Raum hier auch **schließen**.
- Räume **bleiben bestehen** — sie überstehen ein Neuladen der Seite und einen Neustart der App, damit du immer wieder reinkommst.
- **Ein leerer Raum schließt sich nach fünf Minuten** von selbst und verschwindet aus der Lobby. Ein Mitglied, dessen Browser abstürzt, gilt erst nach 30 Sekunden als weg — in der Praxis lebt ein Raum also rund fünfeinhalb Minuten über das letzte Lebenszeichen hinaus. Die Frist beginnt, wenn der Raum *bekanntermaßen* leer ist, nicht wenn jemand still wird. Ein Neuladen der Seite, ein kurzer Verbindungsabbruch oder ein Telefonat kosten den Host seinen Raum also nie. Ein nach einem Server-Neustart wiederhergestellter Raum, den niemand wieder betritt, wird genauso geschlossen. **Raum schließen** beendet einen Raum weiterhin sofort, genau wie bisher.

**Host** ist, wer den Raum startet/zuerst betritt. Verlässt der Host den Raum, geht die Host-Rolle automatisch an das am längsten anwesende verbleibende Mitglied.

## Freunde einladen

Klicke auf **Einladen** für einen **teilbaren Link** (direkt in die Zwischenablage kopiert) und einen **QR-Code**. Freunde öffnen den Link, geben einen Namen ein und treten bei — ohne Konto. Gäste sehen ausschließlich die SyncPlay-Ansicht, sonst nichts von deiner App.

## Auswählen, was läuft

Der Host klickt auf **Wähle, was ihr schaut** und sucht aus deiner **Mediathek** — mit den Tabs **Serien / Filme** und einem Suchfeld. Die Auswahl startet für alle. Wechselt der Host den Titel, **folgen alle automatisch**.

Der Player ist **direkt in die Seite eingebettet** (kein Vollbild-Popup), sodass Chat und Zuschauerliste während des Schauens nutzbar bleiben.

## Während der Wiedergabe

- **Play / Pause / Spulen** werden auf alle synchronisiert. Der Server ist autoritativ, daher landet jemand, der mitten rein kommt, exakt an der **aktuellen Stelle**.
- **Chat** mit „tippt…"-Anzeige.
- **Emoji-Reaktionen** schweben über das Video.
- **Präsenz:** sieh, wer schaut, pausiert, **puffert** oder **abwesend** ist (Tab im Hintergrund) — mit Avataren und Geräte-Icon.
- **Auto-Pause bei Puffern:** stockt es bei jemandem, pausiert die Wiedergabe für alle, bis wieder alle bereit sind.
- **Auto-Next-Folge:** ist eine Folge zu Ende, startet ein **synchroner Countdown** (Netflix-Style) die nächste für den ganzen Raum.
- **Reload-sicher:** ein Neuladen der Seite bringt dich automatisch wieder in deinen Raum.

## Host-Steuerung (⚙)

Der Host öffnet **Host-Einstellungen** (Zahnrad) für:

| Steuerung | Wirkung |
|---|---|
| **Nur ich steuere die Wiedergabe** | Host-Lock: Timeline und Play-Button sind **für alle anderen deaktiviert** — sie können nicht mehr spulen oder pausieren. |
| **Max. Teilnehmer** | Begrenzt, wie viele Leute im Raum sein dürfen. |
| **Raum-Passwort** | Schützt den Raum; Gäste müssen das Passwort eingeben. |
| **Kicken** | Entfernt einen Zuschauer sofort. |
| **Sperren (per IP / Name)** | Entfernt einen Zuschauer und verhindert erneutes Beitreten. |
| **Host übertragen** | Gibt die Host-Rolle an jemand anderen. |
| **Raum schließen** | Beendet den Raum für alle. |

Kicken / Sperren / Übertragen gibt es auch direkt pro Zuschauer in der **Zuschauer**-Liste.

## Performance: ein Transcode für den ganzen Raum

Da alle im Raum **dieselbe Datei an derselben Stelle** schauen, teilt SyncPlay **eine Transcode-Session** (einen ffmpeg-Prozess) und **dieselben Video-Segmente** über alle Zuschauer — statt eines Transcodes pro Person. Vier Leute zusammen = ein ffmpeg, nicht vier.

## Gut zu wissen

- Alle verbinden sich mit **derselben Instanz**, Gäste brauchen also Netzwerkzugang dorthin (gleiches Netz oder eine erreichbare Adresse / Tunnel).
- Es gibt **eine gemeinsame Qualität** pro Raum (kein zuschauer-individuelles Adaptive Bitrate).
- Das Streaming nutzt denselben HLS-Transcoder wie der [Bibliothek](Bibliothek-DE)-Player.

## Reaktionen

Die Reaktionsleiste sendet in den Raum und ist bewusst **kein** Chat: Eine Reaktion ist ein Moment, kein Eintrag. Sie wird verteilt und vergessen statt an den Chatverlauf angehängt — so schiebt es das Gespräch nicht aus dem Verlauf, wenn zwanzig Leute an einem Cliffhanger dasselbe Emoji antippen. Genau das würde dazu führen, dass niemand mehr eins von beidem benutzt.

Die Emoji-Auswahl ist fest. Freitext wäre ein zweiter Chat ohne Längenbegrenzung und ohne Moderation — direkt in die Videofläche jedes Teilnehmers gerendert.

Begrenzt wird **pro Mitglied**, nicht pro Raum: Ein gemeinsames Kontingent würde einer begeisterten Person erlauben, alle anderen zu übertönen.

> Die Leiste ist seit dem Bau der Raumseite in der Oberfläche und postete an einen Endpunkt, den es nie gab. Jeder Tipp war ein stiller 404 — und eine Reaktion, die nie ankommt, sieht genauso aus wie eine, die niemand gesendet hat. Beides ist jetzt aufeinander abgestimmt, und ein Test prüft, dass die Knöpfe im Template und die vom Server akzeptierte Menge übereinstimmen.

## Einladungslinks

Den Raumnamen zu teilen funktioniert, ist aber endgültig und nicht zurückzunehmen. Ein **Einladungslink** ist die widerrufbare Form: Er hat eine Laufzeit (bis zu einer Woche), optional ein Nutzungslimit, und lässt sich widerrufen, ohne den Raum unter denen umzubenennen, die schon drin sind.

Erstellen darf nur der **Host**. Dass ein Gast weitere Einladungen verteilt, ist der Weg, auf dem ein privater Raum aufhört, privat zu sein.

`…/syncplay?invite=<code>` füllt die Lobby mit dem Raum vor. Ein toter oder abgelaufener Code landet einfach in der normalen Lobby, statt zu sagen, dass er *einmal* gültig war — damit kann ein Besucher nichts anfangen, und es bestätigt, dass es den Raum gibt.

Das Auflösen eines Links verbraucht keine Nutzung, erst ein erfolgreicher Beitritt. Sonst würde ein Seiten-Neuladen oder die Passwortabfrage des Raums eine Einmal-Einladung aufbrauchen.
