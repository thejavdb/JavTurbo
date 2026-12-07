# JavTurbo

发布页
[![Telegram](https://img.shields.io/badge/Telegram-Join_Chat-2CA5E0?style=flat&logo=telegram&logoColor=white)](https://t.me/+1PlPh_PuXFQwMjhh)

聊天室
[![Telegram](https://img.shields.io/badge/Telegram-Join_Chat-2CA5E0?style=flat&logo=telegram&logoColor=white)](https://t.me/+RSW4IsgpU6A3OGU5)

语言 / Language: [English](./README.md)

JavTurbo 是一个桌面应用，用于扫描本地 JAV 视频、抓取元数据、下载资源，并将整理结果输出给 Jellyfin、Emby、Kodi、Plex 等媒体库工具使用。

## 功能特性

- 按扩展名和文件大小过滤，扫描本地媒体目录
- 自动从文件名解析 JAV 番号
- 支持分段视频分组处理：同一影片只请求一次元数据，并输出到同一目录
- 并发刮削元数据——速度快于 mdcx、mdcng 和 metatube
- 支持 DMM/Fanza 和 MGS 的高清封面抓取，失败时自动回退至标准清晰度
- 支持为 `poster` 和 `thumb` 自动叠加角标水印（中文字幕及 LTX、破解、流出、无码版本角标），提供三种角落排版样式与实时预览
- 支持自定义标签规则：按目录路径、文件名或文件名后缀自动匹配标签，写入 NFO 并联动角标水印
- 支持手动裁切封面：在已下载大图上自由拖动和缩放裁切区域，可在裁切窗口中直接调整并实时预览角标水印，保存后同步更新 `poster`、`thumb` 与 `fanart`
- 对未按分段规则命名的重复番号进行保护，避免错误合并
- 可配置文件夹、文件名、NFO 标题命名模板
- 可下载资源：poster、thumb、fanart、trailer、NFO、extrafanart、behind-the-scenes
- 刮削后清理：按扩展名或大小删除文件，删除空文件夹
- 实时进度条与结构化运行日志，每次刮削生成独立日志文件
- 控制台页面支持时间线视图、按影片分组、级别筛选和关键字搜索
- 多语言界面（`en`、`zh-CN`、`zh-TW`）

## 环境要求

- Windows 使用 Microsoft Edge WebView2 Runtime。普通安装版会在缺少 WebView2 时自动安装。使用便携版前，如果系统尚未安装 WebView2，请先下载并安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)。目前大多数 Windows 10 和 Windows 11 系统已自带 WebView2。

## 版本说明

### 普通安装版

Windows 普通安装版会安装 JavTurbo，并将设置和日志保存在操作系统的应用数据目录中。安装程序还会检查 WebView2，并在需要时自动下载运行时。

macOS 普通版通过 DMG 提供标准 `JavTurbo.app`，设置和日志保存在操作系统的应用数据目录中。

### 便携版

便携版是独立编译的版本，不需要任何标记文件。它始终将 `settings.json` 和 `logs/` 保存在 Windows 的 `JavTurbo.exe` 旁或 macOS 的 `JavTurbo.app` 旁。首次使用时会自动创建这些文件，之后可以与应用一起移动。

便携版所在目录必须可写。请勿将便携版放在 `Program Files`、`/Applications` 或已挂载的只读磁盘映像等受保护或只读位置。

Windows 便携版不会安装 WebView2。如果系统缺少 WebView2，请在启动 JavTurbo 前下载并安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)。

## 使用方法

### 1. 设置

打开 **设置** 进行配置：

- **媒体目录** — 存放视频文件的目录
- **成功输出目录** — 处理成功的视频和资源将移动到此处
- **失败输出目录** — 无法处理的视频将移动到此处
- **下载类型** — 选择需要下载的资源（poster、thumb、fanart、trailer、NFO、extrafanart、behind-the-scenes）
- **角标水印** — 选择是否对 `poster` 和/或 `thumb` 叠加角标，配置字幕角标（中文字幕）与互斥的版本角标（按 LTX → 破解 → 流出 → 无码优先级匹配），并选择排版样式（顺时针、单一角落、按类型）且支持实时预览
- **标签规则** — 按标签分组配置不区分大小写的匹配条件（文件路径包含、文件名包含、文件名后缀），命中的标签会写入 NFO 的 `<tag>` 并联动角标水印
- **命名规则** — 文件夹模板、文件名模板、NFO 标题模板
- **并发数** — 并行下载工作线程数量

媒体目录、成功输出目录、失败输出目录三者必须是相互独立的目录树，不能互为父子目录。否则扫描、移动或清理文件时可能影响到错误的文件。

### 2. 扫描

在主界面点击 **扫描**。JavTurbo 会遍历媒体目录，按扩展名和大小过滤，并从每个文件名解析番号。无法识别番号的文件将标记为失败。

如果同一影片被拆分成多个文件，请在扩展名前使用 `-cd#` 作为分段后缀：

- `ABC-123-cd1.mp4`
- `ABC-123-cd2.mp4`
- `ABC-123-CD3.mkv`

其中 `#` 可以是 `1` 到 `9`。扫描时后缀大小写不敏感，但 JavTurbo 在最终输出时会统一使用小写后缀，例如 `-cd1`、`-cd2`。

### 3. 刮削

点击 **刮削** 处理所有待处理影片：

- 从 API 获取元数据
- 将视频移动并重命名至成功目录
- 写入 NFO
- 下载所选资源（poster、fanart、trailer 等）
- 如已配置，执行刮削后清理

对于分段视频，JavTurbo 会把同一番号下的所有 `-cd#` 文件当作一个影片组处理：

- 只发送一次元数据请求
- 所有分段输出到同一个影片目录
- 每个输出文件名保留并规范化为小写后缀，例如 `-cd1`、`-cd2`

刮削和扫描过程中，两个按钮均会禁用，防止重复操作。

### 4. 影片查看器

点击任意影片卡片打开查看器：

- 封面与元数据并排显示
- 简介显示在下方
- 预告片（显示封面缩略图与播放按钮）、正面封面和样本图片以网格展示
- 点击任意图片或预告片可打开全屏灯箱，使用左右按钮切换
- 对已刮削的影片，可使用 **手动裁切封面** 修正不准确的自动裁切或单独调整角标水印：
  - 基于已下载的 `fanart`（若不存在则回退使用 `thumb`）作为原图
  - 在大图上自由拖动或缩放裁切框，也可点击 **重设** 恢复默认裁切区域
  - 可在裁切弹窗内直接自定义字幕角标与版本角标，并在裁切框中实时预览效果
  - 保存后按所选区域和角标生成新的 `poster`，并同步更新 `thumb` 与 `fanart`（其中 `fanart` 保持无水印原图）

### 5. 控制台

控制台页面实时展示所有刮削活动的日志。支持按级别筛选、关键字搜索、按影片分组。每次刮削还会在应用日志目录写入日志文件（`javturbo-scrape-YYYYMMDD-HHMMSS.log`）。

## 资源命名

为兼容 Jellyfin/Emby：

- 无前缀模式：
  - `poster.jpg`、`thumb.jpg`、`fanart.jpg`、`movie.nfo`、`trailer.mp4`
- 前缀模式：
  - `<视频文件名>-poster.jpg`、`<视频文件名>-thumb.jpg`、`<视频文件名>-fanart.jpg`、`<视频文件名>.nfo`、`<视频文件名>-trailer.mp4`

## License

当前仓库尚未包含明确的 License 文件。
