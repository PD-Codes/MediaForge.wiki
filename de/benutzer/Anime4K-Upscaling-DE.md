# Anime4K-Upscaling

> 🌐 [English](Anime4K-Upscaling) · **Deutsch**

Die App kann Episoden mit den **Anime4K-GLSL-Shadern** hochskalieren (z. B. 720p/1080p → 1080p/1440p/4K). Die Shader werden mitgeliefert bzw. bei Bedarf automatisch heruntergeladen.

![Screenshot: Upscale-Queue](assets/anime4k-queue.png)

## Modi

| Modus | Beschreibung |
|---|---|
| `disabled` | Kein Upscaling (Standard) |
| `after_download` | Jede fertig heruntergeladene Episode wird sofort in die Upscale-Queue gelegt — alle Episoden eines Download-Auftrags landen dabei in **einem** gemeinsamen Eintrag, der Folge für Folge wächst (nur wenn beim Auftrag „Upscale“ angehakt wurde) |
| `during_download` | Upscaling im Download-Prozess |

Unabhängig davon können Dateien jederzeit manuell aus der [Bibliothek](Bibliothek-DE) in die Upscale-Queue gelegt werden (einzelne Episoden, Staffeln oder ganze Titel).

## Einstellungen

| Einstellung | Werte | Standard |
|---|---|---|
| Engine | `auto`, `mpv`, `libplacebo` | `auto` |
| Shader-Preset | `A`, `B`, `C`, `D` | `B` |
| Shader-Qualität | `high`, `low` | `high` |
| Ziel-Auflösung | `1080p`, `1440p`, `4k`, `source` | `1080p` |
| Original ersetzen | an/aus | an |
| Ausgabe-Codec | `libx264`, `libx265`, `copy` | `libx264` |
| CRF | 0–51 | `18` |
| Encoder-Preset | `ultrafast` … `veryslow` | `medium` |

Zu den Anime4K-Presets: **A** (restauriert, für stark komprimierte Quellen), **B** (ausgewogen, Standard), **C** (schnell/leichtgewichtig), **D** (maximale Qualität). Die Qualitätsstufe wählt zwischen den High-End- und Low-End-Varianten der Shader.

## Engines

- **mpv**: Nutzt mpv im Encoding-Modus mit GLSL-Shadern. Die UI prüft, ob das installierte mpv Encoding unterstützt (unter Windows wird mpv automatisch heruntergeladen).
- **libplacebo**: FFmpeg-Filter `libplacebo` mit denselben Shadern.
- **auto**: Wählt automatisch eine verfügbare Engine. Der Button „Engines prüfen“ zeigt, was auf dem System funktioniert.

## Queue-Verhalten

- Eigener Worker, ein Upscale-Auftrag zur Zeit, mit Live-Fortschritt (bei Mehrdatei-Aufträgen anteilig pro Datei).
- Die Warteschlange ist das Segment **Upscaling** im vereinheitlichten Warteschlangen-Fenster. Auf dem Handy über den Queue-Button in der Kopfzeile öffnen und dort auf das Segment wechseln.
- Upscaling startet nie auf einer Datei, die ein Encoding noch braucht — siehe [Encoding → Zusammen mit Upscaling](Encoding-DE#zusammen-mit-upscaling). Stehen beide Schritte auf *nach dem Download*, läuft das Encoding zuerst und übergibt die fertige Datei.
- Aufträge können abgebrochen, gelöscht und umsortiert werden; nach Neustart werden unterbrochene Aufträge zurückgesetzt.
- Gerendert wird immer zuerst in eine Temp-Datei — `<name>_<id>_upscale_tmp.mkv` in MediaForges Scratch-Verzeichnis auf dem Temp-Laufwerk — und das Ergebnis erst nach Erfolg an seinen Zielort verschoben; ein Abbruch beschädigt das Original also nicht und es landet keine unvollständige Datei in der Bibliothek.
- Schlägt nur ein Teil der Dateien fehl, wird der Auftrag als abgeschlossen mit Fehlervermerk markiert.
- Bei `after_download` startet das Upscaling bereits, während die restliche Staffel noch lädt: neue Folgen werden an den laufenden Auftrag angehängt, in die Queue kommt nur, was auch wirklich auf der Platte liegt. Wird der Auftrag abgebrochen, werden auch die restlichen Folgen dieses Downloads nicht mehr eingereiht.

> **Hinweis:** Upscaling ist rechenintensiv. CRF 18 mit Preset `medium` liefert sehr gute Qualität; für schwächere Systeme `out_preset` auf `fast`/`veryfast` stellen.
