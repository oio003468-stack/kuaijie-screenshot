# KuaiJie Screenshot (快截截图)

**English** | [简体中文](#简体中文)

A lightweight screenshot tool for Windows: a global hotkey freezes the screen, drag to select a region, annotate, copy to the clipboard and auto-save as PNG. Single-file portable app based on the built-in .NET Framework 4.x — no network access, no installation.

## Features

- **Global hotkey screenshot**: `Ctrl + A` by default — press it in any app to freeze the screen and start region capture. The hotkey is customizable in the main window (Ctrl / Alt / Shift / Win combinations, F1–F12, PrintScreen).
- **Region capture**: drag to select, with magnifier, coordinates and selection size; selections smaller than 4×4 px are ignored.
- **Annotation tools**: rectangle, ellipse, arrow, brush, text (Chinese paste supported), mosaic, undo; red strokes with white outline; the exported image contains only the selection and annotations.
- **Finish / save / cancel**:
  - `Enter` / double-click the selection / "完成" (Finish): copy to clipboard and, if enabled, auto-save PNG
  - `Ctrl + C`: copy to clipboard only
  - `Ctrl + S` / "保存" (Save): Save As PNG
  - `Esc` / right-click / "取消" (Cancel): discard the capture
- **Full-screen capture**: one click to capture the entire screen.
- **Tray**: closing the main window hides it to the system tray; the tray menu offers capture region, full-screen capture, open main window and exit.
- **Auto-save & run at startup**: custom save folder; file name format `截图_YYYYMMDD_HHMMSS.png`, duplicates get `_2`, `_3`… suffixes.
- **Single instance**; settings are stored locally in `config.ini`; no network access.

## Usage

1. Put `快截截图.exe` in any folder and double-click it (the first run creates `config.ini` next to it).
2. Press `Ctrl + A` to capture; change hotkey, save folder, auto-save and auto-start from the main window.
3. See [使用说明.txt](使用说明.txt) for the full instructions (Chinese).

Requirements: Windows 10 / 11 (64-bit) with the built-in .NET Framework 4.x; no extra runtime needed.

## Shortcut cheat sheet

| Action | Shortcut |
|---|---|
| Region capture (configurable) | `Ctrl + A` |
| Finish capture (copy + auto-save) | `Enter` / double-click selection |
| Copy to clipboard only | `Ctrl + C` |
| Save as PNG | `Ctrl + S` |
| Undo last annotation | `Ctrl + Z` |
| Cancel capture | `Esc` / right-click |

## Repository layout

```
快截截图.exe    Main program (.NET / Windows single-file portable)
使用说明.txt    Full user manual (Chinese)
config.ini     Created on first run (not included; see .gitignore)
```

## Notes

- This repository is the release repository of KuaiJie Screenshot v1.0, containing the executable and user documentation.
- A pure local tool: no network access, no background service; it only uses global hotkeys, the clipboard and `config.ini` in the same folder.
- The default hotkey `Ctrl + A` is global (it takes over "Select All" in other apps); change it, e.g. to `Ctrl + Shift + A`, in the main window.

## License

[MIT](LICENSE)

---

## 简体中文

一个 Windows 下的轻量截图工具：全局快捷键冻结屏幕、框选区域、标注、复制到剪贴板并自动保存 PNG。单文件绿色版，基于系统自带的 .NET Framework 4.x，不联网、无需安装。

### 功能特性

- **全局快捷键截图**：默认 `Ctrl + A`，在任何软件里按下即可冻结屏幕进入区域截图；快捷键可在主界面自定义（支持 Ctrl / Alt / Shift / Win 组合键及 F1–F12、PrintScreen）。
- **区域截图**：拖动框选，带放大镜、坐标与选区尺寸提示；选区小于 4×4 像素不生效。
- **标注工具**：矩形、椭圆、箭头、画笔、文字（支持中文粘贴）、马赛克、撤销；红色描边样式，截图成品只包含选区与标注。
- **完成 / 保存 / 取消**：
  - `Enter` / 双击选区 / 「完成」：复制到剪贴板，并按设置自动保存 PNG
  - `Ctrl + C`：仅复制到剪贴板
  - `Ctrl + S` / 「保存」：另存为 PNG
  - `Esc` / 鼠标右键 / 「取消」：放弃本次截图
- **全屏截图**：一键截取整个屏幕。
- **托盘常驻**：关闭主窗口后隐藏到任务栏托盘继续运行；托盘菜单可快速区域截图、全屏截图、打开主界面、退出。
- **自动保存 & 开机自启**：保存目录可自定义，文件名为 `截图_年月日_时分秒.png`，重名自动追加 `_2`、`_3`。
- **单实例运行**、设置保存在本机 `config.ini`，不联网。

### 使用

1. 下载 `快截截图.exe` 放到任意文件夹，双击启动（首次运行会在同目录生成 `config.ini`）。
2. 按 `Ctrl + A` 截图；主界面可修改快捷键、保存目录、自动保存与开机自启。
3. 详细操作见 [使用说明.txt](使用说明.txt)。

运行环境：Windows 10 / 11（64 位），依赖系统自带 .NET Framework 4.x，无需额外运行库。

### 快捷键速查

| 操作 | 快捷键 |
|---|---|
| 区域截图（可改） | `Ctrl + A` |
| 完成截图（复制 + 自动保存） | `Enter` / 双击选区 |
| 仅复制到剪贴板 | `Ctrl + C` |
| 另存为 PNG | `Ctrl + S` |
| 撤销上一步标注 | `Ctrl + Z` |
| 取消截图 | `Esc` / 鼠标右键 |

### 说明

- 本仓库为「快截截图 v1.0」的发布仓库，包含可执行程序与使用文档。
- 程序为纯本地工具：不联网、不驻留服务，只使用系统热键、剪贴板和同目录的 `config.ini`。
- 默认快捷键 `Ctrl + A` 是全局占用的（会影响其他软件里的「全选」），可在主界面改成 `Ctrl + Shift + A` 等组合键。

### 许可证

[MIT](LICENSE)