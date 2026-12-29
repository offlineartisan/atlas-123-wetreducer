# atlas-123-wetreducer

**Band graft** · Resynthesize tracked pitches across five bands.

![Atlas 123 Band graft CLAP editor with Replace, Square, Tracking and Blend controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [yonie/WetReducer](https://github.com/yonie/WetReducer) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Splits audio into 5 bands and replaces pieces of your mix with pure sine or square waves

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-123-wetreducer/releases) page:

- **Linux (`x86_64`)**: `atlas-123-wetreducer-linux-x86_64.clap.tar.gz` — extract `atlas-123-wetreducer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-123-wetreducer-macos-arm64.clap.tar.gz` — extract `atlas-123-wetreducer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=123 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_123_wetreducer.so` to `atlas-123-wetreducer.clap`.
On macOS, package `target/release/libatlas_123_wetreducer.dylib` into `atlas-123-wetreducer.clap/Contents/MacOS/atlas-123-wetreducer`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
