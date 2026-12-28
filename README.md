<div align="center">

<img src="assets/icons/app_icon.png" width="112" alt="DeepShart app icon">

# DeepShart

**让每个角色记得自己是谁，也记得与你经历过什么。**

*So every persona remembers who it is — and what you've been through together.*

![Version](https://img.shields.io/badge/version-2.0.0--beta%2B26-2563eb?style=for-the-badge)
![Status](https://img.shields.io/badge/status-Beta-f59e0b?style=for-the-badge)
![Tests](https://img.shields.io/badge/tests-1043%20passed-16a34a?style=for-the-badge)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Android-0ea5e9?style=for-the-badge)
![License](https://img.shields.io/badge/license-Personal%20Non--Commercial-6b7280?style=for-the-badge)

[简体中文](#简体中文) · [English](#english)

</div>

---

## 简体中文

### DeepShart 是什么

**DeepShart 是一款本地优先、以角色为核心的 AI 对话工作台。**

普通的 AI 聊天工具以“消息”为单位：一段对话结束，上下文也就散了。DeepShart 以**角色文件夹**为边界，把一个角色的设定、对话、记忆、附件与群聊席位组织成连续的身份。它不只是把问题发给模型，而是让角色在一次次会话里保持“我是谁、我记得什么、我经历过什么”。

你可以把不同的单聊归入同一个角色文件夹，让这个角色默认记得你们之间的重要过去；也可以把它请进群聊，让它以真实的角色身份与其他角色交流。你可以自由选择 AI 服务商并填入自己的 API Key，消息、记忆和附件默认保存在本机。

DeepShart 是一个**独立的个人项目**，不是 DeepSeek 官方产品。它通过你配置的 API 调用第三方模型，因此“本地优先”并不等于“完全离线”：你决定发送给模型的内容，仍会传输到你选择的服务商。

### 四个设计原则

| 原则 | 它意味着什么 |
|---|---|
| **身份连续** | 角色不是每一轮重新扮演的一次性提示词，而是在单聊、群聊与不同会话之间保持稳定的“本人”。 |
| **记忆有归属** | 角色只认领属于自己的记忆；群通用事实归群共享，不会把一个角色的经历悄悄写进另一个角色名下。 |
| **能力有边界** | 角色可以通过只读工具查找自己的经历与资料，但不能读取别人的角色文件夹、未加入的群或任意本机文件。 |
| **数据在自己手里** | 对话、记忆与附件默认留在本机；网络同步只发生在你确认过的局域网设备之间，不需要开发者运营的中央服务器。 |

### 核心能力

- **🗂️ 角色文件夹**：围绕一个角色管理角色卡、头像、生成默认值、记忆策略、多个单聊及群角色席位。同一角色文件夹里的单聊历史会自动回填，换头像、改名字后侧栏与聊天同步更新。
- **🧠 CME 记忆账本**：把记忆分成 `role_private`（角色私有）与 `group_shared`（群共享）两种范围；支持自动提取直接生效、手动添加、编辑、锁定、忘记、来源追溯、去重与隐私黑名单。不再需要逐条审批才能记住。
- **👥 有自我意识的群聊**：群角色来自角色文件夹。每次群聊记忆提取都按角色席位隔离——A 只拿“用户消息 + A 自己的回复”提取并写入 A 的文件夹，B 同样如此；群通用事实单独存入 `group_shared`。
- **🧭 微型 Harness 只读工具**：角色可以通过受权限约束的原生工具或隐藏控制协议，查询自己的会话列表、角色档案、记忆与群历史；原生工具名会自动映射为符合供应商要求的别名，并有调用上限、预算与重复调用保护。
- **📎 附件与内容管线**：内容寻址的本地附件仓库、PDF / DOCX / XLSX / PPTX / 文本抽取、移动端端侧 OCR（Android / iOS）、文本索引与历史图片重建；Windows 桌面选择的外部文件会先复制为应用私有副本，保留安全扩展名与原始显示名。
- **📥 导入、导出与备份**：支持 DeepSeek 官方 JSON / ZIP、TXT / Markdown / HTML / PDF / Office 导入，`.teamJson` 群聊往返导入导出，以及 JSON / Markdown / TXT / HTML 导出；提供定时/手动快照、备份回溯与全量 `.zip` / `.db` 迁移。
- **🛰️ Sync v3 局域网同步**：同一局域网内自动发现附近设备，接收端逐次确认，聊天、角色、记忆与附件通过加密事件日志和密文附件分块同步。旧版 P2P 与腾讯云 COS 云同步已移除。
- **🎛️ 分层设置**：全局、角色与会话各管各的默认值；主题、强调色、字体、数值滑块与精确输入、备份开关、模型与上下文上限都集中而清晰。角色、群聊与单聊设置从各自入口进入，不再在全局设置里堆叠重复项。

### V2.0.0 比前面更新了什么

**V2.0.0 不是一次外观改版，而是从 v1.6.5 以来的地基级升级。** 它把原来的聊天客户端，升级成了拥有角色身份、长期记忆、只读工具与加密局域网同步的本地 AI 工作台。

| 方面 | V2.0.0 的关键变化 |
|---|---|
| **角色与身份** | 引入角色文件夹，把角色卡、多会话、群席位、记忆与档案统一归属；角色卡版本历史、文件快照与恢复为追加新版本。 |
| **记忆体系** | 从会话级“记忆点”升级为 CME 账本：`role_private` / `group_shared`、自动提取直接生效、锁定/编辑/忘记/来源、去重与黑名单；旧待审记忆自动接续。 |
| **上下文与经历** | 单聊会默认带入同一角色文件夹的其它会话及角色所在群的过往经历；新会话第一句话也能自然记得重要旧事，不再依赖用户提醒或模型先调用工具。群聊使用新的分层预算编排器。 |
| **群聊** | 建群只从角色文件夹选人，并把选中角色写为群席位；每个角色只为自己保存记忆；群共享记忆独立管理；群头像、群昵称按席位展示，缺省回退角色文件夹。 |
| **工具能力** | 建立只读 Harness 能力注册/授权、原生 `tool_calls` 与隐藏协议两条通道、工具名兼容别名、单次回复工具调用上限及重复调用防护。 |
| **安全与平台** | 删除旧 P2P 与云端 COS 同步，改为仅局域网、需双方确认的 Sync v3；统一分层设置、导入前/同步前自动备份与完整数据导出。 |
| **内容能力** | 附件解析、文本索引、历史图片重建、五端数据迁移；更完整的官方/通用对话导入与多格式导出。 |
| **质量与体验** | 全量自动化测试 1043 项通过、静态分析 0 error；角色文件夹历史自动回填，群角色头像正确显示，单聊头像缓存避免默认鲨鱼闪烁。 |

**从 preview 到 V2.0.0 beta，最后收口了这些细节：**

- **第一人称的角色认知**：角色卡、私有记忆和同文件夹经历以“你本人”的视角呈现，不再像“阅读资料后扮演角色的助手”；工具只做静默补查。
- **默认已知的过往**：同角色文件夹里的过往经历每轮自动进入上下文（最多 40 条、约 6000 tokens，临时注入、不落盘、不越界），预算不足时仍可用只读工具补查。
- **跨群读取，但不串角色**：群聊中的角色能看到自己所在其它群的亲历内容，单聊也能看到自己所在群的内容；同群其他角色的私人记忆、未加入的群和别群共享事实仍然不可见。
- **角色归属的群内记忆**：每个角色的自我记忆只来自用户消息和自己的回复，并按成员席位而不是昵称归属；群通用事实单独写入 `group_shared`。
- **更干净的设置与更稳的桌面体验**：恢复独立 API 配置区，取消全局生成默认与多套重复入口；数值可精确输入；桌面选择附件修复为安全复制到应用私有目录，并保留原文件名。

### 适合谁

- 希望 AI 角色**长期保持一致**，而不是每次开始都“失忆”的用户。
- 喜欢多角色群聊，又在意角色之间**记忆不串、隐私有边界**的用户。
- 重视本地数据、可迁移备份与明确权限边界的用户。
- 愿意使用自己的 API Key，并接受 Beta 阶段边测边完善的用户。

### 当前状态

**V2.0.0 beta**（`2.0.0-beta+26`）是当前交付版本。Android `versionCode=26`，Windows 安装程序 `FileVersion=2.0.0.26`。当前主要交付 Windows 安装程序与 Android APK；仓库同时保留 macOS、iOS、Web 的构建配置与移植文档。项目仍是 **Beta**：功能与数据结构可能继续调整，Sync v3 局域网同步为实验性能力，重要数据请先备份。自动化测试与静态检查通过，不代表所有设备、网络和真实使用场景都已验收。

完整版本记录与逐项变化见 [`CHANGELOG.md`](CHANGELOG.md)。

### 许可与声明

DeepShart 以**个人非商业使用许可**发布：可个人学习、使用、修改与分发源码，但商业使用需事先取得作者书面许可。详见 [`LICENSE`](LICENSE)、[`DISCLAIMER.md`](DISCLAIMER.md) 与 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

> 独立项目，与 DeepSeek 官方无关。AI 生成内容可能不准确；请自行判断并保留重要数据副本。

---

## English

### What is DeepShart?

**DeepShart is a local-first, role-centric AI conversation workspace.**

Most chat clients treat conversations as isolated message threads: when the thread ends, context falls apart. DeepShart uses **role folders** as the boundary of an identity. A role's card, conversations, memories, attachments and group seats together form one continuous persona — one that remembers who it is, what it knows and what you have been through together.

You can group several one-to-one chats under the same role folder and let that role remember the important past across them by default. You can also seat it in a group chat, where it speaks as its own self alongside other roles. You choose the AI provider and bring your own API key; chats, memories and attachments stay on your computer by default.

DeepShart is an **independent personal project**, not an official DeepSeek product. It calls a third-party model through the API you configure, so "local-first" does not mean "fully offline": content you choose to send to a model still travels to your selected provider.

### Four design principles

| Principle | What it means |
|---|---|
| **Continuous identity** | A role is not a disposable prompt replayed every turn; it remains the same self across one-to-one chats, groups and sessions. |
| **Owned memory** | A role only claims memories that belong to it. Shared group facts stay in the group's shared space, and one role's experiences never silently become another role's private memories. |
| **Bounded capability** | Roles can use read-only tools to look up their own history and materials, but cannot access another role's folder, groups they never joined, or arbitrary local files. |
| **Data in your hands** | Conversations, memories and attachments stay local by default. Network sync happens only between LAN devices you explicitly confirm, with no central server operated by the developer. |

### Core capabilities

- **🗂️ Role folders**: Manage a role's card, avatar, generation defaults, memory policy, one-to-one chats and group seats in one place. Visible history in the same role folder is backfilled automatically; renaming or changing the avatar updates the sidebar and chat UI.
- **🧠 CME memory ledger**: Separate `role_private` and `group_shared` scopes, with automatic extraction that takes effect immediately, manual add/edit, locking, forgetting, source provenance, deduplication and privacy blacklists. No per-memory approval queue.
- **👥 Group chats with self-owned memory**: Group roles come from role folders. Extraction runs per role seat: role A sees only the user's message and A's own reply, and writes only to A's folder; B does the same. Shared group facts go to `group_shared`.
- **🧭 A tiny read-only Harness**: Roles can query their own session list, archives, memories and group history through permission-scoped native tools or a hidden control protocol. Native tool names map to provider-safe aliases, with call limits, budgets and duplicate-call protection.
- **📎 Attachments and content pipeline**: A content-addressed local attachment store, PDF / DOCX / XLSX / PPTX / text extraction, on-device OCR on Android / iOS, text indexing and historical image reconstruction. On Windows, files picked from the native dialog are copied into a private app folder with a safe extension and their original display name.
- **📥 Import, export and backup**: DeepSeek official JSON / ZIP, TXT / Markdown / HTML / PDF / Office imports, `.teamJson` group round-tripping and JSON / Markdown / TXT / HTML exports; manual and scheduled snapshots, restoration and full `.zip` / `.db` migration.
- **🛰️ Sync v3 over LAN**: Discover nearby devices on the same LAN, require receiver confirmation, and sync chats, roles, memories and attachments through encrypted event logs and encrypted attachment chunks. Legacy P2P and Tencent Cloud COS sync have been removed.
- **🎛️ Layered settings**: Global, role and conversation defaults each stay in their own layer; themes, accent colors, fonts, numeric sliders with precise input, backup controls, models and context limits are easy to find. Role, group and one-to-one settings live at their own entry points instead of piling duplicate controls into global settings.

### What's new in V2.0.0

**V2.0.0 is not a cosmetic refresh — it is a ground-up upgrade from v1.6.5.** The old chat client became a local AI workspace with role identities, long-term memory, read-only tools and encrypted LAN sync.

| Area | Key changes in V2.0.0 |
|---|---|
| **Roles and identity** | Role folders unify role cards, multiple chats, group seats, memories and archives. Role cards keep a version history; restoring an old version appends a new one. |
| **Memory system** | Conversation-level "memory points" became a CME ledger: `role_private` / `group_shared`, automatic extraction that takes effect immediately, locking/editing/forgetting/provenance, deduplication and blacklists. Legacy pending memories are carried forward. |
| **Context and experience** | One-to-one chats automatically bring in important experiences from other chats in the same role folder and from groups the role belongs to. Even the first message in a new chat can naturally recall the past — no user reminder and no tool call required. Groups use the new layered budget planner. |
| **Groups** | Group creation seats roles from role folders only. Each role's memories are attributed by seat rather than by nickname; shared group memory is managed separately; group avatars and nicknames prefer seat values and fall back to the role folder. |
| **Tools** | A read-only Harness capability registry and authorization model, native `tool_calls` plus a hidden protocol, provider-safe tool-name aliases, per-response tool-call limits and duplicate-call guards. |
| **Security and platform** | Legacy P2P and cloud COS sync were removed in favor of LAN-only, receiver-confirmed Sync v3; layered settings, auto-backup before import/sync and full data export were unified. |
| **Content** | Attachment parsing, text indexing, historical image reconstruction and cross-platform data transfer; broader official and generic conversation import plus multi-format export. |
| **Quality and polish** | 1,043 automated tests pass and static analysis reports zero errors; role-folder history is backfilled automatically, group avatars render for role seats, and avatar caching removes the default-shark flash in one-to-one chats. |

**From previews to V2.0.0 beta, the final polish includes:**

- **First-person role awareness**: Role cards, private memories and same-folder experiences are presented as "you" rather than as external reference material. Tools are reserved for silent supplementary lookup.
- **History known by default**: Previous experiences from the same role folder are injected every turn (up to 40 items / roughly 6,000 tokens, temporary and never persisted across folders). When the budget runs out, read-only tools can still retrieve more.
- **Cross-group recall without cross-role leaks**: A role in a group can recall its own experiences from other groups it belongs to, and a role in a one-to-one chat can recall its groups. Other roles' private memories, groups it never joined and other groups' shared facts remain invisible.
- **Attributed in-group memory**: Each role's self-memory is extracted only from the user's message and that role's own reply, attributed by member seat rather than nickname. Shared group facts are stored separately in `group_shared`.
- **Cleaner settings and steadier desktop behavior**: The API configuration section was restored, duplicate global-generation and multi-scope controls were removed, numeric inputs can be edited precisely, and desktop file attachments are copied safely into private app storage while preserving their original file names.

### Who is it for?

- People who want AI characters to **stay consistent over time**, not start over every conversation.
- Multi-character group-chat users who care about **memory isolation and privacy boundaries**.
- Users who value local data, portable backups and explicit permission boundaries.
- Tinkerers who are comfortable supplying their own API key and using a Beta product as it matures.

### Current status

**V2.0.0 beta** (`2.0.0-beta+26`) is the current release. Android uses `versionCode=26`; the Windows installer reports `FileVersion=2.0.0.26`. The main deliverables are a Windows installer and an Android APK; build configurations and porting notes for macOS, iOS and Web remain in the repository. This is still **Beta**: features and data structures may change, Sync v3 over LAN is experimental, and you should back up important data first. Passing automated tests and static analysis does not by itself guarantee every device, network or real-world scenario has been validated.

See [`CHANGELOG.md`](CHANGELOG.md) for the full version history and detailed changes.

### License and notices

DeepShart is released under a **Personal Non-Commercial License**: you may use, study, modify and distribute the source for personal non-commercial purposes; commercial use requires prior written permission from the author. See [`LICENSE`](LICENSE), [`DISCLAIMER.md`](DISCLAIMER.md) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

> An independent project, not affiliated with DeepSeek. AI-generated content may be inaccurate; use your own judgment and keep backups of important data.
