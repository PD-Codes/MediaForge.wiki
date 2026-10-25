# Integrationen

> 🌐 [English](Integrations) · **Deutsch**

Alle Integrationen werden auf der Seite **Integrationen** (`/integrations`) konfiguriert.

> Die Seite deckt die Integrationen ab, die MediaForge selbst mitbringt. Die Einstellungen eines installierten **Moduls** stehen nicht hier — sie liegen unter **Modulmanager → Modul-Einstellungen** (`/module-settings`), siehe [Module](Module-DE#modul-einstellungen).

![Screenshot: Integrationen-Seite](assets/integrationen-uebersicht.png)

## MediaPlayer: Jellyfin & Plex

Nach erfolgreichen Downloads stößt die App automatisch einen **Library-Refresh** auf dem Medienserver an, damit neue Folgen sofort auftauchen.

### Jellyfin

- **Server-URL** und **API-Key** eintragen (API-Key in Jellyfin unter *Administration → API-Schlüssel* erzeugen).
- Test-Button prüft die Verbindung und zeigt den Servernamen.

### Plex

- **Plex-URL** eintragen; die Anmeldung läuft bequem per **Plex-OAuth (PIN-Verfahren)** direkt aus der UI — der Token wird automatisch gespeichert.
- Optional eine bestimmte **Library-Section** wählen (sonst werden alle aktualisiert).
- Die UI kann zusätzlich anzeigen, ob der Server gerade scannt.

## MediaScan (Bestandsabgleich)

MediaScan lädt die komplette Bibliothek des Medienservers (Serien + Filme mit TMDB/IMDB/TVDB-IDs) in einen lokalen Cache. Damit kann die UI beim Stöbern markieren, **was bereits in der eigenen Mediathek vorhanden ist**.

- Quelle: Jellyfin (eigene URL + API-Key) oder Plex (eigene URL; der Plex-Token wird mit der MediaPlayer-Integration geteilt — eine OAuth-Anmeldung reicht).
- Aktualisierung: automatisch alle 24 h, ca. 2 Minuten nach jedem erfolgreichen Download (damit der Server die Datei erst aufnehmen kann) sowie manuell per Button.
- Fehlende TMDB-IDs werden, wo möglich, lokal über den CineInfo-Cache aus IMDB-IDs aufgelöst (relevant für Plex-Anime mit alten Agents).

## Overseerr / Jellyseerr („Seerr“)

- **Seerr-URL** und **API-Key** hinterlegen.
- Die Seite **Seerr-Anfragen** (`/seerr`) zeigt offene und genehmigte, noch nicht verfügbare Anfragen (Serien + Filme) mit Postern, Beschreibung, Bewertung und angefragten Staffeln.
- Anfragen können direkt **genehmigt**, **abgelehnt** oder **ausgeblendet** werden — und natürlich direkt als Download gestartet werden.

![Screenshot: Seerr-Anfragen](assets/integrationen-seerr.png)

### Anfragen finden

Die Toolbar filtert den **gesamten** Anfragenbestand serverseitig — nicht nur die Seiten, die das Endlos-Scrollen zufällig schon geladen hat:

- **Suche** nach Titel (entprellt). Bei sehr großen Rückständen erfasst die Suche die neuesten 400 Anfragen und weist darauf hin.
- **Status:** Alle / Ausstehend / Angenommen, jeweils mit Live-Zähler.
- **Medientyp:** Alle / Serien / Filme.
- **Sortierung** nach Anfragedatum, Titel oder Status, mit Richtungsumschalter.
- **Layout:** kompakte Zeilen oder Poster-Raster.

All das merkt sich der Browser. **Versteckt** öffnet die Liste der von dir ausgeblendeten Anfragen, aus der sich jede wiederherstellen lässt.

### Sammelaktionen

Der Checkbox-Button in der Toolbar aktiviert die **Mehrfachauswahl**. Einzelne Anfragen anhaken (oder die Alle-auswählen-Box in der Aktionsleiste nutzen) und eine Aktion auf alle gleichzeitig anwenden:

| Aktion | Wer darf |
|---|---|
| **Annehmen** | Admins |
| **Ablehnen** | Admins |
| **Verstecken** | Alle (Verstecken ist eine benutzerbezogene Ansichtseinstellung) |

Ein Stapel ist auf 50 Anfragen pro Aufruf begrenzt; die Leiste weist darauf hin, wenn die Auswahl größer ist. Ablehnen fragt immer nach, und das Ergebnis meldet, wie viele Einträge fehlgeschlagen sind, falls die Seerr-Instanz welche abgelehnt hat.

> **Hinweis:** *Annehmen* und *Ablehnen* wirken auf die Seerr-Instanz und sind **serverseitig admin-only**, nicht nur in der Oberfläche versteckt. Nicht-Admins können eine ausstehende Anfrage weiterhin herunterladen — die Anfrage bleibt dann schlicht ausstehend, bis ein Admin sie bearbeitet.

### Streams zu einer Anfrage finden

Die Suche **Streams zu dieser Anfrage finden** fragte früher drei fest verdrahtete Seiten für einen Film und sechs für eine Serie ab — eine selbst eingeschaltete oder als Modul installierte Quelle wurde also nie gefragt.

Jetzt wird **jede aktive Suchquelle gefragt, deren Medientyp zur Anfrage passt**: Filmquellen bei einer Filmanfrage, Serienquellen bei einer Serienanfrage. Dabei gilt **deine eigene Quellen-Reihenfolge**, und „Deaktivierte Quellen in der Suche ausblenden" wird beachtet; 18+-Quellen bleiben opt-in hinter der Altersbestätigung. Von einem [Modul](Module-DE) registrierte Quellen sind ohne weitere Konfiguration dabei, und eine Quelle, die sich als reine Filmquelle deklariert, wird zu einer Serienanfrage schlicht nicht befragt.

## CineInfo (TMDB)

Mit einem (kostenlosen) **TMDB-API-Key** reichert die App die Browse- und Suchansichten mit Metadaten an:

| Option | Beschreibung |
|---|---|
| Land | Region für Streaming-Anbieter & FSK (Standard `DE`) |
| Streaming-Anbieter anzeigen | Wo läuft der Titel offiziell? |
| Genres, FSK, Bewertung | Badges auf den Karten |
| Empfehlungen | „Das könnte dir gefallen“ auf Detailseiten |
| Trailer | YouTube-Trailer einbetten |
| Backdrop | Nutzt das TMDB-Backdrop als Kopfbild des Titelfensters. Das Bild reicht bis zum Ende des Kopftextes und liegt unter einem Transparenzschleier (dunkel im dunklen Theme, hell im hellen), damit Titel, Genres und Beschreibung darauf lesbar bleiben. Ausgeschaltet — oder wenn TMDB für den Titel kein Bild hat — sieht das Fenster exakt so aus wie ohne die Option, ohne leeres Band |
| Hover-Infos | Bewertung/Genres/FSK beim Überfahren der Karten. Sie fahren als schmale Leiste an der Unterkante des Posters ein, statt das Artwork zu überdecken; auf Touch-Geräten bleibt die Leiste dauerhaft sichtbar, damit die Badges auch dort lesbar sind |
| Erweiterte Suche | Aktiviert die Seite `/advanced-search` |
| Kalender | Aktiviert die Seite `/calendar`, mit Unterpunkten für Seerr-Anfragen, MediaScan-Serien, die eigene Mediathek und das Aktualisierungsintervall |

TMDB-Antworten werden 24 h lokal gecacht (inkl. automatischer Bereinigung); der Cache lässt sich in der UI leeren.

> **Titel-Lokalisierung:** Im Detail-Dialog wird der Serientitel nur dann durch den TMDB-Titel ersetzt, wenn der Treffer eindeutig passt (Ähnlichkeitsprüfung gegen Original- und lokalisierten Titel). Bei unsicheren Treffern bleibt der Original-Titel der Quelle erhalten — so überschreibt z. B. ein Spin-off nicht den echten Serientitel.

### Erweiterte Suche

TMDB-Discover mit Filtern für Genres, Keywords (mit Autovervollständigung über den täglich heruntergeladenen TMDB-Keyword-Export), Streaming-Anbieter und Region — Treffer lassen sich direkt auf den Streaming-Seiten suchen und herunterladen.

### Kalender

Zeigt kommende Ausstrahlungstermine von Episoden und Filmstarts für deine AutoSync-Jobs, Seerr-Anfragen, MediaScan-Serien und die Serien deiner eigenen Mediathek. Wird hier aktiviert und mit Unterpunkten für die Überlagerungsquellen und das Aktualisierungsintervall konfiguriert. Ein Hintergrund-Watcher cached die Termindaten — die vollständige Beschreibung steht unter [Kalender](Kalender-DE).

### Crunchyroll

Ein optionaler **Crunchyroll-Login** (Unterabschnitt von CineInfo) ergänzt zwei Dinge, die reine TMDB-Daten nicht immer liefern:

- **Provider-Pill für aktuelle Simulcasts.** Ist ein Titel bei Crunchyroll verfügbar, wird im Detail-Dialog eine Crunchyroll-Pill angezeigt — auch für brandneue Simulcasts, die die Provider-Liste von TMDB noch nicht kennt. Die Verfügbarkeitsantwort wird 24 h gecacht.
- **Kalender-Synchronisierung.** Crunchyroll-Veröffentlichungstermine können dem [Kalender](Kalender-DE) als eigene Quelle hinzugefügt werden.

| Option | Beschreibung |
|---|---|
| Crunchyroll-Integration aktivieren | Hauptschalter für alle Crunchyroll-Funktionen |
| E-Mail / Passwort / Sprache | Konto-Login. Das **Passwort wird verschlüsselt gespeichert** (Fernet, wie die anderen Secrets). Das Sitzungs-Token wird in einer verschlüsselten Datei zwischengespeichert, damit nicht bei jeder Anfrage neu angemeldet wird. |
| Profil | Wählt, aus welchem Konto-Profil die Watchlist gelesen wird (über *Verbindung testen* geladen). |
| Anonymer Modus | Nur öffentliche Metadaten, ohne Konto — Provider-Pills funktionieren, Watchlist-Sync nicht |
| Crunchyroll-Provider-Pill | Schaltet die oben beschriebene zusätzliche Pill |
| ↳ Crunchyroll-Simulcast-Kalender synchronisieren | Fügt das **Lineup der aktuellen + nächsten Simulcast-Season** zum [Kalender](Kalender-DE) hinzu. Die Titel kommen aus der Crunchyroll-**API** (bis ~80 Serien, 30 min Cache); die tatsächlichen Termine werden über **TMDB** aufgelöst und nutzen denselben Kalender-Cache wie AutoSync/Seerr |
| ↳ Mit meiner Watchlist/Liste synchronisieren | Hebt Kalendereinträge hervor, die auf deiner Crunchyroll-Watchlist stehen; ist die Simulcast-Synchronisierung aus, werden nur deine Watchlist-Veröffentlichungen angezeigt. Benötigt ein Konto. |

Mit **Verbindung testen** lassen sich die Zugangsdaten prüfen; bei einem Konto-Login werden das aktive Profil und die Premium-Verfügbarkeit angezeigt.

> Die Integration nutzt einen gebündelten Single-File-Build der [crunchyroll-api](https://github.com/Domekologe/crunchyroll-api)-Bibliothek (`src/mediaforge/vendor/crunchyroll_api.py`). Videostreams sind DRM-geschützt und werden **nicht** heruntergeladen — verwendet werden nur Metadaten, Verfügbarkeit und Termindaten.

> **Datenschutz-/ToS-Hinweis:** Hierbei wird dein persönliches Crunchyroll-Konto angemeldet. Die Zugangsdaten verlassen deinen Server nicht. Starke automatisierte Nutzung kann den Nutzungsbedingungen von Crunchyroll unterliegen.

## DNS

Die DNS-Integration (Cloudflare/Google/Quad9/Custom DoH) ist unter [Konfiguration](Konfiguration-DE#dns-einstellungen) beschrieben.


## UpTime-Überwachung

Natives, eingebautes Monitoring der Quellen-Seiten — kein externes Uptime Kuma nötig. Aktiviere es unter **Integrationen → UpTime**; anschließend erscheint ein **UpTime**-Eintrag in der Seitenleiste mit einem Live-Dashboard unter `/uptime`.

| Option | Beschreibung |
|---|---|
| UpTime-Überwachung aktivieren | Hauptschalter — startet die Hintergrund-Überwachung und fügt den Seitenleisten-Eintrag hinzu |
| Prüfintervall | Wie oft jede Seite geprüft wird (Minimum 1 Minute) |
| Speicherdauer | Wie lange die Verlaufsdaten aufbewahrt werden (maximal 7 Tage) |
| Timeout | Gesamt-Zeitbudget pro Prüfung (5–120 s). Wird über den Mirror-Failover einer Seite geteilt, sodass mehrere Mirrors dies nicht mehr zu *Timeout × Anzahl Mirrors* vervielfachen |
| Fehler-Schwelle | Aufeinanderfolgende fehlgeschlagene Prüfungen, bevor eine Seite als **Offline** gemeldet wird (1–10, Standard 2). Eine einzelne abgelaufene oder nicht erreichbare Prüfung wird als *Eingeschränkt* gehalten, bis sie so oft in Folge fehlschlägt — genau das verhindert, dass ein kurzer DNS-/CDN-Aussetzer eine online Seite fälschlich als offline meldet. Eine bestätigte Sperrseite meldet immer sofort Offline, unabhängig von diesem Wert |
| Mit vollständigem GET-Request prüfen | Standardmäßig aus (es wird ein günstiger HEAD verwendet). Aktiviere dies für zuverlässigere Prüfungen bei Cloudflare-/DDoS-Guard-Frontends, die HEAD oft mit einer Challenge beantworten oder die Verbindung offen halten — dafür wird der Seiteninhalt bei jeder Prüfung geladen |
| Überwachte Quellen | Wähle, welche Quellen-Seiten (AniWorld, SerienStream, FilmPalast, MegaKino, filmo.to, 9anime, Aniwaves, hanime) überwacht werden |

Jede Prüfung nutzt **dieselbe Erreichbarkeits- und Echtheits-Verifizierung wie der [DNS-Test](Konfiguration-DE#dns-einstellungen)** — eine Seite gilt nur als online, wenn der echte Inhalt antwortet; eine ISP-/CUII-Sperrseite wird **nicht** als online gewertet. Prüfungen kontaktieren immer zuerst den kanonischen Host der Seite und laufen bei Fehlern weiterhin durch die Mirror-Liste, pinnen den Live-Traffic der App dabei aber nie auf einen Fallback-Mirror. Zustände je Seite:

- **Online** — erreichbar und die echte Seite wurde verifiziert. Verifiziert heißt: der Status liegt unter 400 **und** die CDN-Signatur passt, oder der Seiteninhalt enthält einen bekannten Marker der echten Seite. Ein 403/404 gilt nie allein aufgrund der CDN-Signatur als online — eine Cloudflare-Sperrseite liefert dieselbe Signatur wie die echte Seite und wurde früher fälschlich als **Online** gemeldet.
- **Eingeschränkt** — erreichbar, aber der Inhalt konnte nicht bestätigt werden (z. B. eine Cloudflare-Challenge-Seite), **oder** ein vorübergehender Fehler, der die Fehler-Schwelle noch nicht erreicht hat.
- **Offline** — für *Fehler-Schwelle* aufeinanderfolgende Prüfungen nicht erreichbar, oder eine Sperr-/ISP-Seite wurde erkannt.

Das **Uptime-%** zählt ausschließlich **Online**-Prüfungen. *Eingeschränkt* zählt bewusst nicht mit: die Fehler-Schwelle schreibt genau die ersten Runden eines echten Ausfalls als *Eingeschränkt*, sodass jeder Ausfall sonst systematisch zu kurz ausgewiesen würde.

Die Überwachungsquellen folgen derselben Regel wie überall sonst in der App: jede Quelle ist standardmäßig **an**, eine Erwachsenen-Quelle (hanime) standardmäßig **aus**. Das Dashboard ist ausschließlich für Erwachsenen- und Admin-Konten erreichbar; ein Kinder-Konto bekommt `/uptime` gar nicht mehr zu sehen.

**„Jetzt prüfen".** Eine laufende Prüfrunde wird nie parallel ein zweites Mal gestartet — ein Klick während einer laufenden Runde wird abgelehnt, statt eine zweite Runde daneben laufen zu lassen (das erzeugte doppelte Messpunkte und ließ die Fehler-Schwelle zu früh auslösen).

Das Dashboard zeigt jede überwachte Quelle als volle Reihe mit Uptime-%, durchschnittlicher Antwortzeit, einem Heartbeat-Verlauf und der letzten Fehlermeldung. Es aktualisiert sich live — nach jeweils einem Drittel des Prüfintervalls (mindestens einmal pro Minute, höchstens alle 10 Sekunden) und sofort bei einem Zeitraumwechsel oder *Jetzt prüfen* — ohne die Seite neu zu laden.

**Zeitraum & Detailansicht.** Über den Monitoren kannst du mit einer **Zeitraum-Auswahl** in der Historie zurückblicken: Presets (`1 Std`, `6 Std`, `24 Std`, `3 Tage`, `7 Tage`, begrenzt auf deine Speicherdauer) plus ein **frei wählbarer** Von-/Bis-Zeitraum. Der gewählte Zeitraum wird in eine feste Anzahl Balken aufgeteilt; jeder Balken fasst seinen Abschnitt zusammen (rot = es gab einen Ausfall, orange = eingeschränkt, grün = alles ok). Abschnitte **ohne Daten** (Lücken, Monitor war aus, vor der Aktivierung) zeigen einen **grauen, gestrichelten** Balken und „**Keine Daten vorhanden**". Beim Überfahren eines Balkens erscheinen Zeitspanne, Status, Anzahl Prüfungen, Ø Antwortzeit und ggf. Fehler; ein **Klick/Tipp auf einen Balken** klappt unter dem Monitor eine Detailansicht mit den einzelnen Heartbeats dieses Abschnitts auf. Uptime-%, Ø Antwort und Prüfungszahl beziehen sich auf den gewählten Zeitraum; „Letzte Prüfung" zeigt immer die tatsächlich letzte Prüfung.
