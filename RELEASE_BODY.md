## v0.6.0 Early Access (Windows x64)

**Installer:** `OPALUS_0.6.0_x64-setup.exe`  
**Compared to:** v0.5.6

### Highlights

- **Story Simulation (Beta)** — New sidebar workspace for **Roleplay** and **Scene Simulation**: cast from Knowledge, director notes, archive/unarchive, and **Regenerate / Continue / Edit & Resend** on the latest turn (with recoverable reply versions).
- **Scene Simulation** — Scene brief and settings; the model narrates the scene while you steer as writer/director (not as an in-scene avatar).
- **Session memory** — Confirmed memories for Roleplay and Scene (manual or Auto/Hybrid AI extraction). Memories follow the **active** reply timeline; Hybrid keeps candidates for review.
- **Story length (Scene)** — Short / Medium / Long with hard caps on generated scene text (~8k / ~25k / ~60k), plus **Unlimited** (no hard stop). At the cap, Send/Continue are blocked; Raise tier, Regenerate, or Edit & Resend remain available. Roleplay ignores length caps.
- **Roleplay player identity** — Optional **My identity** card (hand-write or import from Knowledge). Session-only snapshot; the model must not portray you. Scene stays director/observer only.
- **Stop aborts mid-flight** — Cancel stops the in-progress provider request and marks the turn cancelled (no waiting for a full reply).
- **Knowledge Library** — Cross-project read catalog; Simulation cast can snapshot characters from any project (edits stay in the source project).

### Install

1. Download **`OPALUS_0.6.0_x64-setup.exe`** from this Release.
2. Run the installer. Unsigned build: if SmartScreen appears, use **More info → Run anyway** only if you trust this official Release.
3. WebView2 is required; first install may need network if WebView2 is missing.

### Notes

- Still Early Access: no code signing, no auto-updater, no full cloud sync (Drive backup is opt-in, encrypted packages only).
- Story Simulation is marked **Beta** in the nav; Interactive Story remains reserved.
- Simulation needs a configured AI provider (same as Agent).

---

## v0.6.0 Early Access（简体中文）

**安装包：** `OPALUS_0.6.0_x64-setup.exe`  
**相对版本：** v0.5.6

### 主要更新

- **故事演绎（Beta）** — 侧栏新工作区，支持**角色扮演**与**场景演绎**：从知识库选角、导演备注、归档/取消归档，以及对最新回合的**重新生成 / 续写 / 编辑并重发**（可切换回复版本）。
- **场景演绎** — 场景简述与设定；模型推进场面，你以作者/导演方式介入（不以场内化身出演）。
- **会话记忆** — 角色扮演与场景共用确认记忆（可手写，或自动/混合由 AI 抽取）。记忆跟随**当前有效**回复时间线；混合模式提供待审候选。
- **剧情长度（场景）** — 短/中/长对生成正文设硬上限（约 8k / 25k / 60k），另有**不限篇幅**（无硬停）。到上限后不可发送/续写，仍可调高档位或重生成/编辑。角色扮演不受篇幅上限约束。
- **角色扮演·我的身份** — 可选身份卡（手写或从知识库导入）。仅作用于本会话快照；模型不得代你发言/行动。场景模式仍为导演/旁观。
- **可中止的停止** — 「停止」会中断进行中的模型请求并标记该回合为已取消（无需等完整回复）。
- **知识库总览（Library）** — 跨项目只读目录；演绎可从任意项目快照角色（写入仍在原项目）。

### 安装

1. 从本 Release 下载 **`OPALUS_0.6.0_x64-setup.exe`**。
2. 运行安装程序。未签名：若出现 SmartScreen，仅在确认来自本仓库官方 Release 时选择 **更多信息 → 仍要运行**。
3. 需要 WebView2；若本机没有，首次安装可能需联网下载。

### 说明

- 仍为 Early Access：无代码签名、无自动更新、无完整云同步（Drive 云备份为可选，且仅加密包）。
- 侧栏「演绎」带 **Beta** 标记；互动故事仍未开放。
- 演绎需配置 AI 服务（与 Agent 相同）。
