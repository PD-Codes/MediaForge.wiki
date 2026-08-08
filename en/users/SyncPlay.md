# SyncPlay — Watch Together

> 🌐 **English** · [Deutsch](SyncPlay-DE)

SyncPlay lets several people watch the same series or movie **perfectly in sync** — phone, tablet and PC. Everyone connects to the **same instance** of the app; there is **no third-party server** involved. Invited guests can join via a link **without an account**.

## Enabling SyncPlay

Open the **Integrations** page (`/integrations`) → **SyncPlay** tab → turn on **Enable SyncPlay**. The page reloads and a **SyncPlay** entry appears in the sidebar on the left. That's all — there is no server address to configure, because this instance *is* the server.

## Rooms

Open **SyncPlay** from the sidebar (`/syncplay`).

- **Create or join:** enter a **room name** and **your display name** (the name is required for guests), then *Enter room*.
- **Active rooms:** the lobby lists all open rooms with **what's currently playing** and **how many people are active**. Join any of them with one click. Logged-in owners can also **close** a room from here.
- Rooms **persist** — they survive a page reload and an app restart, so you can always rejoin.
- **An empty room closes itself after five minutes** and disappears from the lobby. A member whose browser dies is only noticed as gone after 30 seconds, so in practice a room lives roughly five and a half minutes past the last sign of life — the grace period starts when the room is *known* to be empty, not when someone went quiet. Reloading the page, a short reconnect or a phone call therefore never costs the host their room. A room restored after a server restart that nobody rejoins is closed the same way. **Close room** still ends a room immediately, exactly as before.

The **host** is whoever starts/enters the room first. If the host leaves, host automatically passes to the longest-present remaining member.

## Inviting friends

Click **Invite** to get a **shareable link** (copied straight to your clipboard) and a **QR code**. Friends open the link, type a name and join — no account required. Guests only ever see the SyncPlay view, nothing else of your app.

## Choosing what to watch

The host clicks **Choose what to watch** and picks from your **Library** — with **Series / Movies** tabs and a search box. Selecting a title starts it for everyone. Whenever the host changes the title, everyone **follows automatically**.

The player is **embedded directly in the page** (not a fullscreen pop-up), so the chat and viewer list stay usable while watching.

## While watching

- **Play / pause / seek** are synchronised to everyone. The server is authoritative, so anyone joining mid-stream is dropped in at the **exact current position**.
- **Chat** with a "typing…" indicator.
- **Emoji reactions** float up over the video.
- **Presence:** see who is watching, paused, **buffering** or **away** (their tab is in the background), with avatars and a device icon.
- **Auto-pause on buffer:** if someone stalls, playback pauses for everyone until all are ready again.
- **Auto-next episode:** when an episode ends, a **synced countdown** (Netflix-style) starts the next one for the whole room.
- **Reload-safe:** refreshing the page automatically drops you back into your room.

## Host controls (⚙)

The host opens **Host settings** (gear icon) for:

| Control | Effect |
|---|---|
| **Only I control playback** | Host-lock: the timeline and play button are **disabled for everyone else** — they can no longer skip or pause. |
| **Max participants** | Limit how many people can be in the room. |
| **Room password** | Protect the room; guests must enter the password to join. |
| **Kick** | Remove a viewer immediately. |
| **Ban (by IP / name)** | Remove a viewer and stop them rejoining. |
| **Transfer host** | Hand host to someone else. |
| **Close room** | End the room for everyone. |

Kick / ban / transfer are also available per viewer in the **Watching** list.

## Performance: one transcode for the whole room

Because everyone in a room watches the **same file at the same position**, SyncPlay shares **one transcode session** (one ffmpeg process) and the **same video segments** across all viewers — instead of one transcode per person. Four people watching together = one ffmpeg, not four.

## Good to know

- All participants connect to the **same instance**, so guests need network access to it (same network, or a reachable address / tunnel).
- There is **one shared quality** for the room (no per-viewer adaptive bitrate).
- Streaming uses the same HLS transcoder as the [Library](Library) player.

## Reactions

The reaction bar sends into the room and is deliberately **not** chat: a reaction is a moment, not a record. It is broadcast and forgotten rather than appended to the chat history, so twenty people tapping the same emoji at a cliffhanger does not push the conversation off the top of the log — which is the one thing that would make people stop using either feature.

The emoji set is closed. Free text here would be a second chat with no length limit and no moderation, rendered straight into every participant's video stage.

Rate limited **per member**, not per room: a shared budget would let one enthusiastic person drown out everybody else.

> The bar has been in the UI since the room page was written, posting to an endpoint that did not exist. Every tap was a silent 404 — and a reaction that never arrives looks exactly like a reaction nobody else sent. The two are now in step, and a test asserts that the buttons in the template and the set the server accepts match.

## Invite links

Sharing the room name works, but it is forever and cannot be taken back. An **invite link** is the revocable form: it carries an expiry (up to a week), optionally a use limit, and can be revoked without renaming the room out from under the people already in it.

Only the **host** can create one. A guest handing out further invites is how a private room stops being one.

Following `…/syncplay?invite=<code>` prefills the lobby with the room. A dead or expired code simply lands on the normal lobby rather than saying the code *was* valid once — that is information a visitor has no use for and that confirms a room exists.

Resolving a link does not spend a use; only a successful join does. Otherwise a page refresh, or being bounced by the room's password prompt, would burn a single-use invite.
