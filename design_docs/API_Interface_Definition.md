# API 接口定义

本文档提供了 `deep-agent-ui` 所需的后端API的详细接口定义。

## 认证

-   **类型**: API Key
-   **Header**: `X-Api-Key: <your_api_key>`

---

## 1. Assistants

### `GET /assistants`

搜索和列出可用的智能代理（Assistants）。

**请求:**

-   **查询参数:**
    -   `graphId` (string, optional): 按照Graph ID进行过滤。
    -   `limit` (integer, optional, default: 100): 返回数量限制。
    -   `offset` (integer, optional, default: 0): 分页偏移。

**响应 (200 OK):**

-   **类型**: `Array<Assistant>`

**数据模型: `Assistant`**

```json
{
  "assistant_id": "string (uuid)",
  "graph_id": "string",
  "name": "string",
  "config": "object",
  "metadata": "object",
  "created_at": "string (date-time)",
  "updated_at": "string (date-time)"
}
```

### `GET /assistants/{assistant_id}`

获取指定ID的智能代理的详细信息。

**请求:**

-   **路径参数:**
    -   `assistant_id` (string, required): Assistant的唯一ID。

**响应 (200 OK):**

-   **类型**: `Assistant`

---

## 2. Threads

### `POST /threads`

创建一个新的对话线程。

**请求:**

-   **请求体**: (空)

**响应 (200 OK):**

-   **类型**: `Thread`

**数据模型: `Thread`**

```json
{
  "thread_id": "string (uuid)",
  "created_at": "string (date-time)",
  "updated_at": "string (date-time)",
  "metadata": "object"
}
```
### `GET /threads`

搜索和列出可用的线程。

**请求:**

-   **查询参数:**
    -   `limit` (integer, optional, default: 100): 返回数量限制。
    -   `offset` (integer, optional, default: 0): 分页偏移。

**响应 (200 OK):**

-   **类型**: `Array<Thread>`

---

## 3. Runs

### `POST /threads/{thread_id}/runs`

在指定的线程中创建一个新的运行实例，并以流式返回结果。

**请求:**

-   **路径参数:**
    -   `thread_id` (string, required): 线程的唯一ID。
-   **请求体:**
    ```json
    {
      "assistant_id": "string (uuid, required)",
      "input": {
        "messages": [
          {
            "role": "user" | "assistant" | "system",
            "content": "string"
          }
        ]
      }
    }
    ```

**响应:**

这是一个流式响应，通过WebSocket或SSE返回一系列事件。

-   **类型**: `Stream<Event>`

**数据模型: `Event`**

每个事件都是一个JSON对象，结构如下：

```json
{
  "event": "string (event_name)",
  "run_id": "string (uuid)",
  "data": "object (event_payload)"
}
```

**常见的事件类型 (`event_name`):**

-   `on_chat_model_stream`: 聊天模型正在生成内容。
    -   `data`: `{ "chunk": { "content": "..." } }`
-   `on_tool_start`: 工具开始执行。
    -   `data`: `{ "tool": "search", "input": { ... } }`
-   `on_tool_end`: 工具执行结束。
    -   `data`: `{ "tool": "search", "output": "..." }`
-   `on_run_end`: 运行实例结束。
    -   `data`: `{ "final_output": { ... } }`

---
