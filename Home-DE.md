# MediaForge — Wiki

> 🌐 [English](Home) · **Deutsch**

**Version 1.2.3** · Python ≥ 3.9 · Windows / macOS / Linux / Docker · WebUI-only

MediaForge ist ein WebUI-basiertes Tool zum Herunterladen von Anime, Serien und Filmen von [aniworld.to](https://aniworld.to), [serienstream.to](https://serienstream.to), [filmpalast.to](https://filmpalast.to), [megakino.to](https://megakino.to), [filmo.to](https://filmo.to), [9anime.or.at](https://9anime.or.at) und [aniwaves.ru](https://aniwaves.ru) (beide nur Englisch und standardmäßig aus) sowie [hanime.tv](https://hanime.tv) (18+, standardmäßig aus). Das Projekt ist ein Fork des ursprünglichen AniWorld-Downloaders und wird von TheMRX13 und Domekologe aktiv weiterentwickelt. Die CLI wurde vollständig entfernt — der Befehl `mediaforge` startet direkt die Weboberfläche.

![Screenshot: WebUI Startseite](https://cdn.domekologe.eu/d6c3daa9-2e80-4cdb-8191-5c700b811e2e/9f2fee2a-6b6c-43dd-986c-be2433542317/037e0d0b-d961-44d7-994d-d48c91e05f11.png)

---

## Schnellstart

```bash
pip install mediaforge
mediaforge
```

Danach öffnet sich `http://localhost:8080` — beim ersten Start wird ein Setup-Token im Terminal angezeigt, mit dem das Admin-Konto angelegt wird. Details: [Installation](Installation-DE) → [Erste Schritte](Erste-Schritte-DE).

> **Kommst du von AniWorld Downloader?** Deine vorhandenen Daten in `~/.aniworld` (Einstellungen, Download-Verlauf, Benutzer, Watchlist, Browser-Profil) werden beim ersten Start automatisch in das neue Verzeichnis `~/.mediaforge` übernommen — es geht nichts verloren. Details: [Umzug von AniWorld](Migration-DE).

---

## Benutzer-Dokumentation

| Seite | Inhalt |
|---|---|
| [Installation](Installation-DE) | Voraussetzungen, pip, Dev-Install, Start-Parameter |
| [Erste Schritte](Erste-Schritte-DE) | Setup-Token, Admin-Konto, erster Download |
| [Konfiguration](Konfiguration-DE) | Alle Einstellungen (DB-basiert, kein `.env` mehr) |
| [Web-UI](Web-UI-DE) | Alle Seiten und Funktionen der Oberfläche |
| [Download-System](Download-System-DE) | Queue, Status, Watchdog, Captcha, Namensvorlage |
| [Download-Verlauf](Download-Verlauf-DE) | Durchsuchbares Episoden-Protokoll mit Start-/Endzeit und Details |
| [AutoSync](AutoSync-DE) | Serien automatisch aktuell halten |
| [Kalender](Kalender-DE) | Kommende Ausstrahlungstermine & Releases (TMDB) für AutoSync, Seerr & Mediathek |
| [Bibliothek](Bibliothek-DE) | Lokale Dateiverwaltung, Player & Streaming |
| [Authentifizierung](Authentifizierung-DE) | Benutzer, Rollen, OIDC SSO, Sicherheit |
| [Benachrichtigungen](Benachrichtigungen-DE) | Telegram, Discord, Web Push, Pushover, ntfy, WhatsApp |
| [Integrationen](Integrationen-DE) | Jellyfin, Plex, Overseerr/Jellyseerr, MediaScan, CineInfo |
| [SyncPlay](SyncPlay-DE) | Filme & Serien gemeinsam perfekt synchron schauen; Räume, Chat, Moderation, Auto-Next |
| [Anime4K-Upscaling](Anime4K-Upscaling-DE) | KI-Upscaling mit Anime4K-Shadern |
| [Encoding](Encoding-DE) | Video-Reencoding beim Download (H.264/H.265, HW-Beschleunigung, Encoding-Queue) |
| [Module](Module-DE) | Modul-Manager & Module Store: Erweiterungen installieren, Vertrauensstufen, Abhängigkeiten, Modul-Einstellungen |
| [Backup](Backup-DE) | Vollständiges & selektives Backup/Restore (`.mfbackup`), verschlüsselte Secrets |
| [Betrieb](Betrieb-DE) | Worker-Zustände, Schema-Migrationen, Datenbank-Snapshots & Rollback, Ruhezeiten, Diagnose |
| [Audit-Log](Audit-Log-DE) | Nur anhängbares, hash-verkettetes Protokoll: wer wann was geändert hat |
| [Regeln & Sprachen](Regeln-und-Sprachen-DE) | Bedingte Behandlung pro Titel/Anbieter, Sprachprofile pro Titel |
| [Docker](Docker-DE) | Container-Deployment mit Compose |

## Entwickler-Dokumentation

| Seite | Inhalt |
|---|---|
| [Architektur](Architektur-DE) | Projektstruktur, Startablauf, Hintergrund-Worker |
| [API-Referenz](API-Referenz-DE) | Externe REST-API (v1) und interne Endpoints |
| [Extraktoren](Extraktoren-DE) | Video-Hoster-Extraktoren, neue hinzufügen |
| [Datenmodelle](Datenmodelle-DE) | Series-/Season-/Episode-Klassen, Provider-Auflösung |
| [Datenbank](Datenbank-DE) | SQLite-Schema, verschlüsselte Settings |

---

## Unterstützte Quellen

| Quelle | Inhalte | URL-Schema |
|---|---|---|
| aniworld.to | Anime (Dub + Sub) | `/anime/stream/<slug>` |
| serienstream.to | Serien | `/serie/<slug>` |
| filmpalast.to | Filme | `/stream/<slug>` |
| megakino.to | Filme & Serien | `/watch/<slug>/<id>` |
| filmo.to | Filme (mehrsprachig) | `/movies/<slug>` |
| 9anime.or.at | Anime-Serien, nur Englisch (standardmäßig aus) | `/anime/<slug>` |
| aniwaves.ru | Anime-Serien, nur Englisch (standardmäßig aus) | `/watch/<slug>-<id>` |
| hanime.tv | Erwachsene / 18+ (Hentai) | `/videos/hentai/<slug>` |

## Sprachen & Provider

**Sprachen (aniworld.to):** German Dub · English Sub · German Sub · English Dub
**Sprachen (serienstream.to):** German Dub · English Dub · English Dub (German Sub)
**Aktive Hoster:** VOE · Vidoza · Vidmoly · Vidara · VeeV · Vidavaca (hanime nutzt einen eigenen HLS-Stream)

## Links

- GitHub: https://github.com/PD-Codes/MediaForge
- PyPI: https://pypi.org/project/mediaforge/
- Docker-Image: `ghcr.io/pd-codes/mediaforge:latest`
- Discord: https://discord.gg/TGaZ9hFFhC
