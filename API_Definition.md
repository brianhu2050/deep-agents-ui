# Deep Agent UI API 定义文档

本文档详细定义了 `deep-agent-ui` 前端与后端服务之间的应用程序接口（API）。这些接口分为两部分：**RESTful API** 和 **WebSocket API**。

---

## 1. RESTful API

RESTful API 主要负责聊天线程（Threads）的生命周期管理，包括检索、创建和状态更新。

### 资源: `Threads`

代表一个独立的对话会话。

#### 1.1 搜索/获取线程列表

- **Endpoint**: `GET /threads`
- **说明**: 检索一个分页的、经过排序的线程列表。
- **查询参数**:
  - `limit` (integer, optional, default: 20): 每页返回的线程数量。
  - `offset` (integer, optional, default: 0): 用于分页的偏移量。
  - `sort_by` (string, optional, default: "updated_at"): 排序字段。
  - `sort_order` (string, optional, default: "desc"): 排序顺序，可以是 "asc" 或 "desc"。
  - `status` (string, optional): 根据线程状态进行过滤 (例如, "open", "resolved")。
  - `metadata` (object, optional): 根据元数据进行过滤 (例如, `{ "assistant_id": "..." }`)。
- **成功响应 (200 OK)**:
  ```json
  [
    {
      "thread_id": "uuid-string-1",
      "updated_at": "datetime-iso-string",
      "status": "open",
      "values": {
        "messages": [
          { "type": "human", "content": "你好" },
          { "type": "ai", "content": "你好！有什么可以帮忙的吗？" }
        ],
        // ... 其他状态值
      },
      "metadata": {
        "assistant_id": "assistant-uuid-string"
      }
    },
    // ... more threads
  ]
  ```

#### 1.2 更新线程状态

- **Endpoint**: `POST /threads/{thread_id}/state`
- **说明**: 更新指定线程的状态。这通常用于向线程中添加非消息类型的数据，例如文件。
- **路径参数**:
  - `thread_id` (string, required): 目标线程的唯一标识符。
- **请求体 (Request Body)**:
  ```json
  {
    "values": {
      "files": {
        "file1.txt": "base64-encoded-content",
        "image.png": "base64-encoded-content"
      }
    }
  }
  ```
- **成功响应 (200 OK)**:
  - 响应体通常为空，或包含更新后的完整线程对象。

---

## 2. WebSocket API

WebSocket API 负责实时、双向的聊天消息通信。

- **Endpoint**: 通常通过 `ws://` 或 `wss://` 协议连接到一个特定的API端点，连接时会携带认证信息和助手ID (`assistant_id`)。
- **核心库**: `@langchain/langgraph-sdk` 的 `useStream` hook 封装了底层的连接和消息处理逻辑。

### 2.1 客户端 -> 服务器消息 (提交)

当用户发送消息或触发某个操作时，`stream.submit()` 方法会向服务器发送一个JSON对象。

- **消息格式**:
  ```json
  {
    // `values` 字段包含了要发送给图（Graph）处理的数据
    "values": {
      "messages": [
        {
          "id": "client-generated-uuid",
          "type": "human",
          "content": "用户输入的消息文本"
        }
      ]
    },
    // `config` 字段可以包含一些运行时的配置
    "config": {
      "recursion_limit": 100
    },
    // 当需要从某个中断点继续时，会包含 `checkpoint`
    "checkpoint": {
      // ... checkpoint object ...
    },
    // `interruptBefore` 或 `interruptAfter` 用于控制执行流程的中断
    "interruptBefore": ["tools"]
  }
  ```

### 2.2 服务器 -> 客户端消息 (更新流)

服务器会通过WebSocket连接向客户端实时推送一系列事件，前端的 `useStream` hook 会监听这些事件并更新UI状态。

- **消息流格式**: 这是一个事件流，每个事件都是一个JSON对象，可能包含以下类型：
  - **状态更新**: 反映了后端图（Graph）的当前状态。
    ```json
    {
      "event": "state",
      "data": {
        "messages": [ /* ... array of messages ... */ ],
        "todos": [ /* ... array of todos ... */ ],
        "files": { /* ... object of files ... */ }
      }
    }
    ```
  - **消息块**: AI助手的响应是流式传输的，每个消息块包含部分文本。
    ```json
    {
      "event": "messages_chunk",
      "data": { "type": "ai", "content": "AI响应的一小部分" }
    }
    ```
  - **工具调用**: 当AI需要调用工具时，会发送此事件。
    ```json
    {
      "event": "tools",
      "data": {
        "tool_name": "search_tool",
        "tool_input": { "query": "LangGraph" }
      }
    }
    ```
  - **中断**: 当执行流程到达一个预设的中断点时。
    ```json
    {
      "event": "interrupt",
      "data": { /* ... interrupt data ... */ }
    }
    ```
  - **结束**: 当整个流程执行完毕时。
    ```json
    { "event": "end" }
    ```
  - **错误**: 当发生错误时。
    ```json
    {
      "event": "error",
      "data": { "message": "An error occurred." }
    }
    ```

---
