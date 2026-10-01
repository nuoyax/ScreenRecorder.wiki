**English** | [简体中文](Usage.zh-CN)

# Usage

## Quick start

1. Launch `screen-recorder.exe` — a small floating toolbar appears at the bottom-right of your screen, and the main window gives you the full settings.
2. Pick a source and quality, then hit **Alt+R** or the start button to begin.
3. **Alt+P** to pause/resume, **Alt+R** again (or the stop button) to stop and save.

Default output: `Videos\ScreenRecord\recording_YYYYMMDD_HHMMSS.mp4`

## Capture source modes

The source selector offers three modes:

| Mode | Description |
|------|-------------|
| Full screen | Captures a monitor; multi-monitor aware (choose which monitor) |
| Window | Captures a single application window (picked from the window list) |
| Region | Captures a precise custom region defined by X / Y / W / H in virtual screen coordinates |

For **Region** mode, the region is resolved relative to the selected monitor, and width/height are clamped to a minimum of 16 px.

The UI reports how many monitors were detected and whether Windows.Graphics.Capture is available on the current system (requires Windows 10 1903+).

## Floating toolbar

An always-on-top, frameless mini control bar is pinned to the bottom-right corner. It is marked with `WDA_EXCLUDEFROMCAPTURE`, so it is **automatically excluded from your own recordings**. The toolbar carries:

- Recording state dot and timer
- Start / pause / resume / stop transport controls
- A history toggle that expands the recent-recordings list
- A button to reopen the main window, and a quit button

## Recording control

| Action | How |
|--------|-----|
| Start | **Alt+R**, or the start button in the main window / toolbar |
| Pause | **Alt+P** (or the pause button) |
| Resume | **Alt+P** again (or the resume button) |
| Stop and save | **Alt+R** again, or the stop button |

The timer freezes correctly during pause. Stopping a large MP4 is finalized in the background, so the UI does not freeze; the app emits a "saved" event when the file is ready.

## Global hotkeys

| Key | Action |
|-----|--------|
| `Alt+R` | Start / stop recording |
| `Alt+P` | Pause / resume |

Hotkeys are registered globally and work even when the app is in the background.

## Auto stop

Stop automatically when a limit is reached. Set either limit to `0` to disable it.

| Setting | Meaning |
|---------|---------|
| Max duration (seconds) | Stop after N seconds; `0` = unlimited |
| Max file size (MB) | Stop once the file reaches N MB; `0` = unlimited |

## Audio

Both sources can be enabled independently and can be mixed into the same MP4 (encoded as AAC).

| Setting | Range / default | Notes |
|---------|-----------------|-------|
| System audio | on / off; default **on** | Captured via WASAPI loopback |
| System volume | 0 – 2; default 1.0 | Per-source gain |
| Microphone | on / off; default **off** | Captured via WASAPI |
| Microphone volume | 0 – 2; default 1.0 | Per-source gain |

If neither source is enabled, the recording is video-only.

## Encoding settings

| Setting | Options |
|---------|---------|
| Frame rate | 15, 30, 60 fps |
| Codec | H.264 (compatibility) or H.265 (smaller, clearer) |
| Quality | Low, Medium, High, Ultra, Custom |
| Rate control | VBR or CBR |
| Custom bitrate (kbps) | Shown when Quality = Custom |

### Quality presets (bitrate guidance at 1080p/30fps)

| Preset | ~Bitrate | Notes |
|--------|----------|-------|
| Low    | ~6 Mbps  | smallest files |
| Medium | ~13 Mbps | balanced |
| High   | ~25 Mbps | recommended, near-lossless for UI content |
| Ultra  | ~55 Mbps | Blu-ray grade, maximum quality |
| Custom | user-set | full control |

> H.265 reaches the same visual quality as H.264 at ~65% of the bitrate.

If H.265 is selected but no HEVC encoder is present, the app probes for one at start time and automatically falls back to H.264 so recording still works.

## Other settings

| Setting | Notes |
|---------|-------|
| Capture mouse cursor | on / off; default **on** |
| Output directory | Defaults to `Videos\ScreenRecord` if left empty |

All settings are persisted as JSON and restored on the next launch.

## Recent recordings

The **Recent** list (in the main window) and the expandable list in the toolbar show the most recent recordings with file size and date. One click opens the file in Explorer.

## Related

- [Installation](Installation)
- [FAQ](FAQ)
