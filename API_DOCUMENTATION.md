# Deep Agent UI API 对接说明文档

## 概述

本文档旨在详细说明 Deep Agent UI 前端如何与后端 API 进行交互。前端与后端之间的通信主要通过两种方式进行：

1.  **WebSocket**: 用于实时聊天功能，实现双向、有状态的通信。
2.  **RESTful API**: 用于获取历史对话线程等非实时数据，实现无状态的请求-响应通信。

这两种通信方式都由 `@langchain/langgraph-sdk` 库提供支持，该库封装了底层的通信细节，为前端开发提供了便利的接口。

---

## 1. WebSocket 通信 (实时聊天)

WebSocket 通信是实现实时聊天功能的核心。前端通过 `useStream` hook (来自 `@langchain/langgraph-sdk/react`) 与后端建立一个持久的 WebSocket 连接。

### 1.1 连接建立

-   **Endpoint**: WebSocket 的连接地址由后端服务的 `deploymentUrl` 决定。
-   **`assistant_id`**: 在建立连接时，需要提供一个 `assistant_id`，用于标识当前聊天的 AI 助手。
-   **`thread_id`**: `thread_id` 用于标识一个特定的对话线程。如果提供了 `thread_id`，则会加载现有的对话；否则，后端会创建一个新的对话线程。

### 1.2 消息格式

通过 WebSocket 发送和接收的消息都遵循特定的 JSON 格式。

#### 1.2.1 前端发送的消息 (Client -> Server)

当前端用户发送一条新消息时，会通过 `stream.submit()` 方法向后端发送一个消息对象。

-   **`messages`**: 一个包含消息对象的数组。
-   **`id`**: 每条消息都有一个由 UUID 生成的唯一标识符。
-   **`type`**: 消息类型，对于用户发送的消息，固定为 `human`。
-   **`content`**: 消息的具体内容。

**示例:**

```json
{
  "messages": [
    {
      "id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
      "type": "human",
      "content": "你好，请问你叫什么名字？"
    }
  ]
}
```

#### 1.2.2 后端返回的消息 (Server -> Client)

后端通过 WebSocket 连接实时返回 AI 助手的响应。响应的数据结构与前端发送的类似，但 `type` 字段通常为 `ai`。

**示例:**

```json
{
  "messages": [
    {
      "id": "b2c3d4e5-f6a1-b2c3-d4e5-f6a1b2c3d4e5",
      "type": "ai",
      "content": "我是一个 AI 助手，你可以叫我小助手。"
    }
  ]
}
```

---

## 2. RESTful API 通信 (数据查询)

RESTful API 主要用于获取历史对话线程等非实时数据。前端通过 `@langchain/langgraph-sdk` 的 `Client` 实例来调用这些 API。

### 2.1 API 端点

-   **Base URL**: 所有 RESTful API 的基础 URL 都由后端服务的 `deploymentUrl` 决定。

### 2.2 认证

-   **`X-Api-Key`**: 所有对 RESTful API 的请求都需要在请求头中包含一个有效的 API 密钥 (`X-Api-Key`)。这个密钥用于验证请求的合法性。

### 2.3 主要 API

#### 2.3.1 获取对话线程列表 (`/threads`)

-   **Method**: `GET`
-   **Description**: 此端点用于获取一个对话线程的列表，支持分页和筛选。
-   **Query Parameters**:
    -   `limit`: 每页返回的记录数 (默认为 20)。
    -   `offset`: 分页查询的偏移量。
    -   `sort_by`: 排序字段 (例如 `updated_at`)。
    -   `sort_order`: 排序顺序 (`asc` 或 `desc`)。
    -   `status`: 根据线程状态进行筛选。
-   **Response**:
    -   返回一个包含线程对象的数组。每个线程对象都包含了 `thread_id`、`updated_at`、`status` 等信息。

**示例响应:**

```json
[
  {
    "thread_id": "thread_abc123",
    "updated_at": "2024-07-30T10:00:00Z",
    "status": "active",
    "values": {
      "messages": [
        { "type": "human", "content": "你好" },
        { "type": "ai", "content": "你好，有什么可以帮你的吗？" }
      ]
    }
  },
  {
    "thread_id": "thread_def456",
    "updated_at": "2024-07-29T15:30:00Z",
    "status": "resolved",
    "values": {
      "messages": [
        { "type": "human", "content": "请帮我预定一张去北京的机票" },
        { "type": "ai", "content": "好的，正在为您查询航班信息。" }
      ]
    }
  }
]
```

---

## 3. 总结

Deep Agent UI 的前后端通信架构清晰、高效。通过结合使用 WebSocket 和 RESTful API，系统既保证了实时聊天的流畅性，又实现了对历史数据的高效查询。`@langchain/langgraph-sdk` 库在其中扮演了关键角色，极大地简化了前端的开发工作。
