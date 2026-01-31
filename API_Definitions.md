# 后端 API 接口定义

本文档详细列出了 DeepAgent UI 所使用的后端 API 接口及其定义形式。这些接口主要遵循 LangGraph Server 标准。

## 1. 助手 (Assistants) 接口

### 1.1 获取助手详情

- **接口**: `GET /assistants/{assistant_id}`
- **说明**: 获取指定助手的元数据、配置和关联的图 ID。
- **UI 使用场景**: 页面初始化时加载助手名称和基本配置。

### 1.2 搜索助手

- **接口**: `POST /assistants/search`
- **请求体**: `{ "graph_id": "...", "limit": 100 }`
- **说明**: 根据图 ID 查找对应的助手实例。

## 2. 线程 (Threads) 接口

### 2.1 搜索/列表线程

- **接口**: `POST /threads/search`
- **请求体**:
  ```json
  {
    "limit": 20,
    "offset": 0,
    "sort_by": "updated_at",
    "sort_order": "desc",
    "status": "idle",
    "metadata": { "assistant_id": "..." }
  }
  ```
- **UI 使用场景**: 左侧边栏展示历史对话列表。

### 2.2 更新线程状态

- **接口**: `PATCH /threads/{thread_id}/state`
- **请求体**: `{ "values": { "files": { ... } } }`
- **说明**: 修改或覆盖线程当前的变量状态。
- **UI 使用场景**: 用户更新文件列表或手动调整智能体状态。

## 3. 运行 (Runs) 接口

### 3.1 流式运行 (Stream Run)

- **接口**: `POST /assistants/{assistant_id}/runs/stream`
- **说明**: 创建一个执行任务并以 SSE 形式返回结果。
- **关键参数**:
  - `input`: 传入的消息或状态更新。
  - `thread_id`: 运行所在的线程。
  - `stream_mode`: `["values", "messages"]`（UI 通常同时请求这两种模式）。
  - `interrupt_before`/`interrupt_after`: 指定在哪些节点前后中断执行。

## 4. 数据结构定义

### 4.1 Message (消息对象)

```typescript
{
  "id": string,
  "type": "human" | "ai" | "tool",
  "content": string | Array<any>,
  "tool_calls"?: Array<{
    "id": string,
    "name": string,
    "args": any
  }>
}
```

### 4.2 Thread (线程对象)

```typescript
{
  "thread_id": string,
  "created_at": string,
  "updated_at": string,
  "values": any, // 存储当前图的状态（如 todos, files）
  "status": "idle" | "busy" | "interrupted"
}
```
