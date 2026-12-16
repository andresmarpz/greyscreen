# Building Greyscreen

Rustup reads the pinned toolchain from [rust-toolchain.toml](../rust-toolchain.toml). Run these commands from the repository root.

## Windows

Install [rustup](https://rustup.rs/) with the MSVC toolchain and the **Desktop development with C++** workload in Visual Studio Build Tools, including the Windows SDK.

```powershell
cargo build --release --locked -p greyscreen -p greyscreen-cli
```

The executables are `target\release\greyscreen.exe` and `target\release\greyscreen-cli.exe`.

## Cross-compile from macOS

Install rustup and [Homebrew](https://brew.sh/), then run:

```sh
brew install just llvm
cargo install --locked cargo-xwin
just build-win
```

The Windows binaries are in `target/x86_64-pc-windows-msvc/release/`. Native macOS builds use simulated capture.

## Development

With [just](https://just.systems/) installed, run `just check` for formatting and Clippy. For a focused test run:

```sh
cargo install --locked cargo-nextest
just test mp4
```

## Project layout

| Path | Description |
| --- | --- |
| `crates/app` | The Rune UI binary. |
| `crates/cli` | The `doctor`, `record`, `recover`, `fake-league`, `thumb`, `storyboard` and `demo` CLI tool. |
| `crates/core` | Settings, events, the session state machine, and clip logic. |
| `crates/engine` | The recording engine. |
| `crates/capture` | Windows capture and hardware encoding. |
| `crates/mp4` | Pure Rust fragmented MP4 writer. |
| `crates/thumbs` | JPEG thumbnails from MP4 frames through the OS decoder. |
| `crates/league` | Live Client Data API client, plus the update and feedback clients. |
| `apps/web` | The website. |
| `apps/api` | The feedback backend on Cloudflare. |

Design notes live in [docs/architecture.md](architecture.md), [docs/roadmap.md](roadmap.md) and [docs/research/](research/).
