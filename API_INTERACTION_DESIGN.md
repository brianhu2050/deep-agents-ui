# Deep Agent UI - API 交互说明

## 1. 概述

Deep Agent UI 是一个基于 Next.js 的前端应用，旨在为用户提供一个与基于 LangGraph 构建的智能代理进行交互的界面。前端与后端服务之间的所有通信都通过 `@langchain/langgraph-sdk` 这个专用的 JavaScript SDK 来完成。该 SDK 抽象了底层的网络请求细节，为开发者提供了一套简洁的 API 来管理助手（Assistants）、线程（Threads）和消息流。

## 2. 通信协议

该架构采用了两种主要的通信协议，以兼顾效率和实时性：

-   **HTTPS (RESTful API)**: 用于执行状态无关的、一次性的请求。这包括获取助手列表、查询特定助手信息、创建新的聊天线程等操作。这些操作通常是同步的，客户端发起请求后等待服务器返回完整响应。
-   **WebSocket**: 用于实现客户端与服务器之间的实时、双向通信。在聊天场景中，当用户发送一条消息后，后端代理开始处理，并可能产生一系列中间步骤或思考过程。WebSocket 使得服务器能够将这些更新以事件流（Stream）的形式实时推送给前端，前端接收到后可以即时更新界面，从而极大地提升了用户体验。

`@langchain/langgraph-sdk` 在内部封装了这两种协议的使用。开发者在调用 SDK 方法时，无需关心具体使用了哪种协议。例如，获取助手信息可能是一个 RESTful 调用，而执行聊天流则会自动切换到 WebSocket 连接。

## 3. 认证机制

后端 API 通过 HTTP 请求头中的 `X-Api-Key` 字段进行认证。

-   **密钥提供**: 用户需要在 Deep Agent UI 的设置界面中配置 `Langsmith API Key`。
-   **请求注入**: 前端的 `ClientProvider` 在初始化 `@langchain/langgraph-sdk` 的 `Client` 实例时，会将此 API Key 作为 `defaultHeaders` 的一部分。
-   **安全传输**: 所有请求都通过 HTTPS 发送，确保 API Key 在传输过程中的安全。

每次客户端通过 SDK 发起请求时，这个 `X-Api-Key` 都会被自动添加到请求头中，由后端服务器进行验证。

## 4. 核心交互流程

### 4.1 应用初始化与客户端配置

1.  **加载配置**: 应用启动时，会从本地存储（`localStorage`）或配置文件中读取后端服务的 `deploymentUrl`（API 地址）、`assistantId`（默认助手 ID）以及 `langsmithApiKey`。
2.  **实例化 SDK 客户端**: 使用上述配置信息，通过 `new Client(...)` 创建一个 SDK 客户端实例。这个实例被注入到应用的 React Context (`ClientProvider`) 中，供所有子组件使用。

### 4.2 获取助手（Assistant）信息

1.  **触发获取**: 在应用主页加载时，会根据配置的 `assistantId` 来获取助手的详细信息。
2.  **两种模式**:
    -   如果 `assistantId` 是一个标准的 UUID，应用会直接调用 `client.assistants.get(assistantId)` 来精确获取该助手。
    -   如果 `assistantId` 是一个图（Graph）的名称，应用会调用 `client.assistants.search({ graphId: ... })` 来查询该图下的所有助手，并通常会选择一个系统默认的助手进行展示。
3.  **渲染 UI**: 获取到助手信息后，前端会将其展示在界面上。

### 4.3 聊天交互（基于线程）

1.  **创建或选择线程**:
    -   用户可以通过点击“New Thread”按钮来创建一个新的聊天会话。在 SDK 层面，这对应着创建一个新的线程（Thread），并获得一个唯一的 `threadId`。
    -   用户也可以从线程历史列表中选择一个已有的线程，以继续之前的对话。
2.  **发送消息**:
    -   当用户在输入框中输入消息并发送时，前端会调用与消息发送相关的 SDK 方法。
    -   该方法会将用户输入的内容、当前的 `threadId` 以及 `assistantId` 一同发送到后端。
3.  **数据流式传输与处理 (Streaming)**:
    -   后端服务接收到请求后，开始执行 LangGraph 代理。
    -   执行过程中，代理的每一个步骤、状态变化或生成的部分响应，都会通过 WebSocket 连接以事件流的形式发送回前端。
    -   前端的 `ChatProvider` 或相关组件会监听这些事件，并根据事件类型实时更新 UI。例如：
        -   显示“Agent is thinking...”状态。
        -   逐步展示代理生成的文本响应。
        -   渲染代码块、工具调用等特定类型的消息。
4.  **交互结束**: 当代理完成所有操作后，会发送一个结束事件。此时，WebSocket 连接可能会关闭，前端则完成了本次交互的最终渲染。整个线程的对话历史被保留，以便用户后续查看。
