# Deep Agent UI - API 规范

## 1. 概述

本文档定义了 Deep Agent UI 前端与后端 LangGraph API 之间的通信接口。该 API 支持两种主要的通信方式：

1.  **HTTP REST API**：用于管理和修改持久化的线程状态。
2.  **WebSocket API**：用于实时、双向的聊天消息和流式事件通信。

## 2. 认证

所有对后端 API 的请求（包括 HTTP 和 WebSocket）都必须包含一个 `X-Api-Key` 请求头，用于身份验证。

```
X-Api-Key: YOUR_API_KEY
```

## 3. 数据模型

### 3.1 Message

`Message` 对象代表聊天中的一条消息。

| 字段      | 类型     | 描述                               |
| :-------- | :------- | :--------------------------------- |
| `id`      | `string` | 消息的唯一标识符 (UUID v4)         |
| `type`    | `string` | 消息类型，如 `human`、`ai`、`tool` |
| `content` | `string` | 消息的文本内容                     |

**示例:**

```json
{
  "id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "type": "human",
  "content": "你好，世界！"
}
```

### 3.2 State

`State` 对象代表一个线程在特定时间点的完整状态。

| 字段       | 类型                  | 描述                                     |
| :--------- | :-------------------- | :--------------------------------------- |
| `messages` | `Message[]`           | 当前线程中的消息列表                     |
| `todos`    | `TodoItem[]`          | 待办事项列表                             |
| `files`    | `Record<string, string>` | 文件字典，键为文件名，值为文件内容 |
| `...`      | `any`                 | 其他自定义状态字段                       |

**示例:**

```json
{
  "messages": [
    {
      "id": "...",
      "type": "human",
      "content": "帮我把这个文件存起来"
    }
  ],
  "todos": [],
  "files": {
    "example.txt": "这是文件的内容。"
  }
}
```

## 4. HTTP REST API

### 4.1 更新线程状态

此端点用于修改或更新指定线程的状态。这通常用于非聊天操作，例如上传文件。

-   **Endpoint**: `POST /threads/{thread_id}/state`
-   **Method**: `POST`
-   **URL 参数**:
    -   `thread_id` (string, required): 目标线程的唯一标识符。
-   **Request Body**:
    请求体包含一个 `values` 字段，其内容为要更新的状态。

**示例请求：**

```json
{
  "values": {
    "files": {
      "document.pdf": "JVBERi0xLjQKJ..."
    }
  }
}
```

-   **响应**:
    -   `200 OK`: 状态更新成功。
    -   `404 Not Found`: 找不到指定的线程。
    -   `401 Unauthorized`: 认证失败。

## 5. WebSocket API

WebSocket API 是实现实时聊天功能的核心。它允许在客户端和服务器之间进行全双工通信，以流式传输消息和状态更新。

### 5.1 连接

WebSocket 连接由 `@langchain/langgraph-sdk` 客户端库在 `useStream` hook 中自动管理。连接 URL 基于 `Client` 初始化时提供的 `apiUrl`。

### 5.2 从客户端到服务器的消息

客户端通过 `stream.submit` 方法向服务器发送消息。

#### 5.2.1 提交新消息

当用户发送新消息时，客户端会提交一个包含消息内容的对象。

**示例 Payload:**

```json
{
  "input": {
    "messages": [
      {
        "id": "...",
        "type": "human",
        "content": "下一个任务是什么？"
      }
    ]
  },
  "config": {
    "recursion_limit": 100
  }
}
```

#### 5.2.2 发送控制指令

客户端可以发送不含消息体的指令来控制服务器上的执行流程。

**示例 Payload (结束对话):**

```json
{
  "command": {
    "goto": "__end__",
    "update": null
  }
}
```

**示例 Payload (从中断处恢复):**

```json
{
  "command": {
    "resume": "这是用户提供的额外信息。"
  }
}
```

### 5.3 从服务器到客户端的消息 (Stream Events)

服务器通过 WebSocket 连接向客户端发送一系列事件，以实时更新 UI。

-   **State Patch**: 对线程 `State` 的部分更新。客户端应用这些补丁来保持与服务器状态的同步。
-   **Messages**: 聊天中的新消息，通常来自 AI 助手或工具。
-   **Interrupt**: 当执行流程暂停并需要用户输入时发送。
-   **Finish/Error**: 当执行流正常完成或遇到错误时发送。

这些事件由 `useStream` hook 内部处理，并相应地更新 `stream.messages`、`stream.values` 和 `stream.interrupt` 等状态。
