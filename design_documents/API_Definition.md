# Deep Agent UI - 后端 API 定义

本文档详细定义了 `deep-agent-ui` 前端所需的后端 API 接口，这些接口遵循 `@langchain/langgraph-sdk` 的规范。

## 1. 认证

所有 API 请求都必须在 HTTP 请求头中包含 `X-Api-Key` 字段以进行身份验证。

```json
{
  "X-Api-Key": "YOUR_API_KEY"
}
```

## 2. RESTful API

这些 API 用于线程（会话）的持久化管理。

---

### **GET /threads**

搜索并获取线程列表，支持分页和过滤。

*   **URL**: `/threads`
*   **方法**: `GET`
*   **查询参数**:
    *   `limit` (integer, optional, default: 20): 每页返回的条目数。
    *   `offset` (integer, optional, default: 0): 查询的偏移量，用于分页。
    *   `sort_by` (string, optional, default: "updated_at"): 排序字段。
    *   `sort_order` (string, optional, default: "desc"): 排序顺序，`desc` 或 `asc`。
    *   `status` (string, optional): 根据线程状态过滤，如 `running`, `interrupt`, `done`。
    *   `metadata` (object, optional): 根据元数据进行过滤，例如 `{"assistant_id": "your-assistant-id"}`。

*   **成功响应 (200 OK)**:
    ```json
    [
      {
        "thread_id": "uuid-thread-1",
        "assistant_id": "uuid-assistant-1",
        "updated_at": "2024-07-30T10:00:00Z",
        "status": "done",
        "values": {
          "messages": [
            { "type": "human", "content": "Hello" },
            { "type": "ai", "content": "Hi there!" }
          ]
        }
      }
    ]
    ```

---

### **POST /threads**

创建一个新的空线程。

*   **URL**: `/threads`
*   **方法**: `POST`
*   **请求体**: (可选) 可以包含线程的初始 `values`。
    ```json
    {
      "values": {
        "messages": []
      }
    }
    ```

*   **成功响应 (200 OK)**:
    ```json
    {
      "thread_id": "new-uuid-thread-2",
      "assistant_id": "uuid-assistant-1",
      "updated_at": "2024-07-30T11:00:00Z",
      "status": "new",
      "values": {
        "messages": []
      }
    }
    ```

---

### **PUT /threads/{thread_id}/state**

更新指定线程的状态 (`values`)。

*   **URL**: `/threads/{thread_id}/state`
*   **方法**: `PUT`
*   **路径参数**:
    *   `thread_id` (string, required): 要更新的线程的 ID。
*   **请求体**: 包含要合并到现有状态的 `values`。
    ```json
    {
      "values": {
        "files": {
          "file1.txt": "content...",
          "file2.pdf": "content..."
        }
      }
    }
    ```

*   **成功响应 (200 OK)**:
    ```json
    {
      "thread_id": "uuid-thread-1",
      "status": "done",
      "values": {
        "messages": [
          { "type": "human", "content": "Hello" }
        ],
        "files": {
          "file1.txt": "content..."
        }
      }
    }
    ```

---

## 3. WebSocket API

WebSocket 用于处理实时的、流式的聊天交互。

*   **连接 URL**: `wss://your-api-url/ws/{assistant_id}`
*   连接时可以通过查询参数指定 `thread_id`，例如: `wss://your-api-url/ws/{assistant_id}?thread_id={thread_id}`

### 3.1. 客户端 -> 服务器消息

客户端通过发送 JSON 对象与服务器通信。

#### **submit (提交任务)**

当用户发送消息或批准工具调用时，客户端发送此消息。

*   **消息格式**:
    ```json
    {
      "type": "submit",
      "payload": {
        "values": {
          "messages": [{ "type": "human", "content": "What's the weather like?" }]
        },
        "config": { "recursion_limit": 100 },
        "checkpoint": "checkpoint-uuid-optional", // 如果从中断点继续，则提供
        "interruptBefore": ["tools"], // 在哪个步骤前中断
        "interruptAfter": [] // 在哪个步骤后中断
      }
    }
    ```

### 3.2. 服务器 -> 客户端消息

服务器向客户端流式发送多个 JSON 数据块 (chunks)。

#### **stream (数据流)**

Agent 执行过程中的状态更新。

*   **消息格式**:
    ```json
    {
      "type": "stream",
      "payload": {
        "chunk": {
          // 增量状态更新
          "messages": [{ "type": "ai", "content": "The weather is..." }]
        },
        "metadata": {
          "source": "agent_step_1"
        }
      }
    }
    ```

#### **interrupt (中断)**

当 Agent 需要用户输入时，发送此消息。

*   **消息格式**:
    ```json
    {
      "type": "interrupt",
      "payload": {
        "checkpoint": "checkpoint-uuid-for-resume",
        "pending": [
          {
            "tool_name": "search_weather",
            "tool_input": { "city": "London" }
          }
        ]
      }
    }
    ```

#### **finish (结束)**

当 Agent 执行完成时，发送此消息。

*   **消息格式**:
    ```json
    {
      "type": "finish"
    }
    ```

#### **error (错误)**

当执行过程中发生错误时，发送此消息。

*   **消息格式**:
    ```json
    {
      "type": "error",
      "payload": {
        "message": "An unexpected error occurred."
      }
    }
    ```
