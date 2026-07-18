# Backup

> 🌐 [English](Backup) · **Deutsch**

Der Tab **Backup** (Einstellungen → Backup, nur Admin) bietet **vollständige und selektive Sicherung/Wiederherstellung** als einzelne `.mfbackup`-Datei — ein JSON-Umschlag, Formatversion 1. Caches werden nie mitgesichert.

## Kategorien

Pro Kategorie wird gewählt, was ins Backup wandert:

| Kategorie | Standard |
|---|---|
| Einstellungen | an |
| Favoriten (inkl. ignorierter Medien & ausgeblendeter Seerr-Einträge) | an |
| Download-Verlauf | an |
| Wiedergabe-Fortschritt | an |
| Eigene Pfade | an |
| Benutzer (inkl. Benachrichtigungseinstellungen pro Benutzer) | an |
| Warteschlangen (Download / Autosync / Encoding / Upscale) | aus |
| Kalenderdaten | aus |
| Push-Abonnements | aus |

[Module](Module-DE) können dieser Liste eigene Kategorien hinzufügen.

## Backup-Passwort und Geheimnisse

Standardmäßig ist ein **Backup-Passwort erforderlich** — beim Export und, bei einem verschlüsselten Backup, beim Import.

Normale Werte liegen als Klartext in der Datei. **Sensible Einstellungen** (API-Schlüssel usw.) werden für das Backup mit einem aus dem Passwort abgeleiteten Schlüssel neu verschlüsselt (PBKDF2-SHA256, 600.000 Iterationen). Beim Import werden sie mit dem eigenen Schlüssel der Ziel-Installation wieder verschlüsselt — Backups sind dadurch **zwischen Installationen portabel**. Bewahre das Passwort sicher auf: Ohne es lässt sich ein verschlüsseltes Backup nicht wiederherstellen.

### Ohne Passwort sichern (unsicher)

Eine optionale Checkbox **„Backup ohne Passwort sichern"** überspringt das Passwort. Nach Bestätigung einer Warnung wird das Backup **unverschlüsselt** geschrieben: Alle sensiblen Werte — API-Schlüssel, Zugangsdaten, Tokens und Passwörter — liegen als Klartext in der Datei, und jeder mit Zugriff kann sie lesen. Ein solches Backup wird **ohne** Passwort importiert. Nutze das nur für eine Wegwerf-/Offline-Kopie, die du selbst schützt — niemals für Cloud, E-Mail oder geteilte Ordner.

## Import

Die `.mfbackup`-Datei hochladen; eine **Vorschau** zeigt den Inhalt des Backups, bevor irgendetwas wiederhergestellt wird. Danach Kategorien wählen und einen von zwei Modi:

| Modus | Verhalten |
|---|---|
| **Zusammenführen** | Bestehende Zeilen/Schlüssel werden bei Kollisionen überschrieben; alles Übrige bleibt erhalten |
| **Ersetzen** | Die gewählten Kategorien werden zuerst geleert und dann aus dem Backup wiederhergestellt |

Zu große Dateien werden abgelehnt.
