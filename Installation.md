**English** | [简体中文](Installation.zh-CN)

# Installation

## Prerequisites

- Windows 10 1903+ (Windows.Graphics.Capture API)
- [Rust](https://rustup.rs) (MSVC toolchain recommended) and Node.js 18+
- WebView2 (preinstalled on Windows 11)

The frontend is a Vite + React app; the backend is a Tauri 2 Rust binary. Both toolchains must be present before building.

## Build

```bash
# install frontend deps
npm install

# build the release binary
npm run tauri build

# or run in dev mode (hot reload)
npm run tauri dev
```

## Output

The binary is produced at:

```
src-tauri/target/release/screen-recorder.exe
```

Tauri runs `npm run build` (Vite) before the Rust build and bundles the compiled frontend from `dist/` into the executable.

## GNU toolchain note

> **GNU toolchain note**: `windres` requires a working C preprocessor — put `mingw64/bin` on PATH, or build with MSVC instead.

When building with the GNU (MinGW) Rust toolchain, the resource compiler `windres` needs a working C preprocessor. If it is missing, either add `mingw64/bin` to `PATH` so the preprocessor is found, or switch to the MSVC toolchain, which is the recommended path.

## Running

Launch `screen-recorder.exe`. A small floating toolbar appears at the bottom-right of your screen, and the main window opens with the full settings. See [Usage](Usage) for the first recording walkthrough.

## Related

- [Usage](Usage)
- [FAQ](FAQ)
