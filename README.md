# 浏览器扩展官网与隐私政策页 / Extension Web Homes & Privacy Policies

本仓库为 6 个浏览器扩展提供公开可访问的静态单页面，用于 Chrome Web Store / Edge 加载项商店提交与审核。所有页面均为**中英双语纯文本 HTML**，无外部 CSS、JS、图片或统计依赖，可直接由 GitHub Pages 托管。

This repository hosts public static pages for 6 browser extensions, used for Chrome Web Store / Edge Add-ons submission and review. All pages are **bilingual (Chinese + English) plain HTML** with no external CSS, JS, images, or analytics dependencies, served directly by GitHub Pages.

- 站点根地址 / Site root: https://hj960511.github.io/my-ext-site/
- 部署来源 / Publishing source: `main` 分支根目录 / `main` branch, `/ (root)`
- 联系邮箱 / Contact: 861157525@qq.com
- 更新日期 / Last updated: 2026-12-27

## 目录结构 / Structure

每个插件目录仅含两个页面：`index.html`（产品介绍首页）与 `private.html`（隐私政策）。

Each extension folder contains exactly two pages: `index.html` (product home) and `private.html` (privacy policy).

```
BookmarkCleaner/
  index.html      # 首页 / Home
  private.html    # 隐私政策 / Privacy Policy
DooAll/
  index.html
  private.html
Webunlink/
  index.html
  private.html
YouqiongAgentSkill/
  index.html
  private.html
YouqiongQrOpen/
  index.html
  private.html
OppallView/
  index.html
  private.html
```

## 单页面地址与说明 / Page URLs and Descriptions

| 插件 / Extension | 首页 / Home | 隐私政策 / Privacy Policy |
| --- | --- | --- |
| BookmarkCleaner（有穹 · 书签失效清理助手） | [index.html](https://hj960511.github.io/my-ext-site/BookmarkCleaner/index.html) | [private.html](https://hj960511.github.io/my-ext-site/BookmarkCleaner/private.html) |
| DooAll（任何链接下载器 / Any Link Downloader） | [index.html](https://hj960511.github.io/my-ext-site/DooAll/index.html) | [private.html](https://hj960511.github.io/my-ext-site/DooAll/private.html) |
| Webunlink（网址黑名单 / URL Blacklist） | [index.html](https://hj960511.github.io/my-ext-site/Webunlink/index.html) | [private.html](https://hj960511.github.io/my-ext-site/Webunlink/private.html) |
| YouqiongAgentSkill（有穹 Agent 技能生成器） | [index.html](https://hj960511.github.io/my-ext-site/YouqiongAgentSkill/index.html) | [private.html](https://hj960511.github.io/my-ext-site/YouqiongAgentSkill/private.html) |
| YouqiongQrOpen（有穹手机打开电脑网址工具） | [index.html](https://hj960511.github.io/my-ext-site/YouqiongQrOpen/index.html) | [private.html](https://hj960511.github.io/my-ext-site/YouqiongQrOpen/private.html) |
| OppallView（链接直接预览，确认无误再下载） | [index.html](https://hj960511.github.io/my-ext-site/OppallView/index.html) | [private.html](https://hj960511.github.io/my-ext-site/OppallView/private.html) |

### 1. BookmarkCleaner — 有穹 · 书签失效清理助手 / Youqiong Bookmark Cleaner

- **index.html**：介绍一键检测失效书签、三档状态分类（失效 / 可疑 / 正常）、多选二次确认清理、零上传的本地检测设计，以及三步使用说明与 Chrome / Edge / Firefox 安装方式。
- **private.html**：说明书签列表与检测结果仅存在于检测面板内存中、关闭即释放；检测请求不带 Cookie 与来源页、只读状态码；逐项解释 `bookmarks`、`tabs`、`storage`、`<all_urls>` 权限用途。
- **EN**: `index.html` describes one-click broken bookmark detection, three-state classification, confirmed multi-select cleanup, and local-only checks. `private.html` states that bookmark data and results stay in panel memory only, requests omit cookies/referrer and read status codes only, and documents each requested permission.

### 2. DooAll — 任何链接下载器 / Any Link Downloader

- **index.html**：介绍按文件魔数嗅探真实类型、修正扩展名、携带来源页 Referer/Cookie 下载防盗链资源、候选源自动尝试、最近 20 条本地下载历史，以及「转换并下载 / 直链下载」使用步骤。
- **private.html**：说明下载历史、设置与统计仅存于 `chrome.storage.local`（`dooall_history_v1`、`dooall_settings_v1`、`dooall_stats_v1`），链接与文件内容不上传；逐项解释 `storage`、`tabs`、`downloads`、`contextMenus`、`scripting`、`offscreen`、`host_permissions` 权限用途。
- **EN**: `index.html` covers magic-byte type sniffing, extension correction, referrer/cookie context for hotlink-protected resources, candidate URL fallback, and local download history. `private.html` documents local-only storage keys, no upload of URLs or file contents, and every requested permission.

### 3. Webunlink — 网址黑名单，干净上网助手 / URL Blacklist & Clean Browsing

- **index.html**：介绍按「协议 + 完整域名 + 完整路径」精确拦截、弹窗与右键三种添加方式、本地拦截提醒页、规则搜索编辑与命中次数统计，以及移出黑名单放行的步骤。
- **private.html**：说明规则列表存于 `chrome.storage.local`（`webunlink_rules_v1`），界面状态仅内存，拦截参数仅在本地扩展页之间传递；插件不发起任何网络请求；逐项解释 `storage`、`tabs`、`webNavigation`、`contextMenus`、`host_permissions` 权限用途。
- **EN**: `index.html` describes exact URL matching, popup/right-click rule creation, local block notices, rule management, and hit counts. `private.html` states that rules stay in local storage, no network requests are made, and documents each permission.

### 4. YouqiongAgentSkill — 有穹 Agent 技能生成器 / Agent Skill Generator

- **index.html**：介绍遵循 robots.txt（RFC 9309）、仅读取首页与最多 4 个公开导航页、生成 SKILL.md、合规声明确认闸门与风险提示，以及复制 / 预览 / 下载 .md 的使用步骤。
- **private.html**：说明页面结构信息仅在弹窗内存中分析、最近生成记录存于 `chrome.storage.local`（`youqiong_agent_skill_v1`）；只读 GET 请求不带 Cookie、15 秒超时、不经过开发者服务器；逐项解释 `storage`、`tabs`、`clipboardWrite`、`host_permissions` 权限用途。
- **EN**: `index.html` covers robots.txt compliance, read-only public page structure extraction, SKILL.md generation, and the compliance confirmation gate. `private.html` documents in-memory analysis, local generation history, cookie-free GET requests, and each permission.

### 5. YouqiongQrOpen — 有穹手机打开电脑网址工具 / QR Open

- **index.html**：介绍本地生成二维码、UTF-8 与中等纠错支持、大图展示、复制网址与右键菜单快捷入口，以及不联网、不保存浏览记录的设计。
- **private.html**：说明当前标签页网址仅用于本地生成二维码、关闭即释放，不使用 `chrome.storage` 或任何持久化存储，不发起网络请求；逐项解释 `tabs`、`contextMenus`、`host_permissions` 权限用途。
- **EN**: `index.html` describes fully local QR generation, UTF-8 support, large-QR view, URL copy, and the context menu shortcut. `private.html` states that no URLs or history are stored, no network requests are made, and documents each permission.

### 6. OppallView — 链接直接预览，确认无误再下载 / Oppall View

- **index.html**：介绍点击文档 / 音视频链接时接管并中断原下载、在本机内存直接预览、确认后再下载；覆盖 DOCX / PPTX / PDF / XLSX、ZIP / TAR / GZ 压缩包、音视频、CSV / TSV 与文本代码；指出解析全部由原生 JS 在本地完成，并说明历史记录、可执行文件拦截与三步使用方式，附 Chrome / Edge 与 Firefox 安装包下载链接。
- **private.html**：说明设置存于 `chrome.storage.local`（`settings`）、预览历史存于 `chrome.storage.local`（`history`，最多 300 条），临时预览文件仅驻留内存、关闭标签页或 30 分钟后释放；预览请求以当前登录态向「你点击的文件地址」发起，不经过开发者服务器、不上传文件内容；逐项解释 `storage`、`downloads`、`tabs`、`notifications`、`webRequest`、`host_permissions` 权限用途。
- **EN**: `index.html` covers link interception that holds back the original download, in-memory local preview, download only after confirmation, supported formats, local-only native-JS parsing, history, and blocked executables. `private.html` documents local-only storage keys (`settings`, `history` max 300), memory-only preview files, requests targeting only the clicked URL, and each permission.

## 维护说明 / Maintenance

- 页面内容须与各插件 `manifest.json` 中的权限及 Chrome Web Store 后台「隐私权」勾选保持一致。
  Page content must stay consistent with each extension's `manifest.json` permissions and Chrome Web Store privacy disclosures.
- 修改后推送到 `main` 分支，GitHub Pages 会自动重新构建发布（约 1–2 分钟）。
  Push changes to `main`; GitHub Pages rebuilds and publishes automatically (about 1–2 minutes).
- 文件名 `private.html` 即隐私政策页，非拼写错误；商店后台「隐私政策网址」请填写对应的 `private.html` 完整链接。
  `private.html` is the privacy policy page by design; use its full URL in the store's privacy policy field.
