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

## What's inside

There are 8 addons right now under `addons/`:

- **hicine** (`1.4`) — Movies, series and anime with episodes, direct links and skip timings.
- **moviebox-redesign** (`1.3`) — MovieBox provider with home rows, search, multi-season episodes, subtitles and skip timings.
- **anipm-redesign** (`1.4`) — Anime catalog with season-grouped episodes, sub/dub streams, subtitles and AniSkip timings.
- **matchdekho** (`1.2`) — Live cricket and football matches with channel picker (HLS / DASH).
- **hdhub4u** (`1.5`) — English and Hindi movies and series.
- **multimovies** (`1.3`) — Hindi-focused movies, series and anime.
- **fourkhdhub** (`1.4`) — Movies and series, mostly higher-quality releases.
- **vegamovies** (`1.4`) — Hindi and dual-audio movies and series.

Each addon folder has its `manifest.json`, `provider.js`, and logo (Match Dekho uses a hosted icon URL).

Note: Standalone `moviebox` isn't included since `moviebox-redesign` already covers it.

## Updating / Building locally

After changing any manifest or script, run:

```bash
npm run build
```

That validates all `manifest.json` files and regenerates `addons/index.json`, `repo.json`, `repo-movies.json`, and `repo-anime.json`.

If you want to browse the catalog locally in a browser:

```bash
npm start
```

## Notes

Maintained by **zkLuckyX** for **LuNa-Addons**. Third-party sites change domains or break pretty often, so availability can go up and down. If something stops working, feel free to open an issue on this repo.

## License

MIT — see [LICENSE](LICENSE) for full license text and copyright notices.
