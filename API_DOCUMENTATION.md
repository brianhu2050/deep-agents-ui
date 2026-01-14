# Deep Agent UI API 对接说明文档

## 1. 概述

`deep-agent-ui` 是一个专为与基于 **LangGraph** 构建的 Agent 服务进行交互而设计的前端应用。它并非一个通用的聊天前端，其所有后端通信都强依赖于 `@langchain/langgraph-sdk` 库所定义的协议。

因此，要与此 UI 对接，**后端服务必须是一个兼容 LangGraph SDK 的 Agent 服务**。

该前端应用通过两种主要方式与后端进行通信：

1.  **RESTful API**: 用于获取和管理非实时性数据，例如助手（Assistant）信息和历史会话（Thread）列表。
2.  **WebSocket**: 用于处理核心的实时聊天功能，通过流式协议（Stream Protocol）接收 Agent 运行过程中的每一步更新。

这两种通信方式均由 `@langchain/langgraph-sdk` 中的 `Client` 对象和 `useStream` Hook 进行封装，前端代码不直接调用原生的 `fetch` 或 `WebSocket` API。

## 2. `@langchain/langgraph-sdk` 的核心角色

这个 SDK 是前端与后端之间的“翻译官”和“通信官”，它承担了所有底层通信的细节：

*   **`Client` 类**: `src/providers/ClientProvider.tsx` 文件中会初始化一个全局的 `Client` 实例。前端通过调用此实例上的方法（如 `client.assistants.get()`、`client.threads.search()`）来发起 RESTful API 请求。
*   **`useStream` Hook**: `src/app/hooks/useChat.ts` 文件中使用的 `useStream` Hook 是实现实时聊天的核心。它负责建立和管理与后端 WebSocket 服务的连接，处理消息的发送（`submit`）、接收流式数据、处理中断（interrupt）等复杂逻辑。

## 3. 认证机制

所有对后端的请求（包括 REST API 和 WebSocket 连接）都依赖于一个 API Key 进行认证。

*   **认证方式**: HTTP Header
*   **Header 名称**: `X-Api-Key`
*   **值**: 用户在 UI 的设置对话框中配置的 `LangSmith API Key`。

后端服务必须验证此 Header 以确保请求的合法性。

## 4. 后端 API 详解

### 4.1 RESTful API 端点

后端需要实现以下与 LangGraph SDK 兼容的 RESTful API 接口。

#### 4.1.1 助手 (Assistants)

*   **`GET /assistants`**
    *   **功能**: 搜索/列出助手。UI 使用此接口根据 `graph_id` 查找默认的助手。
    *   **SDK 调用**: `client.assistants.search({ graphId: ... })`
    *   **查询参数示例**: `?graph_id=my-graph&limit=100`
    *   **成功响应 (200 OK)**: 返回一个包含助手对象的数组。

*   **`GET /assistants/{assistant_id}`**
    *   **功能**: 获取指定 ID 的助手的详细信息。
    *   **SDK 调用**: `client.assistants.get(assistant_id)`
    *   **成功响应 (200 OK)**: 返回一个助手对象。

#### 4.1.2 会话 (Threads)

*   **`GET /threads`**
    *   **功能**: 搜索/列出历史会话，用于在 UI 左侧显示会话列表。
    *   **SDK 调用**: `client.threads.search({ limit, offset, ... })`
    *   **关键查询参数**:
        *   `limit`: 分页大小 (e.g., `20`)
        *   `offset`: 分页偏移量
        *   `sort_by`: `updated_at`
        *   `sort_order`: `desc`
        *   `metadata.assistant_id`: 用于过滤特定助手创建的会话。
    *   **成功响应 (200 OK)**: 返回一个包含会话对象的数组。每个会话对象中应包含 `values` 字段，其中有 `messages` 列表，UI 会用此信息生成会话的标题和描述。

*   **`PATCH /threads/{thread_id}/state`**
    *   **功能**: 更新指定会话的状态。UI 目前用它来同步文件上传的状态。
    *   **SDK 调用**: `client.threads.updateState(thread_id, { values: { files: ... } })`
    *   **请求体**: 包含 `values` 字段，其结构需与 LangGraph 的状态图 (StatefulGraph) 匹配。例如: `{ "values": { "files": { "file1.txt": "content" } } }`
    *   **成功响应 (200 OK)**: 返回更新后的会话状态。

### 4.2 WebSocket 实时流协议

这是实现 Agent 实时交互的核心。当用户进入一个聊天会话时，`useStream` Hook 会尝试连接到后端的 WebSocket 服务。

*   **连接端点 (Endpoint)**: 通常是 `/threads/{thread_id}/stream` 或类似的路径格式，由 LangGraph SDK 定义。
*   **核心交互流程**:
    1.  **建连**: 前端通过 `useStream` Hook，携带认证信息（`X-Api-Key`）发起 WebSocket 连接。
    2.  **发送数据 (`submit`)**: 当用户发送消息、批准工具调用或继续执行时，前端调用 `stream.submit()`。SDK 将这些操作和数据打包成特定格式的 JSON 消息，通过 WebSocket 发送给后端。
    3.  **接收数据流**: 后端 Agent 在接收到消息并开始执行后，必须**以流的形式**将执行过程中的每一个步骤、每一次状态变更，通过 WebSocket 发送回前端。

*   **数据流内容**: 后端发送回的流数据必须符合 LangGraph Stream Protocol。这些数据会被 `useStream` Hook 解析，并实时更新前端状态。关键的流数据类型包括：
    *   **消息块 (Message Chunks)**: AI 消息的 token 流，用于实现打字机效果。
    *   **状态更新 (State Updates)**: LangGraph 状态图中任何值的变化。UI 期望的状态（定义在 `src/app/hooks/useChat.ts` 的 `StateType` 中）至少包含：
        ```typescript
        {
          "messages": Message[], // 消息列表
          "todos": TodoItem[],   // 任务列表
          "files": Record<string, string>, // 文件
          // ... 其他自定义状态
        }
        ```
        后端 LangGraph 的 `StatefulGraph` 的状态定义必须与此结构兼容或为其超集。
    *   **中断 (Interrupts)**: 当 Agent 执行到需要人类输入的步骤时（例如，工具调用需要批准），后端应发送一个 `interrupt` 事件。`useStream` Hook 会捕获此事件，并更新 `stream.interrupt` 状态，UI 则会根据此状态渲染出相应的提示（如“工具调用批准”卡片）。

## 5. 总结：后端实现要求

为了与 `deep-agent-ui` 成功对接，后端服务必须满足以下条件：

1.  **基于 LangGraph 实现**: 核心业务逻辑应构建在 LangGraph 的 `StatefulGraph` 之上。
2.  **兼容 LangGraph SDK**: 必须暴露与 `@langchain/langgraph-sdk` 完全兼容的 REST API 和 WebSocket 接口。最简单的方式是直接使用 LangGraph 提供的 `add_routes` 功能来部署服务。
3.  **匹配的状态结构**: 后端 LangGraph 的状态图 (State) 定义必须与前端 `StateType` 的核心字段（`messages`, `todos`, `files`等）保持一致。
4.  **支持 `X-Api-Key` 认证**: 必须能解析并验证 `X-Api-Key` Header。

遵循以上规范，即可确保 `deep-agent-ui` 能够正确地与后端服务进行数据交互和实时通信。
