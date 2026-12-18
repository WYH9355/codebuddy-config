# codebuddy-config

个人 CodeBuddy 规则、Skill 与 MCP 配置的备份仓库，用于换机后一键恢复。

## 内容

| 路径 | 说明 |
| --- | --- |
| `rules/token-and-verify-discipline.mdc` | 省 token 与验证纪律（用户级、alwaysApply） |
| `rules/falsification-review.mdc` | 证伪式代码审查规则 |
| `skills/caveman/` | 输出预算模式（`/caveman` 触发） |
| `skills/code-review/` | 代码审查 skill |
| `skills/task-contract/` | 任务契约 skill |
| `CODEBUDDY.md` | 全局用户说明（fastsh 使用规则等） |
| `mcp.json` | 原机 MCP 配置（含本机绝对路径） |
| `mcp.example.json` | MCP 配置模板，换机后复制为 `mcp.json` 并改路径 |

不包含：`settings.json`、`codebuddy.db`、`logs/`、`projects/`、会话记录、任何 API Key 或 Token。

## 新机恢复

在 PowerShell 中执行：

```powershell
$repo = "$env:TEMP\codebuddy-config"
git clone https://github.com/WYH9355/codebuddy-config.git $repo
$cb = "$env:USERPROFILE\.codebuddy"
New-Item -ItemType Directory -Force -Path "$cb\rules", "$cb\skills" | Out-Null
Copy-Item "$repo\rules\*" "$cb\rules\" -Recurse -Force
Copy-Item "$repo\skills\*" "$cb\skills\" -Recurse -Force
Copy-Item "$repo\CODEBUDDY.md" "$cb\CODEBUDDY.md" -Force
Copy-Item "$repo\mcp.example.json" "$cb\mcp.json" -Force
```

然后：

1. 按实际安装路径修改 `~\.codebuddy\mcp.json` 里的 `fastsh.exe` 路径（没有 fastsh 就删掉该 MCP 条目）。
2. 安装 fastsh（若需要）：`CODEBUDDY.md` 中记录的命令依赖 `fastsh.exe`。
3. **新建会话**后规则与 skill 生效；`caveman` 需输入 `/caveman` 触发。

也可以把下面这段直接发给新机的 CodeBuddy 会话：

```text
克隆 https://github.com/WYH9355/codebuddy-config 到临时目录，把 rules/ 和 skills/ 复制到 ~/.codebuddy/ 对应目录，CODEBUDDY.md 复制到 ~/.codebuddy/CODEBUDDY.md，mcp.example.json 复制为 ~/.codebuddy/mcp.json 并把 fastsh.exe 路径改成当前机器实际路径（未安装则删除该条目）。完成后告诉我需要新建会话生效。
```

## 更新本仓库

原机修改 `~/.codebuddy` 下对应文件后，同步到本仓库并提交：

```powershell
$repo = "C:\Users\freec\Desktop\workspace\codebuddy-config"
Copy-Item "$env:USERPROFILE\.codebuddy\rules\*.mdc" "$repo\rules\" -Force
Copy-Item "$env:USERPROFILE\.codebuddy\skills\*" "$repo\skills\" -Recurse -Force
Copy-Item "$env:USERPROFILE\.codebuddy\CODEBUDDY.md" "$repo\CODEBUDDY.md" -Force
Copy-Item "$env:USERPROFILE\.codebuddy\mcp.json" "$repo\mcp.json" -Force
git -C $repo add -A
git -C $repo commit -m "update config"
git -C $repo push
```

注意：`skills\*` 会带上各 skill 目录下的 `_skillhub_meta.json` 等市场元数据，提交前可用 `git status` 检查并按需排除。
