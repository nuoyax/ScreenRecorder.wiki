[English](Installation) | **简体中文**

# 安装

## 环境要求

- Windows 10 1903+（Windows.Graphics.Capture API）
- [Rust](https://rustup.rs)（推荐 MSVC 工具链）与 Node.js 18+
- WebView2（Windows 11 已内置）

前端是 Vite + React 应用，后端是 Tauri 2 Rust 二进制。构建前需同时具备两套工具链。

## 构建

```bash
# 安装前端依赖
npm install

# 构建发布版二进制
npm run tauri build

# 或开发模式运行（热重载）
npm run tauri dev
```

## 产物

二进制产物位于：

```
src-tauri/target/release/screen-recorder.exe
```

Tauri 会先执行 `npm run build`（Vite 打包），再将 `dist/` 中编译好的前端内嵌进可执行文件，然后进行 Rust 构建。

## GNU 工具链注意

> **GNU 工具链注意**：`windres` 需要可用的 C 预处理器 —— 请将 `mingw64/bin` 加入 PATH，或改用 MSVC 构建。

使用 GNU（MinGW）Rust 工具链构建时，资源编译器 `windres` 需要一个可用的 C 预处理器。若缺失，请将 `mingw64/bin` 加入 `PATH` 以便找到该预处理器，或改用 MSVC 工具链 —— 后者是推荐做法。

## 运行

启动 `screen-recorder.exe`。屏幕右下角会出现悬浮工具栏，主窗口同时打开并提供完整设置。首次录制流程见 [使用](Usage.zh-CN)。

## 相关

- [使用](Usage.zh-CN)
- [常见问题](FAQ.zh-CN)
