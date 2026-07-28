# Library

> 🌐 **English** · [Deutsch](Bibliothek-DE)

The library (`/library`) shows all downloaded series and movies from the download path and all custom paths — as a single, searchable list of titles (season/episode detail lives inside each title), including file sizes.

![Screenshot: library](assets/bibliothek-uebersicht.png)

## Browsing

- **Grid or list view** — toggle in the toolbar; both show the same data. The choice is stored **on your account**, together with the results-per-page setting, so the layout you pick follows you to every browser and device instead of resetting to the poster grid on each visit.
- Every title carries a **Series/Movie** pill and, if you have more than one library path (custom path), a small **volume tag** showing which one it came from — titles from every path/language folder are listed together instead of being grouped into separate sections. On a phone the tag keeps its label in list view and in the expanded header; only in the poster grid, where there is no room for it, does it shrink to its icon.
- A **"New"** ribbon marks titles added to disk in the last two weeks.
- Click a card or row to expand its seasons/episodes **inline**, directly underneath it — clicking again (or the close button) collapses it. Only one title is open at a time.
- **Filter** by all/series/movies and **sort** by name/size/episode count, in either view.
- **Pagination** — the list is paged (10/20/50/100 titles per page, your choice, remembered for next time); changing the filter, sort, search or page size takes you back to page 1.

## Automatic refresh

- On startup the library is fully scanned once and cached in the DB.
- A **file watcher** (watchdog) monitors all library paths and automatically rescans only the affected folder on changes.
- A manual **refresh** can be triggered from the UI at any time.
- With language separation enabled, each title's volume tag reflects its language folder as well.

## File management (admin only)

| Action | Description |
|---|---|
| **Rename** | Rename series folders and files according to the naming template |
| **Move** | Move titles between library paths — with progress display (copied bytes / total) |
| **Delete** | Delete episodes, seasons or entire titles |
| **Media info** | Technical details via ffprobe: codec, resolution, audio/subtitle tracks, duration, bitrate |

## In-browser player (live transcode)

Every file can be played directly in the browser:

1. When playback starts, the app probes the file via ffprobe and starts an **HLS transcode session** (FFmpeg).
2. The best available H.264 encoder is chosen automatically — hardware (NVENC, VAAPI, VideoToolbox) before software (libx264). The [Encoding](Encoding) page shows the detection and lets you reset it.
3. The player supports seeking (the session restarts at the requested position).
4. **Progress saving (per user):** the playback position is stored **per user and file**. When you reopen a partly-watched file a dialog offers **Resume** (at the saved position) or **Start over**. A "continue watching" pill in the library shows the percentage.

For security, only files inside the configured library paths can be streamed; stream URLs are token-based and restricted to the app's own origin.

> Besides playing **downloaded** files, episodes can also be **streamed directly** from the provider without downloading first, and a **Watch Together (Syncplay)** mode synchronises playback with others — see [Web UI → Playback & streaming](Web-UI#playback--streaming).

## Upscaling from the library

Individual episodes, seasons or entire titles can be sent to the upscale queue straight from the library ([Anime4K Upscaling](Anime4K-Upscaling)).

## Add to Auto-Sync

A series can be added to [AutoSync](AutoSync) directly via the **"Add to Auto-Sync"** action in its menu. Because the library only knows folder names, the app first searches **AniWorld** and **serienstream.to** for the title and only proceeds if it is actually found there. If several sources match, a picker lets you choose which one (each result shows its source site and a match score). The standard AutoSync configuration dialog then opens (language, provider, path, episode filter). Movies are excluded, as AutoSync is episode-based.

## External API

The library inventory is also available via the external REST API (`/api/v1/library`, `/api/v1/library/series`, `/api/v1/library/movies`) — see [API Reference](API-Reference).
