# Loom 织机 v4.0.0 · 安装与使用

## 安装

交付目录的 `Loom-Setup-4.0.0.exe`（全量）与 `Loom-Setup-4.0.0-Default.exe`（默认包）是**单文件安装包**，不需要另装 .NET、NSIS 或 Inno Setup，也不联网下载组件。

1. 双击 `Loom-Setup-4.0.0.exe`。
2. 默认安装到 `%LOCALAPPDATA%\Programs\Loom`，可点“浏览…”改目录，再点“安装 Loom”。
3. 安装程序会创建桌面和开始菜单快捷方式，并在“设置 → 应用 → 已安装的应用”登记卸载项。安装结束可立即启动。
4. 静默安装（批量分发 / 自动测试）：`Loom-Setup-4.0.0.exe /S`，同样安装到默认目录。也可加 `/DIR=D:\Apps\Loom` 指定目录；自动化/隔离测试可加 `/NoShell` 跳过快捷方式和卸载登记（仅释放文件）。安装器和卸载器都是原生 Win32 程序，内置 miniz 解压 ZIP，不调用 PowerShell。

卸载：从开始菜单右键卸载，或运行安装目录里的 `uninstall.exe /uninstall`。卸载会结束安装目录内的 Loom / H2O 中继进程，移除快捷方式、HKCU 卸载登记和程序文件（不会主动删除你保存的下载文件）。

如果不希望安装，可直接解压 `Loom-Portable-4.0.0.zip` 到任意目录，运行 `loom.exe`。便携包内是不含个人缓存和运行日志的干净运行目录。

## 启动后做什么

- Loom 默认以悬浮织机条在屏幕右侧出现：顶部齿轮打开设置，格子用于保存剪贴板内容，右下角圆球用于“投梭”传输。
- **字号与行距**：设置 → 外观 → “界面字号”（默认 16，可用 − / + 或直接输入，10–24）。字号改变时设置行高与多行段落行距同步缩放；点步进/输入时立即在织机与设置页预览，点“保存设置”才写入配置；点“取消”恢复打开设置前的字号、主题、透明度。
- **传输与多选**：鼠标停在内容格子上，点右下角“传”球进入投梭全屏界面；点“多选”球或直接空白拖动框选/点电脑加选，再点另一台是切换选中而不是清空之前的选择；`Ctrl` 加选、`Ctrl+A` 全选、`Enter` 把所选的所有内容格逐个发送给所有勾选主机。选择织位时 `RShift+F1…F12` 或 `RShift+1…9` 选第一格后，继续按槽位键即可累积多选（`RCtrl` 加选同样可用），`Esc` 取消。投梭界面按显示器完整区域全屏，自适应 1–6 列，右侧滚动条、鼠标滚轮、`PgUp/PgDn/↑/↓` 都可翻动更多主机。
- **按需发现**：空闲 Loom 不再广播；打开投梭界面/白名单选择器、点击右下角「重新搜索」或按 `RShift+B` 才短时搜索。收到别的 Loom 的搜索请求会回应，但同一发送者 1.2 秒内只回应一次；普通公告不会回射，避免多人环境里广播回环拖慢机器。若没找到设备，等一秒后按「重新搜索」即可。
- **传送小球显隐**：托盘菜单「传送小球 Send ball」可切换显示/隐藏；隐藏悬浮织机（`RShift+H` 或托盘「显示悬浮窗」）只是临时隐藏小球，再次显示悬浮织机时按原偏好恢复小球。
- **传送白名单**：设置 → 习惯与开机 → 传送白名单，可直接输入，也可按右侧「从传送列表选择」打开传送选择界面勾选电脑加入。支持电脑名（`*` 通配）、精确 IP、`192.168.1.*` 和 `192.168.1.0/24`，分号/换行分隔，`#` 后为说明；名单为空不限制，非空时只允许与名单内电脑互传（普通传送界面也只显示名单内电脑，选择器仍显示全部）。保存设置后生效。
- **协议 2.0**：新版本之间先尝试 `LOOM2` 握手，接收端逐文件边收边算 SHA-256，校验通过才发送 `LOOM2|VERIFIED` 并放入队列；校验或中途出错会清理本次所有临时文件。若对端是旧版，会自动重连并用旧 `LOOM_ASK`/`LOOM_FILE`/`LOOM_END` 格式发送，旧版无需升级即可收；旧版发来的内容新版也继续接收，不要求哈希。旧版成功传输后不会生成名为 `loom_file.bin` 的占位文件；无名文件会按失败处理并清理。
- **接收确认**：设置 → 传输 → “自动接收倒计时”，默认 **3 秒**超时自动接收；可填 0–60 秒，0 = 必须手动确认。提示窗标题显示剩余秒数；点接受/拒绝/关闭或 Esc 仍可提前处理。到期自动接收会在 `RShift+L` 传输日志写 `[自动接收]`。
- **接收文件黑名单**：设置 → 传输 → “接收文件黑名单”，默认空（不拦截）。用 `;` 分隔（也支持逗号/换行/`|`），不区分大小写；支持精确文件名、扩展名与通配符，例如 `.exe; *.tmp; secret*; 报告.pdf`。命中的文件/图片/压缩包不弹窗、不落盘，发送端会收到拒绝/失败并清理本次已传输的文件；纯文字/网页内容不受影响。规则在元数据预检和实际文件帧两层生效。
- **窗口**：设置、工坊、作品页、示例列表、传输日志、下载加速面板、独立下载器、反馈窗口的右上角都有“—（最小化）”“□（最大化/还原）”“×（关闭）”，拖动任意边/角可调整大小，边缘会显示对应的左右/上下/斜向缩放鼠标指针；这些窗口统一使用 Loom 图标与中文任务栏标题，最小化后保留在任务栏。磁吸悬浮织机条仍保持贴边停靠，不套普通窗口边框；新工具窗口（GitHub加速、链接解析、网盘下载）为圆角手绘风。
- **窗口缩放与首帧**：设置窗口、主程序里的“浏览器接管”加速面板和独立下载器都按**真实客户区**自适应重排：左侧导航、标题区、输入框、滑条、分片图、速度曲线和底栏按钮跟随窗口宽高伸缩，不缩放固定设计画布，也不会出现白边。设置最小尺寸 620×660，加速面板最小尺寸 520×360，独立下载器最小尺寸 640×460；首次打开即铺满自己的客户区，无黑边。
- **窗口置顶**：设置 → 行为 → “窗口置顶”，默认关闭。仅控制设置、工坊、作品页、示例列表、传输日志、下载加速面板；悬浮织机/手册/菜单/传送球/投梭全屏等剪贴板与传送组件始终保持原层级，不受此开关影响。保存设置后立即应用。
- **工坊工具**：
  - 解析几何绘制器（由“动态多函数绘制”更名）：纯静态网页，断网可用。
  - 平衡受力分析器：物理工具。推荐在浏览器中打开它的自检地址 `.../平衡受力分析器/index.html#selftest` 查看当前机器结果。
  - 保卫你的 H₂O v4：**1114 物种 / 53 条分子路线反应 / 44 张常驻试剂卡**；每支试管的 H₂O 用蓝色矩形水位条表示，损失下降、盈利上升，满格为初始水量的 2 倍；搜索/分类/价格排序/仅可负担、反制窗口、浓度、可选战壕 3×3、权限日志、本地存档与导出。详见该目录 README。
  - 下载器：独立 `tools\下载器\main.exe`，Loom 手绘卡片界面、自适应窗口；HTTP(S) 用内置线程池，其他常用协议随附 curl / aria2c。网络下载带浏览器 UA/Accept 与 Bilibili Referer，兼容忽略 Range 的服务器（自动单流转储）。
  - GitHub加速：4.0.0 重做无黑框圆角界面——顶部标题与状态胶囊、一张主状态卡、单行主/次操作按钮与底部提示；显示系统代理/8118/是否生效，一键开启、取消等待、关闭、刷新、打开 GitHub/Loom；异步进度与中文错误提示，浅/深色、DPI 缩放；命令行参数仍兼容。
  - 链接解析：自研 Loom 解析封装（无外部解析器字样）+ 圆角 GUI，粘贴链接解析、自选清晰度、筛选含音频、发送到下载器；纯视频可选“合并下载（带声音）”——调用 Loom 下载器 `--headless-merge` 后台静默多线程下载视频/音频，再由随工具附带的 `bin\ffmpeg.exe` 合并（不再由解析器直接合并）；进度/取消/输出路径提示完整。
  - 网盘下载：自研界面，分享链接/提取码识别、文件列表多选；输入链接后若需要登录会自动弹出登录提示（扫码/粘贴凭证，登录成功自动重新解析并显示文件树），随后可选文件下载；下载走 Loom 全局加速（8118 代理），可单开运行；支持范围以该工具 README 为准。
  - 自动执行器、软件打包器保持原功能。
  - **默认包 / 全量包**：默认包含下载器、GitHub加速、三件学科工具与 `tools\bin`；全量包再含链接解析、自动执行器、软件打包器、网盘下载。缺失工具在工坊显示“未安装”，可逐项勾选、全选或批量下载/重装；未安装时点「打开软件」会先下载再运行；右键可卸载单个工具。下载与安装均有进度/取消，失败保留旧安装。
- 搜索栏下方有分类标签：“全部 / 小游戏 / 小工具 / 学科工具”（动态）。类别来自各作品目录里的 `category.txt`（UTF-8 文本）：**一个作品可以同时属于多个类别**——一行写一个类别，或用 `,` / `，`、`、`、`;` / `；`、`|`、换行分隔（自动去重）；未内置的新类别会自动生成标签。当前分类：学科工具 = 平衡受力分析器、解析几何绘制器、保卫你的 H₂O（`tools\保卫你的H2O\category.txt` 里两行标签为 小游戏 + 学科工具）；小游戏 = 保卫你的 H₂O；小工具 = 下载器、自动执行器、软件打包器。

界面设计与剪辑截图素材已单独放在项目根目录的 `素材图片\界面素材` 和 `素材图片\截图存档`，不随运行包分发，详见其中 README。

## 保卫你的 H₂O v4 启动与联机

1. **本地**：浏览器打开 `tools\保卫你的H2O\index.html`，选模式、限时和房间规则，点“开始对战”；无需服务器。本地对局自动存 `localStorage`。
2. **联机**：在工坊点“保卫你的H2O → 打开软件”会自动启动隐藏的 `h2o_server.exe` 并打开联机页面（默认 8787）；也可双击 `一键启动.cmd`。页面内“本机服务器设置”可修改服务器名与端口，保存后后端真实重绑并跳转新地址，重启保留配置。选模式、限时和规则后“创建房间”。同一 Wi-Fi 设备打开分享地址，从房间列表点加入。房主是座位 1 和权威端，计时/结算/按座位裁剪后的 state 广播由房主负责；服务器拒绝挑战者冒充其他座位的 action 和挑战者 state。
3. **分子路线**：1114 物种 / 53 反应 / 44 常驻卡；搜索（化学式/中文名/元素）、分类、价格排序、仅可负担；商品卡无反应提示。采购私密，只有投到对方/中立的投放公开；反制窗口先结算反制再结算原投放；收入 `4 + floor(总水×1.5)` 可调；浓度、战壕 3×3、eq 占领、归属、分权限日志、导出与本地存档。
4. **公排错**：公网需放行 TCP 8787 或部署 `h2o_server.exe`；首次启动防火墙允许专用网络。完整说明见 `tools\保卫你的H2O\README.md`。

## 多协议下载

手工下载用 **`tools\下载器\main.exe`**（工坊“下载器”卡片、托盘“下载器...”、`loom.exe --download <url>` 都会调用它并传链接；重复启动可复用已打开窗口）。独立窗口按真实客户区自适应布局，界面是 Loom 深色/浅色手绘卡片，不再使用系统灰控件和大文本框。手工下载器与主程序里的“下载加速（浏览器接管）”分工：后者只负责把浏览器/curl/IDM 的本机代理下载透明加速，保留它们自己的进度条与保存位置。

开启“下载加速”后，网盘网页和通过 Windows 系统代理的电脑端网盘客户端（百度网盘、夸克网盘、阿里云盘、123云盘、PikPak、MEGA、迅雷等可识别进程）发起的 HTTP(S) 文件 GET 也会进入 Loom 的多线程 Range 中继：文件仍由原客户端保存和显示进度，Loom 只接管取字节的连接。若网盘客户端绕开系统代理使用私有协议、P2SP、QUIC/HTTP3 或自建直连，则无法拦截；请在该客户端设置里启用“使用系统代理”。不伪造接管状态。

**GitHub 加速**：工坊里的 `tools\GitHub加速\main.exe`（无参数打开 GUI）会自动确认/启动 Loom 本地代理 8118，把 Windows 系统代理指到它、写入代理环境变量并打开 GitHub。界面显示代理/监听状态，可一键开启、关闭、刷新、打开 GitHub/Loom；长操作异步可取消。命令行 `main.exe --status` 可看状态，`--no-open` 只开启，`--disable` 关闭，`--console` 可显示控制台。GitHub 域名使用 1 MiB 阈值并处理 codeload/分块响应的 Range 探测；走系统代理的浏览器和下载工具生效，不读系统代理的 git/客户端需要自行设代理。

下载器随 Loom 附带官网构建的 curl 8.24.0（支持 Vista/7 及以上）和 aria2 1.37.0，放在 `tools\bin\`，用户不用另行安装。下载器优先使用这些随附程序，找不到时才查 `PATH`；不会假装未安装的专有客户端存在：

| 协议 | 需要的后端 | 说明 |
| --- | --- | --- |
| HTTP / HTTPS | 已内置 WinHTTP | 线程数独立设置（1–32），初始分片数约为线程数 2 倍；空闲线程会从仍在下载的分片尾部动态拆走一段；5 秒收不到字节的请求由看门狗重连并从原偏移续下；暂停/取消；失败或进程被结束后可用同一 URL 断点续传；服务器不支持 Range 时自动用随附 curl 单流回退 |
| FTP / FTPS | 随附 aria2c，curl 回退 | 多连接；curl 单流仍带重试与断点 `-C -` |
| SFTP / SCP | 随附 aria2c 或 curl | 需要可用 SSH 凭据/私钥 |
| SMB / CIFS、NFS | 已内置 | 使用 `smb://host/share/path`、`nfs://host/export/path` 映射为 UNC/Windows NFS 路径，由 CopyFileEx 复制；访问凭据用 Windows 凭据管理器 / `net use` / NFS 客户端配置 |
| TFTP | 随附 curl，回退系统 tftp.exe | tftp.exe 仅默认 69 端口 |
| rsync | rsync.exe | 需自行安装 MSYS2/cwRsync 并放到 PATH 或程序 bin |
| BitTorrent | 随附 aria2c.exe | 支持 magnet 与 .torrent |
| WebDAV | 随附 curl | `webdav://`/`webdavs://` 自动转为 http(s) |
| S3 / 对象存储 | aws.exe 或 rclone.exe | 凭据来自 aws configure / 环境变量 / rclone config |
| tus 可续传端点 | 随附 curl | 支持可 Range 的读取；tus 上传由服务端/官方客户端负责 |
| FASP / Aspera | IBM ascp.exe（专有） | 仅检测到已安装 ascp 时调用；可用 `LOOM_ASCP_PATH` 指定路径。未安装时明确提示，不伪造支持 |
| thunder:// / flashget:// / qqdl:// | 已内置 | Base64 解码（自动剥 AA…ZZ / [FLASHGET] 包装）后复用 HTTP/FTP/BitTorrent 引擎 |
| ed2k:// mms:// rtsp:// rtmp:// 等 | 系统已注册处理器 | 交给本机已安装的电驴/流媒体/其它客户端；无处理器时明确报错 |

自动探测顺序：Loom 的 `tools\bin\`（随附版本）→ Loom 程序目录及 `bin\` → `PATH`。第三方可选后端也可以放到 `tools\bin` 或 `PATH`。下载器窗口“协议支持”显示本机矩阵；HTTP(S) 内置分段保存到 `%USERPROFILE%\Downloads`，其它协议保存到 `%USERPROFILE%\Downloads\Loom`。失败时窗口内给出原因。

查看完整能力矩阵的源码入口：`loom_protocol.cpp` 的 `Protocol_Capabilities()`。

Win10/11 链接解析工具：`tools\链接解析\main.exe` 无参数打开圆角 GUI；`--probe <URL>` 仍输出规范化 JSON，`--help/--version` 兼容。解析后显示标题/站点/上传者/时长与可滚动格式表（清晰度、容器、大小、编码、音视频标记），可筛选含音频、单选清晰度；“发送到下载器并下载”把直链交给随附多线程下载器（纯视频/纯音频先确认）。选择纯视频时可“合并下载（带声音）”：自动挑选最佳音频轨，启动 `tools\下载器\main.exe --headless-merge` 在后台静默用 Loom 自有 WinHTTP 多线程引擎下载视频/音频，再调用同目录 `bin\ffmpeg.exe` 合并（解析器不直接做合并）；若 FFmpeg 缺失会明确说明并降级为分别下载两条流。解析/下载/合并过程显示进度、可取消；合并文件默认保存到 `%USERPROFILE%\Downloads\Loom`（可用 `LOOM_MERGE_DIR` 覆盖）。内置解析组件要求 Win10+，Win7 主程序不依赖该工具；合集、缩略图下载、评论/弹幕等仍不在本版范围。

## 打包脚本

在项目根目录执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\一键打包.ps1 -NoRun
# 或
powershell -NoProfile -ExecutionPolicy Bypass -File .\packaging\package.ps1 -NoRun
```

产物在 `release\`：

- `Loom-Setup-4.0.0.exe` — 全量单文件安装包（含全部工具；原生 ZIP 解压 + 快捷方式 + HKCU 卸载登记）
- `Loom-Portable-4.0.0.zip` — 全量便携运行包
- `Loom-Setup-4.0.0-Default.exe` — 默认包单文件安装包（不含链接解析/自动执行器/软件打包器/网盘下载，可由工坊补下）
- `Loom-Portable-4.0.0-Default.zip` — 默认包便携运行包
- `SHA256SUMS.txt`、`manifest.json` — 校验与元数据

`-SkipBuild` 跳过编译直接用现有产物；`-NoRun` 打包后不自动启动；`-Version x.y.z` 改版本标签。只构建不打包用 `packaging\build.ps1`。

## 仅最新版更新与无感升级

- 设置 → 版本与更新：查看当前版本、检查更新、最新体验版卡片（版本/日期/分支/安全最低版本/说明）。只有唯一最新版；**没有稳定版通道、跨分支开关、历史版本列表或倒回旧版本**，也不再读取 `versions.txt` / `versions.json`。
- 设置 → 更新与工具包：更新使用全量包（默认包更新更快、更小）、检查更新并应用、恢复说明文档。
- 任何比当前版本新的最新版都会静默更新；低于安全最低版本且存在更新版时会强制升级到 latest。`branch` 只用于展示，不再限制跨分支。
- 更新失败、最新发布列表为空、工坊共享工具清单获取失败时，界面显示彩蛋文案：`没找到，可能是你卡了，也可能是开发者跑路了，先用着吧`（完整技术原因写 `%TEMP%\LoomUpdate.log`）。
- 新流程先安装到兄弟目录 `Loom-<版本>`，完整同步 `data\` 后再优雅退出旧版、写快捷方式、启动新版、卸载旧目录；失败保留旧版。3.3.11 及更早客户端升级到本版仍走旧 `/UPDATE`；从本版起后续更新使用新流程。

## 更新源与单一仓库：先 Cloudflare Pages，再 GitHub Pages

- 唯一仓库 `tuboshu5418/loom-update` 同时承载 Pages 与 Releases：更新指针、说明文档、共享工具库（`tool-store/`）和默认包镜像走 Pages；4 个安装包、11 个工具 zip、校验文件挂在该仓库 `v<版本>` Release。
- 最新指针 `latest.txt`（`latest.json` 为同内容 JSON 镜像）、说明文档、工具清单均先请求 Cloudflare Pages 静态站 `https://loom-update.pages.dev/`（连接 `tuboshu5418/loom-update`，推送/提交后自动构建）；Cloudflare 返回非 200 或网络失败时自动回退 `https://tuboshu5418.github.io/loom-update/`。更新日志会写 `manifest source=pages.dev (first)` 或 `github.io (fallback)`。
- 默认包更新先对 Pages 上的安装包镜像 `https://loom-update.pages.dev/files/Loom-Setup-<版本>-Default.exe` 做有界单流尝试（Pages 不支持 Range，约 15 秒×可用通道），通过 SHA-256 才采用；缺失/超时/校验不符则改用同仓库 GitHub Release，并运行主程序内置的**后台静默多线程 Range 下载器**（按设置的线程数，经系统代理或 127.0.0.1:8118 加速；失败再单流重试）。全量包及 60 MB 的链接解析工具超过 Pages 单文件 25 MB 限制，直接走 GitHub 多线程 Release。更新 helper 和安装包放在 `%LOCALAPPDATA%\Loom\updates\`，首次 `/NoShell` 安装失败自动重试一次，仍失败自动拉起旧版并保留旧安装。
- Pages 发布内容：`latest.txt`、`latest.json`、`index.html`、`docs/`（三份说明）、`files/`（默认安装包/默认便携包镜像）、`tool-store/`（共享工具库）。旧的 `versions.txt`、`versions.json`、`tools.json`、`loom-releases` 归档页和独立 `loom-tool-store` 仓库已废弃。

## 问题反馈与上传 GitHub

- 设置 → 关于 → 「问题反馈」：需填写**真实姓名**、**联系方式**（微信/QQ/邮箱/手机）和反馈正文；点「上传反馈」提交，点「仅保存草稿」只写本地。
- **隐私拆分**：姓名和联系方式只写入私密仓库 `tuboshu5418/loom-feedback-private/contacts.txt`（`userID<TAB>姓名<TAB>联系方式<TAB>版本<TAB>更新时间`）；公开仓库 `tuboshu5418/loom-feedback/feedback/4.0.1.txt` 只收到 `userID:\n正文` 格式的条目，**不含姓名和联系方式**。
- 第一次上传自动分配内部序号 `userID = U0001、U0002…`，保存在本地 `data\feedback\profile.txt`；旧版 `feedback.txt` 仅保留为历史只读，不再写入。
- 本地同时写 `data\feedback\feedback.txt`（历史）与 `data\feedback\draft.txt`（待上传）。上传失败（无网络/凭据）会提示“暂时保存，稍后上传”；设置 → 关于 → 「上传反馈草稿」可重试，成功后清空草稿。队列与反馈草稿互不混用。
- 上传凭据只存在本机（不写入安装包/仓库）：`LOOM_FEEDBACK_TOKEN` 环境变量、`%LOCALAPPDATA%\Loom\feedback_token.txt` 或 `data\settings\feedback_token.txt`。权限与两个仓库配置见 `docs\反馈密钥配置.md`。

## 剪贴板缓存

队列最多保留设定数量的条目；被淘汰条目的缓存副本现在会真正删除，并在启动/入队时清理孤儿缓存。旧版曾因前缀长度错误累计大量 `data\cache\file_*.bin`；3.3.12 启动时会自动清理无引用项（只保留队列仍在用的缓存），无需手工删 `data\cache`。

## 开发者回归测试

> 维护提示：`loom_windows\loom.dev` 与 `Makefile.win` 已包含全部模块并互相校验。新增 `.cpp/.h` 时：把文件放进 `loom_windows\`，在两处登记，然后先运行 `tests\check_project.ps1`；`packaging\build.ps1` 也会在编译前自动执行该闸门，不一致会中止构建。Makefile 使用 `-MMD -MP` 自动生成头文件依赖，不需要维护长串依赖表。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\run_all.ps1
```

`run_all.ps1` 共 10 步，包含：SHA-256 标准向量、H₂O 规则引擎（含 25 局随机压力）、H₂O UI（无头 Edge + CDP）、H₂O WebSocket 中继、受力分析器无头自检、**设置 / 浏览器接管加速面板自适应窗口 UI 冒烟**、**独立下载器手绘界面 / 线程与分片并发冒烟**、**原生安装器 / ZIP 解压 / 原生卸载**。需要本机有 Dev-Cpp MinGW64、Node.js、Edge。测试脚本会临时启动并结束自己拉起的进程。

另有主程序窗口冒烟。测试用 `-DLOOM_TEST_HARNESS` 独立构建放在 `build\ui_test\Loom\loom.exe`，单实例互斥名按进程区分，**不用关闭你正在使用的 Loom**：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\build_ui_harness.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\loom_ui_smoke.ps1
```

它用 Win32 窗口消息测试传送小球 54×54、设置首帧无黑边、任务栏样式、默认不置顶、760×720 非等比放大后按钮命中、字号预览/保存/取消、自动接收秒数与黑名单保存、窗口置顶开关、最大化/还原、最小化/恢复；还验证浏览器接管加速面板从 660×396 拉到 880×560、最小 520×360 时客户区铺满，旧 660 画布之外的 URL 输入仍可点、“查看下载记录”/返回按钮/最大化/关闭命中正确的真实坐标。不会注入全局键盘鼠标，也不会改写其他目录的配置（测试完清理暂存目录的 `loom.ini`）。

独立下载器另有 GUI 冒烟：`tests\downloader_ui_smoke.ps1`（自带 Node Range 源，使用临时 USERPROFILE，不碰你的下载目录）。它验证 Loom 手绘窗口 760×560 首帧、最小 640×460、880×620 下的输入框/按钮命中、真实下载文件的 SHA-256，以及日志中的 `workers=32 chunks=64`。`tests\downloader_scheduler_test.ps1` 让源站故意把首个 64 KiB 子请求挂 7 秒，验证 5 秒看门狗与空闲线程动态拆段（日志出现 `splits`、`retries`）；`tests\downloader_resume_test.ps1` 以 30 KiB/s/连接限速下载后强制结束进程，再用同一 URL 验证 `.loomstate` 断点续传和 SHA-256。`tests\installer_native_test.ps1` 用自带 miniz 的安装器源码重新编译小安装包，验证无 PowerShell 调用、中文路径 ZIP、`../` 路径穿越拒绝、静默安装与原生卸载。`tests\link_parser_test.ps1` 编译并运行 `link_parser_test.cpp`，用 `tests\fixtures\bilibili_bv1gj411x7h7.json` 做 19 项离线 JSON 规范化断言。它们在 `run_all.ps1` 第 9、10 步内。

黑名单规则匹配的独立测试（构造成 `build\blacklist_test.exe` 后运行）：

```powershell
g++ -std=c++14 -O2 -finput-charset=UTF-8 -Iloom_windows tests\blacklist_test.cpp loom_windows\loom_warp.o loom_windows\loom_shuttle.o loom_windows\loom_hash.o -o build\blacklist_test.exe -static -lws2_32 -lgdi32 -lshell32 -lole32 -lshlwapi -luuid -lcrypt32 -ladvapi32
.\build\blacklist_test.exe
```

本轮还使用 `-DLOOM_TEST_HARNESS` 测试构建（不进入安装包）验证了 `WM_LOOM_ASK` 默认 3078ms 自动接收、黑名单 `secret.tmp` 立即拒绝且不弹窗，以及工坊动态分类点击后的条目数；测试代码由 `LOOM_TEST_*` 环境变量启动，正常 `loom.exe` 不包含这些分支。

## Loom 4.0.0 操作补充

- **退出整个软件**：`Ctrl+Alt+Q`（全局，任意窗口），托盘菜单「退出 Exit (Ctrl+Alt+Q)」同样可用。会先保存队列索引并恢复系统代理。
- **传送显示方式**：传送界面上选后普通点击会按当前模式发送；多选开启后点击为切换选中/取消，不再清空之前的已选主机。投梭开始后顶部出现实时日志磁吸条（成功/失败/拒绝及原因）；约 9 秒无日志自动隐藏。
- **临时授权拉取**：多选/批发送发送方先为整份选择建立绑定目标 IP 的一次性 token 授权；接收方只需确认一次，之后按电脑 CPU 核数（2–8 个 worker）并行回连拉取各条内容并校验 SHA-256。授权在连续 60 秒没有提取请求后自动关闭（传输中的请求会刷新活动时间）；完成时日志条显示 ok/total。
- **显示尺寸**：设置 → 织入的节奏 → 磁吸条大小（80–140%）、操作说明大小（80–160%）、悬浮提示字号（9–20 px）。三项相互独立，步进即时预览、取消回滚、保存生效；悬浮提示卡片会随字号放大。
- **传送小球显隐**：托盘菜单「传送小球 Send ball」切换并记忆到 `ballVisible`；重启后保持上次选择。隐藏主悬浮窗不会改掉这个偏好。
- **下载监控已默认关闭**：旧版「下载监控」会把普通复制文件误当下载，导致队列被覆盖/动画刷屏。升级后默认禁用一次（`dlCaptureRev=1`），如需使用可在 设置 → 传输与下载 重新手动开启；开启后只识别浏览器临时文件（`.crdownload` / `.part` 等）改名为最终文件的下载。命中后由 Loom 自己的多线程下载引擎接管（默认 16 线程、最小切段 1MB），可在下载面板看到进度。
- **工坊新工具**：人体节律提醒（`tools\人体节律提醒\index.html`）：输入出生日期（localStorage 保存），悬浮卡可拖动，内部设置字号/不透明度/自动透明/点击穿透。体力 23 天、情绪 28 天、智力 33 天，本地多条随机建议。
- **物理工具磁吸**：平衡受力分析器里拖动弹簧端点时，与水平/垂直夹角 <1° 会吸附并加粗；拖动物体角点/边中点可吸附到其它对象的角点/边中点，每命中一次线宽 +1.3px（可叠加两次）。原求解、JSON 保存、质点开关不变；`#selftest` 109/109。
- **共享工具存储库**：`https://tuboshu5418.github.io/loom-update/tool-store/manifest.json`（与 `index.json` 相同，镜像也在 Pages 的 `tool-store/`）是唯一工具下载清单。客户端每次启动后台先取 Cloudflare Pages、失败回退 GitHub Pages，解析校验后原子写入 `data\settings\tools-store.json`；工坊可下载条目只来自这份最新清单（失败时使用上次成功缓存），旧 `tools.json` 与随包 `tools\manifest.json` 不再是下载回退。发布新工具只需更新 `tuboshu5418/loom-update` 的 `tool-store/`，不需要重发 Loom 安装包。反馈密钥只用 `LOOM_FEEDBACK_TOKEN` / 本机 `feedback_token.txt` 写入 `loom-feedback` 仓库，不能用于发布。
- **仅最新版**：当前 4.0.0 是唯一最新体验版；不再有 stable 概念或旧版本索引。更新只读 `latest.txt`；`security_minimum` 仍会在低于安全最低版本时强制升级到最新版。发布与清理步骤见 `docs\发布与自动更新.md`。
