# Notifications

> 🌐 **English** · [Deutsch](Benachrichtigungen-DE)

The app can notify through six services. Global service configuration (tokens, webhooks) is managed by the admin; **per user**, services and individual events can be toggled (`/notifications`).

![Screenshot: notification settings](assets/notifications-settings.png)

## Events

| Event | Trigger |
|---|---|
| `on_completed` | Download fully successful |
| `on_partial` | Download partially successful |
| `on_errors` | Download failed |
| `on_cancelled` | Download cancelled |
| `on_autosync` | AutoSync downloads new episodes |
| `on_sync_error` | AutoSync error |
| `on_sync_hold` / `on_sync_resume` | AutoSync paused/resumed (custom path unreachable / back again) |
| `on_disk_space_low` | Free disk space below threshold (default 5 GB, max. 1 message/hour) |

## Language and wording

Message texts follow the **UI language of the account** the notification belongs to (English or German) — the account that started the download or created the AutoSync job, not the server. The wording also matches the job: a movie is announced as a movie (never as an episode or a series), and a single episode reads "1 episode", not "1 episode(s)".

## Services

### Web Push (browser)

Push notifications straight to the browser (even with the tab closed, PWA-friendly). VAPID keys are generated automatically (`~/.mediaforge/vapid_keys.json`) — no configuration needed, just click "Enable" in the UI and grant the browser permission. Subscriptions are per user; expired subscriptions are cleaned up automatically.

### Telegram

1. Create a bot with [@BotFather](https://t.me/BotFather) and store the **bot token** as admin (`notif_telegram_bot_token`).
2. Send the bot a message.
3. Enter your **chat ID** in your own notification settings — or use the "Detect chat ID" button.

### Discord

Store a channel's webhook URL (`notif_discord_webhook_url`). Discord messages arrive as colored embeds (green = success, orange = partial, red = error, grey = cancelled) incl. an episode count (or "Movie" for a movie job) and the error list. Discord is a global channel (not per user).

### Pushover

Admin stores the **app token** (`notif_pushover_app_token`); each user enters their own **user key**.

### ntfy

Self-hosted or ntfy.sh: configure **server URL** and **topic**; optional auth via bearer token or username/password.

### WhatsApp (via Twilio)

Requires a Twilio account: admin stores **account SID**, **auth token** and **sender number**; each user enters their own recipient phone number.

## Testing & troubleshooting

The notifications page has a **test button** per service. For issues, enable debug mode — every send attempt is logged with a reason (e.g. "event disabled in user prefs"). Sensitive values (bot tokens, webhook URLs, app tokens) are stored encrypted in the database ([Database](Database)).
