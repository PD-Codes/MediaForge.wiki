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
| **Abbrechen** | Bricht den laufenden Auftrag ab (killt den aktiven Subprozess sofort) |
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

## Speicherplatz-Prüfung

Vor jedem Auftrag prüft der Worker den freien Platz am Zielpfad. Unterschreitet er das konfigurierte Minimum (`notif_disk_space_min_gb`, Standard 5 GB, `0` = deaktiviert), wird eine Warnung verschickt (max. 1×/Stunde) — der Download startet trotzdem.

## Statistiken

Pro Auftrag werden Durchschnittsgeschwindigkeit (MB/s) und Gesamtgröße erfasst; aggregierte Werte gibt es auf der Statistik-Seite (`/stats`).
