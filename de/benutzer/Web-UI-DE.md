# Web-UI

> 🌐 [English](Web-UI) · **Deutsch**

Die Oberfläche ist als **Progressive Web App (PWA)** gebaut — sie kann über den Browser „installiert“ werden und ist in **Deutsch und Englisch** verfügbar (Sprachumschalter unten in der Sidebar, pro Benutzer gespeichert — dieselbe Auswahl mit Flaggen steht unter **Dein Profil → Sprache**). Mit welcher Sprache ein *neu angelegtes* Konto startet, legt ein Admin unter **Einstellungen → Design → Standard für neue Konten → Sprache** fest; bestehende Konten bleiben davon unberührt. Derselbe Block setzt auch Theme, Akzentfarbe und — unter **Erweiterte Einstellungen** — die acht zusätzlichen Design-Optionen, mit denen ein neues Konto startet (Leuchteffekt, Kopfzeilenfarbe, abgeschwächte Kopfzeile, Skeleton-Loader, Auswahl-Hervorhebung, Download-Hervorhebung, Knopfdruck-Animation, Icon-Animationen). Ändern kann sie danach jeder auf seiner eigenen Profilseite, und Konten, die schon selbst gewählt haben, bleiben unberührt.

![Screenshot: Übersicht der WebUI](assets/webui-uebersicht.png)

## Navigation (Sidebar)

### Entdecken

| Seite | Pfad | Beschreibung |
|---|---|---|
| **Startseite** | `/` | Suche über alle Quellen, Browse-Kategorien (Neue Animes, Beliebte Animes, Neue Serien, Beliebte Serien, Neue Filme), Zufalls-Anime. Mit konfiguriertem TMDB-Key werden Poster, Bewertungen, FSK, Genres u. v. m. angereichert ([Integrationen](Integrationen-DE)). Reihenfolge, Sichtbarkeit und Bereichs-Layout der Quellen-Blöcke sind konfigurierbar ([Konfiguration → Quellen](Konfiguration-DE)) |
| **Favoriten** | `/favourites` | Pro Benutzer gespeicherte Serien-Lesezeichen |
| **Bibliothek** | `/library` | Heruntergeladene Dateien verwalten und abspielen ([Bibliothek](Bibliothek-DE)) |
| **Warteschlangen** | Modal | Ein Fenster für alle drei Warteschlangen, oben über die Segment-Umschaltung gewechselt: **Downloads** (Live-Fortschritt, [Download-System](Download-System-DE)), **Encoding** (aufgeschobene Encodings nach dem Download, [Encoding](Encoding-DE#encoding-zeitpunkt--queue)) und **Upscaling** (Anime4K, [Anime4K-Upscaling](Anime4K-Upscaling-DE)). Dazu **Alles**, die zusammengeführte Ansicht über alle drei. In der Seitenleiste steht dafür **ein** Eintrag *Warteschlangen*, der das Fenster direkt auf **Alles** öffnet; sein Badge ist die Summe aller drei Warteschlangen. Siehe [unten](#das-warteschlangen-fenster) |
| **Erweiterte Suche** | `/advanced-search` | TMDB-Discover: Genres, Bewertungen, Jahre, Laufzeit, Keywords, Originalsprache, Serien-Status, Sender und Streaming-Anbieter, gruppiert in einem schwebenden Filtermenü mit Schnellauswahlen (nur sichtbar, wenn in CineInfo aktiviert) — siehe [unten](#erweiterte-suche-tmdb-discover) |
| **Kalender** | `/calendar` | Kommende Ausstrahlungstermine & Filmstarts für AutoSync-, Seerr- und Mediathek-Titel (nur sichtbar, wenn in CineInfo aktiviert) ([Kalender](Kalender-DE)) |

### Verwaltung

| Seite | Pfad | Beschreibung |
|---|---|---|
| **Seerr-Anfragen** | `/seerr` | Offene Overseerr-/Jellyseerr-Anfragen ansehen, genehmigen, ablehnen und direkt herunterladen |
| **AutoSync** | `/autosync` | Automatische Serien-Synchronisierung ([AutoSync](AutoSync-DE)) |
| **Statistiken** | `/stats` | Download-, Queue- und Sync-Statistiken |
| **Download-Verlauf** | `/history` | Durchsuchbares Episoden-Protokoll mit Start-/Endzeit und Details ([Download-Verlauf](Download-Verlauf-DE)) |
| **UpTime** | `/uptime` | Live-Monitoring der Quellen-Seiten im Uptime-Kuma-Stil — erscheint, wenn unter Integrationen → UpTime aktiviert ([Integrationen](Integrationen-DE#uptime-überwachung)) |

### System

| Seite | Pfad | Beschreibung |
|---|---|---|
| **Benachrichtigungen** | `/notifications` | Eigene Benachrichtigungsdienste und Events ([Benachrichtigungen](Benachrichtigungen-DE)) |
| **Integrationen** | `/integrations` | Jellyfin/Plex, MediaScan, Seerr, CineInfo/TMDB ([Integrationen](Integrationen-DE)) |
| **Encoding** | `/encoding` | Reencoding-Einstellungen, nur Admin ([Encoding](Encoding-DE)) |
| **Einstellungen** | `/settings` | Globale Einstellungen + Benutzerverwaltung, nur Admin ([Konfiguration](Konfiguration-DE)) |

Menüeinträge, die von [Modulen](Module-DE) beigesteuert werden, tragen eine kleine **„M"-Plakette** neben dem Namen — so sind eingebaute Seiten und Modul-Seiten auf einen Blick unterscheidbar.

## Die neue Startseite (optional)

Die neue Startseite ersetzt den klassischen Entdecken-Block durch Zeilen, die
nach *Frage* statt nach Quelle gruppiert sind. **Jedes Konto wählt sein
eigenes Layout** — wer sie ausprobiert, ändert für niemanden sonst auf der
Instanz etwas.

Drei Wege dorthin, alle dieselbe Einstellung:

- der Banner **„Teste die neue Startseite"** oben auf der klassischen Seite.
  Er erscheint einmal pro Konto und kommt nie wieder, sobald du geantwortet
  hast — egal ob du umschaltest oder auf *Nicht mehr anzeigen* klickst;
- **„Deine Startseite" → Layout** auf der Startseite selbst (der Knopf unter
  den Quellen-Chips im klassischen Layout, das Regler-Symbol neben den
  Filter-Auswahllisten im neuen). *Dem Instanz-Standard folgen* ist dort die dritte
  Option und der Zustand, in dem du startest;
- **Einstellungen → Startseite** für Admins, dort zusätzlich der Standard für
  Konten, die nie selbst gewählt haben.

### Zwei Tabs statt einer langen Bahn

Die Seite ist zweigeteilt, weil sie in einer einzigen Spalte zwei verschiedene
Fragen beantwortet hat: *Was ist mit meinen Sachen los* und *Was soll ich
schauen*. Das erste ist ein Fünf-Sekunden-Blick, das zweite ist Stöbern — und
am einen vorbeizuscrollen, um ans andere zu kommen, hat beides schlechter
gemacht.

- **Übersicht** ist der Tab, auf dem du landest: die Knopfleiste, Quellen, die
  gerade nicht antworten, die Einrichtungs-Checkliste und deine persönlichen
  Zeilen (*Weiterschauen*, *Deine Merkliste*, *Neu in deiner Bibliothek*,
  *Demnächst*, *Lücken schließen*).
- **Entdecken** ist die Stöber-Hälfte: *Könnte dir gefallen*, danach die
  Filterleiste und die Quellen-Zeilen (*Weil du X gesehen hast*, *Neu diese
  Woche*, *Gerade beliebt*, *Filme*).

Der **große Such-Hero ist weg** in diesem Layout. Das Suchfeld sitzt jetzt in
einem klebenden Streifen ganz oben, neben dem Tab-Umschalter, und bleibt so
beim Scrollen erreichbar, statt einen ganzen Bildschirm vor dem ersten Poster
zu belegen. (<kbd>/</kbd> springt weiterhin hinein.)

Welcher Tab offen war, wird **im Konto** gemerkt — die Seite kommt auf jedem
Gerät so zurück, wie du sie verlassen hast. Hat die Übersicht wirklich nichts
zu melden — keine Warteschlange, keine persönlichen Zeilen, Checkliste
erledigt — sagt sie das in einer Zeile und verweist auf *Entdecken*, statt
eine leere Spalte zu zeigen.

Das **klassische Layout bleibt unverändert**: eine lange Seite, keine Tabs,
Such-Hero wo er immer war.

**Deine eigenen Zeilen** (Übersicht) erscheinen jede nur, wenn sie etwas zu
sagen haben — eine frische Installation zeigt keine davon:

- **Weiterschauen** — jede Datei, die du mitten drin gestoppt hast, mit
  Restlaufzeit und Fortschrittsbalken. Ein Klick startet den Player an der
  Sekunde, an der du aufgehört hast.
- **Neu in deiner Bibliothek** — was der Bibliotheks-Scan zuletzt gefunden hat.
- **Deine Merkliste** — deine Favoriten.
- **Demnächst** — die nächsten zwei Wochen aus dem Kalender (braucht den
  CineInfo-Kalender und einen TMDB-Schlüssel).

Jede Überschrift nennt, woher ihr Inhalt kommt — *aus deinen Favoriten*, *aus
dem Kalender*, *aus deinem Wiedergabe-Fortschritt* — und dieser Hinweis
verlinkt auf die Seite, der die Daten gehören.

**Die Entdecken-Zeilen.** **Neu diese Woche** und **Gerade beliebt**
mischen jede aktive Quelle in eine Zeile, abwechselnd sortiert, damit eine
Zeile nie mit zwanzig Karten derselben Quelle beginnt; **Filme** sammelt ein,
was oben noch nicht vorkam. Ein Titel steht **genau einmal** auf der Seite —
die oberste Zeile, in die er passt, gewinnt.

- Jedes Poster trägt ein kleines Herkunfts-Etikett, weil die Überschrift das
  nicht mehr tut. Ein Titel, den zwei Quellen haben, wird **eine** Karte mit
  einem Etikett wie *FilmPalast +1* — **klick das Etikett an**, um die Quelle
  zu wählen.
- **Drei Auswahllisten** darüber — **Quellen**, **Art** und **Status**,
  nebeneinander, mit dem Knopf für die Seiteneinstellungen daneben — sagen, was
  an ist, und filtern zugleich. Es sind dieselben Bedienelemente, die das Handy-Layout
  schon hatte, jetzt in jeder Breite: Die Reihe anklickbarer Chips ist weg. Auf
  einer Instanz mit neun Quellen war sie ein Band aus zwölf Chips, das auf eine
  zweite Zeile umbrach, bevor überhaupt ein Poster zu sehen war — viel
  Bildschirm für einen Filter, den die meisten Besuche nie anfassen. Beide
  Listen erlauben Mehrfachauswahl. Eine unter **Einstellungen → Quellen**
  abgeschaltete Quelle steht **gar nicht** mehr darin — weder ausgegraut noch
  als gesperrter Eintrag: Eine Liste dessen, was man nicht haben kann, ist kein
  Filter, und erklärt wird die Abwesenheit dort, wo der Schalter sitzt. Eine
  nicht erreichbare Quelle steht weiterhin da, markiert als *offline*. **Art**
  (Serien, Filme, 18+ wenn hanime aktiv ist) funktioniert genauso. Die Auswahl
  liegt **am Konto**, die Filter vom Desktop gelten also auch auf dem Handy.
- **Status** beantwortet eine andere Frage als Art: nicht *was ist das*,
  sondern *habe ich das schon*. Zwei Einträge, **Vorhanden** und **Im
  Auto-Sync**, beide standardmäßig **an**. Wählst du einen ab, verschwindet
  jede Karte mit dem entsprechenden Abzeichen aus den Entdecken-Zeilen — und
  weil diese Zeilen einen Reservepool halten, rücken die nächsten Karten nach,
  die Zeile bleibt also so lang wie eingestellt statt kürzer zu werden. Die
  Antworten sind dieselben, die hinter den Abzeichen auf der Karte stecken:
  Was der Filter entfernt, ist genau das, was markiert war. Anders als bei
  Quellen und Art dürfen hier **beide** aus sein — „zeig mir nur, was neu für
  mich ist" ist der Sinn der Sache, und leer machen kann diese Liste die Seite
  von sich aus nicht.
- Der Status-Filter gilt für die **Entdecken**-Zeilen (Neu diese Woche,
  Gerade beliebt, Filme) und bewusst nicht für die persönlichen. *Neu in
  deiner Mediathek* ist eine Liste dessen, was du hast, und *Weiterschauen*
  eine Liste dessen, was du angefangen hast — „Vorhanden" dort herauszufiltern
  würde sie nicht einschränken, sondern leeren.
- Eine Quelle, die nicht antwortet, wird **benannt**, mit einem
  *Erneut versuchen*-Knopf — eine leere Zeile und eine tote Seite sehen nicht
  mehr gleich aus.
- Jede Zeile ist **eine eigene Anfrage** (`/api/home-feed/row/<row>`), und
  Zeilen unterhalb des Falzes werden erst geladen, wenn du hinscrollst. Eine
  nicht antwortende Seite verzögert damit eine Zeile statt der ganzen Seite,
  und eine Startseite, die niemand scrollt, ruft auch keine fünf Seiten ab.
  Die 18+-Quelle wird weiterhin nur abgerufen, wenn sie ausgewählt ist. Jede
  Zeile holt außerdem einen **Vorrat** an Karten über die angezeigte Anzahl
  hinaus — eine abgewählte Quelle oder Art kürzt die Zeile dadurch nicht mehr:
  die nächstbesten Karten rücken nach, und die Zeile behält die eingestellte
  Länge (**Einstellungen → Startseite**, Karten pro Zeile), solange überhaupt
  noch etwas zu zeigen ist.
- **Der Vorrat ist nicht leer.** Die CineInfo-/TMDB-Angaben hinter den
  zurückgehaltenen Karten — Genres, Bewertung, Altersfreigabe,
  Streaming-Plaketten — werden im Hintergrund in Stapeln aufgelöst, während du
  auf die Zeile schaust. Ein geänderter **Quellen**- oder **Art**-Filter lässt
  damit fertige Karten nachrücken statt leerer, die sich einen Moment später
  füllen. Eine einmal geholte Antwort zu einem Titel bleibt außerdem für den
  Rest des Besuchs gemerkt — derselbe Titel in zwei Zeilen kostet also eine
  Abfrage, nicht zwei.
- Poster, die Badges „Vorhanden" und Auto-Sync, die TMDB-Anreicherung und der
  Klick auf eine Karte sind dieselben Bausteine wie auf der klassischen Seite.
  Das Badge **„Vorhanden"** hängt nicht mehr davon ab, über welche Quelle du
  gekommen bist: Der Titel wird gegen den Ordner auf der Platte abgeglichen —
  ohne Rücksicht auf Satzzeichen, Leerzeichen und Groß-/Kleinschreibung, und in
  beide Richtungen. Eine Serie, die eine Seite als *&lt;Titel&gt;:
  &lt;Romaji-Untertitel&gt;* schreibt, wird damit auch in einem Ordner erkannt,
  der nach der zuerst herunterladenden Seite benannt ist. Mit hinterlegtem
  TMDB-Schlüssel wird zusätzlich ein Ordner erkannt, dessen Name mit dem Titel
  der Karte gar nichts gemeinsam hat — siehe
  [Vorhandenes erkennen](Konfiguration-DE#vorhandenes-erkennen-egal-über-welche-quelle-du-kommst).

### Könnte dir gefallen

Die einzige Zeile der Seite, die aus Titeln besteht, die du **nicht** hast.
Sie eröffnet den Tab **Entdecken** mit einem Hero — großes Hintergrundbild,
Handlung, Jahr und Genres — und einer Leiste weiterer Vorschläge dahinter.

Woher sie kommen: Jeder Titel, den du *hast*, trägt in MediaForges Cache
TMDBs eigene *recommendations*-Liste. Zu zählen, wie viele deiner Titel auf
denselben Fremden zeigen, ist ein völlig brauchbares „das würde dir vermutlich
gefallen" — und kostet **keinen einzigen Netzwerkaufruf**, denn die ganze
Auszählung kommt aus Caches, die aus anderen Gründen schon gefüllt sind. Was
schon in der Bibliothek liegt, fliegt raus (eine Entdecken-Zeile, die
vorschlägt, was man besitzt, ist ein Fehler im Kostüm einer Funktion), und
jede Karte nennt bis zu zwei *deiner* Titel, die sie erzeugt haben — ein
schlechter Vorschlag liest sich so als Fehlgriff statt als Rätsel. Bei
Gleichstand entscheidet die TMDB-Bewertung.

- **Neu mischen** würfelt die Zeile neu. Ansonsten hält das Ergebnis sechs
  Stunden pro Konto: ein Neuladen rechnet nie neu, ein heute Morgen
  importierter Titel taucht aber am Nachmittag auf.
- Nur die **fünf Hero-Einträge** bekommen eine vollständige TMDB-Detailabfrage
  (Hintergrundbild, Handlung, Genres), 24 Stunden gecacht. Der Rest bleibt
  Poster-only. Die Startseite muss sofort erscheinen, und dieses Budget kauft
  höchstens fünf Abfragen am Tag.
- **Sie braucht einen TMDB-Schlüssel.** Ohne einen unter
  [CineInfo](Konfiguration-DE) eingerichteten Schlüssel steht statt der Zeile
  ein kurzer Hinweis, der benennt, was fehlt. In diesem Zustand wird nichts
  geholt — ohne Schlüssel gibt es auch keine gecachten Empfehlungen zum Zählen.

**Lücken schließen** steht auf der **Übersicht**, hinter deinen persönlichen
Zeilen. Die Zeile listet Serien mit Löchern — *3 fehlen*, *S2E4, S2E7* — und ein Klick
übergibt den Titel an die normale Suche. Eine Staffel, der eine Folge fehlt,
ist damit einen Klick vom Fertigsein entfernt statt eine Zahl auf der
Statistikseite. Slots, die du unter **Statistik → Medien** auf „ignorieren"
gesetzt hast, bleiben auch hier verborgen.

Nicht jede Lücke ist eine, die man schließen will. Jede Karte trägt oben rechts
ein **×**, das die Serie dauerhaft aus der Zeile nimmt. Geschrieben wird
derselbe Ignorier-Eintrag wie auf der Statistikseite — für die **ganze Serie**,
nicht für die einzelne Episode. Eine hier weggeklickte Serie verschwindet damit
auch aus der Liste **unvollständiger Serien** unter **Statistik → Medien**. Dort
lässt es sich auch zurücknehmen: das Modal *Unvollständig* öffnen, auf den Tab
**Ignoriert** wechseln und die Serie wiederherstellen — sie steht dann an beiden
Stellen wieder.

**Dichte und Modi** sitzen neben den Filter-Auswahllisten:

- **Komfortabel / Kompakt / Liste.** Kompakt passt auf einem breiten Bildschirm
  etwa doppelt so viele Karten; *Liste* lässt die Zeilen nicht mehr seitlich
  scrollen, sondern legt sie als dichtes Textraster aus. Die Wahl wird auf
  deinem Konto gespeichert.
- **Standard / Kinder.** Der Umschalter erscheint erst, wenn ein Admin unter
  **Einstellungen → Startseite → Kindermodus** sowohl *Kindermodus auf der
  Startseite anbieten* angehakt als auch eine PIN gesetzt hat — beides, denn
  ein Modus, den niemand verlassen kann, sperrt das Konto aus seiner eigenen
  Startseite aus. Die Altersgrenze setzt der **Server** beim Bauen der Zeilen
  durch, sie ist also nicht durch Ändern einer URL zu umgehen, und der
  18+-Eintrag wird zur genannten Tatsache statt zum Schalter. Das Betreten fragt
  nie nach etwas, das Verlassen öffnet einen PIN-Dialog. Nach fünf falschen PINs
  bittet der Dialog, vor dem nächsten Versuch zu warten (30 Sekunden, mit jedem
  weiteren Fehlversuch doppelt so lange, höchstens fünf Minuten) — die PIN lässt
  sich so nicht durch Ausprobieren aller Kombinationen erraten. Über den Zeilen steht
  dann, dass die Seite begrenzt ist — sonst sieht eine Grenze, die nichts zu
  entfernen hatte, wie ein wirkungsloser Knopf aus.

**Tastatur.** Pfeiltasten laufen durch eine Zeile, <kbd>↑</kbd>/<kbd>↓</kbd>
wechseln die Zeile und behalten dabei die Spalte, <kbd>Pos1</kbd>/<kbd>Ende</kbd>
springen an die Zeilenenden, <kbd>Enter</kbd> öffnet. Jede Zeile ist **ein**
Tab-Stopp, <kbd>Tab</kbd> springt also von Zeile zu Zeile statt durch vierzig
Poster.

**Die Einrichtungsliste** erscheint auf einer frischen Instanz — Quellen,
TMDB-Key, Bibliotheks-Scan, Module, Medienserver-Profil — und verschwindet von
allein, sobald alles erledigt ist. *Ausblenden* entfernt sie endgültig;
Schritte, die nur ein Admin erledigen kann, werden einem normalen Konto gar
nicht erst gezeigt.

**Rückblick** ist ein Knopf in der Knopfleiste, direkt neben *System*:
gesehene Stunden, meistgesehener Titel, Top-Genre, Downloads, Datenmenge,
meistgenutzte Quelle, größter Einzeldownload — für den gerade beendeten Monat.
Ein Feld und keine Karte auf der Seite, weil ein Rückblick etwas ist, das man
sich ansieht, und nicht etwas, das die Seite unterbricht, die man zum Suchen
geöffnet hat. Die Hälfte *gesehen* stammt aus deinem verknüpften
Jellyfin-/Plex-Profil und fehlt ohne eines schlicht — sie wird **nicht** aus
MediaForges eigenen Wiedergabepositionen geschätzt, denn die kennen nur
Dateien, die MediaForge selbst heruntergeladen hat.

### Dein Jellyfin-/Plex-Profil

Wenn ein Admin einen Medienserver verbunden hat (**Einstellungen →
Integrationen → MediaPlayer**), kannst du unter **Deine Startseite → Dein
Jellyfin-/Plex-Profil** *deinen* Benutzer auf diesem Server auswählen. Dann:

- zeigt **Weiterschauen**, was der Medienserver weiß — inklusive allem, was du
  in der Jellyfin- oder Plex-App begonnen hast und MediaForge nie gesehen hat.
  Diese Karten öffnen den Medienserver statt MediaForges eigenen Player, weil
  dahinter keine lokale Datei steht, und sie sagen, von welchem Server sie
  kommen. Die lokale Zeile wird dabei **ersetzt**, nicht zusammengeführt: zwei
  Zeilen halber Wahrheiten in unterschiedlicher Reihenfolge sind schlechter als
  eine;
- zählt **der Monatsrückblick**, was du dort gesehen hast.

Bilder werden über MediaForge geholt, dein Browser braucht also weder die
Adresse noch das Token des Medienservers — was nebenbei dafür sorgt, dass das
auch von außerhalb dieses Netzwerks funktioniert.

**Das Suchfeld** (auf beiden Startseiten) merkt sich, wonach du gesucht hast,
und zeigt jetzt eine Vorschau beim Tippen: passende Titel **in deiner
Mediathek**, Einträge **auf deiner Merkliste** (die die Serie direkt öffnen,
statt nach ihrem Namen zu suchen) und deine letzten Suchen. Pfeiltasten wählen
aus, <kbd>Enter</kbd> nimmt den markierten Eintrag — oder sucht, wenn nichts
markiert ist, genau nach dem Getippten. <kbd>/</kbd> springt von überall auf
der Seite hinein.

### Die Knopfleiste

Ganz oben im Tab **Übersicht** sitzt eine Reihe Knöpfe und darunter **ein** Feld, dessen
Inhalt vom gedrückten Knopf abhängt. Es beantwortet die Frage, die die
Poster-Zeilen nicht beantworten: Was macht diese Instanz gerade?

- **Warteschlange** — was läuft und was wartet, mit Fortschritt.
- **Aktivität** — was zuletzt fertig wurde (oder fehlschlug).
- **Mediathek** — wie viel du hast und was zuletzt dazukam.
- **Speicher** *(Admins)* — wie voll jeder Download-Pfad ist; ab 90 % wird der
  Balken gelb, ab 95 % rot.
- **System** *(Admins)* — Version, Encoding- und Upscaling-Warteschlange, ob
  der Downloader pausiert ist, und jeder fehlgeschlagene Eintrag.

Ein Klick auf den bereits offenen Knopf schließt das Feld wieder. Welches Feld
offen war, merkt sich MediaForge **an deinem Konto** — die Seite kommt so
zurück, wie du sie verlassen hast. Ein Knopf, hinter dem etwas Wissenswertes
steckt, trägt eine kleine Zahl.

Aktualisiert wird nur das offene Feld (alle 20 Sekunden, und nur solange der
Tab im Vordergrund ist). Die Leiste kostet damit eine Anfrage pro Besuch statt
einer pro Kasten. Auf dem Handy scrollen die Knöpfe seitwärts, das Feld nimmt
die volle Breite.

Admin-Felder sind für ein normales Konto nicht nur versteckt — die Daten
werden gar nicht erst ausgeliefert.

> **Für Modul-Autoren:** `register_home_panel()` fügt einen eigenen Knopf mit
> eigenem Feld hinzu — siehe [Module](Module).

### Einstellungen → Startseite

Welche Zeilen du bekommst, in welcher Reihenfolge und mit wie vielen Karten,
ist eine Einstellung und keine Entscheidung, die jemand anders für dich
getroffen hat. **Einstellungen → Startseite** hat sie — und dasselbe Fenster
öffnet der **Regler-Knopf** neben der Chip-Reihe auf der Startseite selbst.
Das ist der Weg für Konten ohne Admin-Rechte (`/settings` ist Admins
vorbehalten).

- **Zeilen** — zwei Gruppen. Die **Entdecken-Zeilen** („Neu diese Woche",
  „Gerade beliebt", „Filme", „Weil du … gesehen hast") lassen sich wie
  gewohnt per Ziehen oder Pfeil in die gewünschte Reihenfolge bringen. Die
  **Dashboard-Widgets** („Weiterschauen", „Deine Merkliste", „Neu in deiner
  Bibliothek", „Demnächst", „Lücken schließen") haben hier nur noch den
  An/Aus-Schalter — wo sie sitzen, stellst du ein, indem du die Karte selbst
  auf der **Übersicht** ziehst, oder über **Spalten** /
  **Kartenreihenfolge** weiter unten. In beiden Fällen gilt: eine
  abgeschaltete Zeile wird gar nicht erst geholt, „Demnächst" auf einer
  Installation ohne TMDB-Schlüssel auszublenden spart also auch die Arbeit
  dahinter.
- **Karten pro Zeile** — 10, 20, 30, 40 oder 60.
- **Spalten** — 2 oder 3. Ein schmales Fenster fällt von selbst auf weniger
  zurück; auf dem Handy stapeln sich die Karten zu einer Spalte, erste Spalte
  zuerst — was am Desktop von links nach rechts gelesen wird, liest sich am
  Handy von oben nach unten.
- **Kartenreihenfolge** — in welcher Spalte jede Karte sitzt und in welcher
  Reihenfolge. Ziehen einer Karte auf der Übersicht schreibt dieselbe
  Einstellung, Liste und Brett sind also zwei Sichten auf eine Anordnung.
  (Zwei frühere Layouts wurden entfernt: das frei positionierbare
  Kartenraster, das sich mit jeder Aktualisierung biss, und die vier
  benannten Sektionen.)
- **Startseiten-Tabs** — wie Dashboard und Entdecken angeordnet sind, drei
  Varianten: *Dashboard und Entdecken als Tabs* (Standard — Wechsel per
  Tab-Leiste), *Nur Entdecken* (Dashboard samt Sperr- und
  Widget-hinzufügen-Knopf komplett weg, Seite startet immer bei Entdecken)
  oder *Alles auf einer Seite* (beide Bereiche gestapelt auf einer Seite —
  Dashboard über Entdecken — ganz ohne Tab-Leiste und ohne Umschalten). Bei
  Tabs legt **Starten mit** fest, welcher zuerst aufgeht — Dashboard
  (Standard) oder Entdecken; bei den anderen beiden Varianten fällt die
  Option weg, da es dort keinen ersten Tab zu wählen gibt. Gilt nur für dich,
  wie alles andere auf dieser Karte.
- **Auf die Vorgabe dieser Installation zurücksetzen** — gibt die Seite an
  das zurück, was der Admin eingestellt hat.

Ein **Admin** sieht eine zweite Hälfte: *Vorgabe für neue Konten*, mit
derselben Zeilenliste, den Karten pro Zeile, den **Standard-Chips** (welche der
aktiven Quellen und Arten beim ersten Besuch aus sind — eine unter *Quellen*
abgeschaltete Quelle hat von vornherein keinen Chip) und dem Schalter „Neue
Startseite verwenden". Eine Änderung der Vorgabe überschreibt nie, was ein
Benutzer schon gewählt hat — jeder Teil einer Benutzer-Einstellung löst sich
erst dann von der Vorgabe, wenn der Benutzer genau diesen Teil ändert.

Das klassische Layout bleibt die Voreinstellung, behält einen Block je Quelle
mit eigenen Zeilen und bleibt das, was Dashboard-Widget-Module erweitern. Der
Wechsel greift beim nächsten Laden von `/` — kein Neustart nötig.

> **Für Modul-Autoren:** eine mit `register_home_feed_source()` registrierte
> Quelle taucht von selbst in diesen Zeilen und in der Chip-Reihe auf — siehe
> [Module](Module-DE). Die klassische Startseite hat ihre Zeilen fest im
> Template und kann Modul-Quellen deshalb nicht zeigen.


## Das Warteschlangen-Fenster

Seit Juli 2026 liegen alle drei Warteschlangen in **einem** Fenster. Es wird über
*Warteschlangen* in der Seitenleiste (oder das Queue-Symbol in der mobilen
Kopfzeile) geöffnet; die Segment-Umschaltung oben wechselt zwischen **Alles**,
**Downloads**, **Kodierung** und **Upscaling**, jeweils mit der Anzahl dessen,
was noch läuft. *Alles* ist die zusammengeführte Ansicht — eine Liste über alle
drei Warteschlangen. Die Seitenleiste hat dafür genau einen Eintrag — kein
Untermenü mehr, seit alle drei ohnehin in diesem Fenster liegen —, und sein Badge
ist die Summe der drei Warteschlangen.

- **Ein laufendes Element oben, groß.** Poster, Titel, Episode, Herkunft und
  eine Zeile, die sagt, was gerade passiert — Tempo, Restzeit, Größe, Sprache.
  Darunter die Stationen, die ein Download durchläuft, *Download → Encoding →
  Upscaling → Bibliothek*, damit nicht nur die Prozentzahl sagt, wo er steht.
  Encoding- und Upscaling-Jobs leuchten an ihrer eigenen Station.
- **Alles andere als schmale, nummerierte Zeilen** in drei Gruppen: **Braucht
  dich** für alles, was auf eine Entscheidung wartet (Captcha, fehlgeschlagen,
  teilweise fertig), **Als nächstes** in der Reihenfolge der Abarbeitung und
  **Heute fertig** mit der Uhrzeit. Die farbige Kante links benennt die Station
  statt den Status zu wiederholen: violett für Downloads, gelb für Encoding,
  blau für Upscaling, grün für fertig, rot wenn es dich braucht.
- **Fehlerhafte Zeilen lassen sich aufklappen.** Ein rotes Chevron vor dem Titel
  markiert sie; ein Klick auf die Zeile (oder Enter/Leertaste bei Fokus) klappt
  den Fehler darunter auf. Bei Downloads steht eine Zeile je fehlgeschlagener
  Episode mit ihrem Episodencode, Encoding und Upscaling zeigen ihre einzelne
  Meldung. Das Feld bleibt beim Aktualisieren der Liste offen, damit eine lange
  ffmpeg-Meldung in Ruhe gelesen werden kann. Aufträge, die zwar durchgelaufen
  sind, bei denen aber einzelne Dateien fehlgeschlagen sind, tragen den Hinweis
  ebenfalls — obwohl ihr Status *abgeschlossen* lautet.
- Fährt man über eine Zeile, tritt an die Stelle des Statuswortes die passende
  Knopfreihe — nach oben/unten, entfernen, abbrechen, neu starten. Auf
  Touch-Geräten sind die Knöpfe dauerhaft sichtbar. Ein Klick auf diese Knöpfe
  klappt den Fehler nicht auf.
- *Fertige aufräumen* entfernt abgeschlossene, fehlgeschlagene und abgebrochene
  Einträge aus der gerade gezeigten Auswahl. *Alles pausieren* erscheint, wenn
  es etwas zu pausieren gibt und die große Karte es nicht ohnehin schon anbietet.

Auf dem Handy füllt das Fenster den Bildschirm, die vier Umschalter teilen sich
die Breite, und die Episoden-Spalte entfällt, damit Titel und Status Platz
behalten.

## Suche

Die Suchleiste auf der Startseite durchsucht je nach gewählter Quelle:

- **AniWorld** — Anime-Suche über die aniworld.to-API
- **serienstream.to** — Seriensuche über serienstream.to
- **FilmPalast** — Filmsuche über die Autocomplete-API; Treffer-URLs werden automatisch validiert (auch bei Umlauten im Titel)
- **MegaKino** — Film- & Seriensuche über die megakino.to-JSON-API
- **filmo.to** — Filmsuche über die serverseitig gerenderte Ergebnisseite (inkl. Poster)
- **9anime** / **Aniwaves** — Anime-Seriensuche, rein englischsprachige Kataloge; werden nur abgefragt, wenn die Quelle aktiviert ist (standardmäßig aus, keine Altersbestätigung nötig)
- **hanime** — Erwachsenen-Suche (18+); wird nur abgefragt, wenn die Quelle aktiviert ist

Eine Quelle, die ein [Modul](Module-DE) über `register_search_source()` registriert, reiht sich von selbst in diese Liste ein — dafür ist nichts zu konfigurieren, und sie wird nach denselben Regeln abgefragt wie eine eingebaute Quelle. Ein Modul, das nur `register_provider()` aufruft (URL-Auflösung, keine Stichwortsuche), bekommt jetzt ebenfalls einen Schalter hier, standardmäßig aktiv wie jede andere Quelle — vorher tauchte es in dieser Liste gar nicht auf, obwohl das Einfügen einer seiner URLs bereits funktionierte.

Das **Stream-Suchfenster** — der Knopf *Suchen* / *Streams suchen* in der Erweiterten Suche, in den Eintrags-Details des Kalenders und im geteilten Detail-Modal, das ein Modul einbinden kann — fragt **jede aktive Quelle** in deiner eigenen Reihenfolge ab, Modul-Quellen eingeschlossen. Vorher waren dort vier Seiten fest verdrahtet (AniWorld, serienstream.to, FilmPalast, MegaKino), filmo.to, 9anime und Aniwaves fehlten also. Die Option *„Deaktivierte Quellen auch aus den Suchergebnissen ausblenden"* wird beachtet, und Erwachsenen-Quellen bleiben opt-in.

## Erweiterte Suche (TMDB Discover)

`/advanced-search` ist eine Filter-Suche auf Basis der TMDB-Discover-API — praktisch, wenn man noch keinen konkreten Titel im Kopf hat. Die Seite erscheint nur in der Sidebar, wenn unter Integrationen → CineInfo die **Erweiterte Suche** aktiviert ist.

Die Filter sind in vier Gruppen aufgeteilt, umgeschaltet über das schwebende Menü links (auf dem Handy öffnet es sich über den Button oben rechts als Drawer). Die Zahl am Menüeintrag zeigt, wie viele Filter in dieser Gruppe gerade aktiv sind.

| Gruppe | Filter |
|---|---|
| **Grundlagen** | Medientyp (Serien/Filme), Sortierung, Genres, Genres ausschließen |
| **Bewertung & Jahr** | Mindestbewertung, Mindestanzahl Stimmen, Erscheinungsjahr von/bis, Laufzeit von/bis |
| **Streaming** | Streaming-Region, Anbieter einschließen, Anbieter ausschließen |
| **Details** | Keywords, Originalsprache, Serien-Status, Sender |

Darunter liegen sechs **Schnellauswahlen** (Top-Anime, Beliebte Serien, Beliebte Filme, Neu dieses Jahr, Action & Thriller, Geheimtipps) — ein Klick setzt einen kompletten Filtersatz und sucht sofort.

Hinweise:

- **Mindestanzahl Stimmen** ist der Filter, der „nach Bewertung sortieren“ überhaupt brauchbar macht: ohne ihn steht oben, was drei Leute mit 10,0 bewertet haben.
- **Serien-Status** und **Sender** gelten nur für Serien und werden bei Filmen ausgeblendet. Beim Wechsel des Medientyps werden außerdem die Genres zurückgesetzt, weil TMDB für Serien und Filme unterschiedliche Genre-IDs verwendet.
- **Anbieter-Filter brauchen eine Streaming-Region** — ohne Region weiß TMDB nicht, wo etwas läuft.
- Aktive Filter erscheinen als Chips über den Ergebnissen; das ✕ am Chip entfernt genau diesen Filter und sucht erneut.
- Die Ergebnisse sind mit Seitenzahlen und Sprungfeld paginiert. TMDB liefert pro Abfrage maximal 10.000 Treffer, dort endet die Seitenzahl — dann lieber die Filter enger setzen.
- Die Filter bleiben 24 Stunden gespeichert, die zuletzt geladene Ergebnisseite 5 Minuten. Ein Seitenwechsel wirft die Auswahl also nicht weg.
- Beim Überfahren einer Ergebniskarte (auf dem Handy dauerhaft sichtbar) erscheinen zwei Buttons: **Suchen** startet die Stream-Suche für diesen Titel über **jede aktive Quelle** in deiner eigenen Reihenfolge — Modul-Quellen eingeschlossen, deaktivierte übersprungen, Erwachsenen-Quellen nur nach Opt-in ([Suche](#suche)). **Details** öffnet die vollständige TMDB-Beschreibung samt Bewertung, Stimmenanzahl, Jahr, Staffelzahl, Genres und Originalsprache — vorher stand dieser Text nur gekürzt in einem Hover-Overlay, das auf dem Touchscreen gar nicht erreichbar war. Im Details-Dialog gibt es einen eigenen **Streams suchen**-Button, man kann also erst lesen und dann suchen.
- Karten für bereits heruntergeladene oder in AutoSync eingetragene Titel sind entsprechend markiert.

## Sprachen & Provider bei der Auswahl

| Key | aniworld.to | serienstream.to |
|---|---|---|
| 1 | German Dub | German Dub |
| 2 | English Sub | English Dub |
| 3 | German Sub | English Dub (German Sub) |
| 4 | English Dub | — |

Als Provider stehen die aktiven Hoster zur Wahl (aktuell VOE, Vidmoly, Vidoza, VeeV) — die App prüft beim Start automatisch, welche Extraktoren funktionsfähig sind.

## Statistiken

Die Statistikseite (`/stats`) bündelt Download-, Queue-, Mediathek- und Sync-Kennzahlen und stellt sie als Diagramme dar. Ein **Zeitraum-Umschalter** im Seitenkopf (7 / 30 / 90 / 365 Tage) gilt für alle Verlaufs-Diagramme; der Zeitraum wird allein über `/api/stats/trends` geladen, ein erneuter Bibliotheks-Scan findet dabei nicht statt.

**KPI-Zeile.** Downloads, Datenvolumen, Ø-Geschwindigkeit und Erfolgsquote für den gewählten Zeitraum. Jede Karte trägt eine kleine Sparkline und ein Trend-Abzeichen, das die neuere Hälfte des Zeitraums mit der älteren vergleicht. Die Geschwindigkeits-Karte ist anklickbar und öffnet das Detail-Modal.

**Verlaufs-Diagramme.**

- **Downloads pro Tag** — erfolgreich vs. fehlgeschlagen als zweireihiges Flächendiagramm.
- **Volumen pro Tag** — heruntergeladene Datenmenge als Balken.
- **Geschwindigkeit im Zeitverlauf** — Tagesdurchschnitt in MB/s.
- **Aktivität nach Wochentag & Stunde** — Heatmap, die zeigt, wann deine Downloads tatsächlich laufen.

**Aufteilung.** Donut-Diagramme nach Provider und nach Auslöser (manuell, Auto-Sync, …), dazu horizontale Balken für Sprachen und deine Top-Titel.

**Queue & Auto-Sync.** Queue-Status als Donut über alle sechs Zustände sowie ein Auto-Sync-Ring, der zeigt, wie viele der konfigurierten Jobs aktiv sind — mit gefundenen Episoden und Zeitpunkt der letzten Prüfung.

**Gesamtzahlen.** Eine kompakte Faktenleiste mit den Lebenszeit-Werten (Downloads, Episoden, Filme, Fehlschläge, letzte 24 h, Ø-Dauer, Gesamtvolumen) — unabhängig vom gewählten Zeitraum.

Die Verlaufs-Diagramme lesen aus der episodengenauen Download-Verlaufstabelle. Bei einer frischen Installation — oder wenn die Aufbewahrungsfrist des Verlaufs alles bereinigt hat — zeigen die Diagramme einen leeren Zustand, während die KPI-Karten auf die Gesamtzahlen zurückfallen.

Alle Diagramme werden als Inline-SVG von MediaForges eigenem Chart-Modul gezeichnet — keine externe Chart-Bibliothek, kein CDN. Sie folgen dem aktiven Theme (inklusive [Theme Packs](Theme-Packs-DE)) und sind vollständig responsiv; ein Hover oder Tipp auf eine Reihe, einen Balken, ein Segment oder eine Heatmap-Zelle zeigt den exakten Wert.

**Auf dem Smartphone** sind alle Diagramme zunächst eingeklappt — ein Tipp auf den Titel öffnet sie — damit Zahlen und Tabellen nicht unter einem Stapel bildschirmhoher Diagramme verschwinden. Die Tabellen in den Modals werden dort ebenfalls zu je einer beschrifteten Karte pro Zeile, statt seitlich zu scrollen.

### Kategorie „Media“ (optional)

Ist **Medien-Statistik** in den [Einstellungen → Mediathek](Konfiguration-DE) aktiviert, erscheint eine zusätzliche Kategorie **Media**, deren Daten aus der [Bibliothek](Bibliothek-DE) stammen und vom dortigen Datei-Watcher aktuell gehalten werden:

- **Filme**, **Serien**, **Episoden**, **Belegter Speicher** (samt Gesamt-Dateizahl), **Unvollständig** und **Duplikate** als KPI-Karten.
- Diagramme für **Vollständigkeit** (Anteil kompletter Serien), **Auflösungen**, **Codecs**, die **größten Serien** nach Speicherbedarf und — wenn mehr als ein Bibliotheks-Speicherort konfiguriert ist — den Speicherbedarf **je Speicherort**.
- **Unvollständig** ist anklickbar und öffnet ein Modal mit allen Serien, die Lücken haben — fehlende Episoden innerhalb einer Staffel oder eine fehlende Staffel — samt Speicherort und den fehlenden Stellen (z. B. `S1E3, S2`).
- **Duplikate** ist anklickbar und öffnet ein Modal mit Medien, die mehrfach mit derselben Identität vorhanden sind — gleicher Serien-/Filmtitel, gleiche Staffel und Episode (und im Sprachtrennungs-Modus dieselbe Sprache) — aber mit unterschiedlichen Dateien. Häufigster Fall ist dieselbe Episode in zwei Auflösungen (z. B. 480p und 720p): Auflösung und Codec sind bewusst **nicht** Teil des Abgleichs, sodass genau unterschiedliche Qualität auffällt. Filme werden über den Dateinamen abgeglichen, damit verschiedene Filme in einem Ordner nicht zusammengefasst werden. Zu jedem Duplikat zeigt das Modal Auflösung, Codec, Größe und den vollständigen Dateipfad jeder Kopie und markiert die **größte Kopie** grün, damit sofort klar ist, welche du behalten solltest. Eine Zusammenfassung oben nennt Anzahl der Gruppen und Dateien sowie den Speicherplatz, den du freigeben würdest, wenn du je Gruppe nur die größte Kopie behältst — dazu ein Donut über die Auflösungs-Verteilung. Ein Suchfeld filtert die Tabelle nach Titel.

Die **Sprache gehört zur Identität**, die deutsche und die englische Fassung derselben Episode sind also keine Duplikate voneinander. Ist die Sprachtrennung aus, kennt MediaForge dafür keinen Ordner — die Sprache steckt über den Platzhalter `{language}` der Namensvorlage im Dateinamen und wird von dort ausgelesen (ersatzweise aus den Staffel-/Ordnernamen).

Als Kopie zählen nur *unterschiedliche Dateien*: dieselbe Datei, die über zwei sich überlappende Bibliotheks-Speicherorte erreichbar ist, wird einmal gezählt — abgeglichen über den echten Pfad (unter Windows ohne Beachtung der Groß-/Kleinschreibung). Speicherorte, die nicht mehr konfiguriert sind, werden komplett ignoriert und ihre übrig gebliebenen Scan-Daten beim nächsten Bibliotheks-Scan entfernt. Ein alter Cache-Eintrag eines gelöschten Custom Path ließ zuvor jede Episode wie ein Duplikat aussehen.

Die Listen der Duplikate und der unvollständigen Serien werden **erst bei Bedarf geladen, seitenweise**, und stecken nicht mehr in den Daten der Statistik-Seite. Bei einer großen Mediathek macht das den Unterschied: 90 000 Dateien ergeben zehntausende Duplikat-Gruppen, die zuvor vollständig in die Antwort der Seite serialisiert wurden — rund 28 MB bei jedem Aufruf, ganz gleich ob du das Modal je geöffnet hast. Zusätzlich werden die Ergebnisse serverseitig zwischengespeichert und erst nach einem abgeschlossenen Bibliotheks-Scan neu berechnet.

Alle drei Modals (Geschwindigkeits-Details, unvollständige Serien, Duplikate) haben dasselbe Layout: Kopfzeile mit Icon, Zusammenfassungsleiste mit Kennzahlen, ein Diagramm wo sinnvoll und eine durchsuchbare Tabelle mit **Seitenblätterung zu je 20 Einträgen** — der angezeigte Bereich steht über den Seitenzahlen. Die Suche filtert die gesamte Liste, nicht nur die sichtbare Seite, und springt zurück auf Seite 1. Im Modal für unvollständige Serien bleibt deine Auswahl beim Blättern und Filtern erhalten, du kannst also über mehrere Seiten hinweg ankreuzen und alles auf einmal ignorieren; der Zähler neben dem Button zeigt, wie viele ausgewählt sind. Auf dem Smartphone wird jede Tabellenzeile zu einer eigenen beschrifteten Karte.

Die Vollständigkeit wird rein aus der lokalen Mediathek über Nummern-Lücken ermittelt; eine Serie, der nur die neuesten, noch nicht erschienenen/geladenen Episoden fehlen (ohne Lücke), gilt als vollständig.

## Favoriten

Die **Favoriten**-Seite (`/favourites`) enthält deine **benutzerbezogenen Serien-Lesezeichen**. Füge eine Serie über die Serienseite hinzu (die ♥-Schaltfläche in der Detailansicht); jeder Benutzer hat seine eigene Liste. Praktisch als schnelle Merkliste für Serien, die du verfolgst oder beginnen möchtest.

Jeder Favorit wird als Karte mit Metadaten-Badges für **Typ** (Film / Serie), **Quelle** (AniWorld, SerienStream, Megakino, …) und die beim Speichern gewählte **Sprache** angezeigt. Sobald Favoriten vorhanden sind, kannst du über eine Steuerleiste nach Namen **suchen**, **sortieren** (zuletzt hinzugefügt, älteste zuerst, Name A–Z / Z–A) und die Liste nach Quelle, Typ oder Sprache **gruppieren**.

Jede Karte bietet drei Aktionen: **Öffnen** springt zur Detailansicht der Serie, **Auto-Sync** (nur Serien) öffnet direkt die [Auto-Sync](AutoSync-DE)-Einrichtung für diese Serie, und **Entfernen** löscht das Lesezeichen.

## Wiedergabe & Streaming

Anime und Serien lassen sich direkt im Browser ansehen — entweder aus einer **heruntergeladenen** Datei ([Bibliothek](Bibliothek-DE)) oder **direkt vom Provider gestreamt**, ohne herunterzuladen.

![Screenshot: In-Browser-Player](assets/player-streaming.png)

### Direkt-Streaming (ohne Download abspielen)

Jede Episode in der Such-/Serienansicht hat einen **Play-Button (▶)**. Ein Klick streamt die Episode sofort:

1. Die App löst den Provider-Stream auf und leitet bei HLS-Quellen die **native Playlist/Segmente des Providers** durch den Server (nur mit den nötigen Headern) — kein FFmpeg, kein Re-Encode, flüssige Wiedergabe und sofortiges Springen.
2. Ist die Quelle kein HLS, greift automatisch ein server-seitiger **HLS-Transcode** (FFmpeg) als Fallback.
3. **Die Quelle ist live umschaltbar** — über das Kennzeichen in der Titelzeile des Players, siehe [Der Player](#der-player) unten.

### Der Player

Die Bedienelemente liegen **über dem Bild** und blenden sich nach ein paar
Sekunden Ruhe aus. Das Video verliert dadurch keine Höhe an eine Leiste.

**Steuerung.** Play/Pause und vier Sprungtasten: je 10 s und 30 s vor und
zurück. Mehrfaches Tippen summiert sich und wird einmal ausgeführt — viermal
vorwärts springt also 40 s am Stück, statt den Stream viermal neu zu starten.

**Spuren und Qualität.** Untertitel, Tonspur, Qualität und Geschwindigkeit
werden in der Leiste gewählt (auf dem Handy im Einstellungs-Blatt):

| Auswahl | Datei aus der Bibliothek | Direct Play |
|---|---|---|
| Untertitel | jede eingebettete Textspur, bei Bedarf nach WebVTT umgewandelt; bildbasierte Spuren (PGS, VobSub) werden stattdessen ins Bild gezeichnet | was die HLS-Quelle des Providers mitliefert |
| Tonspur | jede eingebettete Spur, mit Sprache und Kanalzahl | die alternativen Tonspuren des Providers, falls vorhanden |
| Qualität | Original plus 1080p / 720p / 480p / 360p | die eigenen Stufen des Providers, sonst dieselben Downscales |
| Tempo | 0,5× – 2× | 0,5× – 2× |

Ein Wechsel von Tonspur, Qualität oder einem bildbasierten Untertitel **startet
die serverseitige Umwandlung neu** — FFmpeg kann das in einer laufenden Ausgabe
nicht umschalten. Die Position bleibt erhalten, die Wiedergabe läuft nach einer
kurzen Pause an derselben Stelle weiter.

**Kapitel, Intro und Vorschau.** Kapitel in der Datei erscheinen als Kerben in
der Fortschrittsleiste und werden in der Vorschau benannt. Für heruntergeladene
Dateien erzeugt der Server im Hintergrund Vorschaubilder; bis sie fertig sind,
zeigt die Vorschau nur die Zeit. Anime-Episoden mit Aniskip-Daten bekommen einen
Knopf **Intro überspringen**, der nur innerhalb des markierten Bereichs
erscheint.

**Als Nächstes.** Gegen Ende einer Folge wird die nächste mit Countdown
angeboten. Der automatische Start lässt sich im Einstellungsmenü abschalten; die
Einstellung merkt sich der Browser.

**Touch.** Doppeltipp links oder rechts springt 10 s, Wischen hoch/runter regelt
rechts die Lautstärke und dunkelt links das Bild ab, langes Drücken gibt 2×
Tempo, Wischen nach unten schließt den Player. Die Fortschrittsleiste lässt sich
mit dem Finger ziehen — im alten Player wurden nur Maus-Ereignisse ausgewertet,
auf dem Handy passierte gar nichts.

**Tastatur.**

| Taste | Aktion |
|---|---|
| `Leertaste` / `K` | Play / Pause |
| `←` / `→` | 10 s zurück / vor |
| `Umschalt` + `←` / `→` | 30 s zurück / vor |
| `J` / `L` | 10 s zurück / vor |
| `↑` / `↓` | Lautstärke |
| `0` – `9` | zu 0 % – 90 % springen |
| `C` | Untertitel ein / aus |
| `M` | Stumm |
| `F` | Vollbild |
| `P` | Bild im Bild |
| `<` / `>` | langsamer / schneller |
| `N` | nächste Folge |
| `Esc` | schließen (bzw. offenes Menü schließen) |

### Die Quellenauswahl (nur bei Direct Play)

Wird eine Episode gestreamt statt von der Platte abgespielt, trägt die
Titelzeile ein Kennzeichen mit laufendem Hoster, Sprache und Auflösung. Es ist
gleichzeitig der Knopf für die **Quellenauswahl**.

Die Liste zeigt alle Hoster der Seite **für alle Sprachen**, nicht nur für die
auf der Serienseite gewählte. Jeder Eintrag wird gemessen: Der Server löst den
Link auf und stoppt die Zeit bis zur ersten Antwort; das Ergebnis erscheint als
Signalbalken mit Zeitangabe. Ein Hoster, der zwar gelistet, aber tot ist, ist
damit sichtbar, bevor man hinwechselt. Messungen werden einige Minuten
zwischengespeichert, **Neu prüfen** erzwingt eine frische Runde.

Beim Wechsel bleibt die Position erhalten. Bricht die laufende Quelle mitten in
der Folge weg, zeigt der Player keinen toten Fehlerbildschirm, sondern schlägt
die nächstbeste Quelle mit kurzem Countdown vor und wechselt von selbst, wenn
man nichts anderes wählt.

In einem SyncPlay-Raum ist die Auswahl gesperrt — ein Quellenwechsel würde alle
anderen im Raum aus dem Takt bringen.

### Resume pro Benutzer

Die Abspielposition wird **pro Benutzer** gespeichert. Beim erneuten Öffnen eines teilweise gesehenen Titels (heruntergeladen oder gestreamt) erscheint **Fortsetzen** (an der gespeicherten Zeit) oder **Von vorne**.

### Gemeinsam ansehen (Syncplay)

Der Player hat einen **Gemeinsam-ansehen**-Button, der einem [Syncplay](https://syncplay.pl)-Raum beitritt. Play/Pause/Springen werden mit allen anderen im Raum synchronisiert — auch mit Nutzern der **Syncplay-Desktop-App** mit mpv/VLC, da der Server das echte Syncplay-Protokoll spricht. Der Syncplay-Server wird unter [Einstellungen → Syncplay](Konfiguration-DE#syncplay) konfiguriert.

### Web-Konsole

Admins können unter [Einstellungen → Allgemein](Konfiguration-DE#web-konsole) eine schreibgeschützte **Web-Konsole** aktivieren, die die Live-Ausgabe der App/FFmpeg direkt im Browser spiegelt — praktisch zur Diagnose eines Streams oder Downloads ohne Shell-Zugriff.

## Weitere UI-Funktionen

- **Update-Hinweis:** Die App prüft alle 24 h auf neue Versionen (GitHub-Releases bzw. `models`-Branch bei Dev-Installationen) und zeigt einen Badge in der Sidebar.
- **Versionsanzeige:** Unten in der Sidebar (`vX.Y.Z`, bei Dev-Installation mit Commit-Hash).
- **Hell/Dunkel-Theme** und responsives Layout für Mobilgeräte.
- **Prefetch:** Ein Hintergrund-Worker wärmt alle 15 Minuten Browse-Listen, Poster und TMDB-Daten vor, damit die Startseite sofort lädt.
- **Dev-Infos:** Beiträge in der Dev-Infos-Ansicht lassen sich einzeln als gelesen markieren; der Sidebar-Badge zeigt die Anzahl ungelesener Beiträge und aktualisiert sich sofort. Der Gelesen-Status gilt instanzweit, nicht pro Benutzer. Jeder Beitrag hat einen Typ: *Feature*, *Fix*, *Ankündigung*, *Warnung*, *Wichtig* oder *Release*. **Warnungen** erscheinen zusätzlich als ausblendbares Banner oben auf der Startseite. **Wichtig**-Beiträge zeigen dieses Banner **und** öffnen auf der Startseite ein Popup, das sich nicht wegklicken lässt — mit dem Bestätigen wird der Beitrag als gelesen markiert und die Dev-Infos-Seite geöffnet. Das Popup erscheint so lange erneut, bis der Beitrag als gelesen markiert ist (es ist keine browserlokale Ausblendung). **Release**-Beiträge kündigen eine Version an: Das Banner auf der Startseite zeigt die Überschrift, die Versionsnummer und einen **Zu den Updates**-Button, der direkt zu Einstellungen → Updates springt; auf der Dev-Infos-Seite steht der Text und darunter eine aufklappbare **Changelog**-Box mit den Release Notes dieser Version. Kein Popup.

## „Weil du X gesehen hast"

Eine persönliche Startseiten-Zeile aus dem, was ohnehin auf der Platte liegt — keine Bewertungen, kein kollaboratives Signal, kein Nutzergraph. MediaForge hat nichts davon, und so etwas aus dem Sehverhalten eines einzelnen Haushalts zu erfinden wäre Astrologie mit Fortschrittsbalken.

Verlässlich ist dagegen: was du zu Ende gesehen hast, was in der Bibliothek liegt, und was der TMDB-Cache über beides schon weiß. Der zuletzt **beendete** Titel wird zum Ausgangspunkt (Aktualität schlägt „am meisten gesehen" — was jemand gestern Abend beendet hat, sagt mehr über heute als ein Marathon vor zwei Jahren), und Titel der Bibliothek mit gemeinsamen Genres werden vorgeschlagen, sortiert nach Überschneidung.

Drei bewusste Grenzen:

* Die Zeile **nennt ihren Ausgangspunkt** in der Überschrift. Sie ist die einzige Zeile der Startseite, die rät, und ein Vorschlag, den niemand auf einen Grund zurückführen kann, ist ein Vorschlag, dem niemand traut — X zu nennen macht aus einer schlechten Karte „falsch geraten" statt „warum steht das hier".
* Schon gesehene Titel fallen raus, der Ausgangspunkt selbst ebenfalls.
* Gibt es keinen Ausgangspunkt oder keine Genre-Information dazu, **erscheint die Zeile nicht**. Eine Überschrift ohne Inhalt darunter wirkt wie ein Fehler.

Alles kommt aus den Caches — nie von der Platte, nie aus dem Netz. Die Startseite ist das Erste, was nach dem Login rendert, und eine Zeile, die auf einen Dateisystem-Durchlauf wartet, ist der Weg, auf dem eine Übersichtsseite sich schlechter anfühlt als die Liste, die sie ersetzt hat.

In der Standardreihenfolge steht sie hinter „Weiterschauen": Was du bereits angefangen hast, schlägt alles, was hier erschlossen werden kann. Kinderkonten bekommen die Zeile gar nicht, da der Ausgangspunkt aus dem gemeinsamen Fortschritts-Topf käme.

## Skeletons und Leerzustände

Jede Seite hatte ihren eigenen Wartezustand erfunden — hier ein Spinner, dort „Lädt…", woanders eine leere Fläche. Drei Probleme, mit steigenden Kosten: Es sah nach drei Anwendungen aus; eine leere Fläche ist nicht von „hier ist nichts" zu unterscheiden, man weiß also nicht, ob man warten oder gehen soll; und Inhalt, der in eine leere Box fällt, lässt die Seite springen.

Jetzt gibt es einen Satz Bausteine (`mf_components.css` + `window.MFSkeleton`), geformt wie das, was kommt — die echten Karten landen genau in dem Platz, den der Platzhalter gehalten hat. Das Schimmern ist ein Farbverlauf, der durchläuft, kein Aufblinken der Deckkraft: Dutzende gleichzeitig pulsende Kästen wirken wie eine Störungsanzeige, ein Durchlauf wirkt wie Fortschritt. Bei `prefers-reduced-motion` steht es still.

Leerzustände sind die andere Hälfte: Sie sagen, was fehlt — und wo es einen gibt, auch den Weg dahin.

## Offline-Verhalten (PWA)

MediaForge lässt sich auf den Startbildschirm legen und empfängt Push-Nachrichten, war aber bislang nur dem Namen nach eine PWA: Der Service Worker legte zwei Dateien in den Cache und lieferte sie nie aus — es gab überhaupt keinen Fetch-Handler — die App wurde also weiß, sobald das Netz zuckte.

Jetzt behandelt er Anfragen, mit drei bewusst verschiedenen Regeln:

| Anfrage | Strategie |
|---|---|
| `/static/…` | Zuerst Cache, Auffrischung im Hintergrund. Ein Stylesheet von der Platte ist der Unterschied zwischen sofortigem Rendern und kurz ungestylt aufblitzen |
| Seitenaufrufe | Zuerst Netz, dann Cache, zuletzt die Offline-Seite |
| Alles andere, **inklusive `/api/`** | Nur Netz, nie gecacht |

Die letzte Zeile ist die wichtige. API-Antworten zu cachen, damit die App „offline funktioniert", ist verlockend und wäre aktiv schädlich: Eine Warteschlange, die drei laufende Downloads behauptet, während der Server nicht erreichbar ist, oder eine Bibliotheksliste voller heute Morgen gelöschter Dateien, ist schlimmer als ein ehrliches „du bist offline". Veraltete Betriebsdaten liest man als Wahrheit.

Die Offline-Seite zeigt deshalb **gar keine Daten** und sagt das auch. Range-Anfragen (Video) gehen unangetastet durch — der Player verlässt sich auf die 206-Behandlung des Servers, und ein Service Worker, der dort „hilft", zerstört das Spulen. Nicht-GET-Anfragen werden nie abgefangen: Ein aus dem Cache wiederholter POST wäre ein doppelt eingereihter Download.

> **Offline-Wiedergabe — Episoden für einen Flug herunterladen — ist nicht umgesetzt.** Das braucht Background Fetch (nur Chromium), Range-Behandlung und ein Konzept für das Speicherkontingent; eine halbfertige Variante, die still die ersten 40 MB einer Datei behält, ist schlechter als gar keine.
## Katalog

`/catalogue` zeigt die **vollständige A–Z-Liste** einer Quellen-Seite — AniWorlds rund 2.400 Animes und SerienStreams rund 10.800 Serien — sodass du beliebig viele Titel markieren und auf einmal übergeben kannst. In der Seitenleiste steht der Eintrag unter **Home**, neben Erweiterter Suche und Favoriten.

| Bedienelement | Wirkung |
| --- | --- |
| Quellen-Chips | Die Liste ist eine gemeinsame A–Z-Liste; die Chips schränken sie auf eine Quelle ein. Ein Titel, den beide Seiten führen, ist EINE Zeile mit einer Pille je Seite — ein Klick auf die Pille legt fest, woher geladen wird. Eine in den Einstellungen ausgeschaltete Quelle wird angezeigt, ist aber nicht auswählbar. |
| Status-Chips | Schränken auf das ein, was schon in der Mediathek liegt, bereits in der Warteschlange steht oder auf Auto-Sync läuft. Jeder Chip trägt eine mitlaufende Anzahl. |
| Filter | Sofortsuche über den sichtbaren Titel **und** die Alternativtitel der Seite — „Shingeki no Kyojin" findet „Attack on Titan". |
| Alle angezeigten auswählen | Markiert, was der aktuelle Filter übrig lässt, nicht den ganzen Katalog. |
| Details | Cover, Beschreibung, Genres, Jahr und die Episodenliste eines Titels, mit einem Haken an jeder Episode, die schon auf der Platte liegt. Staffel 1 klappt sofort auf, die übrigen laden beim Aufklappen — jede ist eine Live-Abfrage bei der Quellen-Seite. Das Öffnen ändert die Markierung nie. |
| Nur fehlende Episoden | Standardmäßig an: bereits vorhandene Episoden werden gar nicht erst eingereiht. |

Markierte Titel bleiben über Filtern, Quellenwechsel, Details-Modal und Neuladen der Seite erhalten.

### Warteschlange oder Auto-Sync

- **In die Warteschlange** — ein Eintrag je Serie mit allen Episoden, die es heute gibt.
- **Auto-Sync-Aufträge anlegen** — ein Auto-Sync-Auftrag je Serie. **Nur für Admins**, genau wie das Anlegen auf der Auto-Sync-Seite: ein wiederkehrender Auftrag lädt noch lange nach dem Klick weiter. Dieser Klick lädt nichts herunter; der Auto-Sync-Worker übernimmt die Serie und holt auch künftige Episoden. Bei laufenden Serien ist das meist das, was man eigentlich will.

Da `/api/download` eine Episodenliste braucht, muss die Auswahl erst aufgelöst werden: jede Serienseite und jede ihrer Staffeln wird abgerufen. Das passiert **auf dem Server**, eine Serie nach der anderen mit kurzer Pause, als Hintergrund-Auftrag, den du beobachten und stoppen kannst — Tab schließen oder wegnavigieren stoppt ihn nicht, und beim Zurückkommen wird die Fortschrittsanzeige wieder aufgenommen. Der Auftrag taucht außerdem unter **Einstellungen → Betrieb** auf wie jeder andere Worker.

Die gewählte Sprache gilt für die gesamte Auswahl — deshalb ist eine **Sprachgruppe** (Einstellungen → Downloads) hier meist die bessere Wahl: jede Serie hat andere Sprachen, und eine einzelne feste Sprache scheitert bei einer großen Auswahl an einem guten Teil davon.

Es gibt bewusst **keine Obergrenze** dafür, wie viele Serien eine Aktion tragen darf: den ganzen Katalog zu markieren ist ein legitimer Wunsch, und die Kosten einer großen Auswahl werden dort aufgefangen, wo sie hingehören — eine Serie nach der anderen, in einem Hintergrund-Auftrag, den du stoppen kannst — und nicht dadurch, dass die Anfrage abgelehnt wird.
