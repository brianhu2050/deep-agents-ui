# Deep Agent UI - 后端 API 接口定义

## 1. 引言

本文档为 `deep-agent-ui` 前端应用所需的后端服务定义了详细的 API 接口规范。所有端点的设计都旨在与 `@langchain/langgraph-sdk` 完全兼容。

## 2. 通用规范

### 2.1. 基础 URL

所有 RESTful API 端点的 URL 都相对于一个基础路径（`apiUrl`），例如 `https://your-backend-service.com/api`。

### 2.2. 认证

所有对 API 的请求（包括 WebSocket 升级请求）都必须在 HTTP 请求头中包含 `X-Api-Key` 字段以进行身份验证。

```http
X-Api-Key: YOUR_API_KEY
```

### 2.3. 数据格式

所有请求体和响应体都使用 `application/json` 格式。

## 3. WebSocket API

### `GET /assistants/{assistant_id}/threads/{thread_id}/ws`

建立一个 WebSocket 连接，用于与指定的 `assistant` 和 `thread` 进行实时的双向通信。

- **URL 参数**:
    - `assistant_id` (string, required): 目标助手的唯一标识符。
    - `thread_id` (string, required): 对话线程的唯一标识符。
- **通信流程**:
    - **客户端 -> 服务器**: 客户端通过 `@langchain/langgraph-sdk` 的 `stream.submit()` 方法发送 JSON 格式的指令。这些指令包括发送消息、中断或恢复执行流程等。
    - **服务器 -> 客户端**: 服务器通过此连接实时推送一系列 JSON 对象，代表着状态的更新、新消息的生成或工具的调用。SDK 会将这些事件解析并更新到前端的状态中。

## 4. RESTful API

### 4.1. Assistants (助手)

#### `GET /assistants`

获取所有可用的助手列表。

- **成功响应** (`200 OK`):
```json
[
  {
    "assistant_id": "asst_example_123",
    "name": "Project Manager Assistant",
    "config": { "configurable": { "thread_id": "" } }
  }
]
```

#### `GET /assistants/{assistant_id}`

获取指定 ID 的助手的详细信息。

- **URL 参数**:
    - `assistant_id` (string, required): 助手的唯一标识符。
- **成功响应** (`200 OK`):
```json
{
  "assistant_id": "asst_example_123",
  "name": "Project Manager Assistant",
  "config": { "configurable": { "thread_id": "thread_abc_456" } }
}
```

### 4.2. Threads (对话线程)

#### `GET /threads`

获取所有对话线程的列表。

- **成功响应** (`200 OK`):
```json
[
  {
    "thread_id": "thread_abc_456",
    "assistant_id": "asst_example_123",
    "updated_at": "2023-10-27T10:00:00Z",
    "name": "My First Conversation"
  }
]
```

#### `POST /threads`

创建一个新的对话线程。

- **请求体**:
```json
{
  "assistant_id": "asst_example_123"
}
```
- **成功响应** (`201 Created`):
```json
{
  "thread_id": "thread_new_789",
  "assistant_id": "asst_example_123",
  "updated_at": "2023-10-27T11:00:00Z",
  "name": "New Conversation"
}
```

#### `GET /threads/{thread_id}/state`

获取指定线程的当前完整状态。

- **URL 参数**:
    - `thread_id` (string, required): 线程的唯一标识符。
- **成功响应** (`200 OK`):
```json
{
  "values": {
    "messages": [
      { "type": "human", "content": "Hello!" }
    ],
    "todos": [],
    "files": {}
  },
  "config": { /* ... */ },
  "checkpoint": "chk_123..."
}
```

#### `PATCH /threads/{thread_id}/state`

更新指定线程的状态。此端点用于实现文件上传等功能。

- **URL 参数**:
    - `thread_id` (string, required): 线程的唯一标识符。
- **请求体**:
```json
{
  "values": {
    "files": {
      "file1.txt": "Content of file 1"
    }
  }
}
```
- **成功响应** (`200 OK`):
```json
{
  "values": {
    "messages": [
      { "type": "human", "content": "Hello!" }
    ],
    "todos": [],
    "files": {
      "file1.txt": "Content of file 1"
    }
  },
  "config": { /* ... */ },
  "checkpoint": "chk_456..."
}
```
