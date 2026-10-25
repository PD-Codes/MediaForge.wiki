# AutoSync

> 🌐 **English** · [Deutsch](AutoSync-DE)

AutoSync keeps series up to date automatically: at a configurable interval the app checks whether new episodes are available online and whether episodes are missing locally — missing ones are queued for [download](Download-System) automatically.

![Screenshot: AutoSync page](assets/autosync-seite.png)

## Creating a job

On the AutoSync page (`/autosync`) you create one job per series with:

| Field | Description |
|---|---|
| Series URL | aniworld.to or serienstream.to series |
| Language | A single language or **All Languages** (downloads every available language; `English Sub` can be excluded globally) |
| Provider | Host used for the downloads |
| Custom path | Optional dedicated download target |
| Enabled | Jobs can be paused individually |
| Episode filter | Optional selection of which seasons/episodes to sync (see below) |
| Movies/specials | Optionally sync the "Movies" collection too — with its own download path |
| Path-unavailable action | `skip` or `hold` (per job, overrides the global setting) |

A job is created from the **search page**: in the series dialog the **"Set up Auto-Sync"** button opens the configuration dialog (language, provider, path, episode filter). The path is prefilled with the folder chosen under *Settings → Auto-Sync → Default Path*; editing an existing job keeps that job's own path. Existing jobs can be changed via **Edit** on the AutoSync page.

You can also create a job straight from the **[Library](Library)**: the **"Add to Auto-Sync"** action on a series first searches AniWorld and serienstream.to for that title — so only titles that actually exist on a site are added. If several sources match, you pick which one to use, then the same configuration dialog opens. See [Add to Auto-Sync](Library#add-to-auto-sync).

The **schedule** (interval or weekly plan) is global for all jobs and is set in [Settings](Configuration) — see [Schedule](#schedule-interval-or-weekly-plan). The worker checks every 10 seconds which jobs are due; changes take effect immediately.

## Episode filter (per job)

By default a job syncs **all** seasons. The filter in the setup/edit dialog lets you control per job exactly what is downloaded. Two modes:

- **Sync everything** — all seasons and episodes, including future ones. No selection needed (the season list is hidden in this mode).
- **Only selected** — the series' seasons are loaded and expandable; per season you click individual episodes as chips to include/exclude. The season checkbox = the whole season incl. future episodes; a partial selection is stored as a range (e.g. `1-12`). Unchecked seasons are not synced, and brand-new seasons stay out until you enable them.

**aniworld vs. serienstream.to:** the selection is based on the series' real season list — you don't need to know the sites' differences. On serienstream.to, specials appear as `Season 0` in the list; on aniworld, movies/OVAs live in a dedicated **"Movies/specials"** collection.

**Movies/specials** have their own toggle (no per-episode filter) and a **separate download path**, so series and movies can land in different folders. FilmPalast movies are unaffected.

> Saving a changed filter immediately triggers a sync run so the card counters are correct and missing in-scope episodes are queued right away. Already downloaded files are never deleted — the filter only controls what is fetched in the future.

## Schedule: interval or weekly plan

The schedule is global and set in [Settings → Auto-Sync](Configuration). Two modes:

- **Interval** — a fixed gap (`1min` to `24h`). Each job runs at `last check + interval`.
- **Weekly plan** — clickable **weekdays** (Mon–Sun) and one or more **times**. A job runs once per time slot on the selected days. If the app was off at that time, the run is caught up on the next start. The time base is the local server time.

The "Next check" on the job card shows the next slot or interval time depending on the mode — while a job is in Adaptive Auto-Sync pause mode (see below) it reflects the wider retry interval instead. Instead of a time it can also show:

- **Running now** — the job is being synced at this moment.
- **Queued** — the job waits for a free slot after *Sync now* / *Sync all* (see [Actions](#actions)).
- **Due** — the time has passed; the background worker runs due jobs one after another, most overdue first.
- **When path is reachable** — the job is on hold because its custom path is offline (see below).

The page refreshes these states on its own (every few seconds while something runs, otherwise every 15 seconds while the tab is visible).

## Adaptive Auto-Sync (interval mode)

To avoid checking long-finished series as often as actively airing ones, a job can slow itself down automatically. When a job finds **no new episode for the configured period** (*Pause after*, 2–8 weeks), it enters **pause mode**: instead of the normal interval it is only re-checked at the wider **Retry after** interval (e.g. every 2 days, weeks or months). As soon as a new episode appears again, the job returns to the normal cycle on its own.

- Applies only in **interval** mode (weekly plans run on fixed slots).
- Jobs in pause mode show an **"In Adaptive Auto-Sync"** status pill on their card, and their **"Next check"** reflects the wider retry interval.
- Configured in [Settings → Auto-Sync](Configuration): *Adaptive Auto-Sync* (on/off), *Pause after* (weeks) and *Retry after* (value + unit: **days, weeks or months**).

## Groups, view & search

With many sync jobs, grouping helps keep an overview. Three controls sit at the top of the AutoSync page:

- **View** (dropdown): switches between **All**, the fixed **Adaptive Auto-Sync** group, and each group you created. **All** shows every job **except** those captured by Adaptive Auto-Sync. **Adaptive Auto-Sync** lists exactly those captured jobs. Pick one of your own groups to see only its jobs.
- **Auto-grouping** (dropdown): automatically splits the list into collapsible sections by **path**, **language**, **provider** or **user**. While active it replaces the view selector; set it to **Off** to return to the normal view.
- **Search**: live-filters the current view by **series name**.

The last selected view, the auto-grouping mode and collapsed sections are remembered in the browser.

**Captured jobs inside your own groups:** if a job belongs to one of your groups and at the same time enters Adaptive Auto-Sync pause mode, it appears **greyed out** in its group — and simultaneously in the **Adaptive Auto-Sync** group. This keeps it visible where it belongs without cluttering the normal overview (**All**).

### Managing groups

A group is just a free-form name assigned to a job (a job belongs to at most one group).

- **Per job:** fill the **Group** field in the **Edit** dialog (existing names are suggested). Leave empty = no group.
- **In bulk:** select several jobs via the card checkboxes, then type a group name in the bulk bar and click **Set group** — or **Remove from group**.
- **Rename:** use the pencil icon at the top while viewing a group; all jobs in the group move to the new name.
- A group comes into existence as soon as a job is assigned to it, and disappears automatically once no job remains in it.

## How a sync run works

**Phase 1 — online inventory:** All seasons of the series are fetched and the episodes included by the job filter are counted (the "Movies" collection only if enabled). The count is compared with the previous run to detect new episodes. The episode counters on the card (local / online) also reflect only the configured filter scope.

**Phase 2 — local comparison per language:** The download folders (default path + all custom paths; with language separation enabled, the respective language folder) are scanned for files matching the `SxxExx` pattern. For every episode that exists online but not locally, the app additionally verifies that the target language is actually available at the host — only then is it queued. This prevents "language not available" errors in the queue. This check costs one request per episode, so it is only made for episodes that are actually missing: a series that is already complete on disk costs just the series and season pages per run. Movies/specials are — if enabled — queued separately and with their own path.

If a download for the series in the same language is already queued or running, the job is skipped for this cycle.

## Custom path unavailable (NAS offline)

If a job has a custom path that is unreachable:

- **`skip`** (default): the run is skipped and recorded as an error; next attempt in the next interval.
- **`hold`**: the job is **paused** ("on hold") and a notification is sent. The path is re-checked about once a minute; as soon as it is reachable again the job resumes automatically (with a notification).

## Errors & retries

- **Network errors** (timeouts, DNS, connection resets) count as transient: no retry counter, retried next interval.
- **Other errors** increase the retry counter. With `sync_error_retries` (0–10) and `sync_error_retry_time` (0–5 min) the job is retried at a shorter interval after failures. Optionally, error notifications are only sent once all retries have failed.
- **Site-wide problems** (site layout changed / undecodable response) open a shared **5-minute backoff window**: all AutoSync jobs due within that window are skipped without fetching anything, and only the **first** job that detected the problem sends a single error notification — so a burst of jobs doesn't produce a flood of duplicate notifications.
- **Ordinary transient errors** (e.g. HTTP 503 / maintenance) simply retry on the next cycle; the error message is a plain sentence like *"aniworld.to is down or in maintenance (HTTP 503)"*.

## Actions

| Action | Description |
|---|---|
| **Sync now** | Run a single job immediately (queued behind a running *Sync all*, if any) |
| **Sync all** | Queue all enabled jobs; they run **two at a time** instead of all at once, so a long list does not hit the site in one burst |
| **Export / Import** | Back up all jobs as JSON / restore them |
| **Batch add** | Add multiple series URLs at once |
| **Set / remove group** | Assign selected jobs (bulk) to a group or remove them from it |
| **Search & view** | Filter jobs by name and switch between All / Adaptive Auto-Sync / groups, or auto-group them |

## Notifications

AutoSync fires the events `on_autosync` (new episodes are being downloaded), `on_sync_error`, `on_sync_hold` and `on_sync_resume` — configurable per service and user ([Notifications](Notifications)).

## Dry run

**Dry run** on a job card answers "what would this job do if it ran right now?" — and does none of it.

The result shows how many episodes exist online, how many are already on disk, and per language exactly what would be queued (with a sample of the episodes and a count). Anything skipped because it is already in the queue is listed separately, with the reason.

The point is the number. A job that is about to queue 200 episodes because of a filter typo says so **before** it does it, which is the one moment that is cheap to fix.

Nothing is written. Not the queue, and — the part that is easy to get wrong — not the job's own bookkeeping either: `last_check`, `episodes_found`, the "new episodes" badge and the retry count are all left alone. A preview that resets those has changed the thing it was asked to describe, and the next real run would find nothing new.

The same holds when the preview **fails**: an unreachable provider during a dry run does not set `last_error`, does not burn a retry, and does not fire an error notification for a run that never happened.

It runs synchronously, so it can take a few seconds while the provider is fetched. A preview whose result has to be polled for is a preview nobody uses.
