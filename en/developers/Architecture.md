# Architecture

> 🌐 **English** · [Deutsch](Architektur-DE)

## Project layout

```
src/mediaforge/
├── __main__.py / entry.py     # Entry point: always launches the WebUI
├── arguments.py               # CLI flags (-wP, -wH, -wN, -d)
├── config.py                  # Global config, HTTP session, language/URL patterns
├── env.py                     # Legacy .env merge (only if the file exists)
├── logger.py                  # Logging setup
├── autodeps.py                # Auto-download of dependencies (Chromium, mpv, …)
├── providers.py               # Source registry (AniWorld, SerienStream, FilmPalast, MegaKino, hanime)
├── mirrors.py                 # Per-site domain lists + transparent host failover on egress
├── domain_resolver.py         # Live domain lookup for sites that rotate theirs (MegaKino)
├── search.py                  # Search + browse lists (new/popular anime & series)
├── extractors/
│   └── provider/              # One module per video host (voe.py, vidoza.py, …)
├── models/
│   ├── aniworld_to/           # Series / Season / Episode for aniworld.to
│   ├── s_to/                  # Series / Season / Episode for serienstream.to
│   ├── filmpalast_to/         # Episode (movie) for filmpalast.to
│   ├── megakino_to/           # Series / Season / Episode + Movie for megakino
│   ├── hanime_tv/             # Series / Season / Episode for hanime.tv (browser-based)
│   ├── direct_link/           # Direct Link: probe, resolver, browser sniffing
│   └── common/                # Download logic: yt-dlp + FFmpeg, progress
├── playwright/
│   └── captcha.py             # Captcha detection & interactive solving (Patchright Chromium)
├── anime4k/                   # Upscaling (mpv/libplacebo) + bundled GLSL shaders
└── web/
    ├── app.py                 # Flask app: all routes, workers, create_app()
    ├── auth.py                # Login, setup, OIDC, user management, rate limit
    ├── db/                    # SQLite access, split by domain (see Database)
    ├── dbmigrate.py           # Versioned schema migrations + database snapshots
    ├── audit.py               # Append-only audit log in its own audit.db
    ├── groups.py              # Permission sets + library scoping
    ├── rules.py               # Conditional download handling
    ├── langprofiles.py        # Per-title language fallback chains
    ├── maintenance.py         # Time-of-day worker limits
    ├── worker_registry.py     # Worker heartbeats
    ├── error_explain.py       # Raw failure -> cause + next step
    ├── diagnostics.py         # Scrubbed support bundle
    ├── settings_profile.py    # Secret-free, shareable settings export
    ├── notifications.py       # Web Push, Telegram, Discord, Pushover, ntfy, WhatsApp
    ├── transcoder.py          # HLS live transcoding for the browser player
    ├── library_watcher.py     # watchdog-based library monitoring
    ├── library_aliases.py     # TMDB-resolved alternative names per library folder
    ├── templates/             # Jinja2 templates (one file per page)
    ├── static/                # CSS/JS (one CSS/JS file per page) + PWA assets
    └── translations/          # Flask-Babel (de)
```

## Startup flow

1. `mediaforge` → `entry.mediaforge()`: terminal title, `ensure_patchright_chromium()` (downloads Chromium if needed), argument parsing.
2. `start_web_ui()` → `create_app()`:
   - Database initialisation (all tables, migrations)
   - Setup token generation if no admin exists
   - One-time `.env` → DB migration, then sync of all DB settings into `os.environ`
   - DNS patch according to the stored setting
   - Start of the background workers (see below)
3. Production server: **Waitress** (16 threads) with clean signal handling (Ctrl+C kills running FFmpeg/Chromium subprocesses); Flask dev server in debug mode.

## Background workers (daemon threads)

| Worker | Task | Cadence |
|---|---|---|
| Queue worker | Process downloads sequentially (with watchdog) | poll 3 s |
| AutoSync worker | Run due sync jobs | poll 10 s |
| Upscale worker | Process Anime4K jobs | poll 4 s |
| Encoding worker | Process re-encode jobs; hands the not-yet-processed files over to the upscale queue when an item dies | poll 4 s |
| Browse prefetch | Warm browse lists, posters and TMDB data | every 15 min |
| Update checker | Check GitHub releases / models branch | every 24 h |
| Auto-update | Run the self-update at the configured weekday/time, if enabled | poll 30 s |
| MediaScan scheduler | Reload Plex/Jellyfin inventory | every 24 h |
| TMDB keyword sync | Download keyword export for advanced search | checked hourly |
| TMDB cache eviction | Delete expired TMDB / provider / browse cache entries | hourly |
| Image cache cleanup | Drop stale entries from the image-proxy cache; the converted-eBook cache rides along on the same loop | every 24 h |
| Transcoder cleanup | End idle HLS sessions, sweep orphaned session directories (started on import of `transcoder.py`) | every 60 s |
| UpTime monitor | Probe the configured sites and write heartbeats for the UpTime dashboard | `uptime_interval` setting, default 300 s |
| devInfos monitor | Poll the devInfos server for new posts (idles until a server URL is set) | every 300 s |
| Telemetry client | Send queued telemetry events; nothing leaves the machine without consent | queue-driven |
| Calendar watcher | Cache TMDB schedule data for AutoSync/Seerr/Library titles (bilingual) into `calendar_media`/`calendar_episodes` | poll 10 s, 1 title/cycle |
| Library watcher | Filesystem events → partial rescans of the affected title folders | event-driven |
| Library auto-rescan | Rescan locations whose cache has aged past the rescan interval — covers what the watcher cannot (changes while MediaForge was down, network shares) | check every 15 min |

### Library watcher vs. statistics

Both used to hang off the same reaction: every filesystem event triggered a
full re-walk of the library root (`iterdir` + `rglob` + `stat` over every
file), and the statistics were recomputed from scratch right after. On a large
library that kept the disk busy after every single finished download.

The two reactions are now separated:

* **Library** — `_lib_apply_partial()` derives the affected title folder from
  each changed path, re-reads only that folder (`_lib_scan_base(..., only_folder=…)`,
  or `only_loose=True` for movie files sitting directly in the root) and
  replaces just those entries in the cache. Folders that vanished are dropped.
  A full scan is only used as a fallback — when a path cannot be attributed to
  the root, when language separation is active, or when there is no usable
  cache yet.
* **Statistics** — `_media_results()` is computed lazily when a statistics page
  is opened, and at most once per minute (`_MEDIA_MEMO_MIN_INTERVAL`). While an
  active library keeps changing, the previous result is served instead of
  recomputing on every request.

All workers are started idempotently via `_ensure_*` functions; in Flask debug mode only in the reloader child process (prevents duplicate downloads).

## Settings system

Three layers, merged by `create_app()` at startup:

1. **DB (`app_settings`)** — the authoritative source, written by the UI (sensitive keys encrypted, see [Database](Database)).
2. **`os.environ`** — populated from the DB at startup (`_sync_db_settings_to_env`); lets older code use `os.environ.get("MEDIAFORGE_*")` everywhere.
3. **Legacy `.env`** — only imported once (`_migrate_dotenv_to_db`, guarded by the `env_migrated` flag).

## HTTP layer

- **niquests** with a thread-local session pool (`GLOBAL_SESSION`), default DNS via DoH (Google), switchable per setting (`rebuild_global_session`).
- **Domain failover** (`mirrors.py`): every request for a known source site is rewritten to whichever of that site's domains is currently healthy, and the winner is remembered for 10 minutes. Non-site URLs (TMDB, hosters, DoH) pass through untouched. Only `GLOBAL_SESSION` is wired to this — a bare `niquests` session never sees a mirror.
- **Rotating domains** (`domain_resolver.py`): sites that mint a new domain instead of switching between known ones (MegaKino) have theirs looked up from `https://mediaforge.softarchiv.com/domains.json`, cached in memory, persisted in `app_settings`, and refreshed in the background. The answer becomes that site's canonical host in `mirrors.py`; the shipped domains stay behind it, so stored URLs keep resolving. Reads never block and never fetch — `resolved_host()` runs inside `_load_mirrors()`, i.e. on the egress path. Opt-in per site (`RESOLVABLE_SITES`), validated before use, off with `MEDIAFORGE_NO_DOMAIN_LOOKUP=1`.
- **curl_cffi** (Chrome impersonation) as fallback/complement when resolving host redirects (Cloudflare bypass).
- Availability detection: `is_source_unavailable()` recognises 404/410/451 plus typical "video removed" markers in the HTML.

## Security (web layer)

- Auth decorator wrapping: all routes except auth/static/v1 API automatically get `login_required`; a defined list (`_admin_only`) gets `admin_required`.
- CSRF: forms via Flask-WTF; JSON APIs are exempt but `Content-Type: application/json` is enforced for POST/PUT/DELETE.
- SSRF protection: user-configured server URLs (Jellyfin/Plex/Seerr) are validated against cloud metadata endpoints and link-local networks.
- Security headers incl. CSP on every response.

## Third-party extension points

`register_thirdparty` (`web/thirdparties/registry.py`) registers the module
itself — menu entry, settings card, dashboard widget, enable toggle. Around it
sit the registries that extend individual parts of the app, each keyed by the
module's own `item_id` so `unregister_module()` cleans them up automatically
on disable/uninstall:

| Registry function | Where | Adds |
|---|---|---|
| `register_thirdparty` | `web/thirdparties/registry.py` | The module itself: menu entry, settings card, dashboard widget, `extra_settings` fields, enable toggle. The card lands on **Module Manager → Module Settings**; only `settings_host="notifications"`/`"monitoring"` additionally get a tab of their own on those pages. Integrations → Third Party is core-only and renders no module cards |
| `register_provider` | `providers.py` | A new content source's URL patterns + scraper classes, checked by `resolve_provider()` after every built-in site |
| `register_search_source` | `search.py` | The search-bar/`/api/search` handler for a new content source's `site` id. Optional `media_types=` declares films/series/adult so a lookup that already knows what it wants (the Seerr "find streams" search) can skip the source; built-in equivalents live in `web/source_policy.py` |
| `register_home_feed_source` | `home_feed.py` | Discovery rows + a filter entry for a new content source on the new home page's Discover tab (`/api/home-feed`) |
| `register_home_panel` | `home_panels.py` | A button in the home page's panel bar, with its own panel and an optional count badge |
| `register_hoster` | `extractors/__init__.py` | A new video hoster, the external-module equivalent of a file in `extractors/provider/` |
| `register_site_mirrors` | `mirrors.py` | A domain fallback/mirror list for a content source, plus the Settings → Sources mirror-editing card for it, automatically. Read the primary host back with `mirrors.canonical_host(site_id)` (what URLs are written with now) rather than a constant; `mirrors.shipped_canonical_host(site_id)` is the registered one. They differ only for a site whose domain is resolved remotely by `domain_resolver.py` — core-only and opt-in, so never for a module's own site |
| `register_cineinfo_source` | `web/cineinfo/registry.py` | A metadata source next to TMDB |
| `register_subtitle_source` | `subtitle_sources.py` | An external subtitle source in the download path, next to the built-in OpenSubtitles lookup |
| `register_monitor_site` | `web/uptime_monitor.py` | An UpTime dashboard card + heartbeat tracking for a content source |
| `register_notification_channel` | `web/thirdparties/registry.py` | A new notification channel next to Telegram/Pushover/Discord/ntfy, fired from `web/notifications.py`'s `notify_all()` |
| `register_event_hook` | `web/thirdparties/registry.py` | A reaction to a lifecycle event (`on_completed`, `on_errors`, `on_autosync`, ...), fired from the same place |
| `register_background_worker` | `web/thirdparties/registry.py` | A worker thread started and stopped with the module (and restarted when its settings change) |
| `register_backup_category` | `web/backup.py` | The module's own tables in the Full/Selective backup |
| `register_sensitive_keys` | `web/db/settings.py` | Settings keys that are encrypted at rest |
| `register_ui_pref_key` | `web/db/ui_prefs.py` | A per-user UI preference stored on the account (`user_ui_prefs`), saved through `/api/user/preferences` and rendered into every page as `window._USER_PREFS` — the same mechanism as the core theme/dark-light/accent settings |

`register_restart_handler` (`web/restart.py`) also exists but is **not** part of
this API: it is core-internal and only called by `web/app.py`.

The full reference with a runnable example per entry point lives in
[Module API](Module-API) and in `.examples/thirdparties/README.md`.

## Data flow of a download

```
UI (/api/download) ──> download_queue (SQLite)
                            │ claim_next_queued()
                            ▼
                      queue worker
                            │ resolve_provider(url) → episode class
                            ▼
                  episode.download()
                   │ provider_data → extractor (e.g. VOE) → direct link
                   │ captcha if needed (playwright/captcha.py, interactive via UI)
                   ▼
              yt-dlp + FFmpeg → .mkv according to naming template
                            │
                            ▼
   status (completed/partial/failed) → notifications → Plex/Jellyfin refresh
                                          → optional upscale queue
```
