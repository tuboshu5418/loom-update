# Loom 织机 v4.3.6 · 变更说明

本文件按“改了什么、如何验证、边界在哪里”记录每一轮集中修改。历史源码的只读备份位于 `_baseline_src\`（开发用，不进入安装包）。

## v4.3.6：传送球保留“传”字标志、修复工具误报更新（按内容哈希判断）（2027-01-02）

- **传送球提示标志**：玻璃球保留径向渐变与液态玻璃，但中央恢复大号“传”字（多选为“多”），不再只画抽象织梭；右上角保留金色小圆点。
- **工坊搜索升级**：先搜标题，再搜所有解释/介绍 txt（Explanation.txt、Function.txt、README/说明/帮助/教程等）正文；标题命中排在前、正文命中排在后。命中文字标黄；正文命中的工具把下方简介替换为“……”包围的匹配上下文片段。
- **修复小工具误报更新**：此前共享工具清单把 `version` 跟着 Loom 发布版本一起递增（4.2.0→4.3.x），但 zip 内容没有变化，导致工坊误报“可更新”，点击后反而把用户从新发布包恢复的新工具覆盖成旧包。
  - 现在 `tool-versions.txt` 记录 `id=版本|zip_sha256`；`ScanTools()` 只在远端 `zip_sha256` 与本机记录（或随包 `tools/manifest.json` 的基线哈希）不同时才判定 `hasUpdate`。
  - 清单版本号与 zip 未变时不再显示“更新”，已安装工具可安心保持发布包里的版本。
  - 共享 `tool-store/manifest.json` 的版本恢复为工具实际包版本 `4.2.0`。
- 版本：`loom.exe` 资源版本 4.3.6.0。

## v4.3.5：返回键修复、4K优先、崩溃一键恢复、浅色玻璃优化、A 加选多选、传送球玻璃化、网盘加速接线（2027-01-02）

- **工坊简介返回键**：修复简介窗口 WM_LBUTTONDOWN 未处理“返回”热区的问题；按钮移到左上角（醒目“← 返回工坊”胶囊），不再放在右上角。
- **补拍实拍图**：GitHub加速、网盘下载、软件打包器、链接解析新增 `photo1.png` 实拍图；保卫你的H2O 用页面实拍补齐，工坊“实测图集”不再有空缺。
- **崩溃一键恢复老版本**：崩溃提示窗口在保留原有日志/转储信息基础上询问“是否一键恢复到老版本”；选择后再次询问“是否保留个人文件”。保留则把当前 data 迁移到老版本目录（旧数据先备份 data-bak-*），不保留则直接启动旧版；通过 `--crash-recover` helper 在崩溃进程退出后执行并启动旧版。
- **浅色液态玻璃重做**：配色由高饱和冰蓝改为中性雾灰蓝“磨砂珍珠”，降低玻璃色池/顶部高光/描边强度；每套配色仍可独立开关液态玻璃。
- **多选交互**：投梭/传送选择时，同时按住 A 为“加选这个格子”（只增不减），不按 A 为“取消已选 + 只选当前格子”；Ctrl 保留旧加选语义。新增 `multiFuseMs` 设置（默认 5000ms，0=不自动取消），多选闲置超时自动取消全部选择。
- **传送小球**：改为径向渐变玻璃球 + 金线织梭图标；开启液态玻璃时叠加当前配色的玻璃层；悬停打开时间改为可配置 `ballHoverMs`（300–5000ms，默认 1000ms），设置→外观新增“传送球悬停时间”。
- **网盘加速接线**：MITM 客户端白名单加入 `pan-engine.exe`（以及 `h2o_server.exe`），网盘引擎经 8118 的解析/下载流量真正进入多线程中转，不再只是显示“加速中”而实际直连。
- **链接解析 4K 优先 + 合并下载修复**：解析工具列表头新增“4K 优先”开关，自动选 2160p 视频并在合并下载时配最佳音频；支持 `LOOM_COOKIES`（cookies.txt）与 `LOOM_COOKIES_FROM_BROWSER`（edge/chrome/firefox）让 B站等站点返回 4K 格式；合并下载不再在界面层因 FFmpeg 探测失败而提前拒绝，交由 Loom 下载器按自身顺序查找 FFmpeg。
- **版本**：`loom.exe` 资源版本 4.3.5.0；链接解析工具 main.exe 重新编译。

## v4.3.4：工坊小工具不再强制更新、工具管理面板、逐工具卸载按钮（2027-01-01）

- **更新不再挡住打开**：已安装工具的主按钮恢复为“打开”，更新不会自动或强制替换当前版本；清单版本更高时只在行内显示一个“更新”徽标。
- **工具管理面板**：点击“更新”徽标打开面板，显示当前版本与清单版本，并提供“打开当前版本 / 更新到新版 / 卸载 / 关闭”。只有用户在面板中点击“更新到新版”才会下载安装；关闭面板或点“打开当前版本”都保持当前版本可用。
- **逐工具卸载按钮**：每个已安装工具行新增“卸载”按钮（仅删除 `tools\<dir>`，不删除用户数据，之后可重新下载）；原右键卸载继续保留；卸载成功同步移除 `data/settings/tool-versions.txt` 中的版本记录。
- **版本**：`loom.exe` 资源版本 4.3.4.0。

## v4.3.3：设置闪退与崩溃提示、整套配色主题、下载突发回传、历史版本与回退迁移、工坊小工具更新、打包脚本修复（2027-01-01）

- **设置闪退修复**：`g_setThemeRc[4]` 扩为 `[9]`，消除主题卡热区越界；回退主题色页新增的色块亮度校正绘制逻辑；设置每次打开固定从第 0 页开始。4.3.2 二进制复现（GDI+→msvcrt+0x5E083）在 4.3.3 源码重建后不再出现。
- **崩溃黑匣子升级**：崩溃日志记录 `module=模块名 offset=偏移`、模块完整路径、异常参数与线程号；仍写 mini dump；新增崩溃提示窗口，显示版本、错误码、位置、日志与 dmp 路径。
- **主题系统重构**：`theme` 只表示 跟随系统/浅色/深色，新增 `themeGlass` 独立液态玻璃开关与 `themePalette` 5 套整套配色（靛蓝/青绿/琥珀/樱粉/紫罗兰）。配色同时作用于背景、卡片、面板、边框、正文、次要文字、数字、强调色、选中、金色点缀与遮罩；玻璃色彩池跟随方案；旧 `theme=3/4` 与旧 `themeAccent` 预设自动迁移。
- **下载回传策略**：MITM `DoStream` 对 ≤96 MiB 的整包/分段采用“多线程全部取完 → 再突发回传”，第三方下载器进度条在结尾瞬间跑完；>96 MiB 保持有序流式；失败分片重试、stalled 45s/总 30min 上限、spool 仅完整发送后落盘。
- **历史版本与回退**：设置 → 更新页列出同级已安装版本（最多 4 个）并可直接回退；新增 `--rollback` helper 进程，回退前先优雅退出当前进程、备份旧 data、用 `UpdCopyTree` 把当前 data 迁移到旧版本目录，再启动旧版；更新与回退记录写入 `data/settings/version-history.txt`；托盘“回退上一版本”复用同一路径。
- **工坊小工具可更新**：新增 `data/settings/tool-versions.txt` 记录已装版本；已装工具的清单版本更高时按钮显示“更新软件”，点击重新下载安装；共享 `tool-store/manifest.json` 升到 4.3.3。
- **更新链路**：发布 Release v4.3.3 的 Setup（全量/默认）、Portable（全量/默认）与 Source；`latest.txt/latest.json` 补齐 `setup_default/setup/setup_full` 及 SHA-256，4.2/4.3.x 旧版可自动升级。
- **构建脚本**：`一键编译打包.cmd` 改为纯 ASCII、无 BOM、CRLF；每次重建资源并用 8.3 短路径调用 windres；打包名从 exe ProductVersion 读取。
- **验证**：TDM-GCC 4.9.2 全量 12 单元编译通过；脚本模式 1 完整通过且 ProductVersion=4.3.3.0；4.3.3 设置页 0/7/8 停留 5–6s 无崩溃；发布包 SHA-256 记录于 `SHA256SUMS.txt`。详细设计与答辩讲稿见《技术路线与代码审查》§13。

## v4.3.1：白名单免确认直传、重命名传送、回退上一版本、浅色节律主题（2027-01-01）

- **白名单语义重定义**：传送白名单 = 名单内电脑发来的内容**免确认直收**（不再拒收名单外来源，只改为照常弹窗）。v2 推送、v3 拉取（临时授权请求）两条接收路径均生效；发送端不再因对方不在白名单被拦，发送选择器始终显示所有在线电脑。设置页与搜索空态文案同步更新。
- **重命名传送（织法菜单 N 键）**：格子菜单新增「重命名 Rename」，改写条目 displayLabel（≤80 字，清空=恢复自动命名），保存进 slots.idx，对方收到的名字随之变化；配套 Win32 内存模板输入框（OK/Cancel、80 字上限）。
- **回退上一版本**：托盘菜单新增「回退上一版本 Rollback」。扫描安装目录同级目录里带版本资源的 `loom.exe`，选版本低于当前的最近旧版，确认后启动旧版并退出当前实例；提示旧版使用其自身目录数据。二进制版本资源修正为与字符串一致（此前 FILEVERSION 停在 4.0.0.0）。
- **节律提醒浅色主题**：页面与悬浮窗支持 `html.loom-light`「晨潮」浅色玻璃主题——优先级 URL `loomtheme=light|dark` > 系统 `prefers-color-scheme` > 宿主 postMessage 实时切换；原生悬浮窗（RhythmDesktop）读注册表 AppsUseLightTheme 自动换浅色玻璃调色板，源码归位 `tools\人体节律提醒\src\`，附 `编译悬浮窗.cmd`（Windows 自带 csc 一键编译）。
- **自动执行器**：新增「置顶窗口」开关（执行中也可切换）；拖动操作、列表拖动排序、文字输入（中英文）核实已在。
- **注释乱码根治**：为 8 个缺 UTF-8 BOM 的自有源文件补 BOM（Dev-C++ 按 GBK 误判的根因），其余文件编码不动。
- **主题色预览**：设置页预设色块按当前深浅色渲染实际应用后的强调色，所见即所得。
- **快捷键手册**：补 `Ctrl+Alt+Q` 全局退出说明。
- **清理**：删除构建/测试日志与 WebView2 用户数据缓存（仓库体积 5.3GB → 1.2GB）。
- **验证**：主程序与改动文件用 MinGW-w64 GCC 14 交叉编译零报错；pan-engine（网盘引擎）在 Go 1.27 下可复现构建（GPL 源码随附不变）；清单第 6 条（网盘登录态）与第 2 条深度加速仍待引擎侧日志定位，见《技术路线与代码审查》§12.4。

---

# Loom 织机 v4.2.0 / 传输协议 2.0 · 变更说明（历史）

本文件按“改了什么、如何验证、边界在哪里”记录这一轮集中修改。历史源码的只读备份位于 `_baseline_src\`（开发用，不进入安装包）。

## v4.2.0：加速白名单 UI、实验性液态玻璃主题（深/浅）、主题色与字体系统

- **加速白名单进入设置**：设置 → 辅助多线程下载 页新增“加速白名单”输入框（`accelWhitelist`），支持 `exe:myclient.exe` 放行进程、`host:example.com` / `*.example.com` 放行主机、`!exe:` / `!host:` 拒绝（优先）、`*` 全部；空=内置默认。保存即写入 `Mitm_SetWhitelist` 生效，重开设置与重启后保留，恢复默认清空。实现位于 `main.cpp`（页 4 字段 SK_FIELD id=6 + 启动/保存/开启加速同步）与既有 `loom_mitm.cpp` 白名单后端。
- **网盘登录态临时备注**：网盘下载工具顶部提示条、登录弹窗、账号面板、README/Explanation/Function 统一写明“登录态获取暂不稳定……正在排查，可重试扫码/粘贴凭证或先用浏览器登录”；不声称已修复，不改登录协议。
- **液态玻璃实验主题（深/浅）**：主题卡扩为 5 张——跟随系统 / 浅色 / 深色 / 液态玻璃·深 / 液态玻璃·浅。`loom_glass.h` 的 GDI+ 玻璃层（圆角渐变底、色彩池、高光、描边）通过 `UiRound/UiRoundGrad` 接入全部卡片/磁贴/窗口；`THEME_GLASS=3` 与 `THEME_GLASS_LIGHT=4`；低占用模式强度降到 45%；无新增定时器。浅色玻璃使用独立浅蓝白调色板，深色玻璃使用深蓝黑高对比调色板。
- **主题色**：设置新页“字体与主题”（第 9 页）提供强调色：自动 + 5 个预设（靛蓝/青绿/琥珀/樱粉/紫罗兰）+ 系统取色器“自定义…”。`themeAccent`（COLORREF，-1 自动）保存 INI；`ApplyThemeCustomization` 按主题明暗校正亮度并派生 `accentBg/accentInk/accentSoft/accentLine/sel/selLine/title`；玻璃主题色彩池随主题色联动。
- **字体颜色**：正文 / 次要 / 标题三色可分别取色（默认自动跟随主题），写入 `fontColorInk/fontColorMeta/fontColorTitle`；自动校正亮度保证可读；可一键“恢复自动”。危险/成功等语义色不受影响。
- **文字描边（仅提示）**：新增 `textOutline`（0 自动 / 1 开 / 2 关）。自动模式只给**透明提示卡**（悬浮提示 LoomTip、快捷键手册 LoomHint）加 1px 对比色 halo；普通卡片/磁贴等有实心背景的文字不描边；开=所有 `UiText` 文字强制描边，关=全部关闭。描边基于文字亮度自动选黑/白 halo。
- **分层字号**：`fontTitlePct / fontMetaPct / fontSmallPct`（70–160%，默认 100）三档可独立步进；`UiFont` 统一映射：标题层（设计 px ≥14）× 标题比例，正文层（10–13）继续跟随界面字号，辅助层（=9）× 辅助比例，小字层（≤8）× 小字比例；`UiLineSpacingPx`/测量/省略号随 `UiFont` 自动跟随。默认 100% 时像素与 4.1.0 完全一致。
- **设置窗口拖动**：设置窗口标题栏空白区按住可拖动（手动捕获 + 客户区坐标换算），不吞掉关闭/最小化/最大化按钮和标题栏热区；松开后大小不变，位置随关闭保存恢复。
- **低权限反馈密钥随全部产物分发**：新建 GitHub fine-grained token「Loom Feedback Client (low-priv)」——**永久有效（No expiration）**、仅授权 `tuboshu5418/loom-feedback` 与 `tuboshu5418/loom-feedback-private` 两个仓库、仅 Contents: Read and write（Metadata 自动只读）；实测可写公开反馈与私密联系表、对 `loom-update` 写入返回 403（不能发布/改更新）。`build\secrets\feedback_token.txt` 为唯一来源（不提交），`packaging\package.ps1` 将其注入 Setup/Portable（全量+默认）与编译结果包的 `data\settings\feedback_token.txt`，`make_extra_zips.ps1` 注入源码包 `loom_windows\data\settings\feedback_token.txt`；`release_zips_test.ps1` 对这唯一文件放行并核对一致，其它 token 规则保持。
- **验证**：`tests/appearance_ui_smoke.ps1`（新，41 项 PASS：白名单保存/重开/MITM 同步、5 主题取消回滚/保存/落盘、深浅玻璃、主题色、描边三态、三层字号像素变化与持久化、恢复默认、标题栏拖动与按钮可用）；`loom_ui_smoke.ps1`（56 PASS）；`check_project`、`release_zips_test`、物理三套 Node 测试、反馈 smoke 等保持通过。截图：`build/shot_page0_glass.png`、`build/shot_page0_glass_light.png`、`build/shot_page8_glass.png`、`build/shot_page4_white.png`。

## v4.1.0：下载中转与白名单、传送组合键与免等待、工具修复、H2O 服务器 GUI

- **下载劫持/中转（需求2）**：MITM 不再把整包 200 强行回给 Range 客户端：解析客户端 `Range` 返回正确 `206 + Content-Range`，支持 IDM 多连接并行分片、`a-b`/`a-`/`-N` 与 416；`hold→突发` 改为有序流式回传（首片小窗、窗口限内存、失败片重试、首片失败回退直通），浏览器/IDM/curl/流式读取器可正常完成。新增共享 spool：整包 GET 与 IDM 多 Range 汇入同一原路径副本，完成后原子落盘并 `CF_HDROP + CF_UNICODETEXT` 复制到剪贴板；无 Range/chunked 正常直通。`Net_SetProxy/Net_SetEnvProxy` 开启前备份用户原代理与环境变量，关闭只还原 Loom 改过的值。
- **下载加速白名单（需求1）**：`loom.ini` 新增 `accelWhitelist`，支持 `exe:`/`host:` 放行与 `!exe:`/`!host:` 拒绝、`*` 全部；空=保持内置名单。`Mitm_SetWhitelist` 已接入启动/开启加速/保存设置。
- **传送（需求3/4/5/11）**：本机显示名称 `displayName`（启动/保存生效，40 字）；进度统一整批千分比并新增顶部进度条，不再逐项回退/显示假完成；`autoAcceptMs` 毫秒精度（默认 3000，旧 `autoAcceptSec` 自动迁移，≤30ms 误差）；多选 OFFER 发出即返回，不再等 OK/GRANTDONE；发送端需保持运行到对方 60s 窗口内拉取。
- **组合快捷键（需求10）**：`RShift + 织位键 + V/O/G/P/X/I` 可同时按/先后按；`V` 粘贴、`O` 打开、`G` 定位、`P` 钉住、`X` 剪断（多选降序）、`I` 投梭（带入已选织位）；无选中时 `RShift+V/P` 保持捕获。`Ctrl+Alt+Q` 全局退出保留并验证。
- **工具（需求7/8/9/15）**：节律日期输入/缩放/1900–2100 提示修复（20080820→2008-08-20，日期框可正常回显）；物理固定杆/铰链杆起止点+磁吸、轻杆结合体角度驱动、A…Z/AA 自动命名、长按 pin；自动执行器“拖动”类型、拖动排序修复、中英文文字动作；H2O 服务器原生 GUI（标题/监听地址/局域网地址/复制/打开/停止，`--gui/--no-gui` 兼容）与局域网 IP 优先显示。
- **注释乱码（需求16）**：自有含中文 C/C++ 源文件由 UTF-8 无 BOM 统一加 UTF-8 BOM（Dev-C++/ANSI 编辑器不再乱码），保持 `-finput-charset=UTF-8` 全量编译通过。
- **文档（需求17）**：新增 `docs/技术路线与代码审查.md`（架构/线程/协议/测试矩阵/审查发现）与 `docs/DSH操作记录.md`。
- **反馈**：`feedback/<版本>.txt` 公开仅 userID+正文，私密 contacts.txt 存姓名/联系方式/userID 序号。

## v4.0.1：课堂低占用模式、节律悬浮窗建议开关、劫持回写原路径

### 课堂/低占用模式（云课堂机房专项）

- **背景**：2 核 2 GB 云课堂虚拟机（约 55 台共享宿主）上运行时出现整体卡顿（视频掉帧）。排查结论：空闲时所有窗口级定时器与后台线程本就按“变化才重绘”门控（`tests\idle_perf_test.ps1` 的空闲单核 <5% 断言保持）；主要放大项是无 GPU 虚拟机上 GDI+ 软渲染在动画期的 45 fps 全量重绘与高频定时器叠加。网络侧复核：主机发现仍为按需突发（仅打开投梭/重搜索时 4 包），应答有冷却合并，不存在周期广播风暴；磁盘/后台无新增常驻写盘。
- **新增 `lowProfile` 设置**（`loom.ini` 的 `lowProfile`，默认 `-1`）：`-1` 自动——检测到**远程会话**（`GetSystemMetrics(SM_REMOTESESSION)`）或**物理内存 ≤3 GB** 时自动启用；`1` 强制开、`0` 强制关。设置 → 织入的节奏新增“课堂低占用模式”按钮，点击循环 自动→开→关。
- **启用后的行为**（功能完全不变，只削动画开销）：动画帧率封顶 20 fps（`AnimFps()` 统一取代所有 `1000/(fps)` 定时器）；主窗空闲定时器 200→400 ms、悬停热态 33→66 ms；投梭网格空闲轮询 1.5→3 s、搜索突发 300→600 ms；磁吸条空闲帧定时器 250→400 ms；粒子动画每片粒子数裁剪到 ≤10。
- **验证**：GCC 14 交叉编译 0 error 0 warning（与 TDM-GCC 4.9.2 产物兼容）；改动点集中在定时器取值与粒子计数，未触碰绘制/传输逻辑。

### 节律工具（HTML 与 EXE 双保留；悬浮窗“今日建议”开关）

- **入口顺序**：工坊按 `main.exe → index.html → 子目录/index.html` 选择入口，有 EXE 优先开 EXE，EXE 删除或不可用时回退 HTML——HTML 与 EXE 双保留。
- **悬浮窗新增“今日建议”行**：设置页新增“悬浮窗显示建议”开关（`floatTip`，默认开，`rhythm-core.js::sanitizeSettings` 清洗）；桌面悬浮窗在三条节律下方显示当天 |值| 最突出节律的一句建议（与页面同一建议池/轮换规则，`app.js::getState` 新增 `tip` 字段）。悬浮窗标题栏新增「语」气泡按钮，点击即时开/关建议行（回写 HTML 设置并持久化）；行高随显隐自动伸缩，位置记忆不受影响。
- **悬浮窗小修**：`TlsEnd`/粒子绘制无关项不动；`NativeFloatForm` 布局随建议行显隐重算，折叠态不显示建议。
- **编译**：`main.exe` 由 `.NET Framework 4 csc.exe` 构建（`build\rhythm_desktop\build.ps1`，`packaging\build.ps1` 会自动调用）；本轮源码补丁需在你机器上跑一次“一键打包”重建 `main.exe` 后随 `rhythm.zip` 发布。

### 下载劫持回写原路径

- **旧行为**：MITM 劫持的 Loom 副本固定落 `%USERPROFILE%\Downloads`（不可写才回退），浏览器自己的文件在原路径——两个落点。
- **新行为**：`loom_dlmon` 新增“最近活跃下载”证据（目录 + 由 `.crdownload/.part` 还原的最终文件名，30 秒有效）；`DlDirAndName` 候选目录改为 **`LOOM_DL_DIR` 环境变量 > dlmon 证据目录（原路径）> Downloads > …**；URL/响应头推不出真实文件名时沿用浏览器正在写的文件名。劫持开启但“下载捕获”关闭时，dlmon 以**仅证据模式**运行（`Dlmon::EnsureEvidenceWatch`，不向 UI 投递捕获、不入队）；劫持关闭且捕获关闭时随之停止。浏览器自身文件仍按浏览器行为落原路径，Loom 副本现在也落在同一个目录、同名，不再另造第二落点。
- **验证**：GCC 14 交叉编译 0 error 0 warning；线程安全（证据记录与读取均在 dlmon 临界区内）。

### 其他

- 版本号统一升至 **4.0.1**（main.cpp/loom_private.h/loom.dev/安装器/打包脚本/物理工具页）。
- `loom_drag.cpp` 对 COM 类 `delete this` 局部关闭 `-Wdelete-non-virtual-dtor`（不改 vtable 布局）；`loom_protocol.cpp` 修正两行易误读缩进；`loom_mitm.cpp` `TlsEnd` 构造补零 `ctx/cred`；`main.cpp`/`loom_mitm.cpp` 死代码标注 `__attribute__((unused))`；`main.cpp`/`loom_shuttle.cpp` 显式 `#include <process.h>`（GCC 14 需要）。
- 安卓端同步：`loom-android` 的解析几何绘制器资产更新为与 Windows 端一致的最新版；安卓源码树随本轮归档为最新基线。

## v4.0.0：低占用局域网发现、稳定多选与实时投梭日志、可调显示尺寸、胞吐动画、节律工具、物理磁吸、独立工具库

### 仅最新版更新 / 单仓库重写（本轮）

- **最新版-only 策略**：`loom_update_policy` 重写为 `Decide(current, latest, security_minimum)`：只跟随唯一 `latest`，任意更新的最新版都更新；不再有稳定版、跨分支开关、倒回、历史版本列表。新增 `ParseLatestPointer` / `PickInstaller`（默认包 `setup_default` → `setup` 回退、全量包 `setup_full`、64 位 SHA-256 校验）与精确彩蛋常量 `NotFoundText()`。
- **main.cpp 删除的历史获取路径**：`UpdLoadVersionsSync`（`versions.txt`）、`UpdRollbackJob/Thread`、`UpdStartVersion`（倒回按钮）、`UpdPickSetup` 的 `stable_` 前缀、`g_updVerts/g_updStable/g_updReadyRollback`、`stableOnly/crossBranch` 设置与 INI 写入、第 7 页历史版本列表/刷新旧版本/倒回、第 8 页只下载稳定版/跨分支开关。保存设置时会删除旧 `loom.ini` 的 `stableOnly`/`crossBranch` 键。保留 `packageFull`、`security_minimum` 强制更新、启动/每日 0 点/手动检查、SHA-256 校验、Pages 镜像 + Release 多线程下载、无感升级 helper 与 `data\` 迁移。
- **设置页**：“版本与更新”只展示当前版本、状态和单个最新体验版卡片（版本/日期/分支/安全最低版本/说明）；列表为空或获取失败时显示精确彩蛋句。“更新与工具包”只保留全量包开关、检查更新并应用、恢复说明文档与状态。
- **彩蛋文案**：`没找到，可能是你卡了，也可能是开发者跑路了，先用着吧`（`loomupd::NotFoundText()`）。出现位置：更新失败状态（latest.txt 不可达/解析失败/缺少安装包/下载校验失败/写包或线程失败）、最新发布空列表、工坊共享工具清单获取失败（底部状态条 + 空状态）、点击下载但清单无地址的弹窗。详细技术原因仍写 `%TEMP%\LoomUpdate.log`。
- **单一仓库 `tuboshu5418/loom-update`**：`latest.txt`/`latest.json` 只含唯一 `latest`（无 `stable*`）；所有安装包/工具 zip 的 Release URL 改到该 repo 的 `v4.0.0`；`index.html` 单页只展示最新体验版；不再生成/引用 `versions.txt`、`versions.json`、`<版本>/info.*`、`loom-releases`、`loom-tool-store`。
- **生成器**：`build\record_version.py` 只写单个 `build\latest_release.json`（不再写 `version_rows.json`）；`build\gen_release_pages.py` 只输出 `build\pages\loom-update\`（latest.*、index.html、docs、files 默认包镜像；保留 tool-store），并生成 `build\pages\PUBLISH_MANIFEST.json`（精确上传列表 + Release 资产 + 旧文件/旧仓库清理清单）与 `STALE_LATEST_ONLY.txt`；`--clean` 可选清理已知旧生成物。`gen_tools_manifest.py` 改单仓库 base、不再生成 `pages/loom-update/tools.json`，`SKIP_DIRS` 加 `data-rhythm` 并排除 `rhythm_trace.log`/`run_probe.txt`/`*.write-test`；`gen_tool_store.py` base 改 `https://tuboshu5418.github.io/loom-update/tool-store` 并镜像到 pages 的 `tool-store/`。
- **工坊工具获取**：`ToolStoreFetchThread` 用 `UpdHttpGetMirror` 取最新 `tool-store/manifest.json`（Pages → GitHub Pages），先解析校验再原子替换缓存并 `WM_LOOM_TOOLSTORE_READY`；`ScanTools` 的可下载条目只来自共享清单（失败时使用上一次成功缓存；随包 `tools\manifest.json` 不再是下载回退，只作本地元数据/新工具提示基线），保留已安装工具磁盘扫描；清单获取失败时工坊底部/空状态显示彩蛋句。`ToolNews` 改读 Cloudflare Pages 与 GitHub Pages 两份 `tool-store/manifest.json` 并与本地 `tools\manifest.json` 比较，保留 `LOOM_TOOL_NEWS_CLOUD`/`LOOM_TOOL_NEWS_GITHUB`、`toolNewsNotify`、`WM_LOOM_TOOL_NEWS` 与工坊彩色“时常更新，记得常看看”提示。
- **验证**：`tests\update_policy_test.cpp`（50 项）与 `tests\update_latest_layout_test.py`（101 项）通过；`main.cpp` 编译通过；更新后的 `tests\loom_ui_smoke.ps1` 覆盖空列表/失败彩蛋与 `packageFull`；`tests\workshop_fixture_zip.py` 覆盖单仓库 base、不再生成 pages/tools.json、节律 zip 排除项。发布上传/清理清单见 `docs\发布与自动更新.md` 与 `build\pages\PUBLISH_MANIFEST.json`。

- **性能（强制项：空闲单核 <5%）**：发现仍是按需搜索（打开投梭/白名单选择器、重新搜索、`RShift+B`），空闲无广播、无定时公告、无公网 IP 探测线程。`tests\idle_perf_test.ps1` 在独立副本中启动后空置测量进程 CPU 时间并断言单核 ≤5%；动画窗口/定时器在无动画时不绘制。白名单、设置尺寸等新增逻辑不增加空闲网络请求。
- **传送小球显隐持久化**：`ballVisible` 写入 `data\settings\loom.ini`；托盘“传送小球”切换时只更新该偏好；启动时调用 `ShowBall(g_set.ballVisible)`，不再每次都强制显示。隐藏主悬浮窗仍只是临时隐藏、不覆盖偏好。
- **多选与日志磁吸条**：修正另一个对电脑到达时 `g_gridSel.clear()` 会清空用户已选目标的问题；现在按 peer ID 重映射并保留选中。多选卡点击切换、框选、Ctrl 加选、Ctrl+A 全选、Enter 逐台发送保持；真实双目标×双内容端到端测试（`tests\warp_multisend_test.cpp`）通过。新增顶部悬浮的 `LoomXferStrip` 实时日志条（类似 cmd，彩色成功/失败/拒绝与原因），Warp 的 `XferAdd` 结果通过新消息逐条送入主窗口，自动显示 9 秒、空闲自动隐藏。失败文案补充了无连接、对方拒绝、请求发送失败、接收不完整、文件不存在等具体原因。
- **临时授权拉取协议（4.0）**：多选/批发送改为 sender 先为整份选择创建随机一次性 token 的 `AccessGrant`（绑定目标 IP、保存 payload 列表与最后活动时间），向目标发 `LOOM2|OFFER|` 摘要请求；对方只弹一次确认框，接受后按自身 CPU 核数选择 `min(8,max(2,逻辑核数),项目数)` 个 worker，通过 `LOOM2|FETCH|token|index` 回连 sender 并行拉取各条内容（`LOOM2|ITEM|len|serialized` + 既有 `LOOM_FILE2` 流 + SHA-256 校验）。sender 的 `HandleGrantFetch` 验证 token、来源 IP、索引并刷新 activity；`JanitorThread` 每秒清理连续 60 秒无请求的 grant 并自动关闭。接受时仍发 `WM_LOOM_SEND_ACCEPTED`（触发胞吐回流），所有 worker 完成后回 `LOOM2|GRANTDONE|ok|total`，日志条显示成功/失败原因。旧 `SendToAsync/SendBatchAsync` 的传输 2.0 推送路径保留兼容；`warp_multisend_test` 验证两个 receiver 各只收到 1 次确认询问却各取回 2 项。
- **传送白名单**（沿用并回归）：设置 → 习惯与开机 → 传送白名单；可手填或从传送列表多选加入；空=不限制，非空时收发均限制；支持名字通配/IP/通配/CIDR，保存到 `transferWhitelist`。
- **可调显示尺寸**：设置 → 织入的节奏新增三个独立步进：磁吸条大小（80–140%，实际改变格子边长/悬浮条尺寸）、操作说明大小（80–160%，快捷键手册卡片整体缩放）、悬浮提示字号（9–20 px，提示卡片尺寸同步）。步进即时预览，取消恢复，保存写入 `magnetScale/hintScale/tipFontSize`。
- **胞吐式传送动画**：单个内容、单个目标发送时，从内容格分裂出小球形液滴，向右沿弧线划出屏幕边缘；收到 `WM_LOOM_SEND_ACCEPTED` 后液滴从右边缘回流入原内容格并缩小融入。多选/多内容发送不启用这一新动画，保留原粒子爆发。
- **人体节律工具（桌面版重写）**：`tools\人体节律提醒\` 保留原 HTML/CSS 设计作为主界面（WebView2 内嵌，固定用户数据目录 `data-rhythm\WebView2`，另存 `state-backup.json` 兜底），刷新/重启不再丢生日与设置；原生 `main.exe` 用 GDI+ 独立绘制系统级置顶悬浮窗（圆角渐变、不透明、自绘三行节律值），不再启动第二个 WebView2；支持拖动、双击归位、折叠、关闭、自动变淡、点击穿透、托盘控制。桌面模式关闭 backdrop-filter 与装饰循环动画、允许 GPU；启动时输出 `main.exe` 与 WebView2 Runtime DLL。出生日期、23/28/33 天节律、本地建议、日期预览、重置等原功能保留。
- **节律数据与科学边界**：23/28/33 天节律是 20 世纪初提出的经典假说，目前没有可靠同行评审/临床证据支持其预测个人体力、情绪、智力或具体事件；页面脚注、说明文档和工坊简介均明确写出，仅作趣味自我观察，不是医学/心理诊断或健康建议。另修复了 `LocalAppData` 被拒绝时启动失败（依次尝试可写目录，回退到工具旁 `data-rhythm`/TEMP）及提权时 WebView2 初始化 `0x8000FFFF`（`--no-sandbox`，仅加载本地 HTML）。
- **独立小工具存储库**：`build\gen_tool_store.py` 生成 `release\tool-store\`（`index.json` + `manifest.json` + 固定名 `tools\<id>.zip`），不包含 Loom 版本号。客户端启动时后台读取共享 `tool-store/manifest.json`（Pages 优先、GitHub Pages 回退），校验后保存到 `data\settings\tools-store.json`；自“仅最新版更新 / 单仓库重写”起，工坊可下载条目只取这份最新共享清单，随包 `tools\manifest.json` 不再是下载回退（仅作本地元数据/新工具提示基线）。工具下载后校验包哈希。`release\tool-store\README.md` 写发布格式。反馈继续使用独立 `LOOM_FEEDBACK_TOKEN`/反馈仓库凭据，仅用于反馈提交，与发布/Cloudflare 凭据隔离（见桌面操作文档）。
- **版本 4.0.0 / 版本号**：Loom 主版本从 3.4.0 升为 **4.0.0**；`build\record_version.py` 只记录唯一最新版到 `build\latest_release.json`。原稳定版/体验版通道与历史版本表已由本轮“仅最新版更新 / 单仓库重写”取代：只保留最新体验版与单一仓库 `tuboshu5418/loom-update`。
- **全局退出快捷键**：新增 `Ctrl+Alt+Q`（低级键盘钩子识别）→ 主窗口执行 `WM_LOOM_QUIT_ALL`：保存队列索引、移除托盘、`PostQuitMessage` 走原参数清理（Warp 停止、系统代理恢复）。托盘“退出 Exit”菜单也标出快捷键。
- **物理自动磁吸**：平衡受力分析器弹簧角度 <1° 自动吸附水平/垂直，物体角点/边中点自动吸附到其他对象锚点；每次命中线宽 +1.3px，命中两次累计加粗；磁吸不写入 JSON/快照，物理求解/示例/质点开关不变。`#selftest` 由 100 增至 109 项并通过，新增 `tests\physics_magnet_test.js` 26 项端到端通过。
- **下载劫持/监控修复**：旧目录下载监听在升级后默认关闭且迁移一次性置 `dlCaptureRev=1`（用户可在设置显式重新开启）；开启时也只把浏览器式临时文件改名（`.crdownload/.part` 等 → 最终文件）视为下载，普通复制 Desktop/Downloads 的文件不会入队或触发速度动画；移除 Desktop 默认监听；停止线程改为共享 3 秒 deadline。MT 下载命中后改为向主窗口 `WM_LOOM_DL_HIJACK` 交给 Loom 自己的多线程引擎（并防 2.5 秒重试重复接管），默认线程16、最小切段1MB，让浏览器下载劫持真正可见。保留原 `--headless` 下载器。
- **目录整理**：根目录测试日志归档到 `docs\旧日志\`；删除/归并后留下 `docs\目录结构.md` 说明源码、构建、测试与发布边界；`release\` 只保留最新版四个安装包和存储库。
- **验证**：`check_project`；新增/更新的 `transfer_policy_test`、`warp_ondemand_test`、`warp_multisend_test`、`transfer_ui_smoke`（35 项）、`physics_magnet_test`（26 项）、`physics_particle_io_test`（23 项）；原 `loom_ui_smoke`、网盘、链接解析、GitHub 加速 UI、更新迁移、闲置 CPU 测试等。

## v3.4.0：自研解析/静默合并下载、全局加速、质点运动学、网盘登录与加速、加速器新界面

- **解析组件与适配逻辑统一为 Loom 自有标识**：链接解析的随包解析组件使用 `bin\loom_extract.exe`，代码、UI、帮助和说明文档只称 Loom 解析组件；规范化与格式选择逻辑由 Loom 自己的 C++ 适配层完成（ffmpeg 仅作合并工具保留）。网盘工具同样使用内置网盘解析组件标识，并保留 GPL 许可证与完整对应源码压缩包。
- **合并下载改走自有下载器**：链接解析的“合并下载（带声音）”调用 `tools\下载器\main.exe --headless-merge`：由下载器自己的 WinHTTP 动态分段多线程引擎在后台静默下载视频/音频（带 UA/Referer、经系统代理或 127.0.0.1:8118 加速），再调用随包 `ffmpeg.exe` 合并；解析器不再自行做合并。下载器新增 `--headless` 单文件静默多线程模式（`--out/--threads/--referer/--sha256`）与 `--headless-merge`。
- **更新后台静默多线程加速**：`UpdDownloadThread` 的安装包下载新增内置多线程 Range 引擎 `UpdHttpGetFast`（默认使用设置线程数，经系统代理/8118，探针确认 206 后并行分段，失败回退单流）。默认包先做有界（约 15 秒/通道）的 Pages 镜像单流尝试（Cloudflare Pages 不支持 Range），超时/失败/SHA 不符后走 GitHub Release 多线程；全量包直接 GitHub 多线程。实测 8 线程下载 3.3.14 默认包 11,975,784 字节耗时约 1.0 秒，SHA-256 与清单一致。helper/安装包改放 `%LOCALAPPDATA%\Loom\updates\`（不再依赖 `%TEMP%`）；首次 `/NoShell` 安装失败等待 0.9 秒重试一次；仍失败自动重新拉起旧版并保持旧安装不变。
- **全局加速稳定性**：Loom 启动不再无条件关闭系统代理——若系统代理已指向 127.0.0.1:8118（例如 GitHub 加速工具开启），Loom 自动接管并启用 MITM/加速；运行中每 2 秒采纳外部开启的全局代理；关闭“全局加速”才恢复系统代理。设置 → 下载加速页改为“全局加速（系统代理+本机加速代理）”状态与按钮，去掉旧版“不使用系统代理、不安装证书”的错误说明；更新、下载器、网盘、GitHub 加速共用 8118 通道。
- **磁吸条/剪贴板稳定性**：剪贴板采集忽略 Loom 自己的临时/缓存/更新文件（`data\cache`、`data\updates`、`LoomUpdate-*.exe`、`LoomSetup_*`、`*.part`、`*.loomstate` 等），自身写剪贴板宽限 1200ms；队列容量/孤儿缓存清理保留，避免更新/下载/文件读写误触把织机条刷满或拖死。
- **高中质点运动学**：物理工具加入“启用高中质点运动学”开关：打开后所有物体质量集中在几何中心（按质点处理、不计转动惯量/自转），滑轮半径按 0 参与运动学/约束/绳长/加速度计算，绳绕法恢复旧版、绘制体积保持不变；关闭时保留当前刚体/几何行为。`loom-scene (3).json` 新弹簧场景替换对应示例并进入动态清单。
- **物理保存**：保存 JSON 时记录当前驱动/作图角度范围 t0/t1 并在载入时恢复；保存/导入改用系统文件选择框（`showSaveFilePicker`/`showOpenFilePicker`，自选路径和文件名），不再自动触发浏览器下载。
- **网盘登录提示与加速**：输入分享链接后如需要登录，立即弹出登录提示（扫码/粘贴凭证），登录成功后自动重新解析并显示文件列表，再勾选文件下载；下载前确保走 Loom 全局加速（8118/系统代理/环境变量或引擎代理），显示加速状态；工具可独立单开，并可用 `--url` 预填。
- **GitHub 加速器新界面**：重做为 780×580 居中卡片：简洁标题+状态胶囊、主状态卡、单行主/次按钮与底部说明，状态刷新/异步进度/取消/错误提示/浅深色/DPI/圆角保留；CLI 兼容与自测更新。
- **局域网发现按需化（性能）**：删除定时广播/心跳线程和启动时的公网 IP 探测。空闲 Loom 不再发任何发现 UDP；只有打开传送界面/白名单选择器、点右下角「重新搜索」或按 `RShift+B` 时才发 4 次短促搜索（每次间隔约 300 ms，总约 0.9 秒）。普通 `LOOM_HERE` 公告只记录、不回射，修复两台 Loom 互相回复形成回环的问题；搜索请求才回复，同一发送者 1.2 秒内只回一次，既能收敛突发探测又不会把 55 人环境的应答放大成持续风暴。发送端同时覆盖 255.255.255.255 和各网卡子网广播；回复使用请求方源端口。可选环境变量 `LOOM_WARP_UDP_PORT` / `LOOM_WARP_TCP_PORT` 供隔离测试换端口；默认仍为 24680/24681。
- **多选修复**：传送界面开启多选后，点击另一台电脑现在是切换选中/取消，不再把之前选中的主机清空；空白拖动可直接框选；`Ctrl` 加选、`Ctrl+A` 全选、Enter 逐台发送保留。选择织位第一格后连续按槽位键（F1…F12 或 1…9）即可累积多选，不再要求同时按住 RCtrl+RShift；上限跟随织位数，`Esc` 取消。
- **传送小球隐藏后恢复**：隐藏主悬浮窗（`RShift+H` 或托盘「显示悬浮窗」）不再把用户的小球显示偏好写成 false；重新显示悬浮窗时按原偏好恢复传送小球。托盘「传送小球 Send ball」仍可独立切换显示/隐藏。
- **传送白名单**：新增可编辑的设备白名单，保存在 `data\settings\loom.ini` 的 `transferWhitelist`。设置 → 习惯与开机 → 传送白名单可直接填写电脑名（支持 `*`/`?` 通配）、精确 IP、`192.168.1.*` 或 `192.168.1.0/24`；分号/换行分隔，`#` 后是显示注释，空名单=不限制。点「从传送列表选择」调出同一个传送选择界面（此时不受现有名单过滤），点击电脑勾选后按 Enter/「加入白名单」；保存设置后生效。名单非空时收发都只允许匹配设备：普通传送界面只列出名单内电脑，TCP 发送前再校验，接收端在弹确认框前依据真实源 IP + 发送方名称拒绝名单外请求并记入传输日志。该名单是设备级（不是文件扩展名黑名单，二者可同时使用）。
- **本轮新增回归**：`tests\transfer_policy_test.cpp`（白名单 28 项）、`tests\warp_ondemand_test.cpp`（自定义端口下按需搜索/冷却/防回环/白名单入站拒绝 24 项）、`tests\transfer_ui_smoke.ps1`（真实 UDP 注入、多选、隐藏恢复、设置编辑、选择器加白名单 25 项）均通过；`tests\loom_ui_smoke.ps1` 主窗口/设置/加速面板回归仍通过。

## v3.3.14：GitHub 加速 GUI 完成

- **GitHub 加速** 从控制台入口改为无黑框 Win32 GUI：暖纸色手绘卡片、线结标志、状态卡/反馈卡、6 个真实 owner-draw 按钮（开启加速/取消等待/关闭加速/刷新状态/打开 GitHub/打开 Loom）、5 个只读状态控件（系统代理/监听/是否生效/环境变量/上次检测）、3 秒自动刷新、浅/深色跟随系统、大/小图标、DPI 缩放、圆角外框。
- 开启/关闭在后台线程执行，等待本地 127.0.0.1:8118 最多 30 秒并显示进度，可「取消等待」；缺 loom.exe、启动失败、注册表写入失败均有中文提示；关闭窗口时忙碌/本工具启动过 Loom 会确认（不退出 Loom、不自动还原代理）。
- 保留 CLI 兼容：`--status`、`--no-open`、`--disable`、`--help`；新增 `--console`。管道/重定向输出 UTF-8；未知参数 exit 2；`--status` 状态可读。
- 测试：新增 `tests\gh_accel_ui_smoke.ps1`，**80 项断言 + 收尾真实代理快照 PASS**；真实模式（工作区外副本）验证了开启/关闭系统代理与环境变量、真实 GUI 关闭、CLI 开启/关闭。工作区内写 HKCU 会被环境拒绝，真实开启/关闭验收需在 `%TEMP%` 等副本运行。
- 本版同时保留 3.3.13 的 Cloudflare Pages 二级更新源（先 `loom-update.pages.dev` 再 GitHub Pages；默认包先 Pages 镜像并校验，再 GitHub Release）。

## v3.3.13：Cloudflare Pages 二级更新源

- **二级获取更新**：更新清单、历史版本表、说明文档现在先请求 Cloudflare Pages（`https://loom-update.pages.dev/`，静态部署并连接 GitHub 仓库 `tuboshu5418/loom-update`，提交即自动构建），请求失败/非 200 再回退 GitHub Pages（`https://tuboshu5418.github.io/loom-update/`）。日志记录 `manifest source=pages.dev (first)` 或 `github.io (fallback)`、`history source`、`docs ... from ...`。
- **默认包下载也先试 Pages**：`Loom-Setup-<版本>-Default.exe` 镜像放在 Pages 的 `files/`（单文件 11.4 MB，低于 Pages 25 MB 限制）。更新默认包时先下载 Pages 镜像并校验 SHA-256，失败/缺失/校验不符再回退 GitHub Release（由 Loom 本地加速器辅助稳定）。全量包与 60 MB 的链接解析工具 zip 超过 Pages 单文件限制，仍走 GitHub Release；旧的实验版没有镜像时自动回退 GitHub。
- **Pages 镜像内容**：`latest.txt`、`latest.json`、`versions.txt`、`tools.json`、`index.html`、`docs/README.md`、`docs/install.md`、`docs/changelog.md`、`files/Loom-Setup-3.3.12-Default.exe`、`files/Loom-Portable-3.3.12-Default.zip`（3.3.13 对应文件在发布时同步上传）。
- **版本**：3.3.13（3.3.12 成为稳定版；设置 → 通道页稳定版说明已改为通用文案）。

## v3.3.12：版本通道 / 版本号文件夹无感升级 / 工坊工具包 / 新工具界面 / 网络下载修复

- **版本通道**：`latest.txt` 新增 `branch`、`channel`、`stable`、`security_minimum`，以及默认包/全量包两套安装包地址与 SHA-256。设置新增「通道」页：只下载稳定版（并从体验版倒回最后一个稳定版）、允许/关闭跨分支自动更新、更新使用全量包。同一分支补丁始终静默更新；低于安全最低版本时强制更新到 latest。3.3.12 是第一个能识别通道的版本，因此当前同时作为稳定版；下个版本发布后稳定版自动变为 3.3.12。
- **版本号文件夹无感升级**：新版本先静默安装到旁边的 `Loom-<版本>` 文件夹（旧目录保持不动）→ 完整复制旧 `data\`（设置、下载记录、缓存等）→ 让旧进程优雅退出并再次同步数据 → 写新快捷方式/卸载登记（保留 data）→ 启动新版 → 旧版 `uninstall.exe /uninstall /S /NoShell` 清理旧目录。任一步失败都保留旧版可继续使用。3.3.11 及更早客户端仍按旧 `/UPDATE` 链条升级到本版；从本版起后续更新走新流程。
- **默认包 / 全量包**：默认包 = 下载器、GitHub加速、学科工具三件、`tools\bin` 运行时；全量包再加链接解析、自动执行器、软件打包器。`latest.txt`、版本归档页、设置里的「通道」页均可区分。
- **工坊工具清单与补下载**：`tools\manifest.json`（每工具 zip、SHA-256、大小、默认/全量分类）。工坊为缺失工具显示「未安装 · 下载并使用」；支持逐项勾选、全选、批量下载/重装；右键已安装工具可卸载后重新下载；下载/解压实时进度、取消、失败不改动旧安装；zip 路径穿越与 SHA 校验；未安装点击「打开软件」时先下载再启动。
- **说明文档恢复**：设置 → 通道新增「恢复说明文档」，从 GitHub Pages 重新下载 README、安装与使用、变更说明到程序目录。
- **反馈上传到 GitHub**：反馈窗口改为「上传反馈」/「仅保存草稿」/「取消」。上传会读取 `tuboshu5418/loom-feedback` 的 `feedback.txt`，按用户名分段追加后提交（同一仓库 txt，A/B 是不同用户名）；本地同时保留 `data\feedback\feedback.txt`，待上传内容在 `data\feedback\draft.txt`。网络/凭据失败会提示“暂时保存，稍后上传”，设置 → 关于新增「上传反馈草稿」重试；上传成功后清空草稿。上传凭据来源：环境变量 `LOOM_FEEDBACK_TOKEN`、`%LOCALAPPDATA%\Loom\feedback_token.txt` 或 `data\settings\feedback_token.txt`（不写入安装包/仓库）。
- **剪贴板缓存失控修复**：`InLoomCache` 的前缀长度少算了 1 字节，导致队列淘汰时旧缓存从不删除；反复复制文件时会无限生成 `data\cache\file_*.bin`（实测曾堆积 7 万个、约 870 MB，CPU 飙高并拖死桌面/DSH）。已修正前缀判断、在启动加载队列后清理无引用缓存，并在每次入队/定期清理孤儿缓存；旧的 7 万文件已清理，只保留队列引用项。
- **GitHub加速 GUI**：从控制台程序改为无黑框手绘风窗口（状态卡、开启加速、关闭加速、刷新、打开 GitHub、打开 Loom），长任务异步可取消；`--status/--disable/--no-open/--help` 仍兼容脚本；`--console` 可看控制台。
- **链接解析 GUI + 合并下载**：从 `--probe` 控制台升级为圆角手绘风窗口：粘贴 URL 解析、格式列表可滚动/单选/筛选含音频、默认选最高含音频格式；可「发送到下载器并下载」，纯视频/纯音频会先确认。新增「合并下载（带声音）」：自动挑选最佳纯音频轨并调用随工具附带的 `bin\ffmpeg.exe` 合并；若缺 FFmpeg 会明确提示并降级为分别下载两条流。`--probe/--help/--version` 兼容。
- **下载器网络下载修复**：请求现在带浏览器 UA、`Accept`、`Accept-Encoding: identity`，Bilibili CDN（含非 bilivideo 域名的直链）自动带 Referer；探测兼容忽略 `Range`、返回 `200 + Content-Length` 或分块传输的服务器（单流转储），并修复普通网络文件在部分 CDN 上 `DL fail probe` 的问题。用 OVH 1MB、Cloudflare 测速 1MB 与 Bilibili 1080p 90.9MB 真实直链验证。
- **豆包素材**：接入/打包第二批素材（更新、反馈、智能加速小球图标与头图）；原始两批素材留档在 `data\assets\doubao`。
- **平衡受力分析器**：弹簧弹力双向（竖直四向）；无铰链轻杆固定、不拖动且有固定端反力；有铰链轻杆可转动并新增杆角驱动；驱动只保留未知力大小、环角/杆角、弹簧伸长量；示例改为 `示例\manifest.json` 动态加载 + `examples_offline.js` 离线兜底 + 文件选择器，修复 03 号示例；圆环命中区改环形，环内空白拖动为平移；自检 73/73。
- **字号与行距**：字号改变时设置行高与多行段落行距同步变化（同一字号驱动）；步进、直接输入和保存后立即预览，取消还原；字号/行距在设置窗口、队列、小球、工坊等重绘。
- **任务栏与窗口**：所有应出现在任务栏的窗口统一 Loom 图标与中文标题（设置、工坊、传输日志、下载加速面板、作品/示例、反馈），最小化/还原和任务栏按钮保持正常；新 GUI 工具同样设置 `WS_EX_APPWINDOW`、图标和圆角。
- **化学游戏**：工坊「打开软件」自动启动 `h2o_server.exe` 后端并打开联机页面；前端可修改服务器名和端口，保存后后端真实重绑，重启保持配置。
- **网盘下载**：新增 `网盘下载` 工具（见该工具 README）；自研链接识别/文件树/多选与下载队列界面，内置 Go `pan-engine.exe` 解析下载组件（GPL-3.0，许可证与完整源码随工具附带）并通过独立进程协议调用；内置百度/夸克/123/Mega/PikPak 支持与扫码/粘贴凭证/多账号/下载队列。**验证边界**：引擎独立启动/ping、Mega 链接 detect、GUI 启停与设置已实测；真实 Mega openShare 在开发网络返回 502，真实登录/分享列表/下载完成/断点续传等未完成端到端验证，请以该工具 README 为准；普通直链请用下载器。
- **版本号**：3.3.12。

## v3.3.11：下载器鼠标命中修复

- **鼠标不再误变缩放光标**：WM_SETCURSOR 原先用屏幕坐标直接比较客户区矩形，导致窗口内部大片区域也被判断为边缘；改为复用客户区命中测试。
- **缩放命中**：窗口边 7px 保持缩放，四角斜向命中扩大到 17px（@100% DPI）；窗口内部始终是普通箭头/手型，不再抢拖拽。

## v3.3.10：每日 0 点更新 / 多选总进度 / 清理缓存进度
- **更新检查**：启动时检查一次，之后每日本地 0 点检查一次，不再 30 分钟一次。
- **多选传输总进度**：按目标台数和项目数计算总体进度，不因文件内进度回退；失败继续后续项目，并进入传输日志。
- **清理缓存**：使用系统删除进度并同步顶部进度条，完成后显示已清理。
- **应用内反馈**：设置 → 关于新增“问题反馈”，打开反馈窗口；按用户名分段（`用户名:\n内容`）写入同一个 `data\feedback\feedback.txt`。
- **更新日志入口**：设置 → 关于新增“更新日志”，打开随安装包附带的 `变更说明.md`。
- **代理关闭时仍可请求**：更新清单和版本列表请求按“系统代理 → 直连 → 显式 127.0.0.1:8118”回退。
- **版本号**：3.3.10。

## v3.3.9：GitHub 静默更新 / 回滚 / 全版本数据迁移

- **静默自动更新**：主程序启动后在后台读取 `https://tuboshu5418.github.io/loom-update/latest.txt`，比较语义版本；有新版本就下载 GitHub Release 的 Setup，必须通过清单里的 `setup_sha256` 校验，随后复制自身为临时更新助手。助手等旧进程完全退出后，用 `/S /UPDATE` 启动安装包，安装完成后再启动新版 loom.exe。下载/安装过程不弹确认框、不播报进度。
- **数据保留 / 旧版清理**：3.3.9 安装器在 `/UPDATE` 模式下先等待旧进程退出，结束后清理安装目录内除 `data\` 之外的所有旧程序文件，再解压新载荷：设置、下载记录、缓存等原样保留。3.3.4–3.3.8 的安装目录/数据布局兼容，同一路径升级均不会覆盖用户数据。
- **设置 → 更新**：新增第七个设置页。可手动“检查更新”，并从 GitHub Pages 的 versions.txt/versions.json 列出 3.3.4–3.3.9；点击旧版本“倒回”会从对应 GitHub Release 下载、SHA-256 校验，再走同一静默安装链路。旧版本只留 GitHub，不占本地空间。
- **版本发布**：本版同步上传 GitHub Release v3.3.9 和 Pages 版本清单；latest 指针改为 3.3.9。

## v3.3.8：网盘下载接管 / GitHub 本机加速 / Win10/11 链接解析内核（阶段 2A）

- **电脑端网盘下载也进 Loom 的 Range 快车道**：HTTPS 解密白名单加入可识别的 PC 网盘客户端（`BaiduNetdisk.exe`、`QuarkCloudDrive.exe`、`aDrive.exe`、`123YunPan.exe`、`PikPak.exe`、`MEGAsync.exe`、`Thunder.exe` 等及 `netdisk/quarkcloud/123pan/adrive/pikpak/thunder/xunlei` 名称族）。以前只有浏览器/下载器会被解密，网盘客户端连接直接盲隧道；现在客户端若按 Windows 系统代理走 HTTP(S)，其文件 GET 会使用与浏览器相同的 Loom 多线程 Range 中继，客户端自己的保存位置和进度条不变。`pan.baidu.com`/`baidupcs.com`、`quark.cn`、`uc.cn`、`123pan.com`、`aliyundrive.com`/`alipan.com`、`pikpak.com`、`mega.nz`、`115.com`、`weiyun.com` 等网盘下载域名放宽 Content-Type/无扩展名限制，并允许用 0-0 Range 探测处理分块传输/无 Content-Length 的响应。
- **边界**：只接管遵守 Windows 系统代理的 HTTP(S) 下载。绕过代理的私有协议、P2SP、QUIC/HTTP3、直连 TCP 或带证书固定的客户端抓不到，也不会伪造“已接管”；这些客户端需要在各自设置里启用“使用系统代理”。HTTPS 解密仍只对网盘客户端/浏览器/下载工具启用，其它程序继续纯隧道。
- **GitHub 加速工具**：新增 `tools\GitHub加速\main.exe`（独立 exe，1.48 MB）。不带参数运行时会确认 Loom 本地代理 127.0.0.1:8118 已监听；未运行则尝试启动同目录上两级的 `loom.exe` 并等最多 12 秒；随后写入 Windows 系统代理（`ProxyOverride=localhost;127.*;<local>` + `InternetSetOption` 刷新）及 HKCU 的 HTTP(S)_PROXY 环境变量，并打开 `https://github.com/`。`--no-open` 只开启不弹浏览器，`--status` 查看状态，`--disable` 关闭系统/环境代理。参考 Steam++/Watt Toolkit 的“本机代理”思路，但不改 hosts、不装驱动。GitHub 域名（`github.com`、`*.githubusercontent.com`、`*.githubassets.com` 等）在 MITM 中单独使用 1 MiB 阈值，并允许对 `codeload.github.com` 的分块/无 Content-Length 响应先做 Range 探测再走多线程中继。
- **GitHub 边界**：只对走 Windows 系统代理的浏览器/下载工具生效；不读系统代理的 git 命令行或客户端需手动设置 `http.proxy`/`https.proxy=http://127.0.0.1:8118`（且要信任本机 Loom 根证书）。它不是 VPN，也不能改善源站限速。
- **下载器素材接入**：用户交付的 `loom-downloader-assets.zip` 已完整解压到 `tools\下载器\assets\`（69 张 RGBA PNG、ICO、源脚本、预览）：品牌标按深/浅主题显示，9 个按钮图标按 DPI 选 @1x/@1.5x/@2x 并按状态着色，空闲/历史空状态插画按主题加载，`loom-downloader.ico` 设为下载器窗口图标；素材缺失时退回原矢量画法且不影响任何下载逻辑。`tests\downloader_ui_smoke.ps1` 已把素材/ICO 一并复制进临时目录，三档窗口冒烟仍全过。
- **Win10/11 可选链接解析内核（阶段 2A，未完成全部解析功能）**：`tools\链接解析\main.exe`（2.07 MB）是一个编译好的控制台可执行文件，随附 Loom 解析组件和 `nlohmann/json` 3.11.3（MIT）。`--probe <URL>` 由自研 C++ 适配层输出规范化 JSON：标题/站点/时长/上传者/缩略图/字幕语言，以及每个 format 的 format_id、ext、分辨率、帧率、大小、vcodec/acodec、direct URL、协议、has_video/has_audio，并汇总 has_combined_format。Bilibili 样例取得 15 个格式（1080p 纯视频 30080、音频 30216 等）。现在只做“解析与格式列表”，下载交接、FFmpeg 合并、合集、网盘解析等在后续阶段，不是全量完成。
- **解析测试与构建**：`tests\link_parser_test.cpp` 用 `tests\fixtures\bilibili_bv1gj411x7h7.json` 离线验证 UTF-8 中文标题、15 格式、纯视频/音频标记、1080p、直接 URL、损坏 JSON/缺 formats/仅 entries 错误、合成 combined 格式等 19 项 PASS。`packaging\build.ps1` 增加 `tools\链接解析\main.exe` 的编译步骤；`tests\run_all.ps1` 第 9 步同时跑这个适配测试。用户已同意后续复杂解析用 Python 实现，但最终仍要 PyInstaller 编译为 exe（本阶段 exe 为 C++）。

## v3.3.7：下载调度（动态拆段 / 5 秒卡死看门狗 / 断点续传）

- **动态拆段**：自研多线程动态拆段调度。初始仍为约 2×线程数的分片；每个工作线程每次只发 64 KiB–4 MiB 的子请求，空闲线程不再只等新分片，而是把正在下载的较大分片在“当前请求之后的尾部”从中间拆走。`inFlightEnd` 标出本线程已发出的子请求，拆分只会发生在它之后；原线程在下次读取时按缩短后的 `b` 截断，避免重复写入。最小可拆长度 128 KiB，拆分会追加新分片，主程序/下载器的分片数实时变化。
- **卡死看门狗**：主调度循环每 250 ms 检查每个在途请求的最后收字节时间；5 秒无字节就关闭该请求，线程从同一个已写偏移重发 Range，不再等 WinHTTP 默认 60 秒。每片连续 8 次无进展才判失败，期间其他线程可以拆走尾部。测试源的第一个 64 KiB 子请求故意挂 7 秒，日志出现 `DL watchdog close stalled range request`；其余线程拆走尾部，唤醒后重试并得到正确文件，日志 `chunks=66 splits=2 retries=2`。
- **断点续传**：活动任务每 750 ms 把 URL、总大小和当前动态分片表（a/b/got）写到 `<文件>.part.loomstate`。启动同一 URL 时先核对 URL、总大小、分片覆盖无洞无重叠及 `.part` 长度，一致就从剩余字节继续；完成后删除 `.part` 和状态文件，主动取消时清理两者，失败/强制退出则保留。注意：取消下载按原语义清理；错误/被结束的下载保留断点，再点同一个链接即可续传。不兼容旧的无状态 `.part`，会重新下载。
- **测试**：新增 `tests\downloader_scheduler_test.ps1`（动态拆段 + 7 秒挂起看门狗，5 项 PASS）和 `tests\downloader_resume_test.ps1`（在 30 KiB/s/连接限速下强制结束下载器，再以同一 URL 续传，8 项 PASS）；继续跑下载器 GUI 冒烟（14 项）、主程序 UI 冒烟（40 项）及原生安装器测试（16 项）。`tests\run_all.ps1` 仍为 10 步，第 9 步现在同时跑 GUI、动态调度与续传。
- **边界**：本版只交付调度算法（独立实现，未拷 GPL 源码）。Win10/11 可选链接解析模块和 FFmpeg 集成尚未交付，后续继续；Win7 主程序与现有下载行为不受影响。

## v3.3.6：下载器手绘界面 / 线程与分片分离 / 原生安装器 / H₂O 蓝色水位条

- **下载器界面改回 Loom 手绘卡片**：`tools\下载器\main.exe` 去掉系统灰控件和简陋的大文本框，改为和设置/工坊一致的 GDI+ 自绘：顶部品牌与最小化/最大化/关闭，链接行（粘贴、开始/暂停）、线程行、实时速度曲线、任务卡（线程数/分片数）、总进度条、打开/文件夹/取消/下载记录/协议支持。三页（下载、下载记录、协议支持）共用同一个自适应手绘窗口，支持拖动、边缘缩放、1:1 文字和 DPI 缩放，最小 640×460；主程序里的“浏览器接管加速”面板仍独立存在，不抢手工下载入口。
- **线程数不再等于分片数**：直连下载实际启动 1–32 个工作线程，分片约为线程数的 2 倍（每片 128 KiB–16 MiB）；线程共享原子游标，先完的先领下一片。旧公式最小分片 2 MiB，12 MiB 文件只能切 6 片、起 6 个线程，确实是“和浏览器一个速度”；本版 12 MiB / 32 线程切成 64 片、起 32 线程。浏览器接管的分片也改为按线程数生成（128 KiB–4 MiB，64 片左右），去掉原来的 16 线程上限，WinHTTP 最大连接数跟随所设线程数。UI 明确显示“线程 N · 分片 M”。
- **下载引擎随安装附带**：新增 `tools\bin\curl.exe`（curl 8.24.0，curl-for-win，支持 Vista/7+）、`aria2c.exe`（官方 1.37.0 win64）、`cacert.pem` 与完整许可/来源文件；先找随附版本，再查 PATH。curl 用 `--ca-native` 走 Windows 根证书库；aria2 直连用随附 CA、在 Loom 本地 MITM 开启时才关闭该进程的证书复验。HTTP(S) 主路径仍是内置 WinHTTP（无需外部引擎）；FTP/FTPS、SFTP/SCP、TFTP、WebDAV、tus、BitTorrent 可用随附件开箱运行。S3、rsync、FASP 等未随附的专有/大体积后端仍只在用户自行提供时启用，不伪造支持。
- **劫持加速验证与取舍**：保留“从源站多线程取真实字节、按序回传给浏览器”的方式，浏览器文件从第一字节起就是真实数据，因此无需猜测浏览器下载目录、`.crdownload/.part` 临时名或在浏览器写盘时替换文件（这些在多下载并发、同名 `(1)`、自定义下载目录下容易换错/损坏，故没有采用全 0 回传再替换的设想）。本地 Range 源实测：`curl --proxy 127.0.0.1:8118` 的 12 MiB 下载被代理切成 64 片，`mitm.log` 出现 `RELAY http … total=12582912` 与 `sent 12582912/12582912`，输出 SHA-256 与源一致；按连接限速 512 KiB/s 的源上，直连单线程理论 24 秒，下载器 32 线程实测 1.35 秒。
- **安装器完全去 PowerShell**：安装外壳内嵌 miniz 3.1.2（MIT）读取 ZIP，用 Win32 API 宽字符路径、递归建目录、IShellLinkW 创建快捷方式、注册表 API 写 HKCU 卸载项；不再调用 `powershell.exe` / `Expand-Archive` / `WScript.Shell`。安装时复制自身为 `uninstall.exe`，卸载用同一原生程序 `/uninstall [/S]`（进程清理、快捷方式/注册表移除、删除其余文件）；最后仅用系统内置 `cmd.exe` 延迟删除仍在运行的 `uninstall.exe` 和空目录，不需要 PowerShell。不再生成/调用 `uninstall.ps1`。`/S`、`/DIR=`、`/NoShell` 保留；所有 API 在 `_WIN32_WINNT=0x0601` 下可用，满足 Win7–Win11 纯净系统。
- **H₂O 水量条**：每支试管的圆底玻璃改为蓝色矩形水位容器（`.water-tank`），填充高度 = `当前 H₂O ÷ (初始水量 × 2) × 100%`，上限封顶 100%（即原先两倍），保留当前水量数字与原有反应/试剂/联机逻辑；损失时下降、盈利时上升；切换/结算时用旧高度过渡，禁止超过满格。测试覆盖 6 管初始 50%、损失管 <50%、盈利管 >50%、9 mol 时封顶 100%。
- **兼容与回归**：设置窗口、浏览器接管面板、传送小球（LoomBall）与主窗口保持 Win7 可用 API，DPI 入口仍动态读取 `SetProcessDPIAware`，不引入 Win8+ 专用调用。主程序 UI 冒烟 40 项 PASS：既包含设置窗口 620×660 / 760×720 / 最大化 / 最小化的原有断言，也新增传送小球 54×54 可见且不受设置缩放影响。新下载器 GUI/并发冒烟 14 项 PASS（含下载记录写入/删除/历史页返回）；原生安装器测试 16 项 PASS（源码可重建、不调用 PowerShell、中文文件名、路径穿越拒绝、安装和原生卸载）。`tests\run_all.ps1` 扩展为 10 步并一次跑完；`tests\check_project.ps1` 同步校验版本号及“README 不得出现版本更新段”。
- **素材需求单**：`docs\下载器UI与素材清单.md` 给出当前实现布局、深/浅色 token、P0/P1/P2 图标与空状态图片的名称、用途、描述、逻辑尺寸、@1.5x/@2x 导出要求。当前界面不依赖这些图片；收到后可按表逐项替换，不改变任务/线程/分片逻辑。
- **版本**：Loom 3.3.6；`docs\安装与使用.md`、`README` 只描述当前功能，版本更新摘要仅保留在本文件。

## v3.3.5：设置窗口与浏览器接管加速面板按真实客户区自适应

- **上一轮理解偏差**：v3.3.4 只把独立下载器改成了自适应，设置窗口和主程序的“下载加速（浏览器接管）”面板仍使用固定设计画布等比缩放居中；非等比例拖动边角时会留下白边。用户实际指的是这些 Loom 软件窗口本身，本版修正这一处。
- **设置窗口**：移除 `PanelFitFor` / `TranslateTransform` / `ScaleTransform`，绘制、鼠标命中、光标形状、右上窗口按钮和底栏都直接使用真实客户区 `W×H`。左导航不变；正文宽度从固定的 416 px 改为 `W-204`，主题三卡按可用宽度均分，所有步进器、数值框、滑条、监控目录/扩展名/黑名单输入框、页面操作按钮、关于页正文都跟随正文宽度；底栏按钮贴底且右侧对齐。最小 620×660，最大化填满当前工作区，非最大化大小会记住。
- **浏览器接管加速面板**：不再缩放 660×396 画布；660×396 仍是首次打开的默认大小，但可拖到 520×360 到任意更大尺寸。链接行按钮贴右、输入框吃掉剩余宽度；线程行、文件名/状态、速度曲线/分片卡片的左右比例（左侧 48%，有上下限）、进度条和底栏按钮按实际高宽重排。历史页同样按实际高度计算可见行数，行内“运行/文件夹/删除”和“清空记录/返回”贴右；返回按钮移到窗口控制按钮左侧，不再叠压。鼠标、滚轮、悬停、按钮和最大化/还原全部改用真实客户区坐标。
- **验证**：新增 `tests\build_ui_harness.ps1`，独立构建 `-DLOOM_TEST_HARNESS`（不进入发布包），单实例互斥按 PID 区分，测试时无需关闭用户正在用的 Loom。`tests\loom_ui_smoke.ps1` 共 **38 项 PASS**：设置 760×720 重排/保存/取消/黑名单/置顶/最大化/最小化；加速面板 660×396→880×560、最小 520×360、旧 660 画布之外 x=670 的 URL 输入焦点、历史页/返回、最大化/还原、关闭。`tests\run_all.ps1` 增加为 8 步。测试/打包脚本自动启动时用 `UseShellExecute=false` 直接 CreateProcess，避免 `ShellExecute` 的“打开文件 - 安全警告”抢前台。

## v3.3.4：弹簧力向标注、独立下载器、全版本拖入、视频时间戳与性能

- **力学弹簧力方向**：静态/动态受力显示都标注“压缩力（推力）”或“伸长力（拉力）”，弹簧箭头不再只给大小；L0 未知、k 未知、负带符号弹力也能正确区分。物理自检从 42 增至 **43/43 PASS**。
- **下载器独立**：下载界面/入口移到 `tools\下载器\main.exe`，为独立小工具；主程序只调用 `LaunchDownloaderTool(url)` 并传链接，工坊、托盘、`--download` 统一使用它。支持单实例（WM_COPYDATA）；浏览器代理加速仍是主程序里的独立“下载加速（浏览器接管）”面板。
- **全协议**：支持 http(s)、ftp/ftps、sftp/scp、smb/cifs、nfs、tftp、rsync、webdav、tus、s3/rclone、BitTorrent、Thunder/FlashGet/QQDL 专用链（Base64 解码后复用既有引擎）；ed2k/mms/rtsp/rtmp 等交给已注册 Windows 协议处理器；缺少 aria2/curl 等后端时给出明确提示。HTTP(S) 服务器不支持 Range 时自动改用 curl 单流回退。“协议支持”按钮显示本机能力矩阵。
- **自适应窗口**：新下载器按客户区真实尺寸布局，输入框、详情、按钮随窗口伸缩，不再缩放固定画布留下白边；按系统 DPI 缩放控件/字体。内置代理加速面板保留旧比例布局，但只由浏览器接管触发。
- **Win7–Win11 拖入**：在 OLE IDropTarget 之外，给织机条、传送球、投梭窗口补 `DragAcceptFiles` + `WM_DROPFILES` 回退；所有入口走同一处理器（格位插入、投梭目标、传送球排队），兼容第三方文件管理器。
- **内部文件/剪贴板复制**：文件投梭/拖出优先用有效原始路径，原件缺失时回退 Loom 缓存副本；复制到剪贴板同时提供 `CF_HDROP` 原件与 `CF_UNICODETEXT` 路径（只读路径的程序也能拿到路径）；资源管理器打不开原件时先尝试原路径，再复制到 Downloads 交接副本并把原路径/副本路径/原件都保留在剪贴板。
- **织入快捷键**：`RShift+T` 改为视频时间戳（原 T 文字移到 `RShift+V`），`RShift+C` 为自动识别（剪贴板文字/图片/文件/网址/视频时间，按来源判断）；`RShift+P/S/F/Z` 保持不变。帮助手册同步更新。
- **视频时间戳与上传**：时间戳项现在记录稳定标题（去掉播放时刻避免窗口标题变化失配）、时间 ms、来源播放器 exe 以及从剪贴板/队列找到的视频文件或直链。时间戳项投梭时随本体上传视频文件；接收端把来源改为收到的本地文件。粘贴/打开时间戳时优先找已打开播放器并发送适配的跳转键（VLC 用 Ctrl+T，PotPlayer/MPC/通用播放器 Ctrl+G，mpv 通过启动参数），未打开时用播放器 CLI 起点打开；找不到播放器则默认关联打开后尽力跳转。
- **性能**：主窗口定时器空闲从 33 ms 降为 200 ms（提示/下载等活跃时恢复 33 ms）；队列动画从常驻 45 Hz 改为无动画时 250 ms 并自动恢复帧率；设置页动画结束后 30 ms → 200 ms。独立下载器只在有下载时轮询，完成后停表。实测空闲私有内存约 3 MB、CPU 0%（单核实测低于 5%）。
- **协议/测试**：`Protocol_Capabilities` 增加专用链/系统协议条目；`Protocol_DecodeWrappedLink` 与 `Protocol_Start` 处理 thunder:// 等；打包脚本编译独立 `tools\下载器\main.exe`。已跑：Loom UI 冒烟 PASS；物理自检 **43/43**；H₂O v4 引擎 16 组/中继/UI PASS；新增 `shuttle_video_test`（15 项时间戳/稳定标题/来源去重）与 `protocol_link_test`（7 项专用链解码/能力矩阵）通过；独立下载器 3 MB Range 分段成功，无 Range HTTP 自动 curl 单流回退成功，thunder:// 通过 `loom.exe --download` 唤起工具并下载成功；安装包/便携包 SHA-256 校验通过。

## v3.3.3 更新：保卫你的 H₂O v4（1114 物种 / 分子路线 / 反制与战壕）

- **用户数据接入**：`chemistry_user.txt` 原始提交含 55 个重复物种 id、9 个未登记引用（64 错误）。已生成清理版并补 9 个物种（`H_plus/OH_minus/Cl_minus/NO/NO2/NH4Cl/NH3_H2O/CH4/C2H5OH`）；原始文件未改。生成器 `build_chemistry.js` 从清理版生成 `chemistry.js`：**1114 物种 / 53 条反应 / 44 张常驻卡**。用户原 54 条中移除离子中和 `neutralize`，其余全保留。
- **分子路线**：`hcl_aq` 从 `H_plus+Cl_minus+water` 改成 `HCl 0.80 + water 0.20`；酸碱反应使用 HCl/NaOH/H₂SO₄ 等分子式。44 张原卡位逐张映射到用户数据（`p2o5`→P₄O₁₀）；`eq` 水、气体为 0，非水非气体溶质未填 eq 的按 1；溶液卡带 `solution:true`。
- **商城**：所有 44 张常驻，支持化学式/中文名/元素搜索、分类、价格升降序、仅可负担；商品卡只显示名称/化学式/物态/价格。价格上纯水默认 6 点/0.50 mol；溶液=基础+水费；固体低价。
- **私密、反制、投放时序**：订单默认私密；只有投到对方/中立的投放（经典为进攻方）公开；自投埋藏仅供对手“存在埋藏物质”提示。采购结束后进入反制窗口（默认 20 秒、5 点补给、每轮 1 次、开单 2 点、撤销退费）；响应方可防守/进攻/放弃；窗口结束先结算反制，再结算原在途投放，然后进入对方回合。反制可关闭。
- **资源与浓度**：收入改为 `基础 4 + floor(总水 ×1.5)`；收入基础/系数/上限、初始水量、轮次上限（默认 12）、反制窗口秒数/补给/费用/次数、自投溶液上限可在“房间规则调参”。自投溶液按份数受限；水 eq=0；浓度倍率 sqrt(2/水量) 限制 0.55～1.60，作用于酸/碱/离子/水溶液参与的反应；非离子/放热蒸发不缩放；仍守恒并保留未反应物供下次投放继续。
- **战壕 3×3**：猜拳阶段任一方可开启；己方/中立/对方各三格；只能进攻与己方已占格相邻（含对角）的格；按双方 mol×eq 占比 >55% 占领、45%～55% 空白；水/气体 eq=0；反应产物归属最后触发反应的一方；占领对方全部基础试管或耗尽对方水即胜，轮末先比格数再比水量。eq 全为 0 时保留基地/中立初始归属。
- **日志权限/导出**：日志条目记录回合/操作者/投放/靶格/水量变化/方程式/进度/浓度/蒸发/占领；公开、私密、房主调试三种权限。新增 `viewFor` 按座位裁剪 state：私密订单、试管内非水物种、私密日志和未公开猜拳不出现在挑战者 state。本地 `localStorage` 自动保存 + 恢复；JSON 导出（挑战者只能导出可见视图）。
- **联机安全**：服务器只允许房主广播 state、挑战者上传自己的 action（丢弃冒充其他座位/挑战者 state）。发现并修复 Edge 对较大文本 WebSocket 消息分片后，中继只读取第一分片导致挑战者收到被截断 JSON 的问题：`WsRead` 现合并 continuation 帧再广播。
- **验证**：`tests/check_chemistry_user.js` 清理版 0 错误；`h2o_engine_test.js` 16 组（数据、收入、隐私、反制、浓度、战壕、归属、经典、重置、14 局随机压力）通过；`h2o_net_test.js` 中继/房间元数据/权限拒绝通过；`h2o_ui_test.js` 商城、撤销退费、反制、战壕、390px 响应式、房间列表、本地存档，以及房主页面 + 原始挑战者真实两客户端隐私测试通过。
- **版本**：Loom 3.3.3，H₂O v4；物理工具内容沿用 v3.3.2（42/42 自检）。

## v3.3.2 修复：绳端/弹簧端拖拽确认 + 弹簧压缩双向力

- **为什么还会看到第 4402 行**：报错行 4402 是修复前（v3.3.0/旧包）`pointermove` 监听末尾的 `});`；v3.3.1 起真正的绳端分支已加 `var at=nearestAttach(p,0.6);`（当前约第 4446 行）。如果仍提示 4402，打开的是旧安装目录/旧缓存副本：本版在工具页面标题和左上副标题加了 `v3.3.2`，请用它核对；同时新安装包的 `tools\平衡受力分析器\index.html` 已带修复。
- **弹簧端点**：`spring` 和 `rope`/`rod` 共用 `state.drag.ep`；同一个 `at` 修复覆盖弹簧端点。新增 selftest：合成 `pointerdown/move/up` 拖动弹簧端点，捕获 `window.error`，确认无 `at is not defined` 且端点移动。
- **弹簧双向力**：动力学原式 `k*(L-L0)` 本来就带符号（压缩推、拉伸拉）；静态显示/校验才是问题：`dispForce` 把弹簧当“只能非负”，`L0` 未知时压缩的带符号负弹力会被隐藏箭头并被 `analyzeBody` 判成“绳/弹簧松弛”。修复：
  - `dispForce` 负弹簧力 `flip=true`、显示箭头；
  - `analyzeBody` 只把绳张力负值判松弛；弹簧仅在 k 未知解出负劲度系数时报错；L0 未知的压缩允许；
  - `computeExtremum` 去掉弹簧 ≥0 约束，保留绳张力 ≥0。
- **新增自检**：①拖弹簧端点无 at 未定义；②同一弹簧压缩 vx>0、拉伸 vx<0；③L0 未知的压缩弹簧静态 raw=-9.80 仍 `arrow=true, flip=true`。物理自检 39→**42/42 PASS**。
- 版本 3.3.2；主程序/安装包/H₂O 均与 3.3.1 功能相同，仅物理工具修复与版本标识。

## v3.3.1 修复：平衡受力分析器拖动绳端点报错（历史）

- **现象**：拖动绳端点时浏览器抛出 `Uncaught ReferenceError: at is not defined`（报错位置在 pointermove 监听函数的末尾附近）。自检 38/38 当时未覆盖这条交互，所以没有提前发现。
- **根因**：旧版 pointermove 在 `state.drag.ep` 分支里自己 `var at=nearestAttach(p,0.6)`；上一轮改造“绳端吸附提示/固定约束不可拖动”时把它删了，只保留了 `at` 的引用，而 `at` 只在 `pointerdown` 里声明过。两个事件回调是不同函数作用域，自然未定义。
- **修复**：在 pointermove 的 `state.drag.ep` 分支重新声明 `var at=nearestAttach(p,0.6);`，再用它更新端点 `o[k]` 与 `state.attachHint`；不改动旧版已正确的几何/求解逻辑。
- **以旧版为基准的核对**：把用户指定的旧版 `C:\Users\Administrator\Desktop\平衡受力分析器\index.html` 与当前文件逐段比对（旧 4019 行，当前 5361 行），确认 `at` 是唯一因改造丢失的声明；其余删除/替换都是新增功能的有意改写。没有整文件回退，否则会丢掉已完成的增强。
- **保留并验证的能力**：冲量动力学与顺序弹性碰撞（牛顿摆：入射球停、中间球静、末端弹起）、所有未知量（含绳张力/支持力/摩擦力/弹簧弹力/μ/质量等）可选为驱动、其余未知量绘成多曲线、图像纵轴取 `|值|` 并按中位数限制极端值（防个别极大值把曲线压扁）、负值方向在悬停文本/括号方向中展示、图例可点击显隐、定时外力/质点模式/固定约束/跨滑轮绳长守恒。
- **新增回归**：自检末尾增加“拖绳端点：pointermove 正常吸附/移动，无 at 未定义”（用合成 pointerdown/pointermove/pointerup + window error 捕获）；完整自检从 38 条增至 **39/39 PASS**。`tests\run_all.ps1` 中的物理工具步骤会重新跑这份自检并提取 PASS 数。
- 版本：3.3.1；仅物理工具一处运行期修复与自检补充，不改变 H₂O v2、Loom 界面或联机协议。

## v3.3 本轮：保卫你的 H₂O v2 自由试剂攻防

### 为什么重构
旧的 H₂O 只有 8 张固定试剂卡/9 条反应、公开显示全部方程式提示，流程固定在“猜拳选身份→双方同时出牌→赢家倒管”。本轮把数据、规则引擎、界面、房间网络全部拆开重构，避免继续往旧状态机堆分支：
- `chemistry.js` 只留化学数据：**73 种物质、85 条反应、44 张试剂卡**（旧为 9 条反应/8 张卡）。覆盖酸碱/弱酸弱碱/碳酸盐、金属与酸/水、金属/非金属氧化物水合、过氧化钠/过氧化氢、电石与氢化物水解、过氧化氢分解、两性铝、沉淀、置换、归中、氢气燃烧、气体生成与 4 条无水放热反应。数据引用完整性、剂量、标签由测试自动校验。
- `engine.js` 重写为纯函数式规则引擎（Node 可直接单测）：每回合发物质点 → 自由采购（任意试剂、1–9 份、投放对象/试管）→ 撤销/提交 → 倒计时自动提交（`timeout` 标记）→ 按优先级反复反应到不再变化 → 彩蛋蒸发 → 胜负判定。
- **平等模式**：双方各有 3 管 2.00 mol 水、猜拳定先手、轮流行动、可攻可守；先令对方总水 ≤0.02 mol 胜、自耗尽判负、12 轮后水多者胜。
- **经典攻守**：共用 3 管水；猜拳赢家选身份并先手；进攻方耗尽全部水胜，否则守满 12 轮防守方胜。
- **资源/公开/无提示**：物质点 = 基础 4 + 当前水量×2 取整（未花完累积上限 60），水越多越高；对手只能看到作用于对方的攻击采购（经典模式为进攻方采购），防守/补水采购隐藏；选卡页不再有方程式/条件/描述/推荐，方程式与条件只在结算后的“上一手结果/对局记录”出现。
- **彩蛋**：只有自身不消耗水的放热规则（`heat`）会按 `heat × extent × 0.12` 额外蒸发目标管 H₂O。现有 `Fe₂O₃+2Al`（heat12，0.45 mol Fe₂O₃ 可蒸发 0.648 mol）、`3CuO+2Al`（10）、`2Mg+CO₂`（7）、`Fe+S`（2）。先投铝粉再投氧化铁可埋伏；有水参与的反应即使放热也不触发这条额外蒸发。

### 界面、启动、联机（H₂O v2）
- 整页重写 `index.html` / `style.css` / `app.js`：大厅模式卡与 30/45/60 秒限时、双棋盘/共用棋盘、玻璃试管液面与粒子标签、无提示分类试剂商店、份数步进、投放对象/目标试管、本轮待投放、公开的进攻采购、上一手方程式/条件、日志、结算与“再来一局”。
- 限时在界面上倒计时并显示进度条；房主/本地到点自动调用 `commitTurn(timeout:true)`，客人到点也会提交一次以兜底；新回合重置倒计时。
- 手机/平板响应式：手机 390px、平板 820px 实测无横向溢出，手机三试管仍一排；触控按钮 ≥40px（主要操作）。
- `h2o_server.cpp/.exe`：房间注册表（Room 元数据）新增 `GET /api/rooms`（房间号/模式/限时/人数/状态）、`GET /api/info`（端口与局域网分享地址）；`hello` 增加 `create`（创建/加入区分）、`mode`、`turnSeconds`；满员/已存在/不存在分别返回 `room_full`/`room_exists`/`room_not_found`；客人加入取最小空座位，支持房主离开后新加入者补位；`state` 广播同步模式/限时元数据。
- 新增 `tools\保卫你的H2O\一键启动.cmd`：检测 8787 是否占用 → 未占用时后台启动 `h2o_server.exe` → 打开浏览器；`启动联机服务.cmd` 保留控制台式启动并打印分享地址。页面大厅显示本机局域网分享地址与完整“一键启动/手机平板联机教程”；房间列表支持刷新、加入、创建。
- 文档：重写 `tools\保卫你的H2O\README.md`、`Explanation.txt`、`Function.txt`，补充数据扩展约定（厂商/测试）、联机协议、限制与彩蛋说明；主 README/安装使用同步更新。

### v3.3 验证（最终实际运行）
- 纯规则：`tests\h2o_engine_test.js` **14 groups PASS**；数据 73/85/44 全部引用有效；包含 2 局伏笔→铝热蒸发 0.648 mol、其他 3 条彩蛋、水/非水反应、两种模式胜负、公开采购过滤、物质点、自动提交、20 局随机压力。
- 联机：`tests\h2o_net_test.js` 在真实 `h2o_server.exe` 上验证房间列表 API、创建/加入座位、房间元数据同步、4KB state 大帧、action/state 中继、room_full/room_exists/room_not_found、peer_left。
- 界面：`tests\h2o_ui_test.js` 无头 Edge 真实流程通过（大厅→平等模式猜拳→采购铝粉埋伏→第二轮氧化铁铝热蒸发→公开采购显示→经典攻守→手机 390px/平板 820px 无横向溢出→真实房间列表）；播放无未捕获异常。
- 构建/打包：`packaging\build.ps1 -Clean` 重新编译 `loom.exe`、`h2o_server.exe`、安装外壳；`Loom-Setup-3.3.0.exe` / `Loom-Portable-3.3.0.zip` 进行静默安装/卸载与内容校验。

## v3.2 增补

### 一个作品属于多个分类
- `category.txt` 从“单个类别”升级为**多标签**：可以一行一个类别，也可以用逗号（`,` / `，`）、顿号（`、`）、分号（`;` / `；`）、竖线（`|`）或换行分隔；自动去重、去首尾空白/BOM；空文件/没有有效标签才回退“小工具”。
- 引擎模型从 `ToolEntry.category`（单字符串）改为 `std::vector<std::wstring> categories`；分类标签是每个作品所有标签的并集（内置“全部”固定在最前），每个分类页只显示**包含该标签**的作品；搜索作为额外过滤条件继续叠加；“全部”仍每件只出现一次。
- 标签解析/规范化/成员判断拆成独立可单测模块 `loom_windows/loom_toolmeta.h/.cpp`，不再把规则散在 UI/扫描代码里；`ScanTools`、`RebuildToolList` 只调用 `ParseToolCategories`、`ToolHasCategory`。
- 示例：`tools\保卫你的H2O\category.txt` 现为两行 `小游戏`、`学科工具`——它同时出现在“小游戏”和“学科工具”两个板块，以及“全部”中；其余作品保持各自原分类。

### Dev-C++ 工程与防“屎山”闸门
- 重写 `loom_windows\loom.dev`：原先 `UnitCount=13` 漏掉后来加入的 `loom_hash.cpp/.h`、`loom_protocol.cpp/.h`，且旧 `loom_mitm.h` / `loom_net.h` 错设 `Link=1`；现在列出全部 **19** 个顶层源文件/头文件（含新模块 `loom_toolmeta.cpp/.h`），.cpp 为 `Compile=1, Link=1`，.h 为 `Compile=1, Link=0`，与 Makefile 同步；编译选项同步 `-O2`/`-std=c++14`/Windows 版本宏/UTF-8；链接器补齐 `-lwinhttp` 等；VersionInfo 更新为 3.2.0。
- `Makefile.win`：`LINKOBJ=$(OBJ)` 单一来源，新增 `loom_toolmeta.o`；启用 `-MMD -MP` + `-include $(DEPS)` **自动头文件依赖**，以后改头文件不再靠手写长依赖；`clean` 同时删 `.d`。
- 新增 `tests\check_project.ps1` 一致性闸门：检查 `loom.dev` 的 UnitCount/FileName/Compile/Link 与实际顶层 `.cpp/.h` 完全一致，`Makefile.win` 的 OBJ 与全部 .cpp 一一对应、LINKOBJ=$(OBJ)、启用自动依赖；构建脚本 `packaging\build.ps1` 在编译前先跑它，不一致直接拒绝继续打包。以后新增模块只需把 .cpp/.h 放进 `loom_windows` 并同步两处，测试会兜底。
- 新增 `tests\toolmeta_test.cpp` 覆盖多分隔符、去重、BOM/空白、自定义标签、成员判断等；并入 `tests\run_all.ps1`（现为 7 步）。`loom_windows\README.md` 的文件地图更新了新模块/新测试。

## v3.1 增补

### 接收确认与黑名单
- **超时自动接收**：默认 3 秒；设置 → 传输 → “自动接收倒计时”可改（0–60 秒，0 = 只允许手动确认）。接收请求标题实时显示“N 秒后自动接收”；到期写传输日志 `[自动接收] … 秒倒计时已到` 并放行；仍可按接受/拒绝/关闭/Esc 提前处理。旧版/新版协议共用这一确认界面。
- **黑名单**：设置 → 传输 → “接收文件黑名单”，默认空（不拦截）。支持 `;`、`|`、逗号、换行分隔；不区分大小写；规则支持精确文件名、扩展名（`.exe` / `.bat` / `.tar.gz`）与通配符（`*.tmp`、`secret*`、`?.txt`）。只匹配发送来的文件/图片/压缩包文件名，不影响纯文字、网页、时间内容。
- 双层拦截：弹窗/自动接收之前用序列化的 ClipItem 元数据预检（命中立即回绝并写 `[黑名单拒收]` 日志，不弹确认）；实际 `LOOM_FILE` / `LOOM_FILE2` 文件帧的 name 再检查一次，命中按协议错误中断并清理本次所有接收文件，不会落盘，也不能靠伪造元数据绕过。
- 接收文件仍先落 `%USERPROFILE%\Downloads\Loom`；超时自动接收同样遵守黑名单；不修改发送端文件。

### 窗口体验
- **最小化到任务栏**：设置、工坊、作品页、示例列表、传输日志、下载面板创建时改为 `WS_EX_APPWINDOW`，去掉 `WS_EX_TOOLWINDOW`；最小化后任务栏保留按钮，外部唤起可恢复。悬浮织机、提示、菜单、投梭球等剪贴板组件和投梭全屏保持原有工具窗/置顶形态（不适用）。
- **首次打开无黑边**：修复 `WM_NCCALCSIZE` 在初始 `CreateWindowEx` 的 `wParam=FALSE` 分支——之前返回给了默认处理，客户区比外框小 7px 形成一圈透明/黑色留边；现在两种 wParam 都按外框作为客户区，并在 `CenterPanel` / 各面板首次定位后发 `SWP_FRAMECHANGED` 强制重算。实测设置首次客户区=外框=620×660。
- **缩放不拉伸**：设置与下载面板原来分别按宽、高做非等比 `ScaleTransform`，窗口非等比放大时字与圆角会横向或纵向变形。现在取 `min(宽比, 高比)` 等比缩放并居中，多出来的留白用面板底色铺满；鼠标/控件命中与光标也用同一组变换反算（修复过一版只减偏移未除比例的坐标 bug，由 UI 冒烟测出）。
- **鼠标缩放样式**：沿用 7px 边缘命中带；`WM_SETCURSOR` 在进入按钮/标题拖拽判断前先判断边缘角落，分别设置 `IDC_SIZEWE`、`IDC_SIZENS`、`IDC_SIZENWSE`、`IDC_SIZENESW`，最大化/最小化状态不显示缩放指针。窗口内部 UI 风格保持不变。
- **窗口置顶开关**：设置 → 行为 → “窗口置顶”，默认关闭。只作用于设置、工坊、作品页、示例列表、传输日志、下载面板；作用于 `WS_EX_TOPMOST`/z-order，保存后立即应用（已打开和之后打开的窗口均生效）。悬浮织机、手册、提示词、菜单、拖拽幽灵、投梭全屏、接收/广播提醒保持自身置顶，不被该开关降级。
- 所有可调面板加 `WM_GETMINMAXINFO`：最大化限制在当前显示器工作区、设最小尺寸，并补 `WM_SIZE` 触发分层表面重绘，避免最大化越界或改大后暂时不刷新。设置窗口默认高度 580→660 仅用来容纳新增的接收设置两行，配色/字体/圆角仍沿用原设计，不重做 UI。

### 性能继续优化
- **去掉重复重绘**：`RefreshQueueUI` 现在只负责 `DetectQueueChange → LayoutQueueWindow`（后者末尾已经 `UpdateQueueSurface`），删掉紧接着的 `InvalidateRect(g_queueWnd)` + 第二次 `UpdateQueueSurface`；`BeginRemoveAnim` 同样去掉已经由 `LayoutQueueWindow` 完成的二次更新；Queue/Menu/Ball/Ghost 的 `WM_PAINT` 不再重复重建已经由 `UpdateLayeredWindow` 直接更新的分层表面（未变化时不再多画一帧）。
- **分层表面逐像素循环加速**：`ULW_End` / `ULW_EndSoft` 只对四角 `r×r` 区域计算 `RoundCov` 抗锯齿（浮点/开方/取绝对值），直边与中间像素直接使用常数 alpha，省掉投梭/织机（64×736）和面板（660×396 等）每帧占绝大多数像素的浮点计算；圆角外观保持相同。
- 第二轮没有改变任何可见尺寸/布局风格（除设置窗为容纳新控件加高 80px）；仍保留可调 fps/粒子数等低配选项。未在真实低配硬件做帧时间基准，改进来自已定位的重复调用与逐像素热点。

### 工坊分类与目录整理
- 工坊窗口搜索栏下方新增动态分类标签（“全部”+ 自动识别到的分类）。每个作品目录下放一个 `category.txt` 文本文件（UTF-8 即可，可带 BOM；也支持 UTF-16）：里面写分类名，例如“学科工具”“小游戏”“小工具”；写入未内置的新词会动态生成新板块，不需要改 C++。缺省目录若无该文件则归“小工具”。
- 现有分类：**学科工具** = 平衡受力分析器、解析几何绘制器；**小游戏** = 保卫你的H₂O；**小工具** = 内置分段下载器、自动执行器、软件打包器。列表可同时叠加搜索关键字和分类过滤；分类切换后重新计算显示数量/滚动。
- 素材独立：原 `loom_windows/assets`、根目录 `assets/raw` 与 `loom_windows/loom_captures` 合并整理到根目录 **`素材图片/界面素材`**、**`素材图片/原始素材`** 与 **`素材图片/截图存档`**，附带说明 README。这些展示/剪辑用图不再放进运行目录或安装包；工坊作品自己的简介图仍留在各 `tools/<工具>/` 内。
- 根目录结构：`release/`（最终安装包/便携包/校验）、`packaging/`（构建、打包、安装外壳）、`tests/`（测试）、`docs/`（安装与变更文档）、`素材图片/`（剪辑/设计图）、`_baseline_src/`（本轮前备份，不打包）；`loom_windows/` 仍只放主程序源码、运行数据与工坊作品。

## 1. 性能与传输协议

### 1.1 性能
- 主窗口定时器从 16 ms 调到 33 ms；投梭格子动画改由织机自己的 `fps` 定时器驱动，去掉主定时器与格子定时器每帧重复重绘 `UpdateLayeredSurface` 的路径。
- 工坊窗口淡入完成后停止定时器；作品页淡入/滚动到位后停止 33 ms 定时重绘，滚动和切换页签时再唤醒。
- 投梭界面改用离屏位图一次性 `BitBlt`，鼠标移动只在悬停卡片变化（或框选/拖动）时请求重绘；主机发现每 1.5 秒先比较内容，未变化不再整屏重绘。
- 未在具体低配机型上做微基准；已去除明显的空转重绘路径，并保留可调 `fps`（设置 → 动画）。

### 1.2 传输协议 2.0
- 新握手：`LOOM2|ASK|<meta-len>|<meta>`。接收端接受后回 `LOOM2|OK\n`，拒绝/忙回 `LOOM2|NO\n`。
- 新文件帧：`LOOM_FILE2|<role>|<name-len>|<size>|<name><bytes>LOOM_FHASH2|<sha256>|`；结束 `LOOM_END2|`；接收端全部校验通过后回 `LOOM2|VERIFIED\n`，否则 `LOOM2|BADHASH\n`。
- **兼容**：新版发端先尝试 2.0；旧端看到未知握手会断开，新端自动重连并发送旧 `LOOM_ASK`→`LOOM_FILE`→`LOOM_END`。旧端不受影响；旧端发来的内容新版照常接收但不要求哈希。新端收到 `LOOM2|NO` 视为对方拒绝，不再误回退重发。
- 哈希实现独立在 `loom_hash.cpp/h`，标准向量与 1,000,000 字节流式向量通过测试；传输时边读边算、边收边算，不需要把大文件读入内存两遍。
- **校验失败清理**：2.0 任一文件摘要不符、协议错误、提前断开，会关闭并删除当前文件以及本次已收到的所有前序文件；旧版路径的错误也会清掉已完成的本次文件。发送端等待 `LOOM2|VERIFIED`，失败/无确认会标记失败而不是假成功。
- **莫名 `.bin`**：`ReceiveFileOpen` 不再为空文件名/清理后为空的名字编造 `loom_file.bin`；2.0 明确要求 1..300 字节的非空文件名，否则拒绝并清理。校验失败不会再留半个文件。
- 记录：`Warp::XferLog` 对 2.0 成功项追加 `v2.0 SHA-256 校验通过`；传输日志窗/进度条读 `RShift+L`。

### 1.3 多选与投梭界面
- 修复“多选队列内容再按 I 只发第一个”：`I` 收集所有多选格子，`Enter` 发送所选 **所有内容格 × 所有目标主机**；`Warp::SendSelectionToPeersAsync` 按内容×目标顺序发送并给出总进度。
- 主机多选：`Ctrl` 加选、空白框选、投梭球切换多选。新增 `Ctrl+A` 全选（低级键盘钩子 + 网格 `WM_KEYDOWN` 两处），底部提示同步更新。
- 布局由固定 3 列、244×116 卡片、居中固定位置改为按显示器完整矩形全屏；1–6 列自适应、卡片宽度均分可用宽度、行虚拟化。主机超出可见行时显示可拖动滚动条，并支持鼠标滚轮、`PgUp/PgDn/↑/↓` 和滚动条箭头区点击。
- “只有前一些、无法滑动”的三个根因对应处理：固定 3 列 → 自适应列；固定不滚动 → 行滚动 + 滚动条/滚轮/键盘；WS_EX_LAYERED 默认工作区大小 → 按当前鼠标所在显示器的 `rcMonitor` 全屏。
- 鼠标移动闪烁：不再每次 `WM_MOUSEMOVE` 都 `InvalidateRect` 整屏；仅在悬停主机变化/框选/拖动滚动条时重绘，并用内存位图双缓冲。

## 2. 显示与界面

- **字号**：此前 `Settings.fontSize` 虽然存在但只在 `EnsureFonts()`（原生控件字体）使用，GDI+ 自绘文字全部走 `UiFont()`，并且设置页没有入口。现在：
  - `UiFont()` 统一按 `g_set.fontSize / 13` 缩放并缓存实际尺寸；
  - 默认值 16（旧默认 13，通过 INI `uiRev<2` 一次性迁移，避免老配置继续过小）；
  - 设置 → 外观新增“界面字号”步进/直接输入，范围 10–24；调节时 `RefreshFontPreviews()` 清空 GDI+ 字体缓存、重建、立刻重绘织机/球/提示/设置窗；取消恢复打开前快照，保存写入 `loom.ini`；
  - `UiText` 给出文本行高修正，避免大字号被过小的固定高度行框截断。
- **投梭画面闪烁**：见 1.3 的双缓冲与按变化重绘。
- **拖放到第 N 格**：`OnCellDropFiles/Text` 不再 `PushFront` 到 0，改用 `QueueInsertAtPoint` 按屏幕坐标命中格子 → `Shuttle::InsertAt` → 一次性 `g_pendingInsertSlot` 标记并在 `DetectQueueChange` 消费，新内容到达动画/光晕落在实际所在格，后续内容后移；插入后窗口自动滚动到该格。
- **鼠标排序的“织入”动画错位**：`ReorderCommit` 期间 `DetectQueueChange` 不再同时触发“新到内容”动画；排序只保留原来的位移滑动动画。
- 内容指纹从“前 4 个 label”改为全部项 + 种类/文本/路径，修复满队列内容替换检测不到的问题。
- **窗口**：设置、工坊、作品页、示例列表、传输日志、下载面板加 `WS_THICKFRAME | WS_MINIMIZEBOX | WS_MAXIMIZEBOX`；`WM_NCCALCSIZE` 去掉系统非客户区，`WM_NCHITTEST`/边缘命中支持四边四角鼠标调整大小；顶部右侧自绘最小化“—”、最大化/还原“□”和关闭“×”，并处理最小化后重新打开的还原。
- 修复加入可变窗口后 `UpdateLayeredWindow` 的尺寸反馈循环：位图按窗口外框尺寸，内容区域以客户区大小缩放/偏移，窗口尺寸稳定且不裁切。
- 重命名“动态多函数绘制” → **解析几何绘制器**（目录、网页 `<title>`、`<h1>`、相关说明）；旧目录不再保留副本。

## 3. 物理工具（平衡受力分析器）

此前仓库中的物理工具已经包含一轮未验证的改动（轻杆长度常量、质点模式开关、开关默认开、未知量驱动、负值绝对值曲线等），本轮逐项核对并补上仍然不成立的部分：

- **绳的真实约束**：
  - `ropeGeom` 现在明确返回 `taut / slack / detached / free / broken`；
  - 路径长度超过指定 `L0 + tol` 时判 **detached（已脱落）**，而不是旧逻辑的“仍按绷直处理”；
  - 松弛、脱落、断裂的绳不向平衡方程加入张力；未指定长度的理想绳标为 `free`，仍由平衡方程解张力，并允许其在解出负张力时改判松弛重解；
  - 约束面板/图例区分“自由端（可收放）”与松弛/脱落；
  - 自检同步改为真实验收：松弛不进入方程、超过 L0 脱落不进入方程、自由端仍可求张力。
- **所有未知量均可作为驱动**：`driverOptions()` 在坐标/角度/外力/质量/摩擦/绳长/杆长/劲度等专有驱动之外，再从已求解方程（含历史列缓存）追加一切其余未知列：绳张力、支持力、摩擦力、杆轴力/固定端分力、待定 μ、g 等。作为横轴扫描时，引擎把该列临时列为已知，其余未知量（包括所有力）继续采样成多曲线。`clearScene` 清空对应缓存。
- 原有图表的 `|值|` 纵轴 + 括号方向显示、带方向的数值悬停、图例隐藏、受力箭头始终显示（平衡/不平衡/动力学）等保留并由自检覆盖。
- 自检由 34 条增加到 **38 条**，全部通过（包含全部示例加载、牛顿摆末端弹出/中间静止/入射停下、杆长恒定、天花板不动、定时外力、质点模式、Ctrl+A、跨滑轮绳长守恒等）。

## 4. 保卫你的 H₂O（新工坊作品）

新增 `tools\保卫你的H2O\`，详见该目录 `README.md` 与游戏内说明：

- 数据层 `chemistry.js` 与规则引擎 `engine.js`、界面/联机 `app.js` 分离；新增试剂/方程式只改数据文件。
- 9 条反应规则（带优先级、离子方程式、完整化学方程式、条件），8 张试剂卡（进攻 4 / 防守 4），每张卡标明每轮摩尔剂量与方程式。
- 三支共享试管，初始各 2.00 mol H₂O，共 6.00 mol；H₂O 总量 ≤ 0.02 mol 进攻方立即胜，否则守满 8 轮防守方胜。
- 流程：猜拳（平局不耗轮次）→ 胜者选进攻/防守 → 双方各选试剂与目标管锁定 → 同时加入并反复结算反应 → 本轮赢家可选一次倒管（全部内容物转移并继续反应）或跳过 → 下一轮。
- 溶液试剂卡带固定溶剂水（稀盐酸/稀硫酸 +0.15 mol，碳酸钠溶液 +0.20 mol，蒸馏水 +0.60 mol）；酸拦截钠/氧化物，碳酸钠消耗 SO₃ 生成的酸，数值经过示例计算并附平衡说明。
- 界面：三支动态液面试管、pH 风格颜色、各粒子 mol 列表、试剂卡方程式与条件、本轮反应记录、对局日志、方程式手册；窄屏自适应，无外部 CDN。
- 联机：`h2o_server.cpp` 编译为 `h2o_server.exe`，同时提供静态页面 HTTP 和 `/ws` WebSocket 房间中继（SHA-1/Base64 RFC6455 握手、掩码帧、4KB+ 帧、房间满拒绝、掉线通知）。房主权威同步整局 state，挑战者只发 action；先入房者为座位 1。先运行服务器、房主和客人输入同一房间号即可；公网需要主机端口可达（转发/云服务器/组网）。
- 测试：规则引擎 9 组测试（含完整回合数值断言与 25 局随机合法动作压力测试）、无头 Edge CDP 的完整 UI 点击流程、与真实 `h2o_server.exe` 的两个 WebSocket 客户端中继测试（含 4KB 大帧/离开通知）全部通过。

## 5. 下载多协议与稳定性

- 新增 `loom_protocol.cpp/h`：`DlStartFromEdit` 把非 HTTP(S) 或 `.torrent`/magnet 链接交给协议调度器；HTTP(S) 继续走内置 MITM Range 引擎，原有暂停/取消/直连回退逻辑保持不变。
- 常见协议不是从零重写：
  - FTP/FTPS、SFTP/SCP、TFTP、WebDAV、tus：优先 aria2c（多连接）或系统 curl（`--retry 5 --continue-at -`）；TFTP 可回退系统 `tftp.exe`；
  - SMB/CIFS、NFS：`smb://`/`nfs://` → UNC/Windows NFS 路径，用 `CopyFileEx`（带进度回调、目标重名自动编号）；
  - rsync：检测 `rsync.exe --partial --progress`；
  - BitTorrent：检测 `aria2c.exe` 处理 magnet/.torrent；
  - S3/对象存储：`aws s3 cp` 或 `rclone copyurl`；
  - FASP/Aspera：仅检测 IBM 专有 `ascp.exe`（或 `LOOM_ASCP_PATH`）时调用 `--mode=recv -QT -k 1 -l 1G`，未安装时给明原因，不伪造支持。
- 外部引擎从 `PATH`、程序目录、程序目录 `bin\` 查找；下载落 `%USERPROFILE%\Downloads\Loom`（同名加序号），失败日志尾部（最多 500 字）进入传输日志；成功/失败通过 `WM_LOOM_PROTOCOL_DONE/FAILED` 更新织机进度。
- 边界：未随包分发任何第三方下载器；对应协议需要本机已有后端。FASP 的授权/密钥、S3 的凭据、SFTP 的 SSH 配置由各自工具配置决定；“企业级”是指能力矩阵可检查、后端成熟、重名/进度/失败可观察和自动回退，不代表在未安装后端的机器上凭空可用。

## 6. 项目结构与安装包

- 根目录新增 `packaging/`（统一构建 `build.ps1`、打包 `package.ps1`、`installer/` 自解压外壳源码与 stub）、`tests/`（各回归脚本 + 测试入口）、`docs/`（安装使用、变更说明）；`一键打包.cmd`/`一键打包.ps1` 保留为入口，内部调用新脚本。
- `packaging/package.ps1` 产出干净 `build/stage/Loom`（不带用户 `data/cache`、下载历史、运行日志、`.o` 等）→ `Loom-Portable-3.2.0.zip` → 把 zip 追加到 `loom_installer_stub.exe` 后加 8 字节长度和 `LOOMSET1` 标记 → `Loom-Setup-3.2.0.exe`，写 SHA256 与 manifest；同步一份到旧 `loom_windows/release`。
- 安装外壳是纯 Win32 单文件 GUI：可选目录，内嵌 PowerShell 脚本执行 `Expand-Archive`、桌面/开始菜单快捷方式、H₂O 联机服务快捷方式、HKCU 卸载登记（含 `uninstall.ps1`）；支持 `/S` 静默安装。不依赖第三方安装器工具链。
- 旧的 `loom_windows/release` 和 `dev/` 历史材料保留未删；打包只在 `_baseline_src` 有只读备份，不在运行包内。

## 6.1 实际验证记录（本机）

- `tests\run_all.ps1`：**ALL TESTS PASS**，包括 SHA-256 标准向量与 1,000,000 字节流式向量、H₂O 规则引擎 9 组测试（含 25 局随机压力）、真实 `h2o_server.exe` 的 WebSocket 房间/大帧/离开通知测试、无头 Edge CDP 的 H₂O 一整回合点击流程（猜拳→选身份→双方选牌→同时结算→倒管→进入下一轮）、物理工具 `#selftest` **38/38**。
- `tests\loom_ui_smoke.ps1`（Win32 窗口消息驱动，不注入全局键鼠）对打包暂存目录的 `loom.exe`：**LOOM UI SMOKE PASS**——设置初始 620×580、调到 760×640 后多次重绘不漂移；点字号 + 只预览不写盘；保存后 `loom.ini` 为 `fontSize=17`、`uiRev=2`；再点 + 两次后取消不写盘且保持 17；□ 最大化、再次 □ 还原、— 最小化、外部唤起恢复全部通过。靠测试发现并修掉了设置页脚“恢复默认”和“取消”命中区域重叠、以及分层窗口用客户区尺寸导致的可变窗口反馈问题。
- 另用测试构建（`-DLOOM_TEST_HARNESS`，不进入交付 exe）验证投梭界面：窗口矩形等于 **1920×1080** 显示器全矩形；60 个模拟主机时自适应为 **6 列 × 6 可见行**，36 张可见卡，可向下滚动 4 行；滚轮 -120 依次 0→1→2，+120 回 1；`Ctrl+A` 消息处理后选中主机数 0→60；交互后进程保持存活。
- 安装包冒烟：`Loom-Setup-3.2.0.exe /S /NoShell /DIR=<临时目录>` 退出码 0，释放 86 个文件（含 `loom.exe`、`h2o_server.exe`、物理/几何/游戏页面和 `uninstall.ps1`），临时 zip 载荷自动删除；随后运行 `uninstall.ps1` 退出码 0、安装目录被清除。测试用 `/NoShell` 避免影响本机已有快捷方式/卸载项；默认双击安装仍按文档创建快捷方式与卸载登记。

### v3.2 增补验证（本机实际运行）

- `packaging\build.ps1 -Clean`：构建前 `PROJECT CHECK PASS: 19 files in loom.dev, 10 objects in Makefile.win`；主程序、H₂O 中继、安装外壳全部重编译通过，`loom_toolmeta.o` 已参与链接，生成 10 个 `.d` 依赖文件（说明 `-MMD -MP` 自动依赖生效）。
- `tests\run_all.ps1` 现为 7 步且 **ALL TESTS PASS**：新增 `tests\check_project.ps1` 通过；新增 `toolmeta_test` **10 passed, 0 failed**（多分隔符、去重、BOM/空白、自定义标签、成员判断）；SHA/H₂O 规则/中继/UI/物理自检保持通过。
- 测试构建真实运行目录（默认 6 件作品、`category.txt` 已更新）逐标签点击验证：`全部` 6 件；`小游戏` 1 件；`学科工具` 3 件（平衡受力分析器、解析几何绘制器、**保卫你的H₂O**）；`小工具` 3 件（内置分段下载器、自动执行器、软件打包器）。分类条目之和为 1+3+3=7 > 作品总数 6，证明 H₂O 一个作品同时出现在两个类别，且“全部”仍只显示它一次。点击各标签后切回“全部”恢复 6 件、无重复。
- `tests\loom_ui_smoke.ps1` 对 v3.2 暂存 exe：**LOOM UI SMOKE PASS**（v3.1 的窗口/字号/倒计时/黑名单/置顶/缩放等回归保持通过）。
- 安装包静默 `/S /NoShell` 释放及卸载清理通过；运行包不含 `assets`、`素材图片` 与个人 `loom.ini`，包含 6 个作品 `category.txt`。

### v3.1 增补验证（历史）

- `tests\loom_ui_smoke.ps1`（更新为对 v3.1 测试构建/暂存 exe 运行）：**LOOM UI SMOKE PASS**。覆盖初始 620×660 且客户区=外框（无黑边）；`WS_EX_APPWINDOW` 已设、无 `WS_EX_TOOLWINDOW`、默认无 `WS_EX_TOPMOST`；调整到非等比 760×720 后外框/客户区稳定且等比映射的保存按钮可点；字号 + 只预览不写盘、保存写 `fontSize=17`、再 +2 取消保持 17；传输页自动接收 +1 保存 `autoAcceptSec=4`、在输入框逐字符键入 `*.tmp` 保存 `recvBlacklist=*.tmp`；行为页打开“窗口置顶”保存 `alwaysOnTop=1`，重开设置带 `WS_EX_TOPMOST`，关闭并保存后清除；□ 最大化/还原、— 最小化/恢复均通过。
- 测试构建（`-DLOOM_TEST_HARNESS`，不进入交付 exe）的 `LOOM_TEST_ASK=accept`：通过真实的 `WM_LOOM_ASK` 消息进入接收弹窗，默认配置下 **3078 ms** 后 `result=1` 自动接收、弹窗隐藏；`LOOM_TEST_ASK=black` 且黑名单 `*.tmp` 时 `secret.tmp` 立即 `result=0`（0 ms、无弹窗），说明元数据黑名单在自动接收前拦截。
- `tests\blacklist_test.cpp`（与 `loom_warp.o/loom_shuttle.o/loom_hash.o` 链接运行）：**19 passed, 0 failed**，覆盖大小写、目录前缀只取文件名、`.EXE` 扩展名、`secret*`、`*.tar.gz`、`?.txt`、中文 `报告.pdf`、多分隔符（`;、；、,、|`、换行）以及清空后全部放行。
- 测试构建的工坊分类（`LOOM_TEST_OPEN_TOOLS=1`，在真实运行目录带六个 `category.txt`）：共 4 个动态标签（全部 + 3 类），总计 6 件；点击“小游戏”显示 1 件、点击“小工具”显示 3 件、点击“学科工具”显示 2 件、回到“全部”显示 6 件，滚动/列表布局随分类切换重算。
- 本轮同时保留 `tests\run_all.ps1` 的 v3.0 回归：SHA-256、H₂O 规则/UI/中继、受力分析器 38/38 重新跑通。

## 7. 未做/未在本轮验证的内容

- 未在真实低配电脑上做帧率/CPU 基准；只有代码层的空转/重复重绘修正。
- 多协议后端中，除 curl/系统自带组件外没有内置下载器二进制；FASP、S3、SFTP、BitTorrent 等需要用户安装并在对应工具里配置凭据。
- 传输 2.0 的哈希/兼容路径通过了代码审查与独立 SHA-256/中继测试，但本轮没有在两台真实电脑或真实旧版 exe 上做端到端互传（旧版 exe 语义按基线源码核对）。
- 物理工具自检在 headless Edge 通过；未覆盖所有高中题型，也没有做长时间数值稳定性验证。
- H₂O 的化学规则是游戏化简化模型：完全反应、强电解质完全电离、H₂/CO₂ 视为逸出、不模拟体积/活度/温度；条件标签只作展示。公网联机要求主机端口可达，不内置 NAT 穿透。
