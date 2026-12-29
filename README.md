# atlas-123-wetreducer

**Band graft** · Resynthesize tracked pitches across five bands.

![Atlas 123 Band graft Nixie Lab CLAP editor with Replace, Square, Tracking and Blend controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [yonie/WetReducer](https://github.com/yonie/WetReducer) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Nixie Lab UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Splits audio into 5 bands and replaces pieces of your mix with pure sine or square waves

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-123-wetreducer/releases) page:

- **Linux (`x86_64`)**: `atlas-123-wetreducer-linux-x86_64.clap.tar.gz` — extract `atlas-123-wetreducer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-123-wetreducer-macos-arm64.clap.tar.gz` — extract `atlas-123-wetreducer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Nixie Lab** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
