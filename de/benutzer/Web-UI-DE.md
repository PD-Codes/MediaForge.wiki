# Web-UI

> 🌐 [English](Web-UI) · **Deutsch**

Die Oberfläche ist als **Progressive Web App (PWA)** gebaut — sie kann über den Browser „installiert“ werden und ist in **Deutsch und Englisch** verfügbar (Sprachumschalter unten in der Sidebar, pro Benutzer gespeichert).

![Screenshot: Übersicht der WebUI](assets/webui-uebersicht.png)

## Navigation (Sidebar)

### Entdecken

| Seite | Pfad | Beschreibung |
|---|---|---|
| **Startseite** | `/` | Suche über alle Quellen, Browse-Kategorien (Neue Animes, Beliebte Animes, Neue Serien, Beliebte Serien, Neue Filme), Zufalls-Anime. Mit konfiguriertem TMDB-Key werden Poster, Bewertungen, FSK, Genres u. v. m. angereichert ([Integrationen](Integrationen-DE)). Reihenfolge, Sichtbarkeit und Bereichs-Layout der Quellen-Blöcke sind konfigurierbar ([Konfiguration → Quellen](Konfiguration-DE)) |
| **Favoriten** | `/favourites` | Pro Benutzer gespeicherte Serien-Lesezeichen |
| **Bibliothek** | `/library` | Heruntergeladene Dateien verwalten und abspielen ([Bibliothek](Bibliothek-DE)) |
| **Queue** | Modal | Download-Warteschlange mit Live-Fortschritt ([Download-System](Download-System-DE)) |
| **Upscale-Queue** | Modal | Warteschlange des Anime4K-Upscalers ([Anime4K-Upscaling](Anime4K-Upscaling-DE)) |
| **Encoding-Queue** | Modal | Warteschlange der aufgeschobenen Encodings nach dem Download ([Encoding](Encoding-DE#encoding-zeitpunkt--queue)) |
| **Erweiterte Suche** | `/advanced-search` | TMDB-Discover mit Genres, Keywords, Streaming-Anbietern (nur sichtbar, wenn in CineInfo aktiviert) |
| **Kalender** | `/calendar` | Kommende Ausstrahlungstermine & Filmstarts für AutoSync-, Seerr- und Mediathek-Titel (nur sichtbar, wenn in CineInfo aktiviert) ([Kalender](Kalender-DE)) |

### Verwaltung

| Seite | Pfad | Beschreibung |
|---|---|---|
| **Seerr-Anfragen** | `/seerr` | Offene Overseerr-/Jellyseerr-Anfragen ansehen, genehmigen, ablehnen und direkt herunterladen |
| **AutoSync** | `/autosync` | Automatische Serien-Synchronisierung ([AutoSync](AutoSync-DE)) |
| **Statistiken** | `/stats` | Download-, Queue- und Sync-Statistiken |
| **Download-Verlauf** | `/history` | Durchsuchbares Episoden-Protokoll mit Start-/Endzeit und Details ([Download-Verlauf](Download-Verlauf-DE)) |
| **UpTime** | `/uptime` | Live-Monitoring der Quellen-Seiten im Uptime-Kuma-Stil — erscheint, wenn unter Integrationen → UpTime aktiviert ([Integrationen](Integrationen-DE#uptime-überwachung)) |

### System

| Seite | Pfad | Beschreibung |
|---|---|---|
| **Benachrichtigungen** | `/notifications` | Eigene Benachrichtigungsdienste und Events ([Benachrichtigungen](Benachrichtigungen-DE)) |
| **Integrationen** | `/integrations` | Jellyfin/Plex, MediaScan, Seerr, CineInfo/TMDB ([Integrationen](Integrationen-DE)) |
| **Encoding** | `/encoding` | Reencoding-Einstellungen, nur Admin ([Encoding](Encoding-DE)) |
| **Einstellungen** | `/settings` | Globale Einstellungen + Benutzerverwaltung, nur Admin ([Konfiguration](Konfiguration-DE)) |

Menüeinträge, die von [Modulen](Module-DE) beigesteuert werden, tragen eine kleine **„M"-Plakette** neben dem Namen — so sind eingebaute Seiten und Modul-Seiten auf einen Blick unterscheidbar.

## Suche

Die Suchleiste auf der Startseite durchsucht je nach gewählter Quelle:

- **AniWorld** — Anime-Suche über die aniworld.to-API
- **serienstream.to** — Seriensuche über serienstream.to
- **FilmPalast** — Filmsuche über die Autocomplete-API; Treffer-URLs werden automatisch validiert (auch bei Umlauten im Titel)
- **MegaKino** — Film- & Seriensuche über die megakino.to-JSON-API
- **hanime** — Erwachsenen-Suche (18+); wird nur abgefragt, wenn die Quelle aktiviert ist

## Sprachen & Provider bei der Auswahl

| Key | aniworld.to | serienstream.to |
|---|---|---|
| 1 | German Dub | German Dub |
| 2 | English Sub | English Dub |
| 3 | German Sub | English Dub (German Sub) |
| 4 | English Dub | — |

Als Provider stehen die aktiven Hoster zur Wahl (aktuell VOE, Vidmoly, Vidoza, VeeV) — die App prüft beim Start automatisch, welche Extraktoren funktionsfähig sind.

## Statistiken

Die Statistikseite (`/stats`) bündelt Download-, Queue- und Sync-Kennzahlen — abgeschlossene Downloads, Episoden, Filme, Fehlschläge, letzte 24 h, Ø-Dauer und Ø-Geschwindigkeit (Klick auf die Geschwindigkeits-Karte zeigt Details pro Download) sowie eine Aufschlüsselung nach Queue-Status, Quelle und Sprache.

### Kategorie „Media“ (optional)

Ist **Medien-Statistik** in den [Einstellungen → Allgemein](Konfiguration-DE) aktiviert, erscheint eine zusätzliche Kategorie **Media**, deren Daten aus der [Bibliothek](Bibliothek-DE) stammen und vom dortigen Datei-Watcher aktuell gehalten werden:

- **Filme (Gesamt)**, **Serien (Gesamt)**, **Serien (Vollständig)**, **Serien (Unvollständig)**, **Episodenzahl** und **Duplikate**.
- **Serien (Unvollständig)** ist anklickbar und öffnet ein Modal mit allen Serien, die Lücken haben — fehlende Episoden innerhalb einer Staffel oder eine fehlende Staffel — samt Speicherort und den fehlenden Stellen (z. B. `S1E3, S2`).
- **Duplikate** ist anklickbar und öffnet ein Modal mit Medien, die mehrfach mit derselben Identität vorhanden sind — gleicher Serien-/Filmtitel, gleiche Staffel und Episode (und im Sprachtrennungs-Modus dieselbe Sprache) — aber mit unterschiedlichen Dateien. Häufigster Fall ist dieselbe Episode in zwei Auflösungen (z. B. 480p und 720p): Auflösung und Codec sind bewusst **nicht** Teil des Abgleichs, sodass genau unterschiedliche Qualität auffällt. Filme werden über den Dateinamen abgeglichen, damit verschiedene Filme in einem Ordner nicht zusammengefasst werden. Zu jedem Duplikat zeigt das Modal Auflösung, Codec und den vollständigen Dateipfad jeder Kopie, damit du die nicht gewünschten Versionen finden und entfernen kannst.

Die Vollständigkeit wird rein aus der lokalen Mediathek über Nummern-Lücken ermittelt; eine Serie, der nur die neuesten, noch nicht erschienenen/geladenen Episoden fehlen (ohne Lücke), gilt als vollständig.

## Favoriten

Die **Favoriten**-Seite (`/favourites`) enthält deine **benutzerbezogenen Serien-Lesezeichen**. Füge eine Serie über die Serienseite zu den Favoriten hinzu; jeder Benutzer hat seine eigene Liste. Praktisch als schnelle Merkliste für Serien, die du verfolgst oder beginnen möchtest.

## Wiedergabe & Streaming

Anime und Serien lassen sich direkt im Browser ansehen — entweder aus einer **heruntergeladenen** Datei ([Bibliothek](Bibliothek-DE)) oder **direkt vom Provider gestreamt**, ohne herunterzuladen.

![Screenshot: In-Browser-Player](assets/player-streaming.png)

### Direkt-Streaming (ohne Download abspielen)

Jede Episode in der Such-/Serienansicht hat einen **Play-Button (▶)**. Ein Klick streamt die Episode sofort:

1. Die App löst den Provider-Stream auf und leitet bei HLS-Quellen die **native Playlist/Segmente des Providers** durch den Server (nur mit den nötigen Headern) — kein FFmpeg, kein Re-Encode, flüssige Wiedergabe und sofortiges Springen.
2. Ist die Quelle kein HLS, greift automatisch ein server-seitiger **HLS-Transcode** (FFmpeg) als Fallback.
3. **Sprache und Provider** sind live über eine kleine Leiste im Player umschaltbar; der Stream wird neu aufgelöst und an der aktuellen Position fortgesetzt.

### Resume pro Benutzer

Die Abspielposition wird **pro Benutzer** gespeichert. Beim erneuten Öffnen eines teilweise gesehenen Titels (heruntergeladen oder gestreamt) erscheint **Fortsetzen** (an der gespeicherten Zeit) oder **Von vorne**.

### Gemeinsam ansehen (Syncplay)

Der Player hat einen **Gemeinsam-ansehen**-Button, der einem [Syncplay](https://syncplay.pl)-Raum beitritt. Play/Pause/Springen werden mit allen anderen im Raum synchronisiert — auch mit Nutzern der **Syncplay-Desktop-App** mit mpv/VLC, da der Server das echte Syncplay-Protokoll spricht. Der Syncplay-Server wird unter [Einstellungen → Syncplay](Konfiguration-DE#syncplay) konfiguriert.

### Web-Konsole

Admins können unter [Einstellungen → Allgemein](Konfiguration-DE#web-konsole) eine schreibgeschützte **Web-Konsole** aktivieren, die die Live-Ausgabe der App/FFmpeg direkt im Browser spiegelt — praktisch zur Diagnose eines Streams oder Downloads ohne Shell-Zugriff.

## Weitere UI-Funktionen

- **Update-Hinweis:** Die App prüft alle 24 h auf neue Versionen (GitHub-Releases bzw. `models`-Branch bei Dev-Installationen) und zeigt einen Badge in der Sidebar.
- **Versionsanzeige:** Unten in der Sidebar (`vX.Y.Z`, bei Dev-Installation mit Commit-Hash).
- **Hell/Dunkel-Theme** und responsives Layout für Mobilgeräte.
- **Prefetch:** Ein Hintergrund-Worker wärmt alle 15 Minuten Browse-Listen, Poster und TMDB-Daten vor, damit die Startseite sofort lädt.
- **Dev-Infos:** Beiträge in der Dev-Infos-Ansicht lassen sich einzeln als gelesen markieren; der Sidebar-Badge zeigt die Anzahl ungelesener Beiträge und aktualisiert sich sofort. Der Gelesen-Status gilt instanzweit, nicht pro Benutzer.
