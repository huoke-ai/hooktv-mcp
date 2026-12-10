# HookTV 画布创作指南

本文档给 Agent 看，说明在 HookTV 画布中完成图片/视频生成任务的操作规范。

## 核心流程

```
create_canvas → edit_canvas（搭节点与连线）→ quote_run（估价）→ [用户确认] → start_run → 轮询 get_run
```

## 必须遵守的规则

### 启动前必须估价
**每次调用 `start_run` 之前，必须先调用 `quote_run`**，把积分消耗告知用户，获得用户明确同意后再启动。
直接调用 `start_run` 会扣除用户真实积分，无法撤销。

### 运行是异步的
`start_run` 返回 `run_id` 后，任务在后台执行。需要轮询 `get_run` 直到所有节点状态变为终态（`completed` 或 `failed`）才能读取结果。建议每 3～5 秒轮询一次，超过 10 分钟未完成可提示用户。

### 素材节点先上传
图片/视频/音频类节点的 `asset_key` 字段需要先通过 `create_upload` + `confirm_upload` 完成上传，不能直接填 URL。

## 画布搭建方式

### 1. 新建画布
```
create_canvas(title="我的第一个画布")
→ 返回 canvas_id 和空白 document
```

### 2. 搭节点与连线（单次批量提交）
用 `edit_canvas` 的 `operations` 数组一次提交所有变更，操作按顺序执行：

| op | 说明 |
|---|---|
| `add_node` | 添加节点，需指定 `node_type` 和 `data` |
| `update_node` | 修改已有节点的 `data` |
| `remove_nodes` | 批量删除节点（同时删关联连线） |
| `connect` | 连接两个节点，返回 `edge_id` |
| `disconnect` | 断开连线 |

节点类型：`image`（静态图）、`video`（静态视频）、`audio`（静态音频）、`text`（文本）、以及各类生成节点（`image_generator`、`video_generator` 等，从 `list_models` 获取）。

生成节点的 prompt 中可用 `{{ref:<edge_id>}}` 引用上游节点的输出。

### 3. 查询可用模型
```
list_models(node_type="image_generator")
→ 返回模型列表、单价和参数可选值
```

### 4. 估价（必须）
```
quote_run(canvas_id=..., run_scope="canvas")
→ 返回积分消耗和当前余额
→ 告知用户后等待确认
```

`run_scope` 可选：
- `canvas`：整个画布
- `node`：指定节点列表
- `upstream`：指定节点及其所有上游
- `dag`：指定节点之间的完整子图
- `group`：指定分组

### 5. 启动生成
用户确认后：
```
start_run(canvas_id=..., run_scope="canvas")
→ 返回 run_id
```

### 6. 轮询结果
```
get_run(run_id=...)
→ 返回各节点状态、结果素材地址、积分消耗
```

## 常见错误处理

| 错误码 | 含义 | 处理方式 |
|---|---|---|
| `error.canvas.version_conflict` | 画布被其他地方同步修改 | 重新 `get_canvas` 后重做编辑 |
| `error.points.insufficient` | 积分不足 | 告知用户充值或缩小生成范围 |
| `error.canvas.not_found` | 画布不存在或无权访问 | 确认 canvas_id 是否属于当前用户 |
| `error.access_token.invalid` | 令牌无效或已过期 | 提示用户在 HookTV 网页重新生成令牌 |
