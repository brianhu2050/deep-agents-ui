# Deep Agent UI - 后端 API 接口定义

本文档定义了 Deep Agent UI 与其后端（基于 LangGraph 的服务）之间交互的 API 接口。这些定义是基于对前端代码中 `@langchain/langgraph-sdk` 的使用方式进行分析和推断得出的。

API 的根路径由部署时提供的 `apiUrl` 决定。所有请求的 `Content-Type` 均为 `application/json`，并且通过 `X-Api-Key` HTTP 头进行认证。

## 1. RESTful API

RESTful API 用于处理状态查询和非实时性操作。

---

### **1.1 对话线程 (Threads)**

#### **1.1.1 搜索/列出对话线程**

- **端点**: `POST /threads/search`
- **方法**: `POST`
- **描述**: 用于分页、排序和筛选对话线程列表。前端在初始化和需要刷新对话列表时调用此接口。
- **请求体 (Request Body)**:

  ```json
  {
    "limit": "integer (optional, default: 20)",
    "offset": "integer (optional, default: 0)",
    "sort_by": "string (e.g., 'updated_at')",
    "sort_order": "string ('asc' or 'desc')",
    "status": "string (optional, e.g., 'active', 'resolved')",
    "metadata": {
      "assistant_id": "string (optional)"
    }
  }
  ```

- **响应 (Response - 200 OK)**:

  ```json
  [
    {
      "thread_id": "string",
      "updated_at": "string (ISO 8601 format)",
      "status": "string",
      "values": {
        "messages": [
          // 消息对象的结构...
        ]
      },
      "metadata": {
        // 元数据...
      }
    }
  ]
  ```

#### **1.1.2 更新线程状态**

- **端点**: `PATCH /threads/{threadId}/state`
- **方法**: `PATCH`
- **描述**: 用于更新指定对话线程的内部状态。例如，在 UI 中上传文件后，会调用此接口将文件信息同步到后端状态中。
- **路径参数**:
  - `threadId`: `string` - 目标对话线程的 ID。
- **请求体 (Request Body)**:

  ```json
  {
    "values": {
      "files": {
        "file_id_1": "file_name_1.txt",
        "file_id_2": "image.png"
      }
      // ... 其他状态字段
    }
  }
  ```

- **响应 (Response - 200 OK)**:

  ```json
  {
    "status": "success",
    "updated_thread": {
      // 更新后的线程对象...
    }
  }
  ```

#### **1.1.3 文件上传 (推断)**

虽然代码中没有直接的文件上传实现，但一个完整的系统通常需要一个专门的接口来处理文件。

- **端点**: `PATCH /threads/{threadId}` 或 `POST /files`
- **方法**: `PATCH` / `POST`
- **描述**: 上传文件并将其与特定线程关联。请求的 `Content-Type` 可能是 `multipart/form-data`。
- **响应 (Response - 200 OK)**:

  ```json
  {
    "file_id": "string",
    "file_name": "string",
    "size": "integer"
  }
  ```

---

## 2. WebSocket API

WebSocket API 用于处理实时、流式的聊天交互。连接地址通常是 `apiUrl` 对应的 `ws` 或 `wss` 协议地址。

### **2.1 连接与消息流**

- **路径**: `/{assistantId}/stream`
- **描述**:
  1.  客户端（UI）通过此路径与指定 `assistantId` 的后端服务建立 WebSocket 连接。
  2.  连接建立后，客户端可以通过 `stream.submit()` 方法向服务器发送消息。
  3.  服务器在收到消息后，开始一个新的执行过程（Run），并通过同一连接以事件流（Event Stream）的形式向客户端推送实时更新。

### **2.2 客户端发送的消息格式**

当调用 `stream.submit()` 时，SDK 会将数据封装成以下格式发送给后端：

```json
{
  "input": {
    "messages": [
      {
        "id": "string (UUID)",
        "type": "human",
        "content": "string (用户输入的消息)"
      }
    ]
  },
  "config": {
    "recursion_limit": 100
    // ... 其他来自 Assistant 的配置
  },
  "checkpoint": "string (optional, 用于从中断点恢复)"
}
```

### **2.3 服务器推送的事件格式**

服务器通过 WebSocket 连接向客户端推送一系列事件，前端 SDK 负责解析这些事件并触发相应的回调。

- **事件示例**: `on_chat_model_stream`

  ```json
  {
    "event": "on_chat_model_stream",
    "run_id": "string",
    "data": {
      "chunk": "string (AI生成的文本片段)"
    }
  }
  ```

- **事件示例**: `on_tool_start`

  ```json
  {
    "event": "on_tool_start",
    "run_id": "string",
    "data": {
      "tool_name": "string (被调用的工具名称)",
      "tool_input": {
        // 工具的输入参数
      }
    }
  }
  ```

- **事件示例**: `on_stream_end`

  ```json
  {
    "event": "on_stream_end",
    "run_id": "string"
  }
  ```

- **中断事件 (Interrupt)**:

  ```json
  {
    "event": "interrupt",
    "run_id": "string",
    "data": {
      "checkpoint": "string (当前执行状态的快照)",
      "reason": "tool_approval (或其他原因)"
    }
  }
  ```

这些事件共同构成了从用户提问到 AI 回答的完整生命周期，使得 UI 能够实时、精细地展示每一步的进展。
