# Unterstützte Seiten

> 🌐 [English](Supported-Sites) · **Deutsch**

Diese Seite listet die Quell-Seiten, von denen heruntergeladen werden kann, sowie die im Hintergrund genutzten Video-Hoster (Extraktoren). Wie die Extraktion in einen Download passt, steht unter [Download-System](Download-System-DE).

## Seiten-Anbieter

Von diesen Seiten können URLs übergeben werden:

| Seite | URL | Status | Hinweise |
| --- | --- | --- | --- |
| AniWorld | aniworld.to | ✅ Funktioniert | Anime, Deutsch/Englisch Dub & Sub |
| SerienStream | serienstream.to | ✅ Funktioniert | Serien, Deutsch/Englisch Dub (die alte `s.to`-Domain wurde deaktiviert) |
| FilmPalast | filmpalast.to | ✅ Funktioniert | Filme, Deutsch Dub |
| MegaKino | megakino.to | ✅ Funktioniert | Filme & Serien, Deutsch Dub (ein Post = eine Staffel) |
| hanime | hanime.tv | ✅ Funktioniert | **Nicht jugendfrei / 18+**, standardmäßig deaktiviert — in den Einstellungen mit Altersbestätigung aktivierbar. Hentai; japanischer Ton + Untertitel; ein Franchise gilt als eine Serie |

## Video-Extraktoren

Die Hoster, die im Hintergrund den Stream liefern:

| Extraktor | Status | Zuletzt getestet |
| --- | --- | --- |
| VOE | ✅ Funktioniert | 06/26 |
| Vidoza | ✅ Funktioniert | 04/26 |
| Vidmoly | ✅ Funktioniert | 06/26 |
| Filemoon | ✅ Funktioniert | 04/26 |
| Doodstream | ✅ Funktioniert | 04/26 |
| Vidara | ✅ Funktioniert | 07/26 |
| Veev | ✅ Funktioniert | 06/26 |
| Vidavaca | ✅ Funktioniert | 07/26 |
| Vidsonic | ⏳ Nicht implementiert | — |
| Upbolt | ⏳ Nicht implementiert | — |
| Streamtape | ⏳ Nicht implementiert | — |
| LoadX | ⏳ Nicht implementiert | — |
| Luluvdo | ⏳ Nicht implementiert | — |

## Priorisierte Extraktoren pro Seite

- **AniWorld** — VOE, Filemoon, Vidmoly
- **SerienStream** — VOE, Vidoza
- **FilmPalast** — VOE (bald Vidara und Vidsonic)
- **MegaKino** — VOE, Vidara, Vidavaca
- **hanime** — eigener AES-128-HLS-Stream (kein Fremd-Hoster); Metadaten und der signierte Stream werden über einen Headless-Browser aufgelöst

## Siehe auch

- [Download-System](Download-System-DE) — wie Downloads, Extraktoren und der Captcha-Löser funktionieren
- [Konfiguration](Konfiguration-DE) — DNS-Einstellungen, falls eine Seite vom ISP blockiert wird
