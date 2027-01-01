# Loom 织机

> 织起窗口，织起设备，织出数学的图像，织出梦幻般的自动操作。

**作者：张明福 · 株洲市南方中学 2611**

Loom 是一台会织布的剪贴板：把散落在不同窗口、不同设备、不同工具里的内容收进同一条流里。v3.0 带来传输协议 2.0、保卫你的 H₂O、加固后的物理工具、多协议下载调度与单文件安装包。

![Loom](data/loom.ico)

## 功能一览

### 织机与织位
- 12 个织位（设置可改到 32；小屏自动可滚动）；复制即入队、重复去重、图片不互盖。
- 左键格子弹“织法”菜单（粘贴/打开/定位/钉住/剪断/投梭）；拖出到其它程序或机内排序。
- 空白处拖动整条悬浮织机，靠屏幕四边磁吸并保留沿边位置；提示卡和传送球跟随。
- 右键托盘菜单、快捷键手册、工坊、投梭球、新内容到达动画、深浅色与跟随系统。

### 投梭与传输 2.0
- 同一局域网自动发现（UDP 24680，TCP 24681）；文件本体 64 KB 流式发送/落盘到 `%USERPROFILE%\Downloads\Loom`，同名自动 ` (1)`。
- 2.0 握手/文件帧/SHA-256 清单见 `docs/变更说明.md`，实现在 `loom_warp.cpp` 与 `loom_hash.cpp`。
- 投梭界面支持框选、Ctrl 加选、`Ctrl+A` 全选、Enter 发送；多内容多目标按顺序执行并显示总进度。
- 接收端拒绝、忙、校验失败分别明确处理；传输日志 `RShift+L`。
- 传的是文件本体；只收到路径没有本体仍判失败，不把本机不存在的路径塞队列。

### 设置与视觉
- 设置 → 外观：主题（跟随系统/浅色/深色，立即预览）、**界面字号**（默认 16）、织位数、透明度、提示手册、停靠位置。
- 设置窗口支持恢复默认、取消（回滚字号/主题/透明度等预览）、保存；保存时应用开机自启、队列容量、加速设置。
- 所有自绘文字经 `UiFont()`，随字号统一缩放；行高不足时自动扩展文字框。
- 窗口右上角“— / □ / ×”与可拖拽缩放；悬浮织机本身保持贴边。

### 工坊（`tools/`）
- 自动发现 `tools\<名字>\main.exe`、`index.html`（支持二级目录）；作品页含简介 / 操作说明 / 实测图集 / 示例列表。
- **解析几何绘制器**（原动态多函数绘制）——纯静态网页，`vendor\math.js` 已内置，断网可用。
- **平衡受力分析器**——绳/杆/铰链约束、受力与加速度、三类驱动（未知力大小、环角/轻杆角、弹簧伸长量）与曲线图；弹簧弹力双向；无铰链轻杆固定、有铰链可转；示例由 `示例\manifest.json` 动态加载并支持文件选择；圆环环形命中/内部平移；`#selftest` 自检 73/73。
- **保卫你的 H₂O**——三试管化学对战；蓝色水位条、1114 物种、53 条反应、44 张常驻卡、可选 3×3 战壕；工坊“打开软件”自动启动 `h2o_server.exe` 并打开联机页面；页面“本机服务器设置”可改服务器名/端口，保存后真实重绑并跳转，重启保留配置（`%LOCALAPPDATA%\Loom\h2o_server.json`，不可写时回退工具目录 `h2o_config.json`）。
- **GitHub 加速 GUI**（`tools\GitHub加速\main.exe`）：无黑框手绘圆角窗口，显示系统代理/8118 状态，可开启/关闭/刷新/打开 GitHub/Loom；`--status/--no-open/--disable/--help` 仍兼容。
- **链接解析 GUI**（`tools\链接解析\main.exe`）：圆角窗口，粘贴链接解析、格式表自选清晰度、筛选含音频、发送到下载器；纯视频“合并下载（带声音）”用工具 `bin\ffmpeg.exe` 合并；进度/取消/超时；`--probe` 兼容。
- **网盘下载**（`tools\网盘下载\main.exe`）：参考 YunX-Desktop 交互与 link-downloader/PanDL 内核；内置 Go `pan-engine.exe`（GPL-3.0，见工具内 SOURCE/LICENSE），支持分享链接/提取码、文件列表多选、Mega 免登录、百度/夸克/123 扫码或粘贴凭证登录、多线程下载/续传；详见该工具 README。
- 自动执行器（`main.exe`）、软件打包器（`main.exe`）保持原有功能。
- 工坊读取 `tools\manifest.json`：默认包缺的四个可选工具显示为“未安装”，可逐项勾选/全选/批量下载或右键卸载；下载 SHA-256 校验、进度/取消，未安装点“打开软件”先下载再运行；支持“恢复说明文档”。

### 下载与多协议
- 下载监控：捕获浏览器/微信下载完成文件；可配目录、扩展名、最小大小、稳定时间。
- **下载器**（`tools\下载器\main.exe`）：独立、自适应窗口，Loom 手绘卡片界面（无系统灰控件和大文本框）。工坊卡片、托盘“下载器...”、`--download` 都会启动它并传入链接；重复启动通过 WM_COPYDATA 交给已打开窗口。HTTP(S) 走内置 WinHTTP 分段引擎：初始约 2×线程数的分片，空闲线程动态拆走忙分片的剩余尾部，5 秒无数据看门狗关闭请求并从原偏移重试，失败/强制退出后从 `.part.loomstate` 续传（主动取消会清理）。请求带浏览器 UA/Accept 与 Bilibili CDN 所需 Referer；服务器忽略 Range 返回 200（含分块）时自动单流转储，普通测速站与 B 站直链均可下载。FTP/FTPS/SFTP/SCP/BitTorrent/TFTP/WebDAV/tus 等优先用随附的 `tools\bin\aria2c.exe`、`tools\bin\curl.exe`，不需要用户另装；thunder/flashget/qqdl 先解码，ed2k/mms/rtsp/rtmp 等交给系统已注册客户端。S3、rsync、FASP 等仍可在本机后端存在时使用。窗口里点“协议支持”看检测矩阵。
- 下载加速：设置 → 加速开启本地代理 + MITM 分段下载（HTTP/HTTPS），可调 1–32 线程与最小切段 MB；关闭恢复系统代理。线程数和分片数分开：HTTP 下载实际启动所设数量的工作线程，分片约为线程数的 2 倍，线程从共享游标动态领取下一片。浏览器/curl/IDM/可识别电脑端网盘客户端的进度条还是它们自己的，主程序的“下载加速”面板只处理接管事件，不再作为手动下载入口。网盘客户端必须使用 Windows 系统代理走 HTTP(S)；私有协议/P2SP/QUIC 直连不会被接管。
- **链接解析（Win10/11）**：GUI 解析与合并下载见上；`--probe <URL>` 保留，输出规范化 JSON（标题、时长、格式、编码、音视频标记、直链等），供测试。合集/评论/弹幕/缩略图下载仍不在本版范围。
- **GitHub 加速**：GUI 见上；仍调用 Loom 127.0.0.1:8118 本地代理，不改 hosts、不装驱动；GitHub 域名 1 MiB 阈值，codeload 分块响应先 Range 探测再并联下载。

### 版本通道与无感升级
- **二级更新源**：更新清单/历史版本/说明文档先请求 Cloudflare Pages 镜像 `https://loom-update.pages.dev/`（静态站连接仓库 `tuboshu5418/loom-update`），失败或非 200 回退 `https://tuboshu5418.github.io/loom-update/`；默认包安装包先试 Pages 的 `files/Loom-Setup-<版本>-Default.exe` 并校验 SHA-256，失败再回退 GitHub Release；全量包/大工具包走 GitHub Release（本地加速器辅助）。
- 启动时 + 每日本地 00:00 读 `latest.txt`；`branch/channel/stable/security_minimum` + 默认包/全量包地址与 SHA-256。
- 设置 → 更新：检查更新、刷新历史版本、倒回；设置 → 通道：只下载稳定版、跨分支开关、全量包开关、恢复说明文档。
- 3.3.12 起新流程：先装兄弟目录 `Loom-<版本>` → 迁移 `data\` → 优雅退出旧版 → 再同步数据 → 写新快捷方式/卸载登记 → 启动新版 → 旧版 `/uninstall /S /NoShell` 清理。任一步失败保留旧版。3.3.12 是首个识别通道的版本，故同时作为稳定版；以后稳定版自动为上一版本。

### 反馈与缓存
- 问题反馈：按用户名分段写入 `data\feedback\feedback.txt` 和待上传草稿 `draft.txt`；「上传反馈」追加到 GitHub `tuboshu5418/loom-feedback/feedback.txt`；网络/凭据失败提示“暂时保存，稍后上传”，设置 → 关于「上传反馈草稿」重试。上传凭据：`LOOM_FEEDBACK_TOKEN` / `%LOCALAPPDATA%\Loom\feedback_token.txt` / `data\settings\feedback_token.txt`（不随包分发）。
- 剪贴板缓存：修复 `InLoomCache` 前缀长度 bug（旧版队列淘汰时不删缓存导致无限堆积）并增加启动/入队孤儿缓存清理；`data\cache` 只保留队列引用项。

## 快捷键

| 操作 | 快捷键 |
| --- | --- |
| 选择织位 / 加选 | `RShift + F1…F12`、数字 1–9 / `RCtrl` |
| 粘贴 / 打开 / 定位 | `V` / `O` / `G` |
| 钉住 / 剪断 / 投梭 | `P` / `X` / `I` |
| 自动识别（剪贴板文字/图片/文件/网址/时间） | `RShift + C` |
| 抓取文字 / 图片 / 网页 | `RShift + V` / `P` / `S` |
| 抓取视频时间戳（粘贴后打开并跳转） | `RShift + T` |
| 抓取文件 / 压缩包 | `RShift + F` / `Z` |
| 广播 / 免打扰 / 显隐 | `RShift + B` / `D` / `H` |
| 打开工坊 | `RShift + U` |
| 传输日志 | `RShift + L` |
| 投梭多选 / 全选目标主机 | 点“多选”球 / 框选 / `Ctrl` 加选 / `Ctrl+A` |
| 投梭翻页 | 滚轮 / `PgUp`、`PgDn` / `↑`、`↓` / 拖动滚动条 |
| 取消 / 关闭 | `Esc` |

## 构建

依赖：Windows 7+、Dev-C++ 自带 MinGW64 g++（C++14）、GDI+。安装外壳内嵌 miniz（MIT）原生解压 ZIP，无 PowerShell 依赖；控制台服务器只需 MinGW + 系统库。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\packaging\build.ps1
```

或手动编译主程序：

```bat
set PATH=C:\Program Files (x86)\Dev-Cpp\MinGW64\bin;%PATH%
g++ -std=c++14 -O2 -D_WIN32_WINNT=0x0601 -DWINVER=0x0601 -D_WIN32_IE=0x0800 ^
  -finput-charset=UTF-8 -c main.cpp -o main.o ...  (完整对象见 Makefile.win)
mingw32-make -f Makefile.win all
```

主程序对象：`main loom_shuttle loom_warp loom_dlmon loom_drag loom_mitm loom_net loom_hash loom_protocol`。
H₂O 中继：`g++ -std=c++14 -O2 h2o_server.cpp -o h2o_server.exe -static -lws2_32`。

## 一键打包（生成安装包）

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\一键打包.ps1 -NoRun
```

实际执行 `packaging\package.ps1`：构建 → 整理干净运行目录（不携带用户缓存/日志）→ 便携 zip → 追加到安装外壳生成 `release\Loom-Setup-<版本>.exe` → 写 `SHA256SUMS.txt`、`manifest.json`。参数：`-SkipBuild`、`-NoRun`、`-Version x.y.z`。也可以直接双击根目录 `一键打包.cmd`。构建同时编译独立下载器 `tools\下载器\main.exe`。

## 测试

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\run_all.ps1
```

单项：

- `tests\h2o_engine_test.js`：Node 运行化学规则引擎（含随机压力）。
- `tests\h2o_net_test.js 8791`：需先启动 H₂O 中继服务器；两个 WebSocket 客户端验证房间/大帧/离开通知。
- `tests\h2o_ui_test.js http://127.0.0.1:8791/`：无头 Edge CDP 点击一整个回合。
- `tests\shuttle_video_test.cpp` / `tests\protocol_link_test.cpp`：视频时间戳解析/稳定标题，以及 thunder/flashget/qqdl 专用链解码与全协议能力矩阵。
- `tests\build_ui_harness.ps1` + `tests\loom_ui_smoke.ps1`：设置窗口与浏览器接管加速面板自适应冒烟（760×720、880×560、最小 520×360、字号预览/保存/取消、最小化/最大化、窗口按钮与历史页命中）。测试构建在 `build\ui_test\Loom\loom.exe`，独立 PID 单实例，无需关闭已开着的 Loom。
- `tests\downloader_ui_smoke.ps1`：独立下载器手绘界面冒烟（760×560、最小 640×460、880×620 命中、32 线程/64 分片、Range 源和 SHA-256 校验；临时 USERPROFILE，不碰真实下载目录）。
- `tests\downloader_scheduler_test.ps1`：首个 64 KiB 子请求被源站挂 7 秒，验证 5 秒看门狗重试和动态拆段（`splits>0 retries>0`）；`tests\downloader_resume_test.ps1`：限速下载中强制结束进程，再用同一 URL 从 `.loomstate` 续传并核对 SHA-256。
- `tests\link_parser_test.ps1`：离线编译并运行 `tests\link_parser_test.cpp`，用 Bilibili yt-dlp JSON 夹具验证 19 项解析/规范化断言（标题、15 个格式、1080p、错误输入等）。
- `tests\installer_native_test.ps1`：自带 miniz 的安装器从源码重建，验证无 PowerShell、中文 ZIP 条目、路径穿越拒绝、静默安装与原生卸载。
- `loom_windows\tools\平衡受力分析器\index.html#selftest`：物理自检 43 条。
- SHA-256 独立测试：`g++ -std=c++14 tests\loom_hash_test.cpp loom_windows\loom_hash.cpp -I loom_windows -o build\loom_hash_test.exe`。

## 文件地图

```
一键打包.cmd / 一键打包.ps1     根目录入口（委托 packaging）
packaging/
  build.ps1                    统一构建主程序 / H2O 中继 / 安装外壳
  package.ps1                  暂存、便携 zip、Setup.exe、校验和
  installer/loom_installer.cpp 单文件安装/卸载程序（原生 miniz ZIP 解压，/S 静默）
  installer/miniz/             MIT 许可的 ZIP 解压库（仅安装外壳使用）
tests/                         H2O 规则/UI/联机测试、黑名单/toolmeta/项目一致性测试、UI 冒烟、run_all.ps1
docs/                          安装使用、变更说明
release/                       最终安装包与便携包
素材图片/                      剪辑/设计素材（界面素材/、截图存档/），不进入运行包
loom_windows/
  main.cpp                     织机 UI / 工坊 / 设置 / 投梭界面 / 对话框
  loom_warp.cpp/.h             局域网发现与投梭协议 1.0/2.0
  loom_hash.cpp/.h             SHA-256
  loom_protocol.cpp/.h         多协议下载调度与能力矩阵
  loom_toolmeta.cpp/.h         工坊多分类标签解析（纯逻辑，可单测）
  loom_shuttle.cpp/.h          剪贴板队列、缓存、接收落盘
  loom_dlmon.cpp/.h            下载目录监控
  loom_drag.cpp/.h             OLE 拖出
  loom_net.cpp/.h              本地代理开关与 CONNECT 隧道
  loom_mitm.cpp/.h             HTTP(S) 分段/MITM 加速
  Makefile.win / loom.dev      主程序构建（Dev-C++ 工程 19 Units；Makefile 自动头文件依赖）
  tools/                       工坊作品（含 保卫你的H2O / h2o_server.exe）
  tools/下载器/main.cpp/.exe   独立下载器小工具（Loom 手绘卡片界面 + 自适应窗口；主程序只传链接）
  tools/bin/curl.exe           随附 curl 8.24.0（FTP/SFTP/TFTP/WebDAV/tus/单流回退）
  tools/bin/aria2c.exe         随附 aria2 1.37.0（BitTorrent/FTP/SFTP 多连接等）
  tools/bin/cacert.pem         随附 HTTPS 根证书（aria2 直连校验用）
  data/                        运行时设置、缓存、图标（安装包不携带个人缓存）
  demo/ dev/ release/           原有历史材料与旧提交归档
loom-android/                  Android 伴侣源码（独立 Gradle 工程）
_baseline_src/                 本轮改动前的只读源码备份（不进入安装包）
```

## 说明与边界

- 所有坐标/尺寸以 100% DPI 为基准；高 DPI 下由系统缩放。
- 局域网投梭需要防火墙放行 Loom；公网投梭并非本轮目标；H₂O 公网联机需要主机端口可达。
- curl/aria2 随 Loom 附带；S3、rsync、FASP 等可选后端仍需外部程序或凭据；FASP 是 IBM 专有协议，未检测到 `ascp.exe` 时只给出明确提示。
- 自动执行器使用 `SendInput`；部分反作弊游戏会忽略软件输入，这是系统边界。
- `data\说明文档.txt` 每次启动会按当前版本重新生成。

---

Loom 织机 · 把窗口、设备与灵感织在一起。

## 4.2.0 外观与设置速览

- 外观：5 主题（跟随系统/浅色/深色/液态玻璃·深/液态玻璃·浅，后两张为实验性）；主题色（强调色）自动/预设/自定义。
- 字体：正文/次要/标题字体色；文字描边（自动仅透明提示卡 / 开 / 关）；分层字号（标题/辅助/小字三档百分比，正文跟随界面字号）。
- 下载：加速白名单进入设置（设置 → 辅助多线程下载）；网盘登录态为已知问题（工具内有临时备注）。
- 设置窗口标题栏可拖动。

