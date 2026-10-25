# Kalender

> 🌐 [English](Calendar) · **Deutsch**

Der Kalender (`/calendar`) zeigt **kommende Ausstrahlungstermine von Episoden und Filmstarts** für die Titel, die dich interessieren — basierend auf TMDB-Metadaten. Es ist eine optionale Ansicht, die über [CineInfo](Integrationen-DE#cineinfo-tmdb) aktiviert wird und von einem Hintergrund-**Watcher** gespeist wird, der die Termindaten lokal cached.

![Screenshot: Kalender-Seite](assets/kalender.png)

## Voraussetzungen

- Ein **TMDB-API-Key** muss unter [Integrationen → CineInfo](Integrationen-DE#cineinfo-tmdb) hinterlegt sein. Ohne Key zeigt der Kalender einen entsprechenden Hinweis.
- Der Kalender muss aktiviert sein (s. u.). Der Sidebar-Eintrag **Kalender** erscheint nur, wenn er an ist.

## Aktivieren & Optionen

Alle Optionen liegen unter **Integrationen → CineInfo**, direkt unter dem Schalter *Erweiterte TMDB-Suche*:

| Option | Setting-Key | Beschreibung |
|---|---|---|
| **Kalenderansicht** | `cineinfo_calendar` | Hauptschalter. Zeigt den Eintrag **Kalender** in der Sidebar (direkt nach *Erweiterte Suche*, bzw. nach *Upscaling*, wenn die erweiterte Suche aus ist). |
| **↳ Seerr-Anfragen im Kalender anzeigen** | `cineinfo_calendar_seerr` | Blendet offene Seerr-Anfragen ein. Nur änderbar, wenn der Kalender an ist **und** eine [Seerr](Integrationen-DE#overseerr--jellyseerr-seerr)-Integration eingerichtet ist. |
| **↳ MediaScan-Serien im Kalender anzeigen** | `cineinfo_calendar_mediathek` | Blendet Serien aus dem [MediaScan](Integrationen-DE#mediascan-bestandsabgleich)-Bestand ein — also aus dem Abgleich gegen Jellyfin/Plex. Ohne diese Integration bleibt die Quelle leer. Nur änderbar, wenn der Kalender an ist. |
| **↳ Eigene Mediathek im Kalender anzeigen** | `cineinfo_calendar_library` | Blendet die Serien deiner eigenen MediaForge-Mediathek ein (aus dem [Bibliotheks](Bibliothek-DE)-Scan) und verfolgt deren kommende Episoden. Braucht kein Jellyfin/Plex. Nur änderbar, wenn der Kalender an ist. |
| **↳ Kalender-Aktualisierungsintervall** | `cineinfo_calendar_refresh_interval` | Wie oft bereits gecachte Titel von TMDB aufgefrischt werden (8 / 12 / 16 / 24 Stunden, Standard 24). |

Die Überlagerungen sind voneinander unabhängig: Seerr funktioniert unabhängig davon, ob eine der Mediathek-Quellen aktiv ist — und umgekehrt.

> **MediaScan vs. eigene Mediathek.** Zwei verschiedene Dinge mit ähnlichem Namen. *MediaScan* ist der Bestandsabgleich gegen **Jellyfin/Plex** und liest die Tabelle `mediascan_cache` — ohne diese Integration hat die Quelle nichts zu bieten. *Eigene Mediathek* ist das, was MediaForge selbst auf der Platte hat (`library_cache`, gefüllt vom Bibliotheks-Watcher). Diese Einträge haben keine TMDB-ID, nur den Ordnernamen — die Titel werden deshalb erst im Hintergrund mit TMDB abgeglichen, siehe [Der Watcher](#der-watcher-hintergrund-caching).

## Ansichten & Layout

Die Toolbar bietet ein Suchfeld, drei unabhängige Umschalter und die Navigation:

- **Bereich:** **Monat**, **Woche** oder **Agenda**.
  - **Agenda** ist eine durchgehende Liste aller kommenden Tage, die tatsächlich Einträge haben, beginnend heute. Sie blättert nicht, daher sind zurück / **Heute** / vor dort deaktiviert. Jeder Tageskopf trägt ein relatives Label (*Heute*, *Morgen*, *in 3 Tagen*, *in 2 Wochen*).
- **Medientyp:** **Alle**, **Serien** oder **Filme**.
- **Layout:** **Kacheln** (Poster) oder **Liste** (kompakte Zeilen).
- **Suche:** Volltextfilter über Titel und Episodenname; wirkt in allen drei Bereichen.
- **Navigation:** zurück / **Heute** / vor, mit Beschriftung des aktuellen Zeitraums. In der Monatsansicht zeigen Tage mit mehr Einträgen als Platz ein **„+N weitere“**-Chip, das ein Popover öffnet.

Bereich, Layout und Medientyp merkt sich der Browser (`localStorage`). Wenn Suche oder Filter nichts übrig lassen, sagt der Leerzustand das explizit und bietet einen **Filter zurücksetzen**-Button — das ist eine andere Meldung als „es steht nichts an“.

Der Kalender ist vollständig responsiv: Auf schmalen Bildschirmen verdichtet sich das Monatsraster und die Toolbar bricht um.

## Eintrags-Details

Ein Klick auf einen beliebigen Eintrag — ein Pill im Monatsraster, eine Zeile oder Kachel in Wochen-/Agenda-Ansicht oder eine Zeile im Tages-Popover — öffnet ein **Detail-Modal** mit Poster, Ausstrahlungsdatum, Episodennummer und -name, TMDB-Inhaltsangabe und Metadaten-Chips (Bewertung, Staffelanzahl, Laufzeit, Genres, Status). Ein Button **Streams suchen** startet die providerübergreifende Suche, **ohne die Seite zu verlassen** — über **jede aktive Quelle**, in deiner eigenen Reihenfolge und inklusive der Quellen, die ein Modul registriert, statt über die vier vorher fest verdrahteten Seiten: die Treffer erscheinen in demselben Modal, das auch die Suchseite und die [Seerr](Integrationen-DE#overseerr--jellyseerr-seerr)-Seite benutzen, und ein Klick darauf öffnet die gewohnte Serienansicht mit Staffeln und Episoden — „die nächste Folge kommt Donnerstag" und „hol mir diese Folge" sind damit ein Ablauf.

Das Modal ist die geteilte Komponente `mf_detail_modal` — externe Module können dieselbe Ansicht einbinden, siehe die Modul-Dokumentation.

## Quellen

Ein Eintrag kann aus bis zu fünf Quellen stammen, gekennzeichnet durch ein kleines farbiges Label:

| Quelle | Herkunft | Angezeigt auf |
|---|---|---|
| **AutoSync** | Aktive [AutoSync](AutoSync-DE)-Jobs (zu einer TMDB-Serie aufgelöst) | Ausstrahlungstermine der aktuell laufenden Staffel |
| **Seerr** | Offene/genehmigte [Seerr](Integrationen-DE#overseerr--jellyseerr-seerr)-Anfragen | Serien → kommende Episodentermine · Filme → Erscheinungsdatum |
| **MediaScan** | Serien aus dem [MediaScan](Integrationen-DE#mediascan-bestandsabgleich)-Cache (Abgleich mit Jellyfin/Plex) | Ausstrahlungstermine der aktuell laufenden Staffel |
| **Mediathek** | Serienordner deiner eigenen [Bibliothek](Bibliothek-DE), über den Namen mit TMDB abgeglichen | Ausstrahlungstermine der aktuell laufenden Staffel |
| **Crunchyroll** | Wöchentlicher [Crunchyroll](Integrationen-DE#crunchyroll)-Simulcast-Plan und deine Crunchyroll-Watchlist | Konkrete Veröffentlichungstermine (Best Effort); Watchlist-Einträge werden hervorgehoben |

Über Filter-Chips oberhalb des Rasters lässt sich jede Quelle ein-/ausblenden; ein Chip **Nur Watchlist** beschränkt die Crunchyroll-Einträge auf Titel deiner Watchlist. Die Auswahl wird gespeichert.

Es werden nur **datierte** Einträge angezeigt. Abgeschlossene Serien (keine kommenden Episoden) und Filme mit Erscheinungsdatum in der Vergangenheit (nur sichtbar, wenn man zu dem Monat blättert) tauchen in der Standardansicht nicht auf — das ist so gewollt, kein Fehler.

## Kalender-Abo (iCal / ICS)

Der **Abonnieren**-Button im Seitenkopf liefert eine persönliche Feed-Adresse, die jede Kalender-App mit iCal-Abo abrufen kann — Google Kalender, Apple Kalender, Thunderbird, DAVx5 usw.:

```
https://<deine-mediaforge>/api/calendar/feed.ics?token=<dein-token>
```

- Der Feed enthält dieselben Einträge wie die Seite (gleiche Quellen, gleicher benutzerbezogener AutoSync-Umfang), als **ganztägige Termine** — Ausstrahlungstermine haben keine Uhrzeit. Serientermine sind die, die TMDB zur Serie führt; **Film**-Termine folgen dem unter CineInfo eingestellten Land und bevorzugen die Veröffentlichung, die man tatsächlich sehen kann (digital, dann Kino, dann TV oder Datenträger) statt einer Festivalpremiere.
- Jeder Termin hat eine **stabile UID**, ein Feed-Refresh aktualisiert Einträge also an Ort und Stelle statt sie zu duplizieren. Der Feed gibt ein 6-Stunden-Aktualisierungsintervall an und umfasst die letzten 30 Tage plus alles Kommende.
- Kalender-Clients senden keine Cookies, deshalb ist der **Token in der URL die einzige Authentifizierung**. Behandle die Adresse wie ein Passwort: Wer sie hat, kann deinen Kalender lesen. **Neue Adresse erzeugen** im selben Dialog rotiert den Token, die bisherige Adresse funktioniert sofort nicht mehr.
- Der Feed funktioniert nur, solange deine MediaForge-Instanz von dort erreichbar ist, wo die Kalender-App läuft. Bei einer reinen LAN-Instanz kommt Google Kalender (das von Googles Servern abruft) nicht heran — ein lokal laufender Client wie Thunderbird schon.

## Der Watcher (Hintergrund-Caching)

Damit es schnell bleibt und das TMDB-Rate-Limit geschont wird, holt der Kalender **nicht** bei jedem Seitenaufruf von TMDB. Ein Hintergrund-**Watcher**-Thread hält einen lokalen Cache (`calendar_media` / `calendar_episodes`) aktuell:

- Er läuft, solange der Kalender aktiviert und ein TMDB-Key gesetzt ist, und prüft alle 10 Sekunden.
- **Prioritäts-Targets** (AutoSync-Jobs + Seerr-Anfragen) kommen zuerst. Pro Durchlauf wird ein Stapel von bis zu 25 noch nicht gecachten Titeln abgearbeitet — Prioritäts-Targets vorn, **MediaScan**- und **Mediathek**-Serien dahinter. Eine große Mediathek verzögert deine AutoSync-Einträge also nicht, sie füllt sich danach auf. Die 15-Minuten-Regel ist etwas anderes: das **Auffrischen** bereits gecachter Titel beginnt erst, wenn nichts mehr fehlt.
- **Mediathek-Titel werden nach und nach aufgelöst.** Ein Ordnername ist keine TMDB-ID, also braucht jede Serie der eigenen Mediathek eine Titel-Abfrage (dasselbe gilt für MediaScan-Serien, die ohne TMDB-ID kamen). Der Watcher macht davon höchstens **10 pro Durchlauf**, die Seite selbst **keine** — sie zeigt nur, was schon aufgelöst ist. Eine große Mediathek füllt sich deshalb über einige Minuten nach dem Einschalten, statt die Seite zu blockieren oder das TMDB-Rate-Limit zu verbrauchen, das AutoSync braucht. Namen, die TMDB nicht kennt, werden als Fehlschlag gemerkt und 24 Stunden nicht erneut versucht.
- Neue, noch nicht gecachte Titel werden einzeln nachgeladen (Rate-Limit-schonend); bestehende Einträge werden gemäß **Aktualisierungsintervall** aufgefrischt.
- Daten werden **zweisprachig** (Deutsch + Englisch) gecacht — der Kalender zeigt Titel und Episodennamen in deiner aktuellen UI-Sprache, ohne neu zu laden.
- **Seerr-Anfragen werden zusätzlich on-demand** im Seitenaufruf selbst synchronisiert — sie erscheinen also sofort, auch wenn der Watcher sie noch nicht erreicht hat (oder nicht läuft).

### Statusanzeige

Der Seitenkopf zeigt einen kleinen **Watcher-Status**:

- Grüner Punkt — *Watcher aktiv*; grau — *Watcher inaktiv*.
- Ein **Wird gescannt…**-Badge, während der Watcher gerade einen Titel abruft.

Solange der Kalender bei der allerersten Befüllung noch leer ist, erscheint ein beruhigender Hinweis: *„Die erste Synchronisierung kann etwas dauern — dein Kalender wird im Hintergrund befüllt."* Ist der Kalender leer, aber Seerr aktiv mit offenen Anfragen, die schlicht keine datierten Einträge haben, erklärt ein separater Hinweis, dass das normal ist.

## Siehe auch

- [Integrationen](Integrationen-DE) — TMDB/CineInfo-, Seerr- und MediaScan-Einrichtung
- [AutoSync](AutoSync-DE) — die Hauptquelle für Kalendereinträge
- [Web-UI](Web-UI-DE) — Navigationsübersicht
- [Module](Module-DE) — die geteilte Detail-Modal-Komponente im eigenen Modul einbinden
