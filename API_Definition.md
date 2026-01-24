# 后端 API 接口定义

本文档定义了 `deep-agent-ui` 前端所依赖的后端 API 接口。

## 认证

所有 RESTful API 请求都应在请求头中包含 `X-Api-Key` 字段以进行认证。

```json
{
  "X-Api-Key": "YOUR_LANGSMITH_API_KEY"
}
```

## 1. Assistants API

### 1.1. 获取 Assistant

- **路径**: `/assistants/{id}`
- **方法**: `GET`
- **路径参数**:
  - `id` (string, required): `Assistant` 的唯一标识符 (UUID)。
- **成功响应 (200 OK)**:
  ```json
  {
    "assistant_id": "...",
    "graph_id": "...",
    "created_at": "...",
    "updated_at": "...",
    "config": {},
    "metadata": {},
    "version": 1,
    "name": "...",
    "context": {}
  }
  ```

### 1.2. 搜索 Assistants

- **路径**: `/assistants/`
- **方法**: `GET`
- **查询参数**:
  - `graph_id` (string, required): `Graph` 的唯一标识符。
  - `limit` (number, optional, default: 100): 返回结果数量限制。
- **成功响应 (200 OK)**:
  ```json
  [
    {
      "assistant_id": "...",
      "graph_id": "...",
      "created_at": "...",
      "updated_at": "...",
      "config": {},
      "metadata": {},
      "version": 1,
      "name": "...",
      "context": {}
    }
  ]
  ```

## 2. Threads API

### 2.1. 搜索 Threads

- **路径**: `/threads/search`
- **方法**: `POST`
- **请求体**:
  ```json
  {
    "limit": 20,
    "offset": 0,
    "sort_by": "updated_at",
    "sort_order": "desc",
    "status": "idle",
    "metadata": {
      "assistant_id": "..."
    }
  }
  ```
- **成功响应 (200 OK)**:
  ```json
  [
    {
      "thread_id": "...",
      "created_at": "...",
      "updated_at": "...",
      "status": "idle",
      "values": {
        "messages": [
          {
            "id": "...",
            "type": "human",
            "content": "..."
          }
        ]
      },
      "metadata": {}
    }
  ]
  ```

### 2.2. 更新 Thread 状态

- **路径**: `/threads/{id}/state`
- **方法**: `PUT`
- **路径参数**:
  - `id` (string, required): `Thread` 的唯一标识符。
- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "file1.txt": "content"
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

## 3. WebSocket API

- **路径**: (由 `@langchain/langgraph-sdk` 内部管理，通常为 `/ws`)
- **协议**: WebSocket
- **功能**:
  - 实时消息传输。
  - `Thread` 状态的流式更新。
  - `Interrupt` 和 `Resume` 控制流。
- **消息格式**: JSON，具体格式由 `@langchain/langgraph-sdk` 定义和处理。
