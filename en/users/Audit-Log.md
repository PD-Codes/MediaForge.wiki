# Audit Log

> 🌐 **English** · [Deutsch](Audit-Log-DE)

The **Audit Log** tab (Settings → Audit Log, admin only) records who changed what, and when.

---

## Why it is a separate database

The audit log lives in `~/.mediaforge/audit.db`, not in `mediaforge.db`, for three reasons that all point the same way:

* **It must survive the main database.** Restoring a [snapshot](Operations), importing a [backup](Backup) or rolling back an upgrade all replace `mediaforge.db` wholesale. An audit log inside it would be replaced too — and the record of *who performed that restore* is exactly the record you least want to lose.
* **Different write pattern.** The log is append-only and never joined against anything. Keeping it out of the main file keeps its writes off the single writer lock the background workers already contend for.
* **Different retention.** Audit records outlive the data they describe.

---

## What is recorded

| Category | Examples |
|---|---|
| `auth` | Login, failed login, logout, permission denied |
| `user` | Account created/deleted, role changed, groups changed |
| `group` | Group created, updated, deleted |
| `settings` | Setting changed, rule/profile/quiet period changed |
| `module` | Module installed, uninstalled, updated |
| `backup` | Backup exported/imported, snapshot created/verified/restored/deleted |
| `queue` | Queue actions worth attributing |
| `library` | Library-level changes |
| `system` | Schema migrated, diagnostics exported, audit exported |
| `api` | External API activity |
| `integration` | Third-party integration changes |

Each entry carries a timestamp, category, action, severity (`info` / `notice` / `warning` / `critical`), the actor (id and name), the target, the client IP, the outcome, and a detail object.

**Failed logins are recorded with the username attempted** — the single most useful thing an audit log holds. The password is never recorded, not even its length: a near-miss typo of a real password is itself a secret worth protecting.

---

## What is never recorded

Values that look like secrets are replaced with `<redacted>` before the entry is written. The **key stays visible** — "someone changed the Telegram bot token at 14:02" is the useful record; the token itself, in a log that is deliberately never deleted, is a second copy of a secret in the one place nobody thinks to rotate.

Matching is by substring (`password`, `secret`, `token`, `api_key`, `pin`, `cookie`, `session`, `private`, `credential`), so a newly added `..._api_key` setting is covered without anybody remembering to add it.

The client IP comes from the connection, not from `X-Forwarded-For`. That header is client-controlled and would let anyone write an arbitrary IP into the audit log. Behind a reverse proxy, configure `ProxyFix` so the connection address is correct at the source.

---

## Append-only and tamper evidence

Two `BEFORE UPDATE` / `BEFORE DELETE` triggers refuse any modification at the **database** level, not just in application code. A trigger is a weak guarantee — anybody who can drop the trigger can then delete — but it stops the realistic case: a future refactor, a stray helper, or a "let me just clean this up" query.

On top of that, each row stores a SHA-256 over its own content **plus the previous row's hash**. **Verify chain** recomputes the chain and reports the first row that does not match.

This does not make the log unforgeable. It makes *selective* edits detectable, which is what the log is actually asked to prove: not "nobody could have changed this", but "nothing was quietly removed from the middle".

Retention pruning is the one sanctioned delete, and it has to open an explicit gate the delete trigger checks — closed again in the same transaction.

---

## Reading it

Filter by free text, category and severity; page through the results; expand any entry for its full detail object. **Export CSV** downloads the filtered view.

Writes are queued and flushed by a background thread, so an audit write can never slow down or fail the request it is recording. If the queue ever overflows, the drop is logged rather than silently swallowed — a gap in the log is never invisible.

---

## See also

* [Operations](Operations) — workers, snapshots, quiet hours, diagnostics
* [Authentication](Authentication) — users, roles and groups
