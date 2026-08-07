# Betrieb

> 🌐 [English](Operations) · **Deutsch**

Der Tab **Betrieb** (Einstellungen → Betrieb, nur Admin) ist die eine Seite, die betriebliche Fragen beantwortet: Was machen die Hintergrund-Worker gerade, in welchem Zustand ist das Datenbankschema, lässt sich diese Installation zurückrollen, und was darf zu welcher Tageszeit laufen.

Es gibt ihn, weil diese Antworten vorher über sechs Tabellen und drei Log-Präfixe verstreut waren. Jede dieser Stellen ist der richtige Ort für die *Daten* eines Workers — keine davon beantwortet die Frage, die im Betrieb tatsächlich gestellt wird.

---

## Hintergrund-Worker

Jeder Worker meldet einen Herzschlag: was er tut, wann er zuletzt lief, wann er das nächste Mal läuft und woran er zuletzt gescheitert ist.

| Zustand | Bedeutung |
|---|---|
| `läuft` | Arbeitet gerade |
| `bereit` | Lebt, wartet auf Arbeit oder auf den nächsten geplanten Lauf |
| `Fehler` | Der letzte Lauf endete mit einem Fehler (wird unter der Karte gezeigt) |
| `überfällig` | Meldet sich als laufend, hat sich aber seit 15 Minuten nicht gemeldet |
| `unbekannt` | Hat sich noch nie gemeldet |

`unbekannt` und „läuft nicht“ sind bewusst zwei verschiedene Dinge. Eine Liste, die nur zeigt, was sie gefunden hat, kann „das Encoding wurde noch nie gestartet“ nicht von „es gibt kein Encoding“ unterscheiden — und das sind sehr verschiedene Probleme.

Der Fehlertext bleibt **stehen**: Er verschwindet nicht, wenn sich der Worker erholt und wieder auf `bereit` geht. Ein Fehler um 4 Uhr morgens ist am Vormittag noch sichtbar.

Erfasste Worker: Download-Warteschlange, Encoding, Upscaling, AutoSync, Bibliotheks-Scan, UpTime-Monitor, MediaScan, TMDB-Schlagwörter, Cache-Bereinigung, Dev-Infos, Audit-Aufbewahrung. Ein [Modul](Module-DE), das einen eigenen Worker betreibt und einen Herzschlag meldet, erscheint hier ebenfalls.

---

## Datenbankschema & Snapshots

### Schemaversion

MediaForge führt seine Schemaversion in einer Tabelle `schema_migrations`. Das Panel zeigt die aktuelle Version, die höchste Version, die dieser Build kennt, und jede noch ausstehende Migration.

Migrationen laufen **einmalig beim Start, bevor irgendetwas anderes die Datenbank anfasst**. Jede läuft in einer eigenen Transaktion: Scheitert eine, bleibt jede frühere committet und die gescheiterte wird vollständig zurückgenommen — eine korrigierte Version setzt genau dort wieder an. Eine gescheiterte Migration ist **nicht** fatal: Die App startet trotzdem, denn ein Startverbot würde genau die Oberfläche wegnehmen, die man zum Zurückrollen braucht.

Eine Installation, die älter ist als die Migrations-Engine, wird **baselined** statt migriert: Das vorhandene Schema wird als Version 1 vermerkt, ohne etwas auszuführen. Nur danach hinzugekommene Migrationen laufen dort wirklich.

### Snapshots

Ein Snapshot ist eine vollständige, in sich geschlossene Kopie der Datenbankdatei.

* Einer wird **automatisch vor jeder ausstehenden Migration** angelegt.
* Einer wird **automatisch vor einem Zurückspielen** angelegt — damit ist auch das Zurückspielen selbst rückgängig zu machen.
* **Manuell** geht es jederzeit.

Automatische Snapshots werden auf die zehn neuesten begrenzt. Manuelle nie — die wurden ausdrücklich angefordert. Sie liegen in `~/.mediaforge/db_snapshots/` direkt neben der Datenbank, und das mit Absicht: Ein Rollback wird genau dann gebraucht, wenn die App nicht mehr startet, und dann muss man die Dateien von Hand finden können.

> Snapshots nutzen die Online-Backup-API von SQLite, keine Dateikopie. Die Datenbank läuft im WAL-Modus, ein Teil des committeten Zustands liegt also jederzeit in der `-wal`-Datei. Nur `mediaforge.db` zu kopieren ergäbe eine *gültige* Datenbank, der still die jüngsten Transaktionen fehlen — der schlimmstmögliche Fehler für ein Rollback-Ziel.

### Prüfen

**Prüfen** öffnet einen Snapshot schreibgeschützt und weist nach, dass er sich zurückspielen lässt: Integritätsprüfung, Fremdschlüsselprüfung, Schemaversion und Zeilenzahlen der Tabellen, deren Verlust wehtut. Ein ungeprüftes Backup ist kein Backup.

### Zurückspielen

**Zurückspielen** ersetzt die laufende Datenbank durch den Snapshot. Es verweigert den Dienst, wenn der Snapshot die Prüfung nicht besteht — eine kaputte Datei über eine funktionierende Datenbank zu spielen macht aus einer behebbaren Lage eine unbehebbare.

Danach muss der Server **neu gestartet** werden: Offene Verbindungen (Worker, Request-Kontexte) zeigen noch auf die ersetzte Datei.

Das Zurückspielen wird vor **und** nach der Ausführung im [Audit-Log](Audit-Log-DE) vermerkt. Das ist einer der Gründe, warum das Audit-Log in einer eigenen Datenbankdatei liegt — der Eintrag, wer zurückgespielt hat, ist genau der, den das Zurückspielen nicht löschen darf.

---

## Ruhezeiten

*Hieß in früheren Versionen „Wartungsfenster“. Hier wird nichts gewartet, sondern gedrosselt — deshalb der neue Name. Die Datenbanktabelle, die `/api/ops/maintenance`-Routen und die `maintenance_window_*`-Audit-Aktionen behalten die alten Bezeichner bewusst, damit bestehende Installationen, Skripte und die Audit-Historie unangetastet bleiben.*

Eine Ruhezeit sagt: **an diesen Wochentagen, zwischen diesen beiden Uhrzeiten, höchstens N Downloads** — und optional gar kein Encoding, Upscaling oder Bibliotheks-Scan.

| Feld | Bedeutung |
|---|---|
| Tage | An welchen Wochentagen die Ruhezeit gilt |
| Von / Bis | Uhrzeiten. Liegt das Ende **vor** dem Start, geht die Ruhezeit über Mitternacht — „22:00 bis 06:00“ ist eine Ruhezeit, nicht zwei |
| Max. Downloads | Obergrenze paralleler Downloads. `0` pausiert Downloads vollständig |
| Encoding / Upscaling / Bibliotheks-Scans | Ob das jeweils während der Ruhezeit erlaubt ist |

Ruhezeiten sind **Einschränkungen**. Außerhalb jeder Ruhezeit gelten die normalen Einstellungen unverändert — eine Installation ohne Ruhezeiten verhält sich exakt wie vorher.

Überlappende Ruhezeiten ergeben zusammen das **strengste** Ergebnis, nicht das zuerst gefundene. Zwei Ruhezeiten, die beide Encoding verbieten, dürfen sich nicht zu einer verrechnen, die es erlaubt.

Das Panel zeigt, welche Ruhezeit gerade aktiv ist (falls eine) und was sie aktuell erlaubt.

---

## Diagnose

**Diagnosepaket herunterladen** erzeugt ein ZIP, das man an einen Fehlerbericht hängen kann.

**Enthalten:** Versions- und Plattforminfos, welche Einstellungen gesetzt sind (sensible Werte durch `<set>` ersetzt), Zeilenzahlen der Tabellen, Worker-Zustände, Schemaversion und Snapshot-Liste, installierte Module, die letzten Warteschlangenfehler und das Ende des Logs.

**Nicht enthalten:** Passwörter, API-Schlüssel, Tokens, Sitzungs-Cookies, Mediendateien und Bibliothekspfade jenseits ihrer gekürzten Form. Das Audit-Log ist ebenfalls nicht dabei.

Log und Warteschlangenfehler werden mit demselben Bereiniger gesäubert, den auch die [Telemetrie](Konfiguration-DE) benutzt — Home-Verzeichnisse eingekürzt, URL-Pfade entfernt, geheimnisartige Zeichenketten geschwärzt. Im ZIP liegt eine `manifest.json`, die das ausbuchstabiert. Bitte trotzdem vor dem Weitergeben kurz durchsehen.

Es wird nichts versendet. Das Paket entsteht auf Anfrage, wird einmal heruntergeladen und nirgends gespeichert.

---

## Einstellungsprofil

Ein **Einstellungsprofil** ist der kleine Bruder des [Backups](Backup-DE): ein Export der Konfiguration selbst als reines JSON — Namensschema, Reihenfolge der Anbieter, Qualitätsvorgaben, Pfad-Layout — und bewusst nichts weiter.

Keine Benutzer, kein Verlauf, keine Warteschlangen, keine API-Schlüssel. Es ist dafür gedacht, in ein Support-Ticket kopiert oder mit jemandem geteilt zu werden, der dasselbe aufsetzt — und was das nicht überstehen würde, wird **ausgeschlossen statt verschlüsselt**.

Welche Schlüssel hineinkommen, entscheidet eine ausdrückliche **Positivliste**. Eine Negativliste würde bedeuten, dass jede neu hinzugefügte sensible Einstellung offenliegt, bis jemand daran denkt, sie einzutragen — genau der Fehler, der aus „schick mir deine Einstellungen“ einen Vorfall macht. Zusätzlich wird alles abgelehnt, was die Datenbank als sensibel führt, auch innerhalb eines erlaubten Präfixes; das bleibt richtig, wenn ein Modul zur Laufzeit ein neues Geheimnis registriert.

Beim Import kommt zuerst ein **Vergleich**: jeder Schlüssel, der sich ändern würde, mit aktuellem und neuem Wert, jeder einzeln abwählbar. Geschrieben wird erst beim Übernehmen. Schlüssel außerhalb der Positivliste werden als abgelehnt aufgeführt statt still verworfen.

---

## Rollback nach einem Selbst-Update

Ein Datenbank-Snapshot wird automatisch angelegt, **bevor der Update-Helfer übernimmt**, und seine ID bleibt im Update-Status stehen, auch nachdem der Hinweis „Update abgeschlossen“ weggeklickt wurde — ein durch ein Update eingeschlepptes Problem fällt meist erst Tage später auf.

Das ist ein anderer Snapshot als der, den die Migrations-Engine anlegt. Jener wird vom *neuen* Code geschrieben, kurz vor dem Migrieren; scheitert die neue Version schon vorher, ist der Vor-Update-Snapshot die einzige Kopie des alten Zustands, die es gibt.

Lässt sich der Snapshot nicht schreiben (Verzeichnis nicht beschreibbar, Platte voll), läuft das Update trotzdem — es gibt dann nur keinen automatischen Weg zurück. Das wird als Warnung protokolliert, statt ein Update zu blockieren, das du angefordert hast.

---

---

## Worker in einem eigenen Prozess betreiben

Standardmäßig laufen die Worker für Downloads, Encoding, Upscaling, Auto-Sync und TMDB-Schlagwörter als Threads im Webprozess. Für eine Ein-Personen-Installation ist das richtig, und es passiert weiterhin, wenn du nichts konfigurierst.

Es ist nicht mehr richtig, sobald Worker und Oberfläche um denselben Prozess konkurrieren: Wegen des GIL bremst ein Worker mit CPU-Last die Anfragebearbeitung, ein in einem blockierenden Aufruf feststeckender Scraper lässt die Oberfläche kaputt wirken, und ein Worker, der einen Unterprozess verklemmt, reißt genau die Seite mit, auf der man ihn abbrechen würde.

Setze `MEDIAFORGE_WORKER_MODE=external` beim Webprozess und starte einen zweiten:

```bash
python -m mediaforge.web.worker_host
```

Beide müssen dasselbe `MEDIAFORGE_CONFIG_DIR` sehen. Abgestimmt wird ausschließlich über die Datenbank — der Claim der Warteschlange war schon immer ein atomares `UPDATE ... WHERE status='queued'`, genau damit zwei Worker nie denselben Job nehmen können. Das ist der Grund, warum das eine Betriebsentscheidung ist und kein anderes Ausführungsmodell.

`MEDIAFORGE_WORKERS=queue,encoding` lässt nur einige dort laufen und den Rest im Webprozess. Ein unbekannter Name in dieser Liste führt dazu, dass wieder alle laufen, und wird als Fehler protokolliert — ein Tippfehler darf nicht still „gar nichts starten“ bedeuten, denn das Symptom wären liegenbleibende Downloads ohne eine Zeile im Log.

Der Host **wartet, bis der Webprozess das Schema migriert hat**, bevor er startet — die Startreihenfolge spielt also keine Rolle. Genau ein Prozess besitzt das Schema, und das ist der Webprozess.

Für Docker Compose liegt der zweite Dienst auskommentiert in `docker-compose.yaml`, mit den Volumes, die er teilen muss.

Die Betriebs-Ansicht zeigt bei jedem Worker den gemeldeten Modus (`inprocess` / `external`) und die PID — man sieht also auf einen Blick, wo ein Worker tatsächlich lebt.

---

## Health-Endpunkte

Zwei Endpunkte antworten **ohne Login**, für Docker-`HEALTHCHECK`, Kubernetes-Probes und externe Monitore wie Uptime Kuma:

| Endpunkt | Bedeutung |
|---|---|
| `GET /healthz` | Lebenszeichen. `{"status": "ok"}`, solange der Prozess läuft |
| `GET /readyz` | Bereitschaft. `200`, wenn die Datenbank antwortet, sonst `503` |

Beide geben genau eine Statuszeichenkette zurück und sonst nichts — keine Version, keine Worker-Namen, keinen Fehlertext. Ein Statusendpunkt, der so etwas an nicht angemeldete Aufrufer verrät, ist ein Aufklärungsendpunkt; die ausführliche Variante liegt hinter dem Admin-Gate unter `GET /api/ops/workers`.

---

## Siehe auch

* [Audit-Log](Audit-Log-DE) — wer wann was geändert hat
* [Regeln & Sprachen](Regeln-und-Sprachen-DE) — bedingte Behandlung pro Titel
* [Authentifizierung](Authentifizierung-DE) — Benutzer, Rollen und Gruppen
* [Backup](Backup-DE) — portabler `.mfbackup`-Export/-Import (etwas anderes als Snapshots)
* [Datenbank](Datenbank-DE) — das Schema, auf dem diese Migrationen arbeiten
