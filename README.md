<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="brand/logo-horizontal-light.svg">
    <img src="brand/logo-horizontal-light.svg" alt="Greyscreen" height="56">
  </picture>
</p>

<p align="center">Greyscreen automatically records your League of Legends matches on Windows.</p>

<p align="center">
  <a href="https://greyscreen.app/download/"><strong>Download for Windows</strong></a> ·
  <a href="docs/guide.md">User guide</a> ·
  <a href="https://greyscreen.app/changelog/">Changelog</a>
</p>

![A Vladimir match in Greyscreen with kills, deaths and objectives on the timeline and four highlight clips below](apps/web/public/screens/hero-desktop.webp)

- Click a kill, death or objective on the timeline to jump to that moment.
- Press **D** to review your deaths. Slow down playback, tag the cause and add notes.
- Choose which highlights to save automatically, or press **F9** in game to save a clip.

## Install

Run [GreyscreenSetup.exe](https://greyscreen.app/download/) on 64-bit Windows 10 (version 2004 or later) or Windows 11. You don’t need an account or administrator rights.

Set League to **Borderless** or **Windowed** and leave Greyscreen running. Recording starts and stops with each match. You’ll find the MP4 files in `Videos\Greyscreen`.

## Build from source

On Windows, install [Rust via rustup](https://rustup.rs/) and the **Desktop development with C++** workload in Visual Studio Build Tools. From the repository root, run:

```powershell
cargo build --release --locked -p greyscreen -p greyscreen-cli
```

Find the app and CLI in `target\release`. See the [build guide](docs/build.md) for cross-compilation and the [architecture](docs/architecture.md) for the capture pipeline.

## License

Copyright (c) 2026 andresmarpz. GNU Affero General Public License, version 3 or later (AGPL-3.0-or-later). See [LICENSE](LICENSE). Releases up to and including `0.1.19-preview.21` were published under the MIT license and stay under it.

Parts that keep their own license:

- The sound effects in `crates/app/assets/sounds` come from [Hex](https://github.com/anomalyco/hex) (MIT, see `LICENSE-hex.txt` there).

## Legal

Greyscreen isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
