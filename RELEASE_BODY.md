## v0.5.6 Early Access (Windows x64)

**Installer:** `OPALUS_0.5.6_x64-setup.exe`  
**Compared to:** v0.5.5

### Highlights

- **Settings polish** — Data, AI, and Account panels use a clearer row layout with shorter, user-facing copy (no developer/ops wording in the UI).
- **Account forms** — Sign-in / sign-up / reset / change-password screens are tighter and consistent with the rest of Settings.
- **Email confirm → sign-in** — After leaving to verify email in the browser, returning to OPALUS opens the sign-in form with the email filled in.
- **Delete account (RPC)** — In-app delete calls the project SQL RPC (`docs/ops/supabase_delete_own_account.sql`) instead of a GoTrue admin-only endpoint, so self-delete works with the publishable key.

### Install

1. Download **`OPALUS_0.5.6_x64-setup.exe`** from this Release.
2. Run the installer. Unsigned build: if SmartScreen appears, use **More info → Run anyway** only if you trust this official Release.
3. WebView2 is required; first install may need network if WebView2 is missing.

### Notes

- Still Early Access: no code signing, no auto-updater, no full cloud sync (Drive backup is opt-in, encrypted packages only).
- Delete account requires the SQL RPC to be installed once on the Auth project.
- Google Drive cloud backup in **Testing** OAuth mode still needs Test users added in Google Cloud Console (or publish the OAuth app).

---

## v0.5.6 Early Access（简体中文）

**安装包：** `OPALUS_0.5.6_x64-setup.exe`  
**相对版本：** v0.5.5

### 主要更新

- **设置页整理** — 数据、AI、账号分区改为更清晰的行布局，文案更短、面向用户（界面不再出现开发/运维口吻）。
- **账号表单** — 登录 / 注册 / 重置 / 改密与设置页风格一致。
- **邮箱验证后回登录** — 在浏览器完成验证后回到 OPALUS，会自动进入登录页并预填邮箱。
- **注销账号（RPC）** — 应用内注销改为调用项目 SQL RPC（`docs/ops/supabase_delete_own_account.sql`），公开密钥即可自助注销。

### 安装

1. 从本 Release 下载 **`OPALUS_0.5.6_x64-setup.exe`**。
2. 运行安装程序。未签名：若出现 SmartScreen，仅在确认来自本仓库官方 Release 时选择 **更多信息 → 仍要运行**。
3. 需要 WebView2；若本机没有，首次安装可能需联网下载。

### 说明

- 仍为 Early Access：无代码签名、无自动更新、无完整云同步（Drive 云备份为可选，且仅加密包）。
- 注销账号需在 Auth 项目中一次性执行上述 SQL RPC。
- Google Drive 云备份若 OAuth 仍为 Testing，仍需在 Google Cloud 控制台添加 Test users（或将应用发布到 Production）。
