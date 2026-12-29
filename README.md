# atlas-058-crispy

**Warm edges** · Warm a signal with odd and even harmonics.

![Atlas 058 Warm edges CLAP editor with Density, Sparkle, Round and Blend controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [spensbot/crispy](https://github.com/spensbot/crispy) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Audio saturation plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-058-crispy/releases) page:

- **Linux (`x86_64`)**: `atlas-058-crispy-linux-x86_64.clap.tar.gz` — extract `atlas-058-crispy.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-058-crispy-macos-arm64.clap.tar.gz` — extract `atlas-058-crispy.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=58 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_058_crispy.so` to `atlas-058-crispy.clap`.
On macOS, package `target/release/libatlas_058_crispy.dylib` into `atlas-058-crispy.clap/Contents/MacOS/atlas-058-crispy`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
