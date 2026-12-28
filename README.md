# WePress for Obsidian — 微信公众号 / 知乎 / 小红书一键排版与直推工作台

> **官网与场景指南**: [wepress.sukli.top](https://wepress.sukli.top/) · [微信公众号排版指南](https://wepress.sukli.top/for/wechat-mp/) · [知乎/小红书/学术长文指南](https://wepress.sukli.top/for/) · [AI 一键安装说明](https://wepress.sukli.top/install.md)
>
> **Closed-source Plugin Notice / 闭源插件说明**: WePress is a **closed-source** commercial plugin distributed as compiled release artifacts (`main.js`, `manifest.json`, `styles.css`). This public repository hosts official releases, documentation, and the issue tracker only. Official Obsidian Community Plugin reviewers may request read-only access to the dedicated review snapshot repository upon submission.

WePress helps you turn Obsidian Markdown notes into publication-ready layouts for **WeChat Official Accounts (公众号)**, **Zhihu (知乎)**, and **Xiaohongshu (小红书)**—with local image pre-compression, crisp vector math rendering, rich theme presets, and one-click draft publishing.

WePress 是面向 Obsidian 的多平台智能排版与发布工作台，支持微信公众号、知乎、小红书一键排版、本地图片预压缩、公式矢量渲染与直发草稿箱。

---

## Features / 核心功能

- **One-click Multi-Platform Layout**: Built-in curated themes tailored for WeChat MP, Zhihu, and Xiaohongshu.
- **Crisp Math & Code Blocks**: Clean vector formula rendering and syntax-highlighted code formatting that survives platform paste/import.
- **Local-First Image Compression**: Images are optimized locally before upload to keep publishing fast and reliable.
- **WeChat MP Draft Box Sync**: Send formatted articles directly to your WeChat Official Account draft box.
- **Cross-Device Support**: Works on Obsidian Desktop & Mobile (`isDesktopOnly: false`).

---

## Required Disclosures (Obsidian Developer Policies)

1. **Closed Source**: WePress is proprietary closed-source software. See [LICENSE](./LICENSE).
2. **Local-First Processing**: All Markdown parsing, theme styling, formula rendering, and image compression execute locally inside your Obsidian vault. WePress does **not** scan or upload unrelated vault notes.
3. **Network Usage**: Network requests occur **only** when you explicitly trigger:
   - Publishing or syncing drafts/images to your configured platform (e.g., WeChat Official Account API / official relay endpoint);
   - Checking for license activation or Pro subscription status;
   - Optional account sign-in or plugin update checks.
4. **Account & Payment Disclosure**: Free local preview/formatting features work without creating an account. Optional cloud publishing relays and Pro subscription features require an account and active license key (`https://wepress.sukli.top`).
5. **Telemetry & Ads**: No third-party ad networks. Zero hidden vault data collection.

### 隐私、网络与付费说明（中文）

1. **闭源声明**：本插件为闭源商业软件，本仓库仅分发编译产物（`main.js`、`manifest.json`、`styles.css`）、说明文档与问题反馈模板。
2. **本地优先**：Markdown 排版、主题渲染、公式矢量转换与图片压缩均在你本机 Obsidian 库内完成，不会扫描或上传无关笔记。
3. **联网说明**：仅在你主动执行草稿推送、图片上传、账号登录、授权校验或更新检查时发起网络请求。
4. **账号与订阅**：基础本地排版可免登录使用；如需多平台高速专线推送或 Pro 订阅功能，可在官网 [wepress.sukli.top](https://wepress.sukli.top) 了解详情。

---

## Installation / 安装方式

### Option 1: Obsidian BRAT (Recommended for Beta & Auto-Updates)

1. Install **BRAT** from Obsidian Community Plugins.
2. Open **BRAT Settings → Add Beta Plugin**.
3. Enter repository URL: `https://github.com/hesperos-lab/wepress`
4. Enable **WePress** in **Settings → Community Plugins**.

### Option 2: Manual Installation

1. Download `main.js`, `manifest.json`, and `styles.css` from the latest [Releases](https://github.com/hesperos-lab/wepress/releases).
2. Copy them into `<YourVault>/.obsidian/plugins/wepress/`.
3. Reload Obsidian and enable **WePress** in **Settings → Community Plugins**.

---

## Support & Feedback / 问题反馈

- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/hesperos-lab/wepress/issues)
- **Official Website & Guides**: [https://wepress.sukli.top/](https://wepress.sukli.top/) · [https://wepress.sukli.top/for/](https://wepress.sukli.top/for/)
- **Hesperos Ecosystem**: [Hesperos Home](https://hesperosai.com/) · [MindLoom](https://mindloom.hesperosai.com/) · [Zotero Assistant](https://za.hesperosai.com/) · [WikiLoom](https://github.com/hesperos-lab/wikiloom)
- **Support Email**: support@hesperosai.com
