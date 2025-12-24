# API 设计文档

本文档详细介绍了 Deep Agent UI 后端API的设计。前端应用程序使用此API与基于LangGraph的代理进行通信。

## 概述

后端API围绕两个核心概念构建：

1.  **线程 (Threads)**：表示与AI助手的对话。
2.  **流 (Streams)**：支持客户端和服务器之间的实时、双向通信。

该API通过 `@langchain/langgraph-sdk` 进行抽象，该SDK简化了与后端的交互。

## 认证

所有API请求都必须使用 LangSmith API密钥进行认证。该密钥必须包含在每个请求的 `X-Api-Key` 头中。

```
X-Api-Key: YOUR_LANGSMITH_API_KEY
```

## API 端点

### 线程管理 (RESTful)

#### `POST /threads/search`

搜索并检索线程列表。

**请求体**

```json
{
  "limit": 20,
  "offset": 0,
  "sortBy": "updated_at",
  "sortOrder": "desc",
  "status": "active", // or "idle", "interrupted", "finished"
  "metadata": {
    "assistant_id": "YOUR_ASSISTANT_ID"
  }
}
```

**响应**

```json
[
  {
    "thread_id": "unique-thread-id",
    "updated_at": "2024-07-29T12:00:00Z",
    "status": "active",
    "values": {
      "messages": [
        { "type": "human", "content": "你好" },
        { "type": "ai", "content": "你好！有什么可以帮你的吗？" }
      ]
    }
  }
]
```

#### `POST /threads/{thread_id}/state`

更新特定线程的状态。

**请求体**

```json
{
  "values": {
    "files": {
      "file1.txt": "文件内容"
    }
  }
}
```

**响应**

```json
{
  "status": "success"
}
```

### 聊天功能 (WebSocket)

#### `WS /threads/ws/{thread_id}`

与特定线程建立 WebSocket 连接。

**协议**

连接建立后，客户端和服务器可以通过 WebSocket 连接交换JSON消息。

**客户端到服务器的消息**

*   **提交 (Submit)**：向聊天机器人发送一条新消息。

    ```json
    {
      "type": "submit",
      "payload": {
        "messages": [{ "type": "human", "content": "我想订一张披萨" }]
      }
    }
    ```

*   **继续 (Continue)**：在中断后继续执行。

    ```json
    {
      "type": "continue"
    }
    ```

**服务器到客户端的消息**

*   **更新 (Update)**：发送聊天状态的更新，包括新消息、待办事项、文件等。

    ```json
    {
      "type": "update",
      "payload": {
        "messages": [
          { "type": "human", "content": "我想订一张披萨" },
          { "type": "ai", "content": "好的，您想要什么尺寸的？" }
        ],
        "todos": [],
        "files": {}
      }
    }
    ```

*   **中断 (Interrupt)**：表示聊天机器人已暂停执行，正在等待用户输入。

    ```json
    {
      "type": "interrupt"
    }
    ```
