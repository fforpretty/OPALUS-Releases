<!-- Maintainer: upload OPALUS_*_x64-setup.exe, optional .sig, and latest.json (exact name) on every Release. See main repo docs/ops/release_updater.md. -->

## v0.6.1 Early Access (Windows x64)

**Installer:** `OPALUS_0.6.1_x64-setup.exe`  
**Compared to:** v0.6.0

### Highlights

- **In-app updates** — Optional check on startup or from Settings → About; confirm before download/install. Packages are ed25519-verified against OPALUS-Releases (`latest.json`).
- **Close to system tray** — Optional setting: window × hides OPALUS to the notification area. Restore from the tray icon; quit from the tray menu or by turning the setting off and closing again.
- **Active | Archived toggles** — Writing, Knowledge, and Simulation lists use exclusive Active/Archived scope buttons instead of a mixed checkbox.

### Install

1. Download **`OPALUS_0.6.1_x64-setup.exe`** from this Release.
2. Run the installer. Unsigned build: if SmartScreen appears, use **More info → Run anyway** only if you trust this official Release.
3. WebView2 is required; first install may need network if WebView2 is missing.

### Notes

- Still Early Access: no Authenticode code signing (SmartScreen may warn).
- **OPALUS does not provide real-time cloud sync.** You may save encrypted backup packages to your own Google Drive and restore them when needed.
- First updater-capable install may need a manual setup once; later versions can update in-app when `latest.json` is published with the Release.

---

## v0.6.1 Early Access（简体中文）

**安装包：** `OPALUS_0.6.1_x64-setup.exe`  
**相对版本：** v0.6.0

### 主要更新

- **应用内更新** — 可在启动时或 设置 → 关于 检查更新；下载安装前需确认。安装包经 ed25519 校验（OPALUS-Releases 的 `latest.json`）。
- **关闭时收到托盘** — 可选：点窗口 × 隐藏到系统托盘。点托盘图标恢复；退出用托盘菜单，或关掉该开关后再关闭窗口。
- **进行中 | 已归档切换** — 写作 / 知识库 / 演绎列表改为互斥的「进行中 / 已归档」切换，不再混用勾选。

### 安装

1. 从本 Release 下载 **`OPALUS_0.6.1_x64-setup.exe`**。
2. 运行安装程序。未签名：若出现 SmartScreen，仅在确认来自本仓库官方 Release 时选择 **更多信息 → 仍要运行**。
3. 需要 WebView2；若本机没有，首次安装可能需联网下载。

### 说明

- 仍为 Early Access：无 Authenticode 代码签名（SmartScreen 可能提示）。
- **OPALUS 不提供实时云同步。** 你可以选择将加密备份包保存到自己的 Google Drive，并在需要时恢复。
- 首次具备更新能力的安装可能需手动装一次；之后在 Release 附带 `latest.json` 时可应用内更新。
