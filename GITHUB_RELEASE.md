# Antigravity Dashboard v1.0.26

## v1.0.26 更新内容

- **12 种仪表盘语言与统一下拉选择器（[#263](https://github.com/wycocoyu/agy-context-dashboard/pull/263)、[#260](https://github.com/wycocoyu/agy-context-dashboard/pull/260)）**：将仪表盘多语言扩展至 12 种（`en`、`zh-CN`、`zh-TW`、`fr`、`ja`、`ko`、`de`、`es`、`ru`、`vi`、`pt`、`tr`），在悬浮条、侧边栏面板、IDE 扩展与 CLI 中提供统一的语言下拉选择器，并新增 `tools/sync-locales.mjs` 自动校验多语言词条一致性。
- **新增土耳其语（`tr`）支持（[#260](https://github.com/wycocoyu/agy-context-dashboard/pull/260)）**：完整覆盖悬浮 UI、侧边栏面板与 CLI 状态栏。
- **双语 README 与分支说明同步**：更新 README 12 语言徽章，并将 `dev` 记录为默认集成分支。

## 安装与升级

- **桌面端扩展包**：将 `antigrative-dashboard-1.0.26.zip` 解压到 `~/.gemini/config/plugins/` 之外的独立目录，运行 `python3 manage.py install`（Windows 用 `python manage.py install` 或 `./install.ps1`；已安装用户也可直接在面板点击「检查更新」，详情见 [README.md](README.md)）。
- **IDE 扩展包**：下载 `antigrative-dashboard-ide-1.0.26.vsix`，在 IDE 扩展视图选择「从 VSIX 安装」。

---

## What changed in v1.0.26

- **Twelve dashboard languages & shared language dropdown ([#263](https://github.com/wycocoyu/agy-context-dashboard/pull/263), [#260](https://github.com/wycocoyu/agy-context-dashboard/pull/260))**: Expanded dashboard localization to 12 languages (`en`, `zh-CN`, `zh-TW`, `fr`, `ja`, `ko`, `de`, `es`, `ru`, `vi`, `pt`, `tr`) with a shared language picker across the inline widget, sidebar panel, IDE extension, and CLI, plus automated locale key synchronization checks (`tools/sync-locales.mjs`).
- **Turkish (`tr`) localization ([#260](https://github.com/wycocoyu/agy-context-dashboard/pull/260))**: Added full Turkish language support across the inline UI, sidebar panel, and CLI status line.
- **Documentation & branch workflow updates**: Updated README language badges for all 12 supported languages and documented `dev` as the default integration branch.

## Install or update

- **Desktop App bundle**: Extract `antigrative-dashboard-1.0.26.zip` to a standalone folder outside `~/.gemini/config/plugins/` and run `python3 manage.py install` (`python manage.py install` or `./install.ps1` on Windows, or use **Check for updates** in the panel; see [README.en.md](README.en.md)).
- **IDE extension**: Download `antigrative-dashboard-ide-1.0.26.vsix` and choose **Install from VSIX…** in the IDE Extensions view.
