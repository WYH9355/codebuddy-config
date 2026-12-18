# codebuddy-config

个人 **CodeBuddy / WorkBuddy** 规则、Skill 与 MCP 配置的备份仓库，用于换机后恢复。

## 内容

| 路径 | 说明 | 恢复位置 |
| --- | --- | --- |
| `rules/token-and-verify-discipline.mdc` | 省 token 与验证纪律（用户级、alwaysApply） | `%USERPROFILE%\.codebuddy\rules\` |
| `rules/falsification-review.mdc` | 证伪式代码审查规则 | `%USERPROFILE%\.codebuddy\rules\` |
| `skills/caveman/` | 输出预算模式（`/caveman` 触发） | `.codebuddy\skills\`、`.workbuddy\skills\` |
| `skills/code-review/` | 代码审查 skill | `.codebuddy\skills\`、`.workbuddy\skills\` |
| `skills/task-contract/` | 任务契约 skill | `.codebuddy\skills\`、`.workbuddy\skills\` |
| `CODEBUDDY.md` | 全局用户说明（fastsh 使用规则等） | `%USERPROFILE%\.codebuddy\CODEBUDDY.md` |
| `mcp.example.json` | MCP 配置模板（`<FASTSH_EXE>` 为占位符） | `%USERPROFILE%\.codebuddy\mcp.json`、`%USERPROFILE%\.workbuddy\mcp.json` |

不包含：`settings.json`、`codebuddy.db`、`logs/`、`projects/`、会话记录、任何 API Key 或 Token。本机 `mcp.json` 已在 `.gitignore` 中忽略，不入库。

> CodeBuddy 与 WorkBuddy 的用户级 Skill/MCP 目录不同：CodeBuddy（及 WorkBuddy Code IDE/CLI 兼容层）使用 `%USERPROFILE%\.codebuddy\`，WorkBuddy 桌面端使用 `%USERPROFILE%\.workbuddy\`（如 `~/.workbuddy/skills/`、`~/.workbuddy/mcp.json`）。项目级 `.codebuddy/rules/`、`.codebuddy/skills/`、`.codebuddy/CODEBUDDY.md` 两种工具均兼容。

## 同名项合并更新（重要）

目标机已经存在**同名**的 SKILL、规则文件或 MCP 条目时，**不要直接整文件覆盖**，必须做合并更新：

| 类型 | 合并规则 |
| --- | --- |
| SKILL（`skills/<name>/`） | 同名目录逐文件合并：更新仓库中已有文件，保留目标机独有的脚本、参考资料和配置，不删除额外文件 |
| 规则（`rules/*.mdc`） | 同名规则先比较差异，把新增/变更段落并入目标文件；保留目标机原有规则、`description`、`alwaysApply`、`enabled` 等 frontmatter 与本机专用条目 |
| MCP（`mcpServers`） | 按服务器名逐 key 合并：只新增或更新仓库模板中的条目，保留目标机独有的 MCP 条目、env、Token 和审批状态，不整文件替换 |
| `CODEBUDDY.md` | 同名文件按段落合并，保留目标机专有说明，只并入仓库中新增或修改的段落 |

合并前先备份原文件；遇到无法自动判断的冲突，先列出差异让用户确认，再写入。首次安装（目标机无同名项）可直接复制。

## 新机恢复

### 首次安装（目标机没有同名规则 / SKILL / MCP）

在 PowerShell 中执行：

```powershell
$repo = Join-Path $env:TEMP "codebuddy-config"
git clone https://github.com/WYH9355/codebuddy-config.git $repo
$cb = Join-Path $env:USERPROFILE ".codebuddy"
$wb = Join-Path $env:USERPROFILE ".workbuddy"
New-Item -ItemType Directory -Force -Path "$cb\rules", "$cb\skills", "$wb\skills" | Out-Null
Copy-Item "$repo\rules\*" "$cb\rules\" -Recurse -Force
Copy-Item "$repo\skills\*" "$cb\skills\" -Recurse -Force
Copy-Item "$repo\skills\*" "$wb\skills\" -Recurse -Force
Copy-Item "$repo\CODEBUDDY.md" "$cb\CODEBUDDY.md" -Force
$fastsh = Join-Path $env:LOCALAPPDATA "fastsh\fastsh.exe"
$mcp = Get-Content "$repo\mcp.example.json" -Raw
if (Test-Path $fastsh) {
  $mcp = $mcp.Replace("<FASTSH_EXE>", $fastsh.Replace("\", "\\"))
  $utf8 = New-Object System.Text.UTF8Encoding($false)
  [System.IO.File]::WriteAllText("$cb\mcp.json", $mcp, $utf8)
  if (Test-Path $wb) { [System.IO.File]::WriteAllText("$wb\mcp.json", $mcp, $utf8) }
} else {
  Write-Host "未找到 $fastsh；跳过生成 mcp.json，需要时按模板手动添加"
}
```

如果目标机已有同名规则、SKILL 或 MCP 条目，**不要执行上面的覆盖复制**；先按「同名项合并更新」逐项合并，或使用下面的提示词让 AI 完成。

### 交给 CodeBuddy / WorkBuddy 的提示词

也可以把下面这段直接发给新机的 CodeBuddy 或 WorkBuddy 会话：

```text
克隆 https://github.com/WYH9355/codebuddy-config 到临时目录，按以下方式恢复配置，适用于 CodeBuddy 与 WorkBuddy：
1. 先检查目标机 %USERPROFILE%\.codebuddy 与 %USERPROFILE%\.workbuddy 下已有的规则、SKILL 和 MCP 条目。
2. 同名项必须做合并更新，不要直接整文件覆盖：SKILL 同名目录逐文件合并并保留本机独有文件；同名规则先比对差异再并入新增段落，保留本机原有 frontmatter 与条目；MCP 按 mcpServers 的服务器名逐 key 合并，保留本机独有条目与凭据；CODEBUDDY.md 按段落合并并保留本机专有说明。冲突无法判断时先列出差异让我确认。
3. 规则复制到 ~/.codebuddy/rules/；SKILL 复制到 ~/.codebuddy/skills/ 和 ~/.workbuddy/skills/；CODEBUDDY.md 合并到 ~/.codebuddy/CODEBUDDY.md。
4. 参考 mcp.example.json，把 fastsh 条目合并到 ~/.codebuddy/mcp.json 和 ~/.workbuddy/mcp.json（仅当目录存在），command 改为本机 fastsh.exe 实际路径（默认 %LOCALAPPDATA%\fastsh\fastsh.exe）；未安装 fastsh 则不要添加该条目。
5. 完成后列出新增/合并/跳过的文件清单，并提醒我新建会话后生效。
```

恢复后：

1. 按实际安装路径确认 `%USERPROFILE%\.codebuddy\mcp.json` 与 `%USERPROFILE%\.workbuddy\mcp.json` 里的 `fastsh.exe` 路径（没有 fastsh 就删除该 MCP 条目）。
2. 安装 fastsh（若需要）：`CODEBUDDY.md` 中记录的命令依赖 `fastsh.exe`。
3. **新建会话**后规则与 skill 生效；`caveman` 需输入 `/caveman` 触发。

## 更新本仓库

原机修改 `~/.codebuddy` 或 `~/.workbuddy` 下对应文件后，同步到本仓库并提交（`$repo` 按实际克隆位置修改）：

```powershell
$repo = Join-Path $env:USERPROFILE "codebuddy-config"
Copy-Item "$env:USERPROFILE\.codebuddy\rules\*.mdc" "$repo\rules\" -Force
Copy-Item "$env:USERPROFILE\.codebuddy\skills\*" "$repo\skills\" -Recurse -Force
Copy-Item "$env:USERPROFILE\.codebuddy\CODEBUDDY.md" "$repo\CODEBUDDY.md" -Force
git -C $repo add -A
git -C $repo diff --cached --stat
git -C $repo commit -m "update config"
git -C $repo push
```

注意：

- `mcp.json` 含本机绝对路径，已被 `.gitignore` 忽略，不会提交；公共 MCP 模板请手动更新 `mcp.example.json`，不要写入个人路径或 Token。
- `skills\*` 会带上各 skill 目录下的 `_skillhub_meta.json` 等市场元数据，提交前可用 `git status` 检查并按需排除。
- WorkBuddy 独有的 skill 如需入库，先复制到仓库 `skills/` 再提交。
