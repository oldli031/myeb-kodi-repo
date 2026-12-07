<div align="center">

# MYEB — Kodi 22 原生 Emby 现代大屏影院皮肤

**零第三方 Emby 插件依赖 · 302 网盘极速秒播 · Apple tvOS 级大屏视觉 · 一键安装自动更新**

![Kodi 22 Piers](https://img.shields.io/badge/Kodi-22%20Piers-17B2E7?style=flat-square&logo=kodi&logoColor=white)
![Native Emby](https://img.shields.io/badge/Emby-Native%20Engine-52B54B?style=flat-square&logo=emby&logoColor=white)
![Repo Version](https://img.shields.io/badge/Repository-v1.0.0-0A84FF?style=flat-square)
![Auto Update](https://img.shields.io/badge/Update-Online%20OTA-blueviolet?style=flat-square)

[📥 下载仓库安装包 (`repository.myeb-1.0.0.zip`)](https://oldli031.github.io/myeb-kodi-repo/repository.myeb-1.0.0.zip) · [🌐 访问展示主页](https://oldli031.github.io/myeb-kodi-repo/) · [📖 安装教程](#-安装教程3-步搞定) · [🎮 遥控器指南](#-遥控器操作速查表)

<br>

![MYEB 沉浸式影院首页](assets/screenshots/01_home.jpg)

</div>

---

## ✨ 什么是 MYEB？

**MYEB** 是一套专为 **Kodi 22 (Piers)** 与 **Emby** 打造的现代大屏影院整机方案（由皮肤本体 `skin.aurora.cinema` + 原生常驻网关 `service.aurora.native` + 极速目录插件 `plugin.video.aurora.fast` 组成）。

与传统 Kodi Emby 方案不同，你**不需要**折腾复杂的 `Emby for Kodi` 数据库同步，也**不需要**忍受慢吞吞的网页感界面——只需安装这 **1 个 31 KB 的仓库包**，就能把电视上的 Kodi 变成一台媲美 Apple TV+ / Infuse 的原生 Emby 私人影院。

### 核心亮点

- **🚀 原生 Emby 极速引擎**：内置 8 路常驻 HTTPS Keep-Alive 连接池、本地图片缓存与 WebSocket 实时同步，开屏秒出封面、观影结束即刻同步 Emby 进度。
- **⚡ 302 网盘直链秒播与防风控**：原生支持 302 直链预热与智能单路防风控策略，规避网盘 CDN 卡顿与假死，多版本片源一键切换。
- **🎨 现代影院大屏美学**：全屏电影剧照融合渐变、ClearLogo 片名、4K / Dolby Vision / Atmos 规格标签、支持接入 **MDBList** 展示烂番茄 / 爆米花 / IMDb / Trakt 权威四评分。
- **🎬 剧集党专属交互体验**：剧集详情页下方直接横排展示整季分集缩略图与观看状态；播放途中按遥控器 **「下键」** 即可呼出贴底横向选集抽屉盲操切集。
- **🧠 智能跳章节 & 自动简中字幕**：播放时按 **「上键」** 智能跳到下一有效章节（自动避开流媒体假片尾章节，无章节时精准快进 `+10 分钟`）；起播自动优选并开启简体中文字幕（兼容内置 PGS 与外挂 ASS/SRT）。
- **📦 一键安装、免配键位、在线更新**：装完皮肤自动拉齐全部依赖并自动部署遥控器键位，独立保存配置，后续新版本在 Kodi 内一键在线升级不丢设置。

---

## 📸 实机界面预览

| 剧集旗舰详情页（底部横排分集墙 + 版本切换） | 电影旗舰详情页（四评分 + 圆角演职员肖像） |
| :---: | :---: |
| ![剧集旗舰详情页](assets/screenshots/02_detail_series.jpg) | ![电影旗舰详情页](assets/screenshots/03_detail_movie.jpg) |

| 探索与全库检索（专题快捷入口 + 20 类精选类型） | 无限下拉分类海报墙（即时筛选排序 + 高分角标） |
| :---: | :---: |
| ![探索与全库检索](assets/screenshots/04_explore.jpg) | ![无限下拉分类海报墙](assets/screenshots/05_library_wall.jpg) |

| 影院级 OSD 与自动简中字幕切换 | 追剧播放中按「下键」呼出贴底选集抽屉 |
| :---: | :---: |
| ![影院级 OSD](assets/screenshots/06_osd_subs.jpg) | ![播放中贴底选集抽屉](assets/screenshots/07_osd_episodes.jpg) |

| MYEB 独立主题设置中心（顶栏风格 / 首页编排 / 交互随心调） |
| :---: |
| ![MYEB 主题设置中心](assets/screenshots/08_settings.jpg) |

---

## 🛠️ 安装教程（3 步搞定）

> **前置要求**：请先在电视 / 盒子 / 电脑 / 平板上安装 **Kodi 22 (Piers)**。

### 第 1 步：开启 Kodi「未知来源」

打开 Kodi，进入右上角或主菜单的 **设置（齿轮图标） → 系统 → 插件**，打开 **未知来源** 开关，并在弹窗点击「是」。

### 第 2 步：安装 MYEB 官方仓库（二选一）

#### ✅ 方式一：电视直接填网址源（最省事，零 U 盘传文件）
1. 进入 Kodi **设置 → 文件管理器 → 添加源**；
2. 点击 `<无>`，输入仓库源地址：
   ```text
   https://oldli031.github.io/myeb-kodi-repo/
   ```
3. 下方媒体源名称填 `MYEB`，点击 **确定**；
4. 返回主界面进入 **插件 → 从 ZIP 文件安装 → MYEB**，点击 **`repository.myeb-1.0.0.zip`**，等待右上角提示「MYEB Repository 已安装」。

#### 📦 方式二：下载 ZIP 包传到设备安装
1. 直接点击下载唯一仓库安装包：[**`repository.myeb-1.0.0.zip`**](https://oldli031.github.io/myeb-kodi-repo/repository.myeb-1.0.0.zip)（仅 31 KB）；
2. 通过 U 盘、局域网共享或手机投送传到电视/电脑；
3. 在 Kodi 进入 **插件 → 从 ZIP 文件安装**，找到并点击 **`repository.myeb-1.0.0.zip`**。

### 第 3 步：一键安装 MYEB 皮肤

1. 在 Kodi 插件页点击 **从库安装 → MYEB Repository → 界面 → 皮肤 → MYEB**；
2. 点击 **安装**（Kodi 会自动一并安装配套的 `MYEB Emby Daemon` 和 `MYEB Emby`，无需手动操作）；
3. 安装完毕弹出 **「是否切换到此皮肤？」**，选择 **是** 并保留更改。

---

## ⚙️ 首次使用配置指南

切换到 MYEB 皮肤后，系统会自动弹出 **MYEB 主题设置**（后续也可随时点首页右上角齿轮图标进入）：

1. **配置 Emby 服务器（必填）**：
   - 在左侧 **Emby 服务器** 中依次填写你的协议（`https` / `http`）、服务器地址、端口、用户名和密码；
   - 点击 **测试连接并保存**，看到连接成功提示后关闭设置窗口，首页即可秒出你的全部片库！
2. **自定义首页栏目（可选）**：
   - 在 **首页自由编排** 中可以自由增删、排序首页/电影/剧集/动漫各栏位（支持继续观看、追剧下一集、最新入库、高分口碑及指定 Emby 媒体库）。
3. **开启权威四评分（可选）**：
   - 如希望展示烂番茄、爆米花、IMDb、Trakt 评分，可在 [mdblist.com](https://mdblist.com) 免费申请一个 API Key，填入 **评分与缓存 → MDBList API Key** 即可。
4. **观影与交互偏好（可选）**：
   - 可在 **观影与交互** 中切换顶部导航栏样式（**仅图标极简风** / **中文文字导航**）、设置 OSD 自动隐藏秒数以及 302 预热策略。

---

## 🎮 遥控器操作速查表

首次启动时 MYEB 已自动为你部署电视遥控器键位，开箱即用：

| 场景 | 按键 | 功能说明 |
| :--- | :--- | :--- |
| **播放影片中** | **上键 `↑`** | 智能跳转到下一有效章节（自动跳过假片尾）；无章节时精准快进 **+10 分钟**，连按可累加 |
| **播放剧集中** | **下键 `↓`** | 呼出 **贴底横向选集抽屉**，带每集缩略图与名称，秒切本季任意一集 |
| **播放影片中** | **左 / 右键 `←` `→`** | 快退 / 快进定位 |
| **播放影片中** | **确认键 `OK` / 菜单键** | 呼出影院级 OSD 控制台（字幕、音轨、倍速、版本/画质信息） |
| **详情页** | **上移到简介** | 直接展开阅读完整剧情简介 |
| **剧集详情页** | **下移** | 浏览本季所有分集缩略图与观看进度，支持切换多季 |
| **任意界面** | **返回键 `Back`** | 关闭弹窗/退出播放并实时同步观看进度至 Emby |

---

## ❓ 常见问题 FAQ

<details>
<summary><b>1. 为什么提示依赖不满足或无法安装？</b></summary>

MYEB 专为 **Kodi 22 (Piers)** 开发，请确认你的 Kodi 版本为 22.x（Alpha / Beta / Nightly / 正式版）。Kodi 20 / 21 因底层 GUI 引擎差异不兼容。
</details>

<details>
<summary><b>2. 装完后没有自动切换或界面还是默认皮肤怎么办？</b></summary>

进入 Kodi「设置 → 界面 → 皮肤 → 皮肤」，手动选中 **MYEB** 即可。
</details>

<details>
<summary><b>3. 后续有新版本怎么更新？</b></summary>

只要装了 `MYEB Repository`，Kodi 默认会自动检查仓库更新；你也可以随时在「插件 → 从库安装 → MYEB Repository」按菜单键点击 **检查更新** 一键升级。你的 Emby 配置和首页编排独立保存，升级不会丢失。
</details>

<details>
<summary><b>4. 这个仓库包含个人服务器信息吗？</b></summary>

完全不包含。所有发版包均通过脱敏脚本自动清除测试环境凭据并进行全包二次安全扫描后构建，干净安全，只连接你自己配置的 Emby 服务器。
</details>

---

## 📦 仓库结构

- 托管地址：`https://oldli031.github.io/myeb-kodi-repo/`
- 仓库索引：`https://oldli031.github.io/myeb-kodi-repo/repo/addons.xml`
- 唯一安装包：`https://oldli031.github.io/myeb-kodi-repo/repository.myeb-1.0.0.zip`
