# Regeln & Sprachen

> 🌐 [English](Rules-and-Languages) · **Deutsch**

Der Tab **Regeln & Sprachen** (Einstellungen → Regeln & Sprachen, nur Admin) vereint die zwei Funktionen, die dieselbe Frage aus verschiedenen Richtungen beantworten: *Wie soll genau dieser Titel behandelt werden?*

---

## Download-Regeln

Jede Entscheidung über einen Download — Zielqualität, Encoding danach, Zielordner — war bisher ein einziger globaler Schalter. Das funktioniert bis zur ersten Ausnahme, und es gibt immer eine erste Ausnahme: Dieser eine Anime soll 1080p bleiben, jene Sammlung gehört in einen anderen Ordner, Downloads von einem bestimmten Anbieter sollen nie hochskaliert werden, weil die Quelle schon sauber ist.

Eine Regel ist **Bedingungen → Aktionen**.

### Auswertung

Regeln laufen nach **Priorität, kleinste Zahl zuerst**. Jede Regel, deren Bedingungen alle zutreffen, steuert ihre Aktionen bei; spätere Treffer überschreiben frühere. Eine Regel mit **Stopp** beendet die Auswertung an dieser Stelle.

Eine Regel **ohne Bedingungen trifft immer zu** — praktisch als Vorgabe mit niedriger Priorität, die spätere, speziellere Regeln überschreiben.

### Bedingungen

| Feld | Typ |
|---|---|
| `title`, `provider`, `language`, `media_type`, `genre`, `url`, `requested_by` | Text |
| `season`, `episode`, `year` | Zahl |

| Operator | Bedeutung |
|---|---|
| `is`, `is_not` | Exakte Übereinstimmung |
| `contains`, `not_contains` | Teilzeichenkette |
| `starts_with` | Präfix |
| `matches` | Regulärer Ausdruck (Groß-/Kleinschreibung egal) |
| `gt`, `lt` | Zahlenvergleich |

Bedingungen sind eine flache **UND**-Liste. Keine Verschachtelung, kein ODER — „zwei verschiedene Fälle“ sind zwei Regeln, und so beschreibt man es auch mündlich.

Zwei Dinge scheitern bewusst **geschlossen** statt offen:

* Eine Bedingung auf ein Feld, das dieser Build nicht kennt, trifft nie zu. Eine Regel, die niemand auswerten kann, darf nicht still zu „immer wahr“ werden und anfangen, ihre Aktionen anzuwenden.
* Ein ungültiger regulärer Ausdruck trifft nie zu. Das ist ein Konfigurationsfehler, kein Treffer.

### Aktionen

`quality`, `language`, `language_profile`, `target_folder`, `priority`, `encode_after`, `upscale_after`, `download_subtitles`, `skip`, `notify`.

Aktionen sind ein fester, geprüfter Satz. Ein Aktionsschlüssel, den dieser Build nicht kennt, wird beim Speichern **verworfen**, nicht gespeichert — eine Einstellung, die als gesetzt angezeigt wird und nichts tut, ist schlimmer als eine, die abgelehnt wurde.

### Regeln testen

**Regeln testen** wertet die gespeicherten Regeln gegen einen gedachten Download aus, den man beschreibt. Das Ergebnis zeigt, welche Regeln **in welcher Reihenfolge** gegriffen haben, und die zusammengeführten Aktionen. Einer Engine, die nur ihr Urteil verkündet, vertraut niemand.

---

## Sprachprofile

Die globale Einstellung „bevorzugte Sprache“ beantwortet die Frage einmal für die ganze Bibliothek — die falsche Granularität für die Bibliotheken, um die es hier geht: eine Anime-Sammlung mit deutschen Untertiteln, eine Serien-Sammlung auf Deutsch synchronisiert und eine Handvoll Titel, bei denen nur der Originalton in Frage kommt, alles in derselben Installation.

Ein **Profil** ist eine geordnete Ausweichkette plus ein Schalter:

| Einstellung | Bedeutung |
|---|---|
| Sprachkette | z. B. `de, en, ja` — in bevorzugter Reihenfolge |
| Erster Treffer (Vorgabe) | Nimm die erste vorhandene Sprache der Kette |
| Alle | Lade jede vorhandene Sprache der Kette |

Die Kette wird entdoppelt, die **Reihenfolge bleibt aber erhalten** — die Reihenfolge ist der ganze Sinn des Feldes.

### Titel binden

Titel werden über die **Serien-URL** an ein Profil gebunden, nicht über die TMDB-ID. Ein guter Teil des Katalogs hat keinen TMDB-Treffer und würde still auf die globale Einstellung zurückfallen — genau die Überraschung, die diese Funktion beseitigen soll.

### Auflösungsreihenfolge

1. Die Aktion `language_profile` einer Regel
2. Die ausdrückliche Bindung am Titel
3. Die globale Spracheinstellung

Dass eine Regel die Titelbindung schlägt, macht Massenregeln nützlich („alles von Anbieter X nutzt Profil Y“), ohne die Kontrolle pro Titel wegzunehmen. Das Ergebnis meldet mit, welche der drei Ebenen entschieden hat — das ist die erste Frage, wenn die Antwort überrascht.

---

## Siehe auch

* [Download-System](Download-System-DE) — die Warteschlange, in die diese Regeln münden
* [Betrieb](Betrieb-DE) — Ruhezeiten, die einschränken, *wann* Downloads laufen
* [Konfiguration](Konfiguration-DE) — die globalen Einstellungen, die eine Regel überschreibt
