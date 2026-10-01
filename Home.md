**English** | [简体中文](Home.zh-CN)

# ScreenRecorder

ScreenRecorder is a lightweight, high-performance screen recorder for Windows, built with Rust + Tauri 2. It captures your full screen, a single application window, or a custom region via **Windows.Graphics.Capture**, encodes with **Media Foundation hardware encoders** (H.264 / H.265 + AAC), and writes compact, directly playable MP4 files — no bloated runtime, no watermarks, no telemetry.

## Documentation

| Page | What it covers |
|------|----------------|
| [Installation](Installation) | Prerequisites, build commands, the resulting binary, and the GNU-toolchain caveat |
| [Usage](Usage) | Capture sources, toolbar, hotkeys, encoding and audio settings, auto-stop, history |
| [FAQ](FAQ) | Licensing, telemetry, audio sources, HEVC fallback, output location, bug reports |

## Key capabilities

### Capture
- **Three source modes** — full screen (multi-monitor aware), any application window, or a precise custom region
- **Floating toolbar** — always-on-top mini control bar pinned to the corner, automatically **excluded from your own recordings** (`WDA_EXCLUDEFROMCAPTURE`)
- **Cursor capture** — mouse pointer included; the yellow recording border is suppressed on supported systems

### Encoding
- **Hardware acceleration** — Media Foundation H.264 / H.265 (HEVC), with automatic HEVC → H.264 fallback when no HEVC encoder is present
- **Quality presets** — from compact low-bitrate clips up to a "Blu-ray grade" ultra preset; or set the bitrate yourself
- **VBR / CBR** rate control
- **Zero-copy GPU path** — frames stay on the D3D11 pipeline from capture to encoder

### Audio
- **System audio** via WASAPI loopback and **microphone**, independently togglable with per-source volume
- Both sources mixed and encoded to AAC inside the same MP4

### Recording Control
- Start / **pause / resume** / stop — the timer freezes correctly during pause
- **Global hotkeys**: `Alt+R` start/stop, `Alt+P` pause/resume — works even when the app is in the background
- **Auto stop** by max duration or max file size
- Non-blocking save: large MP4s are finalized in the background, the UI never freezes

### History & Settings
- **Recent recordings** list with file size and date — one click opens it in Explorer
- All settings persisted as JSON, restored on launch

## Tech stack

| Layer | Technology |
|-------|------------|
| Application shell | Rust + Tauri 2 |
| Screen capture | Windows.Graphics.Capture (WGC), D3D11 |
| Encoding | Media Foundation (H.264 / H.265, AAC) |
| Audio capture | WASAPI loopback + microphone |
| UI | React 19 + antd + Tailwind 4 |

## System requirements

- Windows 10 1903+ (Windows.Graphics.Capture API)
- Rust (MSVC toolchain recommended) and Node.js 18+
- WebView2 (preinstalled on Windows 11)

## Links

- GitHub repository: https://github.com/nuoyax/ScreenRecorder
- License: [MIT](https://github.com/nuoyax/ScreenRecorder/blob/master/LICENSE)
