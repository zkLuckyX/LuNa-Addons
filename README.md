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
- Manga & novels: `https://raw.githubusercontent.com/zkLuckyX/LuNa-Addons/main/repo-manga.json`

## What's inside

There are 14 addons right now under `addons/`:

- **hicine** (`1.7`) — Movies, series and anime with episodes, season info, direct links, audio tags, backdrops and skip timings.
- **moviebox-redesign** (`1.6`) — MovieBox provider with home rows, improved search, multi-season episodes, subtitles and skip timings.
- **anipm-redesign** (`1.4`) — Anime catalog with season-grouped episodes, sub/dub streams, subtitles and AniSkip timings.
- **atsu** (`1.5`) — Manga and novel reader with latest, trending and binge-worthy lists, chapters and page viewer (marked NSFW).
- **mangadex-api** (`2.0`) — Official MangaDex API v5 catalog with 12 feeds, filters, related titles, chapter lists and mirror fallback (22 languages).
- **toonplay** (`1.2`) — Anime, cartoons, movies and series in English, Hindi, Tamil and Telugu.
- **animerulz** (`1.1`) — Multi-language anime catalog (English, Hindi, Tamil, Telugu) with direct playback.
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

That validates all `manifest.json` files and regenerates `addons/index.json`, `repo.json`, `repo-movies.json`, `repo-anime.json`, and `repo-manga.json`.

If you want to browse the catalog locally in a browser:

```bash
npm start
```

## Notes

Maintained by **zkLuckyX** for **LuNa-Addons**. Third-party sites change domains or break pretty often, so availability can go up and down. If something stops working, feel free to open an issue on this repo.

## License

MIT — see [LICENSE](LICENSE) for full license text and copyright notices.
