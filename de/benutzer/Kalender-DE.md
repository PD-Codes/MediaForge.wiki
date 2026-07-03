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
| **↳ Mediathek-Serien im Kalender anzeigen** | `cineinfo_calendar_mediathek` | Blendet Serien aus dem [MediaScan](Integrationen-DE#mediascan-bestandsabgleich)-Bestand ein. Nur änderbar, wenn der Kalender an ist. |
| **↳ Kalender-Aktualisierungsintervall** | `cineinfo_calendar_refresh_interval` | Wie oft bereits gecachte Titel von TMDB aufgefrischt werden (8 / 12 / 16 / 24 Stunden, Standard 24). |

Die drei Quellen sind unabhängig: Seerr funktioniert unabhängig davon, ob die Mediathek-Überlagerung aktiv ist — und umgekehrt.

## Ansichten & Layout

Die Toolbar bietet zwei unabhängige Umschalter plus Navigation:

- **Bereich:** **Monat** oder **Woche**.
- **Layout:** **Kacheln** (Poster) oder **Liste** (kompakte Zeilen). Beide Einstellungen merkt sich der Browser (`localStorage`).
- **Navigation:** zurück / **Heute** / vor, mit Beschriftung des aktuellen Zeitraums. In der Monatsansicht zeigen Tage mit mehr Einträgen als Platz ein **„+N weitere“**-Chip, das ein Popover öffnet (bzw. zu dieser Woche springt).

Der Kalender ist vollständig responsiv: Auf schmalen Bildschirmen verdichtet sich das Monatsraster und die Toolbar bricht um.

## Quellen

Ein Eintrag kann aus bis zu vier Quellen stammen, gekennzeichnet durch ein kleines farbiges Label:

| Quelle | Herkunft | Angezeigt auf |
|---|---|---|
| **AutoSync** | Aktive [AutoSync](AutoSync-DE)-Jobs (zu einer TMDB-Serie aufgelöst) | Ausstrahlungstermine der aktuell laufenden Staffel |
| **Seerr** | Offene/genehmigte [Seerr](Integrationen-DE#overseerr--jellyseerr-seerr)-Anfragen | Serien → kommende Episodentermine · Filme → Erscheinungsdatum |
| **Mediathek** | Serien aus dem [MediaScan](Integrationen-DE#mediascan-bestandsabgleich)-Cache | Ausstrahlungstermine der aktuell laufenden Staffel |
| **Crunchyroll** | Wöchentlicher [Crunchyroll](Integrationen-DE#crunchyroll)-Simulcast-Plan und deine Crunchyroll-Watchlist | Konkrete Veröffentlichungstermine (Best Effort); Watchlist-Einträge werden hervorgehoben |

Über Filter-Chips oberhalb des Rasters lässt sich jede Quelle ein-/ausblenden; ein Chip **Nur Watchlist** beschränkt die Crunchyroll-Einträge auf Titel deiner Watchlist. Die Auswahl wird gespeichert.

Es werden nur **datierte** Einträge angezeigt. Abgeschlossene Serien (keine kommenden Episoden) und Filme mit Erscheinungsdatum in der Vergangenheit (nur sichtbar, wenn man zu dem Monat blättert) tauchen in der Standardansicht nicht auf — das ist so gewollt, kein Fehler.

## Der Watcher (Hintergrund-Caching)

Damit es schnell bleibt und das TMDB-Rate-Limit geschont wird, holt der Kalender **nicht** bei jedem Seitenaufruf von TMDB. Ein Hintergrund-**Watcher**-Thread hält einen lokalen Cache (`calendar_media` / `calendar_episodes`) aktuell:

- Er läuft, solange der Kalender aktiviert und ein TMDB-Key gesetzt ist, und prüft alle 10 Sekunden.
- **Prioritäts-Targets** (AutoSync-Jobs + Seerr-Anfragen) werden zuerst synchronisiert; **Mediathek**-Serien gelten als nachrangig und werden erst verarbeitet, wenn die Prioritätsliste ca. 15 Minuten leer war.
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
