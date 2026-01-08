
# Deep Agent UI 后端 API 分析

## 简介

Deep Agent UI 通过 `@langchain/langgraph-sdk` 与后端进行通信。这个 SDK 抽象了底层的通信细节，使得前端能够通过两种主要方式与后端交互：

1.  **WebSocket**: 用于处理实时的、有状态的聊天会话。
2.  **RESTful API**: 用于管理（如搜索和更新）聊天线程。

这两种通信方式共同为用户提供了一个无缝、动态的交互体验。

## 认证机制

所有对后端 API 的请求都必须经过认证。认证方式是通过在 HTTP 请求头中包含一个 API 密钥。

-   **Header**: `X-Api-Key`
-   **Value**: 用户的 LangSmith API 密钥

这个密钥在 `useThreads.ts` 中被明确设置，并由 `@langchain/langgraph-sdk` 的客户端实例在所有后续请求中自动添加。

## 核心交互

### 1. 实时聊天 (WebSocket)

实时聊天功能是整个应用的核心，它由 `useChat.ts` 中的 `useStream` hook 提供支持。这个 hook 建立并管理一个到后端 LangGraph agent 的 WebSocket 连接。

-   **连接**: 当 `useStream` hook 初始化时，它会根据提供的 `threadId` 连接到后端的 WebSocket 服务。如果 `threadId` 不存在，一个新的线程将被创建。
-   **有状态通信**: 连接是**有状态的**。这意味着服务器会为每一个 `threadId` 维护一个独立的会话状态。

#### 主要操作

-   **发送消息 (`stream.submit`)**:
    -   **功能**: 向当前聊天线程发送消息或命令。这是用户与 agent 交互的主要方式。
    -   **示例**: 当用户在输入框中输入消息并点击发送时，`sendMessage` 函数会被调用，它内部使用 `stream.submit` 来发送包含新消息的 payload。
    -   **数据格式**:
        ```json
        {
          "messages": [
            { "id": "uuid-v4", "type": "human", "content": "用户输入的消息" }
          ]
        }
        ```

-   **更新线程状态 (`client.threads.updateState`)**:
    -   **功能**: 直接修改和更新当前线程的状态。这在 `useChat.ts` 的 `setFiles` 函数中有体现，用于更新与线程关联的文件。
    -   **方法**: 虽然这是通过 RESTful API 端点实现的，但它在功能上与实时聊天密切相关。
    -   **端点**: `PATCH /threads/{thread_id}`
    -   **数据格式**:
        ```json
        {
          "values": { "files": { "filename.txt": "file_content_base64" } }
        }
        ```

### 2. 线程管理 (RESTful API)

线程管理功能允许用户查看、搜索和筛选他们的聊天历史记录。这部分功能由 `useThreads.ts` 中的 `useSWRInfinite` hook 实现，它会定期调用后端的 RESTful API。

-   **客户端**: 使用 `@langchain/langgraph-sdk` 中的 `Client` 类来创建一个 API 客户端。
-   **分页**: `useSWRInfinite` 实现了无限滚动的功能，通过 `offset` 和 `limit` 参数来分页加载线程数据。

#### 主要操作

-   **搜索线程 (`client.threads.search`)**:
    -   **功能**: 根据指定的条件搜索和筛选线程。
    -   **方法**: `GET`
    -   **端点**: `/threads`
    -   **查询参数**:
        -   `limit`: 每一页返回的线程数量。
        -   `offset`: 数据偏移量，用于分页。
        -   `sortBy`: 排序字段（例如 `updated_at`）。
        -   `sortOrder`: 排序顺序（`desc` 或 `asc`）。
        -   `status`: 根据线程状态进行筛选（例如 `pending`, `done`）。
        -   `metadata`: 根据元数据进行筛选（例如 `assistant_id`）。
    -   **响应格式**:
        ```json
        [
          {
            "thread_id": "unique-thread-id",
            "updated_at": "2023-10-27T10:00:00Z",
            "status": "done",
            "values": {
              "messages": [
                { "type": "human", "content": "你好" },
                { "type": "ai", "content": "你好！有什么可以帮助你的吗？" }
              ]
            }
          }
        ]
        ```

## 总结

| 功能 | 通信方式 | 主要 Hook/Client | 关键方法 | 描述 |
| :--- | :--- | :--- | :--- | :--- |
| **实时聊天** | WebSocket | `useStream` | `stream.submit` | 发送消息和命令，实现与 agent 的实时交互。 |
| **状态更新** | RESTful API | `Client` | `client.threads.updateState` | 在聊天会话中，直接修改线程的持久化状态。 |
| **线程列表** | RESTful API | `useSWRInfinite` | `client.threads.search` | 分页加载和展示用户的聊天历史记录。 |

这种架构将实时交互和常规数据管理清晰地分离开来，使得应用既高效又易于维护。
