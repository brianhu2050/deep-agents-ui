# 后端 API 定义文档

本文档详细定义了 `deep-agent-ui` 前端所需的后端 API 接口，包括 RESTful API 和 WebSocket API。所有 API 都通过 `X-Api-Key` 请求头进行认证。

## 1. RESTful API

### 1.1 Assistants API

#### `GET /assistants`

获取所有可用的助手列表。

- **请求**
  ```
  GET /assistants
  Headers:
    X-Api-Key: <YOUR_API_KEY>
  ```

- **响应 (200 OK)**
  ```json
  [
    {
      "assistant_id": "assistant-uuid-1",
      "name": "General Assistant",
      "config": {
        "configurable": {
          "type": "agent"
        }
      }
    },
    {
      "assistant_id": "assistant-uuid-2",
      "name": "Code Interpreter",
      "config": {
        "configurable": {
          "type": "coder"
        }
      }
    }
  ]
  ```

### 1.2 Threads API

#### `GET /threads`

获取历史对话线程列表，支持分页。

- **请求**
  ```
  GET /threads?limit=20&offset=0
  Headers:
    X-Api-Key: <YOUR_API_KEY>
  ```
- **查询参数**
  - `limit` (integer, optional): 每页返回的数量，默认为 20。
  - `offset` (integer, optional): 数据偏移量，用于分页，默认为 0。

- **响应 (200 OK)**
  ```json
  [
    {
      "thread_id": "thread-uuid-1",
      "assistant_id": "assistant-uuid-1",
      "updated_at": "2023-10-01T10:00:00Z",
      "name": "My First Conversation"
    }
  ]
  ```

#### `PUT /threads/{thread_id}/state`

更新指定线程的状态。可用于修改 `messages`, `files` 等状态值。

- **请求**
  ```
  PUT /threads/thread-uuid-1/state
  Headers:
    X-Api-Key: <YOUR_API_KEY>
    Content-Type: application/json

  Body:
  {
    "values": {
      "files": {
        "file1.txt": "content...",
        "file2.py": "print('hello')"
      }
    }
  }
  ```

- **URL 参数**
  - `thread_id` (string, required): 目标线程的唯一标识符。

- **响应 (200 OK)**
  ```json
  {
    "status": "success"
  }
  ```

## 2. WebSocket API

WebSocket API 用于实现前端和后端之间的实时、双向通信，主要用于处理聊天消息流。

### 2.1 连接端点

- **URL**: `wss://<YOUR_DEPLOYMENT_URL>/ws/{assistant_id}/stream`

连接时，客户端可以通过 URL 路径参数指定 `assistant_id`。如果提供了 `thread_id`，则会加入现有线程；否则，将创建一个新线程。

### 2.2 消息格式

消息采用 JSON 格式进行交换。

#### 客户端 -> 服务器

客户端发送消息以启动或继续一个流。

- **提交新消息**
  ```json
  {
    "input": {
      "messages": [
        { "type": "human", "content": "Hello, world!" }
      ]
    },
    "config": { "recursion_limit": 100 },
    "thread_id": "thread-uuid-1" // 可选
  }
  ```

- **从检查点继续**
  ```json
  {
    "checkpoint": "<CHECKPOINT_DATA>",
    "config": { "recursion_limit": 100 }
  }
  ```

#### 服务器 -> 客户端

服务器以数据块（Chunk）的形式流式返回响应。

- **消息块示例**
  ```json
  {
    "event": "data",
    "data": {
      "messages": [
        { "type": "ai", "content": "I am thinking..." }
      ]
    }
  }
  ```

- **流结束事件**
  ```json
  {
    "event": "end"
  }
  ```
- **错误事件**
  ```json
  {
    "event": "error",
    "message": "An unexpected error occurred."
  }
  ```
