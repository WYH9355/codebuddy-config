# fastsh 使用规则（Windows / CodeBuddy & WorkBuddy）

本机仅 Windows PowerShell 5.1（无 `pwsh`）；fastsh 已装 1.5.0，默认路径 `%LOCALAPPDATA%\fastsh\fastsh.exe`（PowerShell 中为 `"$env:LOCALAPPDATA\fastsh\fastsh.exe"`），MCP 亦已配置。本规则对 CodeBuddy 与 WorkBuddy 通用（用户级配置分别位于 `%USERPROFILE%\.codebuddy` 与 `%USERPROFILE%\.workbuddy`）。

## 强制
- 除 Read/Edit/Write 文件内容外，本地命令一律先走 fastsh：查找、rg/grep、ls/fd、读取日志/JSON、git、构建、测试、node/python、curl/fetch。
- 不用原生 Bash；不用 Grep/Glob 工具（fastsh 内置 `rg`/`fd`/`outline`/`slice`/`jq`）。
- 一轮内多个独立命令合并进一次 `fastsh.exe batch` 或 MCP `run_batch`；依赖步骤用 `jobs`/`after`（`$OUT_prev`/`$FILE_prev`）。逐项核对各命令输出与退出码。
- fastsh 的 POSIX 解析器是子集：不支持 `if/for/while/case`、shell 函数和 PowerShell cmdlet（如 `Get-ChildItem`/`Select-Object`）。
- 原生 PowerShell 工具只用于调用 `fastsh.exe` 本身，以及回退场景（parse error / unsupported flag / 交互式或常驻进程 / PowerShell cmdlet 语法）；回退时必须在回复说明具体 fastsh 报错。

## 调用
- 单条：`& "$env:LOCALAPPDATA\fastsh\fastsh.exe" run --cwd "<绝对工作目录>" --quiet -- "<命令>"`
- 批量：`& "$env:LOCALAPPDATA\fastsh\fastsh.exe" batch --cwd "<绝对工作目录>" "<命令1>" "<命令2>" ...`（或 `batch --stdin` 读 JSON 数组）
- MCP 只有 `run`/`run_batch`/`session`；背景服务用 `session(action="start", wait_for="READY"|"port:3000")` 再 `read`/`write`/`kill`。
- 细节以 `fastsh.exe --help`、`run --help`、`batch --help` 实际输出为准，不猜 flag。
- 1.5.0 无顶层 `fetch`/`websearch` 子命令；规则已装好，无需再跑 `install --with-rules`。

## 抓网页
- `fastsh.exe run --cwd "<绝对工作目录>" --quiet -- "fetch <url>"`（`fetch` 是 run 的内建命令，不是 `fastsh.exe fetch`）。
- 网页缓存 1 小时，可续查 `--query`/`--find`/`--section`/`--lines A-B`；`--max-chars 0` 输出完整 distilled markdown，`--raw` 输出原始响应。
- 抓取失败时先查 `C:\Windows\System32\drivers\etc\hosts` 是否残留旧 GitHub 映射；2026-12-18 已注释 `github.com` 等 3 条旧记录，抓取恢复正常。

## 其他
- 需要 Git Bash 时显式说明；PowerShell 与 Bash 不混用。
- 业务失败不自动重跑；保留审批与沙箱，不设置 `dangerouslyDisableSandbox`、不请求提权。
- `fastsh.exe` 未签名，首次运行可能触发 SmartScreen。
