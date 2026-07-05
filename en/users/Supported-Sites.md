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
| MegaKino | megakino.to | ✅ Working | Movies & series, German dub (one post = one season) |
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
- **hanime** — its own AES-128 HLS stream (no third-party hoster); metadata and the signed stream are resolved through a headless browser


## See also

- [Download System](Download-System) — how downloads, extractors and the captcha solver work
- [Configuration](Configuration) — DNS settings if a site is blocked by your ISP
