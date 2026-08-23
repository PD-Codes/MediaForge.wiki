# Supported Sites

> 🌐 **English** · [Deutsch](Unterstuetzte-Seiten-DE)

This page lists the source sites you can download from and the video hosters (extractors) used behind the scenes. For how extraction fits into a download, see [Download System](Download-System).

## Site providers

These are the websites you can pass URLs from:

| Site | URL | Status | Notes |
| --- | --- | --- | --- |
| AniWorld | aniworld.to | ✅ Working | Anime, German/English dub & sub |
| SerienStream | serienstream.to | ✅ Working | Series, German/English dub (the old `s.to` domain was deactivated) |
| FilmPalast | filmpalast.to | ✅ Working | Movies, German dub |
| MegaKino | resolved at runtime (no domain is shipped) | ✅ Working | Movies & series, German dub (one post = one season). The site mints a new numbered domain whenever the current one is blocked, so MediaForge looks the live one up instead of shipping it — see [Domain fallback (mirrors)](Configuration#domain-fallback-mirrors). It also moved to DataLife Engine; stored URLs from before that are rewritten automatically |
| filmo.to | filmo.to | ✅ Working | Movies, multiple languages per movie (unlike FilmPalast/MegaKino) |
| 9anime | 9anime.or.at | ✅ Working | Anime series, **English only** — disabled by default, enable in Settings → Sources. No age confirmation: this is not an adult source |
| Aniwaves | aniwaves.ru | ✅ Working | Anime series, **English only** — disabled by default, enable in Settings → Sources. No age confirmation: this is not an adult source |
| hanime | hanime.tv | ✅ Working | **Adult / 18+**, disabled by default — enable in Settings with an age confirmation. Hentai; Japanese audio + subtitles; a franchise counts as one series |

## Video extractors

The video hosters used behind the scenes to deliver the stream:

| Extractor | Status | Last tested |
| --- | --- | --- |
| VOE | ✅ Working | 06/26 |
| Vidoza | ✅ Working | 04/26 |
| Vidmoly | ✅ Working | 06/26 |
| Vidara | ✅ Working | 07/26 |
| Veev | ✅ Working | 06/26 |
| Vidavaca | ✅ Working | 07/26 |
| Megaplay | ✅ Working | 08/26 |
| EchoVideo | ✅ Working | 08/26 |
| OneAnime | ✅ Working | 08/26 |
| Filemoon | ⏳ Not implemented | — |
| Doodstream | ⏳ Not implemented | — |
| Vidsonic | ⏳ Not implemented | — |
| Upbolt | ⏳ Not implemented | — |
| Streamtape | ⏳ Not implemented | — |
| LoadX | ⏳ Not implemented | — |
| Luluvdo | ⏳ Not implemented | — |
| Firestream | ⏳ Not implemented | — |

## Prioritized extractors per site

- **AniWorld** — VOE, Filemoon, Vidmoly
- **SerienStream** — VOE, Vidoza
- **FilmPalast** — VOE, Veev, Vidara
- **MegaKino** — VOE, Vidara, Vidavaca
- **filmo.to** — resolved per language through the site's own one-shot "mint" tokens, then handed to the matching hoster extractor
- **9anime** — OneAnime (the site's own player on `my.1anime.site`, a plain MP4) and Megaplay; 9anime labels every server "HD", so the hoster is identified by the embed host, not by that label
- **Aniwaves** — EchoVideo (the site calls it "Vidplay")
- **hanime** — its own AES-128 HLS stream (no third-party hoster); metadata and the signed stream are resolved through a headless browser


## See also

- [Download System](Download-System) — how downloads, extractors and the captcha solver work
- [Configuration](Configuration) — DNS settings if a site is blocked by your ISP
