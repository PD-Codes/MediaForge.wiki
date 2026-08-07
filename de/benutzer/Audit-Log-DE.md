# Audit-Log

> 🌐 [English](Audit-Log) · **Deutsch**

Der Tab **Audit-Log** (Einstellungen → Audit-Log, nur Admin) hält fest, wer wann was geändert hat.

---

## Warum eine eigene Datenbank

Das Audit-Log liegt in `~/.mediaforge/audit.db`, nicht in `mediaforge.db` — aus drei Gründen, die alle in dieselbe Richtung zeigen:

* **Es muss die Hauptdatenbank überleben.** Ein [Snapshot](Betrieb-DE) zurückspielen, ein [Backup](Backup-DE) importieren oder ein Upgrade zurückrollen ersetzt `mediaforge.db` komplett. Ein Audit-Log darin würde mitersetzt — und der Eintrag, *wer dieses Zurückspielen ausgelöst hat*, ist genau der, den man am wenigsten verlieren will.
* **Anderes Schreibverhalten.** Das Log wird nur angehängt und nie gejoint. Außerhalb der Hauptdatei belastet es nicht den einen Schreib-Lock, um den die Hintergrund-Worker ohnehin schon konkurrieren.
* **Andere Aufbewahrung.** Audit-Einträge überleben die Daten, die sie beschreiben.

---

## Was erfasst wird

| Kategorie | Beispiele |
|---|---|
| `auth` | Login, fehlgeschlagener Login, Logout, verweigerte Berechtigung |
| `user` | Konto angelegt/gelöscht, Rolle geändert, Gruppen geändert |
| `group` | Gruppe angelegt, geändert, gelöscht |
| `settings` | Einstellung geändert, Regel/Profil/Ruhezeit geändert |
| `module` | Modul installiert, deinstalliert, aktualisiert |
| `backup` | Backup exportiert/importiert, Snapshot erstellt/geprüft/zurückgespielt/gelöscht |
| `queue` | Warteschlangen-Aktionen, die einer Person zuzuordnen sind |
| `library` | Änderungen auf Bibliotheksebene |
| `system` | Schema migriert, Diagnose exportiert, Audit exportiert |
| `api` | Aktivität der externen API |
| `integration` | Änderungen an Drittanbieter-Integrationen |

Jeder Eintrag trägt Zeitstempel, Kategorie, Aktion, Schweregrad (`info` / `notice` / `warning` / `critical`), den Verursacher (ID und Name), das Ziel, die Client-IP, das Ergebnis und ein Detailobjekt.

**Fehlgeschlagene Logins werden mit dem versuchten Benutzernamen erfasst** — das Nützlichste, was ein Audit-Log überhaupt enthält. Das Passwort wird nie erfasst, nicht einmal seine Länge: Ein Beinahe-Treffer auf ein echtes Passwort ist selbst ein schützenswertes Geheimnis.

---

## Was nie erfasst wird

Werte, die nach einem Geheimnis aussehen, werden vor dem Schreiben durch `<redacted>` ersetzt. Der **Schlüssel bleibt sichtbar** — „jemand hat um 14:02 den Telegram-Bot-Token geändert“ ist der nützliche Eintrag; der Token selbst, in einem Log, das bewusst nie gelöscht wird, wäre eine zweite Kopie eines Geheimnisses an genau der Stelle, an die beim Rotieren niemand denkt.

Erkannt wird per Teilzeichenkette (`password`, `secret`, `token`, `api_key`, `pin`, `cookie`, `session`, `private`, `credential`) — eine neu hinzugefügte `..._api_key`-Einstellung ist damit abgedeckt, ohne dass jemand daran denken muss.

Die Client-IP stammt aus der Verbindung, nicht aus `X-Forwarded-For`. Dieser Header wird vom Client gesetzt und ließe jeden eine beliebige IP ins Audit-Log schreiben. Hinter einem Reverse Proxy bitte `ProxyFix` konfigurieren, damit die Verbindungsadresse schon an der Quelle stimmt.

---

## Nur-Anhängen und Manipulationserkennung

Zwei Trigger (`BEFORE UPDATE` / `BEFORE DELETE`) verweigern jede Änderung auf **Datenbankebene**, nicht nur im Anwendungscode. Ein Trigger ist eine schwache Garantie — wer ihn löschen kann, kann danach löschen — aber er verhindert den realistischen Fall: ein späteres Refactoring, eine verirrte Hilfsfunktion oder ein „das räume ich schnell auf“-Statement.

Zusätzlich speichert jede Zeile einen SHA-256 über den eigenen Inhalt **plus den Hash der Vorgängerzeile**. **Kette prüfen** rechnet die Kette nach und meldet die erste Zeile, die nicht passt.

Das macht das Log nicht fälschungssicher. Es macht *selektive* Änderungen erkennbar — und genau das soll das Log belegen: nicht „niemand hätte das ändern können“, sondern „es wurde nichts still aus der Mitte entfernt“.

Das Kürzen nach Aufbewahrungsfrist ist die einzige erlaubte Löschung, und sie muss dafür ausdrücklich ein Tor öffnen, das der Lösch-Trigger prüft — in derselben Transaktion wieder geschlossen.

---

## Lesen

Filtern nach Freitext, Kategorie und Schweregrad, blättern, und jeden Eintrag für sein vollständiges Detailobjekt aufklappen. **CSV exportieren** lädt die gefilterte Ansicht herunter.

Schreibvorgänge werden gepuffert und von einem Hintergrund-Thread geschrieben — ein Audit-Eintrag kann den Request, den er protokolliert, weder verlangsamen noch scheitern lassen. Läuft die Warteschlange je über, wird der Verlust protokolliert statt still verschluckt: Eine Lücke im Log ist nie unsichtbar.

---

## Siehe auch

* [Betrieb](Betrieb-DE) — Worker, Snapshots, Ruhezeiten, Diagnose
* [Authentifizierung](Authentifizierung-DE) — Benutzer, Rollen und Gruppen
