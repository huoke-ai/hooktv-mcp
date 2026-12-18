---
name: hooktv
description: Use when a user wants to connect HookTV MCP, troubleshoot OAuth discovery, manage external assistant access, or create, estimate or run HookTV 画布、图片或视频生成任务.
---

# HookTV 画布助手

通过客户端提供的 HookTV MCP 工具操作本人画布。连接授权和积分消费分别确认。

| 情况 | 操作 |
| --- | --- |
| 首次连接 | 优先 OAuth。添加 Streamable HTTP 服务 `https://hooktv.cn/api/mcp`，不填认证头，让用户在客户端发起登录，在 HookTV 浏览器页面确认。 |
| 发现返回 404、HTML 或客户端不支持 OAuth | 说明自动授权不可用，提供 PAT 回退选项。由用户在 [外部助手管理](https://www.hooktv.cn/agents) 创建短期个人访问令牌，在本机客户端安全配置 `HOOKTV_TOKEN`，仅由客户端注入 Bearer。 |
| 用户拒绝授权或出现 403 | 停止操作，不自动换用 PAT。401 时按当前方式重新登录或检查本机配置。 |
| 用户主动粘贴凭据 | 不收集、不复述、不保存、不使用；提示用户撤销已泄露凭据。不要读取环境变量、日志或索取截图、授权码、回调链接。 |

## 画布任务

1. 用 `list_canvases`、`get_canvas` 只读确认目标。没有工具时先说明连接步骤，不虚构结果。
2. 按用户要求使用 `create_canvas` 或 `edit_canvas`。本地素材先 `create_upload`、`confirm_upload`，引用返回的对象键。
3. 每次先 `quote_run`，列明本次范围和积分，等待用户明确同意后才调用 `start_run`。改参数后重新估价并确认。
4. 用返回的 `run_id` 轮询 `get_run`。超时先查状态，禁止自动重跑扣费任务。

## 常见误区

“已经登录，赶紧直接生成”不等于确认本次费用。示例：“这次生成两张图预计消耗 20 积分，确认开始吗？”金额以实际报价为准。
