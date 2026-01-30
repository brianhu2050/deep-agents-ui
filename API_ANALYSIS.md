# Deep Agent UI - API 分析

本文档详细分析了 `deep-agent-ui` 前端应用程序与其后端服务之间所需的 API 交互。

## 概述

`deep-agent-ui` 采用混合通信模型，将 RESTful API 用于状态管理，将 WebSocket 用于实时、双向的聊天通信。所有 API 交互均通过 `@langchain/langgraph-sdk` 库进行抽象。

## 认证

所有对后端 API 的请求都必须包含一个 API 密钥以进行认证。该密钥在 `X-Api-Key` HTTP 头中提供。

---

## RESTful API 端点

RESTful API 主要用于管理资源，如 assistants 和 threads。

### 1. Assistants

#### `GET /assistants/{assistant_id}`

- **描述**: 根据指定的 ID 检索单个 `Assistant` 的详细信息。
- **参数**:
  - `assistant_id` (路径参数): 要检索的 assistant 的唯一标识符。
- **成功响应 (`200 OK`)**:
  - 返回一个 JSON 对象，其中包含 `Assistant` 的详细信息。

#### `POST /assistants/search`

- **描述**: 搜索 `Assistant` 资源。UI 使用此端点通过 `graphId` 查找默认的 assistant。
- **请求体**:
  ```json
  {
    "graphId": "string",
    "limit": "integer"
  }
  ```
- **成功响应 (`200 OK`)**:
  - 返回一个 `Assistant` 对象数组，这些对象与搜索条件匹配。

### 2. Threads

#### `PATCH /threads/{thread_id}`

- **描述**: 更新特定 `Thread` 的状态。UI 使用此端点来更新与线程关联的文件。
- **参数**:
  - `thread_id` (路径参数): 要更新的线程的唯一标识符。
- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "file_name.txt": "file_content"
      }
    }
  }
  ```
- **成功响应 (`200 OK`)**:
  - 返回更新后的线程状态。

#### `POST /threads` (由 SDK 推断)

- **描述**: 创建一个新的 `Thread`。当用户在没有现有 `threadId` 的情况下发送第一条消息时，`useStream` 钩子会自动处理此操作。
- **成功响应 (`200 OK`)**:
  - 返回新创建的线程的详细信息，包括 `thread_id`。

---

## WebSocket API

WebSocket API 用于处理实时的、流式的聊天交互。连接由 `useStream` 钩子管理。

- **连接端点**: `wss://{deploymentUrl}/...` (具体路径由 SDK 处理)

### 客户端到服务器的事件

#### `submit`

- **描述**: 客户端向服务器发送消息或命令。这是所有用户输入和交互的核心事件。
- **Payload 结构**:
  - **发送消息**:
    ```json
    {
      "messages": [
        { "id": "uuid", "type": "human", "content": "用户消息" }
      ],
      "config": { "recursion_limit": 100, ... }
    }
    ```
  - **继续执行**:
    ```json
    {
      "config": { ... },
      "interruptBefore": ["tools"]
    }
    ```
  - **从中断恢复**:
    ```json
    {
      "command": { "resume": "..." }
    }
    ```

### 服务器到客户端的事件

服务器通过 WebSocket 连接将状态更新流式传输回客户端。

#### 状态更新

- **描述**: 服务器发送 `StateType` 数据模型的增量更新。
- **Payload 结构**:
  ```json
  {
    "messages": [ ... ],
    "todos": [ ... ],
    "files": { ... },
    "email": { ... },
    "ui": { ... }
  }
  ```
  - `messages`: 聊天消息的完整列表。
  - `todos`: 待办事项列表。
  - `files`: 与线程关联的文件。
  - `email`: 邮件草稿或详细信息。
  - `ui`: 用于在前端渲染自定义 UI 组件的动态数据。

#### 中断

- **描述**: 服务器通知客户端执行已暂停，等待用户输入或操作。
- **Payload 结构**:
  - 包含有关中断点和所需操作的详细信息。
