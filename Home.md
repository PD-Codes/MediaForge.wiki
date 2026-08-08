# MediaForge — Wiki

> 🌐 **English** · [Deutsch](Home-DE)

**Version 1.2.3** · Python ≥ 3.9 · Windows / macOS / Linux / Docker · WebUI-only

MediaForge is a WebUI-based tool for downloading anime, series and movies from [aniworld.to](https://aniworld.to), [serienstream.to](https://serienstream.to), [filmpalast.to](https://filmpalast.to), [megakino.to](https://megakino.to), [filmo.to](https://filmo.to), [9anime.or.at](https://9anime.or.at) and [aniwaves.ru](https://aniwaves.ru) (both English-only and off by default) and [hanime.tv](https://hanime.tv) (18+, off by default). The project is a fork of the original AniWorld-Downloader, actively maintained and extended by TheMRX13 and Domekologe. The CLI has been completely removed — the `mediaforge` command launches the web interface directly.

![Screenshot: WebUI landing page](https://cdn.domekologe.eu/d6c3daa9-2e80-4cdb-8191-5c700b811e2e/9f2fee2a-6b6c-43dd-986c-be2433542317/037e0d0b-d961-44d7-994d-d48c91e05f11.png)

---

## Quick Start

```bash
pip install mediaforge
mediaforge
```

The UI opens at `http://localhost:8080` — on first start a setup token is printed to the terminal, which is used to create the admin account. Details: [Installation](Installation) → [Getting Started](Getting-Started).

> **Coming from AniWorld Downloader?** Your existing data in `~/.aniworld` (settings, download history, users, watchlist, browser profile) is imported automatically on first start into the new `~/.mediaforge` directory — nothing gets lost. Details: [Migration from AniWorld](Migration).

---

## User Documentation

| Page | Content |
|---|---|
| [Installation](Installation) | Requirements, pip, dev install, launch flags |
| [Getting Started](Getting-Started) | Setup token, admin account, first download |
| [Configuration](Configuration) | All settings (DB-based, no `.env` anymore) |
| [Web UI](Web-UI) | All pages and features of the interface |
| [Download System](Download-System) | Queue, statuses, watchdog, captcha, naming template |
| [Download History](Download-History) | Searchable per-episode log with start/end time and details |
| [AutoSync](AutoSync) | Keep series up to date automatically |
| [Calendar](Calendar) | Upcoming episode air dates & releases (TMDB) for AutoSync, Seerr & Library |
| [Library](Library) | Local file management, player & streaming |
| [Authentication](Authentication) | Users, roles, OIDC SSO, security |
| [Notifications](Notifications) | Telegram, Discord, Web Push, Pushover, ntfy, WhatsApp |
| [Integrations](Integrations) | Jellyfin, Plex, Overseerr/Jellyseerr, MediaScan, CineInfo |
| [SyncPlay](SyncPlay) | Watch films & series together, perfectly in sync; rooms, chat, moderation, auto-next |
| [Anime4K Upscaling](Anime4K-Upscaling) | AI upscaling with Anime4K shaders |
| [Encoding](Encoding) | Video re-encoding on download (H.264/H.265, HW acceleration, encoding queue) |
| [Modules](Modules) | Module Manager & Module Store: install extensions, trust tiers, dependencies, Module Settings |
| [Backup](Backup) | Full & selective backup/restore (`.mfbackup`), encrypted secrets |
| [Operations](Operations) | Worker states, schema migrations, database snapshots & rollback, quiet hours, diagnostics |
| [Audit Log](Audit-Log) | Append-only, hash-chained record of who changed what and when |
| [Rules & Languages](Rules-and-Languages) | Conditional handling per title/provider, per-title language profiles |
| [Docker](Docker) | Container deployment with Compose |

## Developer Documentation

| Page | Content |
|---|---|
| [Architecture](Architecture) | Project layout, startup flow, background workers |
| [API Reference](API-Reference) | External REST API (v1) and internal endpoints |
| [Extractors](Extractors) | Video host extractors, adding new ones |
| [Data Models](Data-Models) | Series/Season/Episode classes, provider resolution |
| [Database](Database) | SQLite schema, encrypted settings |

---

## Supported Sources

| Source | Content | URL scheme |
|---|---|---|
| aniworld.to | Anime (dub + sub) | `/anime/stream/<slug>` |
| serienstream.to | TV series | `/serie/<slug>` |
| filmpalast.to | Movies | `/stream/<slug>` |
| megakino.to | Movies & series | `/watch/<slug>/<id>` |
| filmo.to | Movies (multi-language) | `/movies/<slug>` |
| 9anime.or.at | Anime series, English only (off by default) | `/anime/<slug>` |
| aniwaves.ru | Anime series, English only (off by default) | `/watch/<slug>-<id>` |
| hanime.tv | Adult / 18+ (hentai) | `/videos/hentai/<slug>` |

## Languages & Providers

**Languages (aniworld.to):** German Dub · English Sub · German Sub · English Dub
**Languages (serienstream.to):** German Dub · English Dub · English Dub (German Sub)
**Active hosts:** VOE · Vidoza · Vidmoly · Vidara · VeeV · Vidavaca · Megaplay (9anime) · EchoVideo (Aniwaves) (hanime uses its own HLS stream)

## Links

- GitHub: https://github.com/PD-Codes/MediaForge
- PyPI: https://pypi.org/project/mediaforge/
- Docker image: `ghcr.io/pd-codes/mediaforge:latest`
- Discord: https://discord.gg/TGaZ9hFFhC
