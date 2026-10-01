[English](FAQ) | **简体中文**

# 常见问题

### ScreenRecorder 是免费的吗？

是的。项目以 [MIT 许可证](https://github.com/nuoyax/ScreenRecorder/blob/master/LICENSE)发布，免费且开源。

### 会添加水印吗？

不会。项目明确声明不带水印。

### 会收集遥测数据吗？

不会。项目明确声明不带遥测。

### 能同时录制系统声音和麦克风吗？

可以。系统声音（WASAPI loopback）与麦克风独立开关，各自音量可调，两路混音后以 AAC 编码封装进同一个 MP4。

### 系统没有 HEVC 编码器会怎样？

若选择了 H.265 但系统未安装 HEVC 编码器，应用会在开始录制时探测，并自动降级到 H.264，录制仍可正常进行。

### 最低支持哪个 Windows 版本？

Windows 10 1903 或更高。这是 Windows.Graphics.Capture API 的要求。此外还需要 WebView2，Windows 11 已内置。

### 录制文件保存在哪里？

默认保存到 `视频\ScreenRecord\`（例如 `视频\ScreenRecord\recording_YYYYMMDD_HHMMSS.mp4`）。可在设置中指定其他输出目录。

### 支持哪些编码格式与容器？

输出为 MP4。视频经 Media Foundation 硬件编码器使用 H.264 或 H.265 (HEVC)；音频为 AAC。

### 如何反馈问题？

项目托管在 GitHub：https://github.com/nuoyax/ScreenRecorder。请在该仓库提交 issue，并附上你的 Windows 版本、所用的编码/画质设置以及复现步骤。

### 相关

- [安装](Installation.zh-CN)
- [使用](Usage.zh-CN)
