# LuNa Addons

Addon repo for **LuNa**, put together and maintained by **zkLuckyX**.

## Repo URL

Paste this link in LuNa (Settings -> Addons) to load everything from here:

```text
https://raw.githubusercontent.com/zkLuckyX/LuNa-Addons/main/repo.json
```

If you only want a specific feed:
- Movies & series: `https://raw.githubusercontent.com/zkLuckyX/LuNa-Addons/main/repo-movies.json`
- Anime only: `https://raw.githubusercontent.com/zkLuckyX/LuNa-Addons/main/repo-anime.json`
- Manga: `https://raw.githubusercontent.com/zkLuckyX/LuNa-Addons/main/repo-manga.json`
- Novels: `https://raw.githubusercontent.com/zkLuckyX/LuNa-Addons/main/repo-novels.json`

## What's inside

There are 18 addons right now under `addons/`:

- **hicine** (`1.7`) — Movies, series and anime with episodes, season info, direct links, audio tags, backdrops and skip timings.
- **moviebox-redesign** (`1.6`) — MovieBox provider with home rows, improved search, multi-season episodes, subtitles and skip timings.
- **anipm-redesign** (`1.4`) — Anime catalog with season-grouped episodes, sub/dub streams, subtitles and AniSkip timings.
- **atsu** (`1.6`) — Manga and novel reader with latest, trending and novel lists, chapters, page viewer and text reader (marked NSFW).
- **mangadex-api** (`2.1`) — Official MangaDex API v5 catalog with 12 feeds, filters, related titles, chapter lists, mirror fallback and data-saver options (22 languages).
- **asurascans** (`1.2`) — Manhwa and manhua direct from AsuraScans with popular, latest and top-rated rows, chapter lists, direct CDN pages, and proxy fallback.
- **weebcentral** (`1.1`) — Large manga library from WeebCentral with popular, shounen and seinen rows, clean titles, chapter lists, and proxy fallback.
- **vortexscans** (`1.1`) — Manga and manhwa from VortexScans with latest, action and fantasy rows, chapter lists, and proxy fallback.
- **novelbuddy** (`1.1`) — Web novels direct from NovelBuddy with popular, system and cultivation rows, full chapter lists, and clean chapter text.
- **toonplay** (`1.3`) — Anime, cartoons, movies and series with live home rows, seasons, and direct MP4/HLS/DASH streams.
- **animerulz** (`1.2`) — Multi-language anime catalog (English, Hindi, Tamil, Telugu) with season lists and embed streams.
- **reanime** (`1.2`) — Anime shows and movies organized by season and episode with embed servers.
- **aniyan** (`1.1`) — Anime catalog with episode lists and direct HLS streams.
- **matchdekho** (`1.3`) — Live cricket and football matches with channel picker and HLS/DASH ClearKey support.
- **hdhub4u** (`1.6`) — English and Hindi movies and series.
- **multimovies** (`1.4`) — Hindi-focused movies, series and anime.
- **fourkhdhub** (`1.5`) — Movies and series, mostly higher-quality releases.
- **vegamovies** (`1.5`) — Hindi and dual-audio movies and series.

Each addon folder has its `manifest.json` and `provider.js`, plus a local `logo.png` (addons without one use a hosted icon URL).

Note: Standalone `moviebox` isn't included since `moviebox-redesign` already covers it.

## Updating / Building locally

After changing any manifest or script, run:

```bash
npm run build
```

That validates all `manifest.json` files and regenerates `addons/index.json`, `repo.json`, `repo-movies.json`, `repo-anime.json`, `repo-manga.json`, and `repo-novels.json`.

If you want to browse the catalog locally in a browser:

```bash
npm start
```

## Notes

Maintained by **zkLuckyX** for **LuNa-Addons**. Third-party sites change domains or break pretty often, so availability can go up and down. If something stops working, feel free to open an issue on this repo.

## License

MIT — see [LICENSE](LICENSE) for full license text and copyright notices.
