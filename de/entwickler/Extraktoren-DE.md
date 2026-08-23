# Extraktoren

> 🌐 [English](Extractors) · **Deutsch**

Extraktoren lösen die Embed-URL eines Video-Hosters in einen **direkten Stream-Link** (meist HLS/MP4) auf, den yt-dlp/FFmpeg herunterladen kann.

## Status der Hoster

Aktiv geschaltet (`SUPPORTED_PROVIDERS` in `config.py`):

| Hoster | Modul | Besonderheiten |
|---|---|---|
| VOE | `voe.py` | Mehrstufige Deobfuskation des Inline-Player-JSON (ROT13, Junk-Entfernung, doppeltes Base64, Byte-Shift, Umkehrung); fällt auf eine Redirect-URL in der Seite zurück, Captcha-Unterstützung. Standard-Provider der meisten Modell-Klassen |
| Vidmoly | `vidmoly.py` | Schlichtes Inline-JS — die `file: '…m3u8'`-URL wird aus den `<script>`-Tags herausgelesen. Referer `https://vidmoly.biz` erforderlich; View-URLs werden zuvor in Embed-URLs umgeschrieben |
| Vidoza | `vidoza.py` | Schlichte Inline-JW-Player-Config, `src: "…"` per Regex, keine Deobfuskation |
| VeeV | `veev.py` | Braucht einen Headless-Browser (patchright): Die CDN-URL funktioniert nur mit den Session-Cookies + User-Agent, für die sie ausgestellt wurde. `download_from_veev()` holt URL/Cookies/UA einmal, schließt den Browser und überträgt per parallelen HTTP-Range-Requests — umgeht damit die generische yt-dlp/ffmpeg-Pipeline. Modelle behandeln VeeV **nicht** als Sonderfall: `_download_via_hoster()` in `models/common/common.py` routet anhand des *aufgelösten Hosts*, dadurch funktioniert es in jeder Model-Familie und in jedem Drittanbieter-Modul automatisch. Verfügbarkeits-Check via `/api/veev/check` |
| Vidara | `vidara.py` | API-basiert: `POST <host>/api/stream` mit dem Filecode liefert die m3u8. Der API-Host stammt aus der Embed-URL, damit alle rotierenden Mirror-Domains von Vidara funktionieren |
| Vidavaca | `vidavaca.py` | Vidara-Klon — dasselbe `/api/stream`-Schema, die Extraktion wird an die Helfer in `vidara.py` delegiert |

Vorhanden, aber deaktiviert (auskommentiert in `SUPPORTED_PROVIDERS`):

| Hoster | Modul | Besonderheiten |
|---|---|---|
| Doodstream | `doodstream.py` | Signierte, kurzlebige Links: `pass_md5`-URL + Token werden aus der Embed-Seite gelesen, der finale Link aus Zufallsstring, Token und einem Unix-Ablaufzeitpunkt zusammengesetzt |
| Filemoon | `filemoon.py` | Zwei Strategien: die moderne Byse-REST-API (`/api/videos/<code>`, AES-256-GCM-Payload, dessen Key aus `key_parts` zusammengesetzt wird), sonst Altseiten mit dem Dean-Edwards-Obfuskator `eval(function(p,a,c,k,e,d))` |
| LoadX | `loadx.py` | Stub — beide Funktionen werfen `NotImplementedError` |
| Luluvdo | `luluvdo.py` | Stub — beide Funktionen werfen `NotImplementedError` |
| Streamtape | `streamtape.py` | Stub — beide Funktionen werfen `NotImplementedError` |

`hanime.py` liegt ebenfalls in `extractors/provider/`, ist aber kein Hoster und
steht nicht in `SUPPORTED_PROVIDERS` — siehe den nächsten Abschnitt.

## hanime (Sonderfall — Browser-basiert, kein Fremd-Hoster)

hanime.tv nutzt keinen externen Video-Hoster, sondern liefert eigenes
**AES-128-verschlüsseltes HLS**. Seit dem Astro-Umbau **signiert die Seite jeden
`/api/v8`-Request** (Handshake über `auth.hanime.tv` + Signatur pro Request) und
der Player lädt den Stream **erst nach dem Klick aufs Poster** — reines HTTP
kommt also nicht an die Daten. Der Provider teilt seine Arbeit deshalb auf:

- **Browsen / Suche** — der unsignierte Host `search.htv-services.com`, reines
  HTTP (kein Browser). Deshalb laden die Startseiten-Karten sofort.
- **Detail + Stream** — ein Headless-Browser (`patchright`, dieselbe Abhängigkeit
  wie VeeV) in `models/hanime_tv/browser.py`. `fetch_video(slug)` liest die
  Metadaten aus `ld+json` + DOM der Seite (Titel, Poster, Tags, Censored,
  Franchise-Episoden) und klickt für den Stream das Play-Overlay, um die
  `…highwinds-cdn.com/….m3u8` abzufangen. Ergebnisse werden 5 min gecacht
  (Pro-Slug-Lock), sodass das Öffnen eines Titels nur einen Browser startet.

Der Extraktor `extractors/provider/hanime.py` stellt `get_direct_link_from_hanime`
(liefert die m3u8 über den Scraper) und `download_from_hanime` bereit.

Der Stream ist **AES-128-verschlüsselt**, daher kann yt-dlp ihn nicht direkt
herunterladen — die Segmente müssen zuerst entschlüsselt werden. Den Download
übernimmt deshalb ein einzelner **FFmpeg**-Durchlauf, der die Segmente holt und
AES-128 nativ entschlüsselt (`-allowed_extensions ALL`, weil die Segmente als
`.html` getarnt sind; `crypto` in der Protocol-Whitelist; und ein Referer, damit
der `sign.bin`-Key geladen werden kann). Die bekannte Manifest-Dauer ergibt einen
echten Fortschrittsbalken.

## Auto-Discovery

`extractors/__init__.py` lädt beim Import **alle Module** aus `extractors/provider/` und registriert jede Funktion, deren Name mit `get_direct_link_from_`, `get_preview_image_link_from_` oder `get_subtitles_from_` beginnt, im Dict `provider_functions`:

```python
provider_functions["get_direct_link_from_voe"](embed_url)
```

Der Modell-Code wählt den Extraktor nicht anhand des Labels, das die Streaming-Seite
neben das Embed geschrieben hat — Seiten beschriften einen Link häufig mit
„Vidara“, während der Redirect auf einer voe.sx-Seite landet. `get_direct_link_for()`
löst zuerst den Redirect auf und schlägt den Netloc in `HOST_PROVIDER_MAP` nach
(exakt oder als Subdomain-Suffix); das Label der Seite ist nur der Fallback.

Beim App-Start probt `_get_working_providers()` (web/app.py) jeden Eintrag aus `SUPPORTED_PROVIDERS` mit einem leeren URL-String: Wirft der Extraktor `NotImplementedError`, gilt er als nicht implementiert; jede andere Exception heißt „implementiert“ (er hat die leere URL korrekt abgelehnt). Nur funktionsfähige Provider erscheinen in der UI (`WORKING_PROVIDERS`).

## Neuen Extraktor hinzufügen

1. **Datei anlegen:** `src/mediaforge/extractors/provider/<hoster>.py`
2. **Funktion implementieren** (Namenskonvention beachten — `<hoster>` klein geschrieben):

```python
import logging
logger = logging.getLogger(__name__)

try:
    from ...config import GLOBAL_SESSION, is_source_unavailable
except ImportError:
    from mediaforge.config import GLOBAL_SESSION, is_source_unavailable


def get_direct_link_from_<hoster>(embed_url: str) -> str:
    if not embed_url:
        raise ValueError("Empty URL")
    resp = GLOBAL_SESSION.get(embed_url)
    if is_source_unavailable(resp.text, resp.status_code):
        raise ValueError("Source removed")
    # ... HTML/JS parsen, Stream-URL extrahieren ...
    return direct_link
```

3. **Provider aktivieren:** Namen in `SUPPORTED_PROVIDERS` (`config.py`) eintragen — die Schreibweise muss `func_name = f"get_direct_link_from_{p.lower()}"` entsprechen.
4. **Header definieren:** Falls der Hoster spezielle Header braucht, in `PROVIDER_HEADERS_D` (Download) und ggf. `PROVIDER_HEADERS_W` (Watch) in `config.py` ergänzen — diese werden beim yt-dlp-/FFmpeg-Aufruf mitgegeben.
5. Optional: `get_preview_image_link_from_<hoster>()` für Vorschaubilder und `get_subtitles_from_<hoster>()` für Untertitelspuren (`[{"url", "lang", "label"}]`, im Fehlerfall `[]` zurückgeben — Untertitel dürfen nie einen Download scheitern lassen).
6. Optional: Liefert der Hoster den Link auch unter weiteren Domains, diese in `HOST_PROVIDER_MAP` ergänzen, damit falsch beschriftete Embeds trotzdem aufgelöst werden.

## Externe Hoster (`register_hoster`)

Die Schritte 1–5 oben ("Neuen Extraktor hinzufügen") gelten, wenn man
MediaForges eigenen Quellcode bearbeiten kann. Ein Drittanbieter-Modul unter
`~/.mediaforge/thirdparties/<name>/` kann keine Datei in
`extractors/provider/` ablegen — dieses Verzeichnis wird nur innerhalb des
Source-Trees automatisch erkannt — und ruft stattdessen aus dem eigenen
`register(app)` `register_hoster()` (`mediaforge/extractors/__init__.py`) auf:

```python
from mediaforge.extractors import register_hoster

def register(app):
    register_thirdparty(item_id="my_hoster_mod", label="My Hoster", ...)
    register_hoster(
        "my_hoster_mod",
        name="MyHoster",
        get_direct_link=get_direct_link_from_myhoster,
        headers={"Referer": "https://myhoster.example/"},
        host_patterns=("myhoster.example",),
    )
```

Das erledigt dasselbe, was die Schritte 3–4 oben von Hand machen — Name in
`SUPPORTED_PROVIDERS` eintragen, Funktion in `provider_functions` einhängen,
Header in `PROVIDER_HEADERS_D`/`PROVIDER_HEADERS_W` mergen — plus
`host_patterns` in `HOST_PROVIDER_MAP` und ein Refresh von
`WORKING_PROVIDERS`, damit der neue Hoster sofort angeboten wird, ohne
Neustart. Der vollständige Vertrag inkl. Deinstallations-/Cleanup-Verhalten
steht im Abschnitt "Hosters (register_hoster)" von
`.examples/thirdparties/README.md`.

## Hilfsmittel und Konstanten aus `config.py`

| Funktion / Konstante | Zweck |
|---|---|
| `GLOBAL_SESSION` | Thread-sichere niquests-Session mit realistischen Headern und DoH-DNS |
| `MEDIAFORGE_TEMP_DIR` | Gemeinsames Scratch-Verzeichnis (`<os-temp>/mediaforge`) für Dateien in Arbeit: Rohdownloads, ffmpeg-Durchläufe, Temp-Ausgaben von Encoding/Upscaling. Zwischendateien hier ablegen und erst nach Fertigstellung an den Zielort verschieben, damit ein langsames oder Netzwerk-Ziel nie eine unvollständige Datei sieht. Vorher `os.makedirs(MEDIAFORGE_TEMP_DIR, exist_ok=True)` aufrufen — ein Neustart oder Tmp-Cleaner kann es entfernt haben. |
| `MEDIAFORGE_CONFIG_DIR` | Konfigurations-/Datenverzeichnis pro Benutzer (`~/.mediaforge`) |
| `is_source_unavailable(html, status)` | Erkennt entfernte Videos (404/410/451 + HTML-Marker) ohne zusätzlichen Request |
| `check_redirect_available(url)` | Folgt dem Redirect der Streaming-Seite und prüft, ob der Hoster das Video noch hat (curl_cffi mit Chrome-Impersonation gegen Cloudflare) |
| `resolve_redirect_url(url)` | Liefert die finale Hoster-URL hinter einem Redirect |

## Captcha-Integration

Erkennt ein Extraktor eine Captcha-Seite (`is_captcha_page` aus `playwright/captcha.py`), kann er `solve_captcha(...)` aufrufen. Läuft der Aufruf im Queue-Worker, ist über Thread-Local die `queue_id` gesetzt — dadurch wird die Lösung **interaktiv in der WebUI** angeboten (Live-Screenshot + Klick-Weiterleitung). Der Chromium läuft mit Stealth-Patches, Netzwerk-Adblock und Schutz gegen Ad-Overlays.

## Provider-Vertragstests

Ein Anbieter geht auf eine sehr bestimmte Art kaputt: Die Seite ändert still ihr Markup, der Parser findet keine Episoden mehr, und Auto-Sync meldet „konnte die Serienseite nicht lesen". Im Code hat sich nichts geändert, also ist in der CI nichts aufgefallen — das erste Signal ist ein Issue von jemandem, dessen Downloads seit drei Tagen stehen.

Zwei Prüfungen schließen diese Lücke, und sie sind bewusst getrennt.

**Offline** (`tests/test_provider_contracts.py`, Teil der normalen Suite). Parst die aufgezeichneten Fixtures in `tests/contracts/` und prüft, dass der Parser weiterhin dasselbe herausholt — Episoden-URLs passen noch auf das `episode_pattern` des Anbieters, Staffeln und Episoden werden gefunden. Das fängt **unsere** Regressionen: Ein Refactoring, das die Episodenerkennung bricht, lässt den Pull Request scheitern, der es eingeführt hat. Ohne Netz, läuft also überall.

**Live** (`MEDIAFORGE_CONTRACT_LIVE=1`, Workflow `provider-contracts.yaml`, täglich). Holt die echte Seite und prüft die *Form* dessen, was zurückkommt. Das fängt **deren** Änderungen. Bewusst nicht in `ci.yaml`: Eine ausgefallene Seite würde sonst einen unbeteiligten Pull Request rot machen, und eine Prüfung, die aus Gründen scheitert, die der Autor nicht beheben kann, wird erst ignoriert und dann abgeschaltet. Gemeldet wird als Kommentar an einem einzigen offenen `provider-contract`-Issue statt täglich ein neues.

Zahlen werden mit einer Untergrenze verglichen, nicht auf Gleichheit — eine Serie bekommt Episoden dazu, und eine Prüfung, die wegen einer neuen Folge anschlägt, glaubt niemand. Unverändert bleiben muss, dass es *überhaupt* Episoden, Staffeln und einen Titel gibt.

### Fixture aufzeichnen

```bash
python tests/contracts/record.py aniworld https://aniworld.to/anime/stream/<slug>
```

Der Rekorder entfernt Skripte und Inline-Handler und **verweigert** eine Seite mit Sitzungsmerkmalen (`logout`, `csrf`, …) sowie eine, in der der Parser keine Episoden gefunden hat — einen kaputten Parse aufzuzeichnen würde den kaputten Zustand als den erwarteten festschreiben. Nichts von einem Erwachsenen-Anbieter kommt dort hinein; die Fixtures liegen in einem öffentlichen Repository.

Scheitert die Live-Prüfung und die Offline-Prüfung nicht, hat sich die Seite geändert: Parser reparieren, neu aufzeichnen — danach schützt der Offline-Test die neue Form.
