# Loom 工具存储库

隶属 `tuboshu5418/loom-update` 的共享工具索引（最新版模型）。客户端读取 `manifest.json`（与 `index.json` 相同），逐工具按 `zip_sha256` 校验后解压到 `tools/<dir>`。

工坊下载只使用这份最新清单；旧 `tools.json` 与随包 `tools/manifest.json` 都不是下载回退列表。
发布小工具新版本时只需更新本目录的 `tools/<id>.zip` 与 `index.json` / `manifest.json`，不需要重发 Loom 安装包。
Cloudflare Pages 单文件上限约 25MiB：更大的工具（当前 `link-parser` 约 60MB）的 `url` 指向同仓库 `loom-update` 的 Release 资产，客户端以清单中的 `url` 为准。
工具只支持当前包（默认/全量）类别的由清单中的 `package` 字段表达。

反馈提交使用独立的反馈凭据文件（仅可写反馈仓库），不要放入发布凭据。
