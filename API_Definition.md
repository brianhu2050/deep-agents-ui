# Deep Agent UI - API 定义

## 1. 认证

所有对后端的 RESTful API 请求都必须包含一个 `X-Api-Key` HTTP 头用于认证。

```
X-Api-Key: YOUR_LANGSMITH_API_KEY
```

## 2. RESTful API 端点

这些端点用于管理资源，如线程。

### 2.1. 线程

#### `GET /threads/search`

检索一个分页的线程列表。

- **查询参数**:
  - `limit` (可选, `integer`): 每页返回的线程数。默认为 20。
  - `offset` (可选, `integer`): 用于分页的起始索引。
  - `sort_by` (可选, `string`): 用于排序的字段。默认为 `updated_at`。
  - `sort_order` (可选, `string`): 排序顺序。可以是 `asc` 或 `desc`。默认为 `desc`。
  - `status` (可选, `string`): 按状态过滤线程 (例如, `open`, `resolved`)。
  - `metadata` (可选, `object`): 基于元数据字段进行过滤。UI 使用 `metadata: { assistant_id: "your-assistant-id" }`。

- **成功响应 (`200 OK`)**:
  ```json
  [
    {
      "thread_id": "uuid-string",
      "updated_at": "timestamp",
      "status": "open",
      "values": {
        "messages": [
          { "type": "human", "content": "..." },
          { "type": "ai", "content": "..." }
        ]
      }
    }
  ]
  ```

#### `PUT /threads/{thread_id}/state`

更新一个特定线程的状态。

- **URL 参数**:
  - `thread_id` (必需, `string`): 要更新的线程的 ID。

- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "filename.txt": "file-content"
      }
    }
  }
  ```

- **成功响应 (`200 OK`)**:
  - 成功时返回一个空响应体。

## 3. WebSocket API

WebSocket 连接用于实时聊天功能，由 `@langchain/langgraph-sdk/react` 的 `useStream` hook 管理。

- **连接**:
  - WebSocket 连接在选择一个线程后建立。

- **发送消息**:
  - **SDK 方法**: `stream.submit({ messages: [...] })`
  - **数据格式**:
    ```json
    {
      "messages": [
        {
          "id": "uuid-string",
          "type": "human",
          "content": "用户的消息"
        }
      ]
    }
    ```

- **接收事件**:
  - **消息流**: 从 AI 代理接收消息块。
  - **状态更新**: 接收线程状态的更新，包括 `todos`, `files` 和 `email`。
  - **中断**: 当代理执行暂停时接收中断事件，用于逐步调试。
