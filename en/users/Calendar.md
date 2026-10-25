# Calendar

> 🌐 **English** · [Deutsch](Kalender-DE)

The Calendar (`/calendar`) shows **upcoming episode air dates and movie releases** for the titles you care about, based on TMDB metadata. It is an optional view that is enabled via [CineInfo](Integrations#cineinfo-tmdb) and powered by a background **watcher** that caches the schedule data locally.

![Screenshot: Calendar page](assets/kalender.png)

## Requirements

- A **TMDB API key** must be configured under [Integrations → CineInfo](Integrations#cineinfo-tmdb). Without a key the calendar shows a corresponding hint.
- The calendar must be enabled (see below). The sidebar entry **Calendar** only appears when it is on.

## Enabling & options

All options live under **Integrations → CineInfo**, directly below the *Advanced TMDB Search* toggle:

| Option | Setting key | Description |
|---|---|---|
| **Calendar View** | `cineinfo_calendar` | Master switch. Shows the **Calendar** entry in the sidebar (placed right after *Advanced Search*, or after *Upscaling* when Advanced Search is off). |
| **↳ Show Seerr requests in calendar** | `cineinfo_calendar_seerr` | Overlays your open Seerr requests. Only changeable when the calendar is on **and** a [Seerr](Integrations#overseerr--jellyseerr-seerr) integration is configured. |
| **↳ Show MediaScan series in calendar** | `cineinfo_calendar_mediathek` | Overlays series found by [MediaScan](Integrations#mediascan-inventory-matching) — i.e. the inventory comparison against Jellyfin/Plex. Stays empty without that integration. Only changeable when the calendar is on. |
| **↳ Show your own library in calendar** | `cineinfo_calendar_library` | Overlays the series in your own MediaForge library (the [Library](Library) scan), and tracks their upcoming episodes. Needs no Jellyfin/Plex. Only changeable when the calendar is on. |
| **↳ Calendar refresh interval** | `cineinfo_calendar_refresh_interval` | How often already-cached titles are refreshed from TMDB (8 / 12 / 16 / 24 hours, default 24). |

The overlays are independent of each other: Seerr works whether or not either library overlay is enabled, and vice versa.

> **MediaScan vs. your own library.** Two different things with similar names. *MediaScan* is the inventory comparison against **Jellyfin/Plex** and reads the `mediascan_cache` table — without that integration it has nothing to offer. *Your own library* is what MediaForge itself has on disk (`library_cache`, filled by the library watcher). Those rows carry no TMDB id, only the folder name, so the titles are matched against TMDB in the background first — see [The watcher](#the-watcher-background-caching).

## Views & layout

The toolbar offers a search box, three independent toggles and the navigation:

- **Range:** **Month**, **Week** or **Agenda**.
  - **Agenda** is a single continuous list of every upcoming day that actually has entries, starting today. It does not page, so previous / **Today** / next are disabled while it is active. Each day header carries a relative label (*Today*, *Tomorrow*, *in 3 days*, *in 2 weeks*).
- **Media type:** **All**, **Series** or **Movies**.
- **Layout:** **Grid** (poster tiles) or **List** (compact rows).
- **Search:** free-text filter over the title and the episode name; it applies to all three ranges.
- **Navigation:** previous / **Today** / next, with the current period label. In month view, days with more entries than fit show a **“+N more”** chip that opens a popover.

Range, layout and media type are remembered in your browser (`localStorage`). When search or filters leave nothing to show, the empty state says so and offers a **Reset filters** button — that is a different message from "nothing is scheduled".

The calendar is fully responsive: on narrow screens the month grid condenses and the toolbar wraps.

## Entry details

Clicking any entry — a pill in the month grid, a row or tile in week/agenda view, or a line in the day popover — opens a **detail modal** with the poster, the air date, the episode number and name, the TMDB synopsis and metadata chips (rating, season count, runtime, genres, status). A **Search streams** button runs the cross-provider search **without leaving the page** — over **every enabled source**, in your own source order and including sources a module registers, rather than the four hardcoded sites it used to query: the results appear in the same modal the search page and the [Seerr](Integrations#overseerr--jellyseerr-seerr) page use, and picking a hit opens the usual series view with its seasons and episodes — so "the next episode airs Thursday" and "get me that episode" are one flow.

The modal is the shared `mf_detail_modal` component, so third-party modules can embed the same view — see the Modules documentation.

## Sources

An entry can come from up to five sources, shown with a small coloured tag:

| Source | Where it comes from | Shown on |
|---|---|---|
| **AutoSync** | Enabled [AutoSync](AutoSync) jobs (resolved to a TMDB series) | Air dates of the currently airing season |
| **Seerr** | Open/approved [Seerr](Integrations#overseerr--jellyseerr-seerr) requests | Series → upcoming episode dates · Movies → release date |
| **MediaScan** | Series from the [MediaScan](Integrations#mediascan-inventory-matching) cache (Jellyfin/Plex comparison) | Air dates of the currently airing season |
| **Library** | Series folders in your own [Library](Library), matched to TMDB by name | Air dates of the currently airing season |
| **Crunchyroll** | Weekly [Crunchyroll](Integrations#crunchyroll) simulcast schedule and your Crunchyroll watchlist | Concrete release dates (best effort); watchlist entries are highlighted |

Filter chips above the grid let you toggle each source on/off; a **Watchlist only** chip narrows the Crunchyroll entries to titles on your watchlist. Your selection is remembered.

Only **dated** entries are shown. Series that have ended (no upcoming episodes) and movies whose release lies in the past (visible only when you navigate to that month) won't appear in the default view — that is expected, not a bug.

## Calendar subscription (iCal / ICS)

The **Subscribe** button in the page header hands you a personal feed URL that any calendar app supporting iCal subscriptions can poll — Google Calendar, Apple Calendar, Thunderbird, DAVx5 and so on:

```
https://<your-mediaforge>/api/calendar/feed.ics?token=<your-token>
```

- The feed contains the same entries as the page (same sources, same per-user AutoSync scope), as **all-day events** — air dates carry no time of day. Series air dates are the ones TMDB lists for the show; **movie** dates follow the region configured under CineInfo and prefer the release you can actually watch (digital, then theatrical, then TV or disc) rather than a festival premiere.
- Each event has a **stable UID**, so refreshing the feed updates entries in place instead of duplicating them. The feed advertises a 6-hour refresh interval and covers the last 30 days plus everything upcoming.
- Calendar clients send no cookies, so the **token in the URL is the only authentication**. Treat the URL like a password: anyone who has it can read your calendar. **Generate new URL** in the same dialog rotates the token and makes the previous URL stop working immediately.
- The feed only works while your MediaForge instance is reachable from wherever the calendar app runs. For a LAN-only instance, Google Calendar (which polls from Google's servers) cannot reach it — a locally running client such as Thunderbird can.

## The watcher (background caching)

To stay fast and gentle on the TMDB rate limit, the calendar does **not** fetch from TMDB on every page load. A background **watcher** thread keeps a local cache (`calendar_media` / `calendar_episodes` tables) up to date:

- It runs while the calendar is enabled and a TMDB key is set, checking every 10 seconds.
- **Priority targets** (AutoSync jobs + Seerr requests) go first. Each cycle drains a batch of up to 25 titles that are missing from the cache, priority ones at the front and **MediaScan** / **Library** series behind them — so a large library never delays your AutoSync entries, it fills in after them. The ~15-minute idle rule is a different thing: **refreshing** titles that are *already* cached only starts once nothing is missing any more.
- **Library titles are resolved gradually.** A folder name is not a TMDB id, so each series in your own library needs one title lookup (the same goes for MediaScan series that came without a TMDB id). The watcher does at most **10 of those per cycle**, and the page itself does **none** — it only shows what has already been resolved. A large library therefore fills in over a few minutes after you enable the option, instead of stalling the page or burning the TMDB rate limit that AutoSync needs. Names TMDB does not recognise are remembered as misses and not retried for 24 hours.
- New titles missing from the cache are added one at a time (rate-limit friendly); existing entries are refreshed according to the **refresh interval**.
- Data is cached **bilingually** (German + English), so the calendar shows titles and episode names in your current UI language without re-fetching.
- **Seerr requests are also synced on demand** inside the page request itself — so they appear immediately even if the watcher hasn't reached them yet (or isn't running).

### Status indicator

The page header shows a small **watcher status**:

- A green dot — *Watcher active*; grey — *Watcher inactive*.
- A **Scanning…** badge while the watcher is currently fetching a title.

When the calendar is still empty during the very first population, a reassuring note is shown: *“The first synchronization may take a while — your calendar is being filled in the background.”* If the calendar is empty but Seerr is active with open requests that simply have no dated entries, a separate hint clarifies that this is expected.

## See also

- [Integrations](Integrations) — TMDB/CineInfo, Seerr and MediaScan setup
- [AutoSync](AutoSync) — the main source of calendar entries
- [Web UI](Web-UI) — navigation overview
- [Modules](Modules) — embedding the shared detail modal in your own module
