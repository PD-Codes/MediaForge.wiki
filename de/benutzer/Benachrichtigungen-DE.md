# Benachrichtigungen

> 🌐 [English](Notifications) · **Deutsch**

Die App kann über sechs Dienste benachrichtigen. Globale Dienst-Konfiguration (Tokens, Webhooks) verwaltet der Admin; **pro Benutzer** lassen sich Dienste und einzelne Events an-/abschalten (`/notifications`).

![Screenshot: Benachrichtigungs-Einstellungen](assets/notifications-settings.png)

## Events

| Event | Auslöser |
|---|---|
| `on_completed` | Download komplett erfolgreich |
| `on_partial` | Download teilweise erfolgreich |
| `on_errors` | Download fehlgeschlagen |
| `on_cancelled` | Download abgebrochen |
| `on_autosync` | AutoSync lädt neue Folgen |
| `on_sync_error` | AutoSync-Fehler |
| `on_sync_hold` / `on_sync_resume` | AutoSync pausiert/fortgesetzt (Custom Path nicht erreichbar / wieder da) |
| `on_disk_space_low` | Freier Speicherplatz unter Schwellwert (Standard 5 GB, max. 1 Meldung/Stunde) |

## Sprache und Formulierung

Die Nachrichtentexte folgen der **UI-Sprache des Kontos**, zu dem die Benachrichtigung gehört (Deutsch oder Englisch) — also des Kontos, das den Download gestartet bzw. den AutoSync-Job angelegt hat, nicht der des Servers. Auch die Formulierung passt zum Job: Ein Film wird als Film gemeldet (nie als Episode oder Serie), und eine einzelne Episode heißt „1 Episode“ statt „1 Episode(n)“.

## Dienste

### Web Push (Browser)

Push-Benachrichtigungen direkt im Browser (auch bei geschlossenem Tab, PWA-tauglich). VAPID-Schlüssel werden automatisch generiert (`~/.mediaforge/vapid_keys.json`) — keine Konfiguration nötig, nur in der UI „Aktivieren“ und die Browser-Berechtigung erteilen. Abos sind benutzergebunden; abgelaufene Abos werden automatisch entfernt.

### Telegram

1. Bot beim [@BotFather](https://t.me/BotFather) anlegen und **Bot-Token** als Admin hinterlegen (`notif_telegram_bot_token`).
2. Dem Bot eine Nachricht schreiben.
3. In den eigenen Benachrichtigungseinstellungen die **Chat-ID** eintragen — oder den Button „Chat-ID erkennen“ nutzen.

### Discord

Webhook-URL eines Channels hinterlegen (`notif_discord_webhook_url`). Discord-Meldungen kommen als farbige Embeds (grün = Erfolg, orange = teilweise, rot = Fehler, grau = abgebrochen) inkl. Episodenzahl (bzw. „Film“ bei einem Film-Job) und Fehlerliste. Discord ist ein globaler Kanal (nicht benutzerbezogen).

### Pushover

Admin hinterlegt den **App-Token** (`notif_pushover_app_token`), jeder Benutzer seinen eigenen **User-Key**.

### ntfy

Selbst gehostet oder ntfy.sh: **Server-URL** und **Topic** konfigurieren; optional Auth per Bearer-Token oder Benutzername/Passwort.

### WhatsApp (über Twilio)

Twilio-Konto nötig: **Account SID**, **Auth Token** und **Absendernummer** als Admin hinterlegen; jeder Benutzer trägt seine eigene Empfänger-Telefonnummer ein.

## Test & Fehlersuche

Auf der Benachrichtigungsseite gibt es pro Dienst einen **Test-Button**. Bei Problemen den Debug-Modus aktivieren — jeder Sendeversuch wird mit Grund geloggt (z. B. „event disabled in user prefs“). Sensible Werte (Bot-Tokens, Webhook-URLs, App-Tokens) werden verschlüsselt in der Datenbank gespeichert ([Datenbank](Datenbank-DE)).
