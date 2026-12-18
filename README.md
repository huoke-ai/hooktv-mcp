# HookTV MCP Plugin

通过 MCP 协议让 Codex、Claude Code、Cursor 等 Agent 以你自己的身份在 HookTV 画布中搭节点、调模型、生成图片与视频。

## 优先使用 OAuth

1. 按下表合并对应模板，保留其他服务。已有 `hooktv` 配置时替换该项，移除旧的认证头和令牌引用。服务地址为 `https://hooktv.cn/api/mcp`（Streamable HTTP）。
2. 在支持远程 MCP OAuth 的客户端选择连接或登录，按浏览器提示在 HookTV 确认。Codex 可运行 `codex mcp login hooktv`。确认页依赖本次授权请求，不能直接收藏打开。
3. 授权后用 `list_canvases` 只读验证。可在 [外部助手管理](https://www.hooktv.cn/agents) 断开授权。网页退出不会撤销授权。

## PAT 回退

若客户端不支持 OAuth，或[公开发现](https://hooktv.cn/.well-known/oauth-protected-resource/api/mcp) 返回 404 或 HTML，可自行选择 PAT。拒绝授权或 403 时请先核对账号权限。

1. 本人登录 [访问令牌与外部助手](https://www.hooktv.cn/agents)，创建短期个人访问令牌。明文只显示一次，丢失请吊销后重建。
2. 仅在本机使用客户端的密钥存储或受保护的进程环境变量 `HOOKTV_TOKEN`。Codex 在 `[mcp_servers.hooktv]` 下增加 `bearer_token_env_var = "HOOKTV_TOKEN"`。其他客户端用其支持的密钥引用为 `hooktv` 设置 `Authorization`，值为 `Bearer ` 加令牌；不要假定所有客户端都会展开环境变量。无法安全引用时请更换客户端。
3. 重新连接并执行只读验证。切回 OAuth 前移除 PAT 引用并吊销不再使用的令牌。助手不收集令牌；不要把令牌、授权码或回调地址发到聊天、日志、截图或配置仓库。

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

模板默认不带凭据。客户端版本对远程 HTTP、OAuth 和密钥引用的支持不同；若不支持导入，请在客户端的远程 MCP 设置中添加同一地址。

## 工具使用规范

支持 Agent Skills 的客户端可将整个 [hooktv](skills/hooktv/SKILL.md) 目录复制到技能目录（如 `~/.agents/skills/hooktv/`），重新加载后使用。安装技能不会自动配置 MCP。详细示例见[画布指南](skills/canvas-guide.md)。
尤其是：**启动生成前必须先调用 `quote_run` 估价，确认积分消耗后再调用 `start_run`。**
