# HookTV MCP Plugin

通过 MCP 协议让 Codex、Claude Code、Cursor 等 Agent 以你自己的身份在 HookTV 画布中搭节点、调模型、生成图片与视频。

## 前置步骤

1. 登录 [HookTV](https://hooktv.cn)，进入「设置 → 访问令牌」，新建一个令牌并复制明文（只显示一次）。
2. 在本地终端中设置环境变量：
   ```bash
   export HOOKTV_TOKEN=htv_pat_xxxxxxxx
   ```
   Windows（PowerShell）：
   ```powershell
   $env:HOOKTV_TOKEN = "htv_pat_xxxxxxxx"
   ```
   建议写入 shell 配置文件（`.zshrc` / `.bashrc` / PowerShell profile）以便持久生效。

## 各工具接入方式

| 工具 | 配置文件 | 说明 |
|---|---|---|
| Claude Code | `claude-code/.mcp.json` | 复制到项目根目录或 `~/.mcp.json` |
| Codex | `codex/config.toml` | 追加到 `~/.codex/config.toml` |
| Cursor | `cursor/mcp.json` | 复制到项目 `.cursor/mcp.json` 或 `~/.cursor/mcp.json` |
| Trae | `trae/mcp.json` | 复制到项目 `.trae/mcp.json` 或全局设置 |
| CodeBuddy | `codebuddy/mcp.json` | 复制到 `~/.codebuddy/mcp.json` |
| OpenClaw | `openclaw/openclaw.json` | 合并到 `~/.openclaw/openclaw.json` 的 `acp.mcpServers` |
| Hermes | `hermes/hermes.yaml` | 合并到 Hermes 配置文件的 `mcp_servers` |

各文件均从 `HOOKTV_TOKEN` 环境变量读取令牌，不要把令牌明文写进配置文件。

## 工具使用规范

在 Agent 中使用 HookTV 工具时，请参阅 `skills/canvas-guide.md` 了解画布搭建流程与注意事项，
尤其是：**启动生成前必须先调用 `quote_run` 估价，确认积分消耗后再调用 `start_run`。**
