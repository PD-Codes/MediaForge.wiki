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
| MegaKino | wird zur Laufzeit ermittelt (keine mitgelieferte Domain) | ✅ Funktioniert | Filme & Serien, Deutsch Dub (ein Post = eine Staffel). Die Seite vergibt eine neue nummerierte Domain, sobald die aktuelle gesperrt wird — MediaForge ermittelt die aktive, statt sie mitzuliefern; siehe [Domain-Fallback (Mirrors)](Konfiguration-DE#domain-fallback-mirrors). Sie ist zudem auf DataLife Engine umgezogen; ältere gespeicherte URLs werden automatisch umgeschrieben |
| filmo.to | filmo.to | ✅ Funktioniert | Filme, mehrere Sprachen pro Film (anders als FilmPalast/MegaKino) |
| 9anime | 9anime.or.at | ✅ Funktioniert | Anime-Serien, **nur Englisch** — standardmäßig deaktiviert, aktivierbar unter Einstellungen → Quellen. Keine Altersbestätigung nötig: keine nicht jugendfreie Quelle |
| Aniwaves | aniwaves.ru | ✅ Funktioniert | Anime-Serien, **nur Englisch** — standardmäßig deaktiviert, aktivierbar unter Einstellungen → Quellen. Keine Altersbestätigung nötig: keine nicht jugendfreie Quelle |
| hanime | hanime.tv | ✅ Funktioniert | **Nicht jugendfrei / 18+**, standardmäßig deaktiviert — in den Einstellungen mit Altersbestätigung aktivierbar. Hentai; japanischer Ton + Untertitel; ein Franchise gilt als eine Serie |

## Video-Extraktoren

Die Hoster, die im Hintergrund den Stream liefern:

| Extraktor | Status | Zuletzt getestet |
| --- | --- | --- |
| VOE | ✅ Funktioniert | 08/26 |
| Vidoza | ✅ Funktioniert | 08/26 |
| Vidmoly | ✅ Funktioniert | 08/26 |
| Vidara | ✅ Funktioniert | 08/26 |
| Veev | ✅ Funktioniert | 08/26 |
| Vidavaca | ✅ Funktioniert | 08/26 |
| Megaplay | ✅ Funktioniert | 08/26 |
| EchoVideo | ✅ Funktioniert | 08/26 |
| OneAnime | ✅ Funktioniert | 08/26 |
| Filemoon | ⏳ Nicht implementiert | — |
| Doodstream | ⏳ Nicht implementiert | — |
| Vidsonic | ⏳ Nicht implementiert | — |
| Upbolt | ⏳ Nicht implementiert | — |
| Streamtape | ⏳ Nicht implementiert | — |
| LoadX | ⏳ Nicht implementiert | — |
| Luluvdo | ⏳ Nicht implementiert | — |
| Firestream | ⏳ Nicht implementiert | — |

## Priorisierte Extraktoren pro Seite

- **AniWorld** — VOE, Filemoon, Vidmoly
- **SerienStream** — VOE, Vidoza
- **FilmPalast** — VOE, Veev, Vidara
- **MegaKino** — VOE, Vidara, Vidavaca
- **filmo.to** — wird pro Sprache über die seiteneigenen Einmal-Tokens („mint") aufgelöst und dann an den passenden Hoster-Extraktor übergeben
- **9anime** — OneAnime (der seiteneigene Player auf `my.1anime.site`, direktes MP4) und Megaplay; 9anime nennt jeden Server „HD", der Hoster wird deshalb über den Embed-Host erkannt, nicht über dieses Label
- **Aniwaves** — EchoVideo (auf der Seite „Vidplay" genannt)
- **hanime** — eigener AES-128-HLS-Stream (kein Fremd-Hoster); Metadaten und der signierte Stream werden über einen Headless-Browser aufgelöst


## Siehe auch

- [Download-System](Download-System-DE) — wie Downloads, Extraktoren und der Captcha-Löser funktionieren
- [Konfiguration](Konfiguration-DE) — DNS-Einstellungen, falls eine Seite vom ISP blockiert wird
