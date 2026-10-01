**English** | [简体中文](FAQ.zh-CN)

# FAQ

### Is ScreenRecorder free?

Yes. It is released under the [MIT license](https://github.com/nuoyax/ScreenRecorder/blob/master/LICENSE) and is free and open source.

### Is there a watermark?

No. The project explicitly states it adds no watermarks.

### Does it collect telemetry?

No. The project explicitly states it does not collect telemetry.

### Can it record system audio and microphone at the same time?

Yes. System audio (WASAPI loopback) and microphone are independently togglable, each with its own volume, and both are mixed and encoded to AAC inside the same MP4.

### What happens if no HEVC encoder is present?

If H.265 is selected but no HEVC encoder is installed, the app probes for one when recording starts and automatically falls back to H.264, so recording still works.

### What is the minimum Windows version?

Windows 10 1903 or later. This is required by the Windows.Graphics.Capture API. WebView2 is also required and is preinstalled on Windows 11.

### Where are recordings saved?

By default to `Videos\ScreenRecord\` (for example `Videos\ScreenRecord\recording_YYYYMMDD_HHMMSS.mp4`). You can set a different output directory in the settings.

### Which codecs and containers are supported?

Output is MP4. Video is H.264 or H.265 (HEVC) via Media Foundation hardware encoders; audio is AAC.

### How do I report a bug?

The project is hosted on GitHub at https://github.com/nuoyax/ScreenRecorder. File an issue there with your Windows version, the codec/quality settings you used, and steps to reproduce.

### Related

- [Installation](Installation)
- [Usage](Usage)
