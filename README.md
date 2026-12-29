# atlas-136-extremesidechain

**Cross product** · Apply multiband ring modulation and recovery.

![Atlas 136 Cross product CLAP editor with Carrier, Ratio, Clip and Blend controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [KaixoCode/ExtremeSidechain](https://github.com/KaixoCode/ExtremeSidechain) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Sidechain effect that literally ring-modulates two signals together instead of ducking

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-136-extremesidechain/releases) page:

- **Linux (`x86_64`)**: `atlas-136-extremesidechain-linux-x86_64.clap.tar.gz` — extract `atlas-136-extremesidechain.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-136-extremesidechain-macos-arm64.clap.tar.gz` — extract `atlas-136-extremesidechain.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=136 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_136_extremesidechain.so` to `atlas-136-extremesidechain.clap`.
On macOS, package `target/release/libatlas_136_extremesidechain.dylib` into `atlas-136-extremesidechain.clap/Contents/MacOS/atlas-136-extremesidechain`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
