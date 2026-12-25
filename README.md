# LuNa Addons

A community addon catalog for LuNa, with a few useful links to independent addon projects for other apps.

## LuNa repository

Copy this URL and add it in LuNa:

```text
https://raw.githubusercontent.com/zkLuckyX/LuNa-Addons/main/repo.json
```

The LuNa feed currently contains nine addons:

- **MovieBox** — movie and series discovery with direct playback, subtitles and skip-segment support where available.
- **MovieBox Redesign** — expanded MovieBox provider with home rows, multi-season episodes, direct streams and subtitles.
- **Ani.pm** — anime discovery and embedded playback, with episode lookup and opening/ending skip timings.
- **Anipm Redesign** — anime catalog with season-grouped episodes, direct playback, subtitles and AniSkip timings.
- **HDHub4u** — English-language movie and series source.
- **MultiMovies** — Hindi-focused movie and series source.
- **4K HDHub** — movie and series source with a focus on higher-quality releases.
- **VegaMovies** — Hindi-focused movie and series source.
- **Hicine** — movie and series discovery with season and episode listings, stream links and skip timings.

Hicine's manifest and provider files are hosted in this repository under `addons/hicine/`, so LuNa uses links from this repository rather than pointing to the original Aperture file paths. The upstream implementation's MIT license notice is retained in `LICENSE`.

Playback, subtitles, downloads and availability depend on each provider. Sources can change or go offline without notice.

## Other app repositories

These are independent third-party projects. They are listed here for convenience; they are **not part of the LuNa feed** and are maintained by their respective developers or communities.

### Zangetsu Providers — by Spyou

A provider repository for the Zangetsu app. Its current index includes anime and movie sources such as AniEmbed, AniKoto, HiAnime, 4K HDHub, UHD Movies, HDHub4u, VegaMovies, MultiMovies, AnimeCube, TorBox and Kartoons.

Repository: https://github.com/Spyou/zangetsu-providers

Add this manifest in Zangetsu under **Settings → Sources → Add repo**:

```text
https://raw.githubusercontent.com/Spyou/zangetsu-providers/main/index.json
```

### Nuvio Plugin Library

A community directory for finding plugins for Nuvio. It includes Nuvio-specific plugins, Stremio-compatible addons and CloudStream extensions. Each plugin or repository has its own maintainer and installation details.

Browse the library: https://nuvioplugin.com/

This is a plugin directory, not one universal repository URL. Choose a listing on the site and follow its installation instructions.

### Stremio Addons

A community-maintained directory for discovering Stremio addons. Each addon has its own manifest URL, so you can choose the addons you want rather than adding one universal feed.

Browse addons: https://stremio-addons.net/

Open an addon listing, copy its manifest URL, then add it in Stremio using **Addons → Install addon**. The directory is community-run and is not affiliated with Stremio.

### CloudStream Extensions — by recloudstream

The CloudStream providers repository maintained by the recloudstream project. Its repository manifest points to the published extension list.

Repository: https://github.com/recloudstream/extensions

Add this repository URL in CloudStream:

```text
https://raw.githubusercontent.com/recloudstream/extensions/master/repo.json
```

The manifest currently points to this generated plugin list:

```text
https://raw.githubusercontent.com/recloudstream/extensions/builds/plugins.json
```

## External repository data

The same third-party links and descriptions are also available in [external-repositories.json](external-repositories.json), in a structured format.

## A quick note

LuNa Addons only provides links and catalog information for the projects listed above. External repositories are not hosted or controlled by LuNa, and their contents, safety, availability and updates remain the responsibility of their respective maintainers. Check each project's details before installing extensions.

## Licensing

See [LICENSE](LICENSE) for the license and attribution details that apply to the files redistributed in this repository.
