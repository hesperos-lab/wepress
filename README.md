# WePress for Obsidian — 微信公众号 / 知乎 / 小红书一键排版与直推工作台

> **官网与场景指南**: [wepress.sukli.top](https://wepress.sukli.top/) · [微信公众号排版指南](https://wepress.sukli.top/for/wechat-mp/) · [知乎 / 小红书 / 学术长文指南](https://wepress.sukli.top/for/) · [AI 一键安装说明](https://wepress.sukli.top/install.md)

**WePress** turns Obsidian Markdown notes into publication-ready layouts for **WeChat Official Accounts (微信公众号)**, **Zhihu (知乎)**, and **Xiaohongshu (小红书)**—with local image pre-compression, crisp vector math rendering, curated theme presets, and one-click draft publishing.

**WePress** 是面向 **Obsidian（桌面端 & 移动端）** 的多平台智能排版与发布工作台，支持微信公众号、知乎、小红书一键排版、本地图片智能预压缩、LaTeX 公式矢量无损渲染与直发微信草稿箱。

---

## Core Features / 核心功能

- **One-Click Multi-Platform Layout / 多平台一键排版**：内置公众号、知乎、小红书与学术长文专属排版主题，实时所见即所得预览。
- **Crisp Math & Code Blocks / 公式矢量与代码高亮**：LaTeX 数学公式自动转高清矢量、代码块保留优雅高亮，粘贴或推送不走样。
- **Local-First Image Compression / 本地图片智能压缩**：发稿前在本地完成图片缩放与体积优化，发稿更快更稳。
- **WeChat MP Draft Box Sync / 直推微信公众号草稿箱**：一键同步标题、封面图与正文至公众号后台草稿箱，告别反复复制粘贴。
- **Free & Pro / 免费与专业版**：基础本地排版与主题预览可免登录免费使用；多平台高速专线直推与高级主题详见 [wepress.sukli.top](https://wepress.sukli.top/)。

---

## Installation / 安装方式

### Option 1: AI One-Line Install or China Direct Download / 新手一键安装（推荐）

前往 [wepress.sukli.top](https://wepress.sukli.top/) 复制 AI 一句话安装口令（适配 WorkBuddy / 豆包 / Claude Code / Codex），或直接下载国内加速包。

### Option 2: Obsidian BRAT (Auto-Updates / 自动更新)

1. Install **BRAT** from Obsidian Community Plugins.
2. Open **BRAT Settings → Add Beta Plugin**.
3. Enter repository URL: `https://github.com/hesperos-lab/wepress`
4. Enable **WePress** in **Settings → Community Plugins**.

### Option 3: Manual Installation / 手动安装

1. Download `main.js`, `manifest.json`, and `styles.css` from the latest [Releases](https://github.com/hesperos-lab/wepress/releases).
2. Copy them into `<YourVault>/.obsidian/plugins/wepress/`.
3. Reload Obsidian and enable **WePress** in **Settings → Community Plugins**.

---

## Remote MCP & Native CLI / 远程 MCP 与 AI 智能体接入

- **Mainland China Remote MCP (Tencent WorkBuddy / 国内高速直连)**: `https://mcp.sukli.top/wepress/mcp`
- **Global Remote MCP (Claude / ChatGPT / Codex / Antigravity)**: `https://mcp.hesperosai.com/wepress/mcp` · Omni Suite: `https://mcp.hesperosai.com/mcp`
- **Cloud MCP Tools**: `wepress_render_wechat_html` (inline-CSS Official Account HTML), `wepress_split_x_thread` (280-weighted-char X threads), `wepress_render_zhihu_article` (footnote-indexed Zhihu column), `wepress_render_image_cards` (3:4 `newspic` SVG cards).
- **Native CLI & Local `stdio` MCP (`wepress mcp`)**: [AI CLI & MCP Guide](https://wepress.sukli.top/for/ai-cli-mcp/) · [Agent SKILL.md](https://wepress.sukli.top/SKILL.md)

---

## Privacy / 隐私与数据说明

- **Local-First / 本地优先**：Markdown 解析、主题渲染、公式矢量转换与图片压缩均在你本机 Obsidian 库内完成，绝不扫描或静默上传无关笔记。
- **On-Demand Network / 仅按需联网**：仅在你主动触发草稿推送、图片上传、账号登录或版本检查时发起对应网络请求，无任何第三方广告追踪。

---

## Support & Ecosystem / 问题反馈与生态

- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/hesperos-lab/wepress/issues)
- **Official Website & Guides**: [wepress.sukli.top](https://wepress.sukli.top/) · [场景指南](https://wepress.sukli.top/for/) · [使用教程](https://wepress.sukli.top/guide.html)
- **Hesperos Ecosystem**: [Hesperos Home](https://hesperosai.com/) · [MindLoom](https://mindloom.hesperosai.com/) · [Zotero Assistant](https://za.hesperosai.com/) · [WikiLoom (MIT)](https://github.com/hesperos-lab/wikiloom) · [Lumno Ultra (GPL-3.0)](https://github.com/hesperos-lab/lumno-ultra)
- **Support**: support@hesperosai.com
