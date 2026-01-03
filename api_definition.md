# Deep Agent UI 后端 API 定义

Deep Agent UI 通过 `@langchain/langgraph-sdk` 与一个符合 LangGraph API 规范的后端服务进行通信。以下是前端 UI 主要调用的核心 API 端点定义。

**基础 URL**: 所有 API 路径都相对于用户在设置中提供的 `deploymentUrl`。

**认证**: 所有请求都需要在 HTTP Header 中包含 `X-Api-Key` 字段，值为用户的 Langsmith API 密钥。

---

## 1. Assistants API (助手接口)

用于查询可用的 AI 助手信息。

### `GET /assistants`

搜索和列出所有可用的助手。UI 使用此端点根据 `graph_id` (在 UI 设置中是 `assistantId`) 来查找默认助手。

- **方法**: `GET`
- **路径**: `/assistants`
- **查询参数**:
  - `graph_id` (string, optional): 根据图（Graph）的 ID 进行过滤。
  - `limit` (integer, optional): 返回结果的最大数量，默认为 100。
  - `offset` (integer, optional): 分页查询的偏移量。
- **成功响应 (200 OK)**:
  ```json
  [
    {
      "assistant_id": "8a6e9a4f-9e6e-4a1e-9e6e-4a1e9e6e4a1e",
      "graph_id": "research-agent",
      "name": "Research Agent",
      "config": { /* ... */ },
      "metadata": { "created_by": "system" },
      "created_at": "2023-11-17T01:11:27Z",
      "updated_at": "2023-11-17T01:11:27Z"
    }
  ]
  ```

### `GET /assistants/{assistant_id}`

获取具有特定 `assistant_id` 的助手的详细信息。

- **方法**: `GET`
- **路径**: `/assistants/{assistant_id}`
- **路径参数**:
  - `assistant_id` (string, required): 助手的唯一标识符 (UUID)。
- **成功响应 (200 OK)**:
  ```json
  {
    "assistant_id": "8a6e9a4f-9e6e-4a1e-9e6e-4a1e9e6e4a1e",
    "graph_id": "research-agent",
    "name": "Research Agent",
    "config": { /* ... */ },
    "metadata": { /* ... */ },
    "created_at": "2023-11-17T01:11:27Z",
    "updated_at": "2023-11-17T01:11:27Z"
  }
  ```

---

## 2. Threads API (线程接口)

用于管理聊天会话（线程）。

### `POST /threads`

创建一个新的聊天线程。

- **方法**: `POST`
- **路径**: `/threads`
- **请求体**: (空)
- **成功响应 (200 OK)**:
  ```json
  {
    "thread_id": "tid-12345678-abcd-efgh-ijkl-mnopqrstuvwx",
    "created_at": "2023-11-17T01:12:00Z"
  }
  ```

### `PATCH /threads/{thread_id}/state`

更新指定线程的内部状态。UI 使用此接口来同步在前端修改的文件内容到后端。

- **方法**: `PATCH`
- **路径**: `/threads/{thread_id}/state`
- **路径参数**:
  - `thread_id` (string, required): 线程的唯一标识符。
- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "example.py": "print('Hello, World!')"
      }
    }
  }
  ```
- **成功响应 (200 OK)**:
  ```json
  {
    "status": "success"
  }
  ```

---

## 3. Stream API (流式接口)

用于实现实时的双向聊天通信。

### `WEBSOCKET /threads/{thread_id}/stream`

建立一个 WebSocket 连接，用于发送用户输入并接收服务端的流式事件。

- **协议**: WebSocket
- **路径**: `/threads/{thread_id}/stream`
- **路径参数**:
  - `thread_id` (string, required): 线程的唯一标识符。
- **发送消息 (Client -> Server)**:
  客户端通过此连接发送 JSON 格式的消息，以驱动 Agent 的执行。
  ```json
  {
    "input": {
      "messages": [
        { "type": "human", "content": "你好，世界！" }
      ]
    },
    "config": { "recursion_limit": 100 },
    /* ...其他参数，如 interruptBefore, interruptAfter, checkpoint 等... */
  }
  ```
- **接收事件 (Server -> Client)**:
  服务端会通过此连接实时推送一系列事件（JSON 对象），前端根据事件类型来更新 UI。
  ```json
  // 示例事件 1: 消息块
  {
    "event": "data",
    "data": {
      "messages": [{ "type": "ai", "content": "你好" }]
    }
  }
  // 示例事件 2: 另一个消息块
  {
    "event": "data",
    "data": {
      "messages": [{ "type": "ai", "content": "！我能帮你做些什么？" }]
    }
  }
  // 示例事件 3: 流结束
  {
    "event": "end"
  }
  ```
