# Deep Agent UI - 后端API定义

## 1. 概述

本文档定义了与 `deep-agent-ui` 前端兼容的后端服务所需实现的API接口。所有接口的设计必须遵循 `@langchain/langgraph-sdk` 的规范。后端需要同时提供 **WebSocket API** 用于实时通信和 **REST API** 用于资源管理。

---

## 2. WebSocket API (用于实时聊天)

这是后端最核心的部分，用于处理 LangGraph 的流式执行。

- **端点路径**: 路径通常包含 `assistant_id` 和 `thread_id`，例如 `/ws/{assistant_id}/{thread_id}` 或通过查询参数传递。具体形式取决于后端 `LangServe` 的配置。
- **协议**: WebSocket (`ws` or `wss`)

### 消息格式 (前端 -> 后端)

前端通过 `useStream` Hook 向后端发送消息。消息体是一个JSON对象，主要包含 `submit` 操作。

- **发送新消息**:
  ```json
  {
    "submit": [
      {
        "messages": [
          { "id": "uuid-v4", "type": "human", "content": "用户输入的内容" }
        ]
      }
    ],
    "config": {
      "recursion_limit": 100,
      "...": "其他配置"
    }
  }
  ```

- **从断点继续**:
  ```json
  {
    "submit": null,
    "command": {
      "resume": "用户提供的值或确认"
    }
  }
  ```

- **从检查点继续**:
  ```json
  {
    "submit": null,
    "config": { "...": "配置" },
    "checkpoint": "checkpoint_id",
    "interruptBefore": ["tools"]
  }
  ```

### 消息格式 (后端 -> 前端)

后端通过WebSocket流式返回一系列事件（`chunk`）。每个事件都是一个JSON对象，前端的SDK会解析这些事件来更新UI状态。

- **流式更新**:
  ```json
  {
    "event": "data",
    "data": {
      "chunk": { "...": "部分状态更新" }
    }
  }
  ```

- **中断信号**:
  ```json
  {
    "event": "interrupt",
    "data": {
      "interrupt_id": "uuid-v4",
      "values": { "...": "当前状态" },
      "callback": ["..."]
    }
  }
  ```

- **流结束**:
  ```json
  {
    "event": "end",
    "data": {}
  }
  ```

---

## 3. REST API (用于会话管理)

这些接口用于对会话（Threads）资源进行查询和管理。

### 3.1. 搜索/查询会话 (`threads.search`)

- **方法**: `POST` (虽然是查询，但SDK使用POST以支持更复杂的过滤条件)
- **路径**: `/threads`
- **请求体 (Request Body)**:
  ```json
  {
    "limit": 20,
    "offset": 0,
    "sort_by": "updated_at",
    "sort_order": "desc",
    "status": "active", // e.g., "active", "suspended", "completed"
    "metadata": {
      "assistant_id": "your-assistant-id"
    }
  }
  ```
- **响应 (Response)**: `200 OK`
  ```json
  [
    {
      "thread_id": "uuid-v4",
      "created_at": "2023-01-01T12:00:00Z",
      "updated_at": "2023-01-01T12:30:00Z",
      "status": "active",
      "metadata": { "...": "..." },
      "values": {
        "messages": [
          { "type": "human", "content": "你好" },
          { "type": "ai", "content": "你好，有什么可以帮您？" }
        ],
        "...": "其他状态值"
      }
    }
  ]
  ```

### 3.2. 更新会话状态 (`threads.updateState`)

虽然UI中没有直接调用，但SDK提供了此功能，后端应予以实现。

- **方法**: `PUT`
- **路径**: `/threads/{thread_id}/state`
- **请求体 (Request Body)**:
  ```json
  {
    "values": {
      "files": { "file1.txt": "content" }
    }
  }
  ```
- **响应 (Response)**: `200 OK`
  ```json
  {
    "thread_id": "uuid-v4",
    "status": "active",
    "...": "完整的会话对象"
  }
  ```

### 3.3. 其他可能的接口 (根据SDK完整性)

`@langchain/langgraph-sdk` 还可能包含其他方法，如 `threads.create()`, `threads.get()` 等。一个完整的后端实现应覆盖SDK `Client` 类中的所有 `threads` 相关方法。

---

## 4. 认证

- **机制**: API Key
- **实现**: 前端在调用REST API和建立WebSocket连接时，会在请求头中附带 `X-Api-Key` 字段。
- **示例**:
  ```
  headers: {
    "X-Api-Key": "YOUR_LANGSMITH_API_KEY"
  }
  ```
后端服务必须验证此密钥的有效性。
