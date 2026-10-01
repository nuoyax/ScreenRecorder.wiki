[English](Home) | **简体中文**

# ScreenRecorder

ScreenRecorder 是一款基于 Rust + Tauri 2 构建的轻量高性能 Windows 屏幕录制工具。它通过 **Windows.Graphics.Capture** 捕获全屏、单个应用窗口或自定义区域，使用 **Media Foundation 硬件编码器**（H.264 / H.265 + AAC）编码，输出紧凑、可直接播放的 MP4 文件 —— 没有臃肿的运行时，没有水印，没有遥测。

## 文档

| 页面 | 内容 |
|------|------|
| [安装](Installation.zh-CN) | 环境要求、构建命令、产物路径与 GNU 工具链注意 |
| [使用](Usage.zh-CN) | 捕获来源、工具栏、快捷键、编码与音频设置、自动停止、历史记录 |
| [常见问题](FAQ.zh-CN) | 许可证、遥测、音频来源、HEVC 降级、输出位置、问题反馈 |

## 主要功能

### 捕获
- **三种来源** —— 全屏（多显示器感知）、任意应用窗口、精确自定义区域
- **悬浮工具栏** —— 置顶迷你控制条固定在屏幕角落，自动**从录制画面中排除**（`WDA_EXCLUDEFROMCAPTURE`）
- **鼠标捕获** —— 光标包含在画面中；支持的系统上自动隐藏录制边框

### 编码
- **硬件加速** —— Media Foundation H.264 / H.265 (HEVC)；系统无 HEVC 编码器时自动降级 H.264
- **画质档位** —— 从低码率小文件到「蓝光级」ultra 档；也可完全自定义码率
- **VBR / CBR** 码率控制
- **零拷贝 GPU 通路** —— 帧数据全程留在 D3D11 管线，从捕获直通编码器

### 音频
- **系统声音**（WASAPI loopback）与**麦克风**独立开关，各自音量可调
- 双源混音，AAC 编码封装进同一个 MP4

### 录制控制
- 开始 / **暂停 / 恢复** / 停止 —— 暂停时计时器正确冻结
- **全局热键**：`Alt+R` 开始/停止、`Alt+P` 暂停/恢复 —— 应用在后台也生效
- **自动停止**：按时长上限或文件大小上限
- 保存不卡界面：大文件 MP4 封装在后台完成，UI 永不假死

### 历史与设置
- **最近录制**列表，带文件大小和日期 —— 一键在资源管理器中打开
- 全部设置持久化为 JSON，启动自动恢复

## 技术栈

| 层 | 技术 |
|----|------|
| 应用外壳 | Rust + Tauri 2 |
| 屏幕捕获 | Windows.Graphics.Capture (WGC)、D3D11 |
| 编码 | Media Foundation（H.264 / H.265、AAC） |
| 音频采集 | WASAPI loopback + 麦克风 |
| 界面 | React 19 + antd + Tailwind 4 |

## 系统要求

- Windows 10 1903+（Windows.Graphics.Capture API）
- Rust（推荐 MSVC 工具链）与 Node.js 18+
- WebView2（Windows 11 已内置）

## 链接

- GitHub 仓库：https://github.com/nuoyax/ScreenRecorder
- 许可证：[MIT](https://github.com/nuoyax/ScreenRecorder/blob/master/LICENSE)
