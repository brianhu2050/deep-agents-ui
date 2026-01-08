
# Deep Agent UI - 后端 API 定义

本文档为 Deep Agent UI 的后端 API 提供了详细的定义，遵循 OpenAPI 3.0 规范。

## 1. WebSocket API

WebSocket API 用于实时、有状态的通信，是聊天功能的核心。

### 连接

-   **URL**: `ws://<deploymentUrl>/`
-   **协议**: WebSocket

### 消息格式

所有通过 WebSocket 发送和接收的消息都应为 JSON 格式。

#### 发送消息 (Client -> Server)

-   **类型**: `stream.submit`
-   **有效荷载**:
    -   `messages`: 一个消息对象数组，用于向 agent 发送新消息。
    -   `command`: 特殊指令，如 `__end__` 用于结束会话。

**示例**:

```json
{
  "messages": [{ "id": "uuid-v4", "type": "human", "content": "你好！" }]
}
```

#### 接收消息 (Server -> Client)

-   **类型**: 流式更新
-   **有效荷载**:
    -   包含 AI agent 响应的流式数据块。
    -   线程状态的实时更新。

---

## 2. RESTful API

RESTful API 用于管理聊天线程的生命周期，例如搜索、创建和更新。

### 认证

所有 RESTful API 请求都必须在 HTTP 头中包含 `X-Api-Key` 字段。

### 端点

#### 2.1 线程管理

##### **GET /threads**

-   **功能**: 搜索和筛选线程。
-   **参数**:
    -   `limit` (integer, optional): 每页返回的线程数。
    -   `offset` (integer, optional): 分页偏移量。
    -   `sortBy` (string, optional): 排序字段，例如 `updated_at`。
    -   `sortOrder` (string, optional): 排序顺序，`asc` 或 `desc`。
    -   `status` (string, optional): 线程状态，例如 `pending` 或 `done`。
-   **响应**: `200 OK`
    -   返回一个线程对象数组。

**示例响应**:

```json
[
  {
    "thread_id": "thread-123",
    "updated_at": "2023-10-27T10:00:00Z",
    "status": "done",
    "values": {
      "messages": [
        { "type": "human", "content": "你好" },
        { "type": "ai", "content": "你好！" }
      ]
    }
  }
]
```

##### **PATCH /threads/{thread_id}**

-   **功能**: 更新特定线程的状态。
-   **路径参数**:
    -   `thread_id` (string, required): 要更新的线程的唯一 ID。
-   **请求体**:
    -   `values`: 包含要更新的线程状态数据的对象。

**示例请求体**:

```json
{
  "values": {
    "files": {
      "document.pdf": "base64-encoded-content"
    }
  }
}
```

-   **响应**: `200 OK`
    -   返回更新后的线程对象。
