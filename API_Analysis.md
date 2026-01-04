# deep-agent-ui API 分析

`deep-agent-ui` 使用 `@langchain/langgraph-sdk` 与后端进行通信。该 SDK 抽象了底层的 API 调用，提供了一套结合了 RESTful 请求和 WebSocket 实时通信的方案。

## 核心组件与概念

### 1. `Client` 对象

`Client` 是与后端进行 RESTful 通信的主要接口。

-   **初始化**: 在 `src/providers/ClientProvider.tsx` 中，通过以下方式创建 `Client` 实例：
    ```typescript
    const client = new Client({
      apiUrl: deploymentUrl,
      defaultHeaders: {
        "Content-Type": "application/json",
        "X-Api-Key": apiKey,
      },
    });
    ```
-   **作用**: 它负责发送所有非实时的 HTTP 请求，例如获取资源或修改状态。

### 2. `useStream` Hook

`useStream` 是处理实时双向通信的核心。

-   **初始化**: 在 `src/app/hooks/useChat.ts` 中，该 hook 被用于建立与后端的 WebSocket 连接。
    ```typescript
    const stream = useStream<StateType>({
      assistantId: activeAssistant?.assistant_id || "",
      client: client ?? undefined,
      threadId: threadId ?? null,
      // ... 其他配置
    });
    ```
-   **作用**:
    -   管理 WebSocket 连接的生命周期。
    -   通过 `stream.submit()` 函数向后端发送消息和指令。
    -   监听从服务器接收到的数据流，并实时更新前端状态（如消息列表 `stream.messages` 和共享状态 `stream.values`）。

### 3. 关键标识符

-   `deploymentUrl`: 后端 LangGraph API 的根 URL。
-   `assistantId`: 唯一标识后端某个特定代理（Assistant）的 ID。所有请求都会被路由到这个指定的助手。
-   `threadId`: 唯一标识一个对话线程的 ID。它允许多个独立的对话可以被保存、加载和继续。

## API 交互详解

### 1. 获取助手信息 (REST)

在应用加载时，前端需要获取当前 `assistantId` 对应的助手信息。

-   **API 调用**:
    -   `client.assistants.get(assistantId)`: 当 `assistantId` 是一个标准的 UUID 时，直接获取该助手。
    -   `client.assistants.search({ graphId: assistantId })`: 当 `assistantId` 不是 UUID（可能是一个图 ID）时，搜索该图下的所有助手，并通常选择一个默认的。
-   **代码位置**: `src/app/page.tsx` 中的 `fetchAssistant` 函数。

### 2. 线程管理

-   **加载线程 (WebSocket)**: 当用户选择一个已有的对话时，`threadId` 会被设置。`useStream` hook 会自动使用此 `threadId` 重新建立连接，并加载该线程的完整历史记录。
-   **创建新线程 (WebSocket)**: 当 `threadId` 为 `null` 时，在用户发送第一条消息后，`useStream` 会自动在后端创建一个新的线程，并通过 `onThreadId` 回调函数将新的 `threadId` 返回给前端。
-   **更新线程状态 (REST)**:
    -   **API 调用**: `client.threads.updateState(threadId, { values: { files } })`
    -   **描述**: 该调用用于修改特定线程的持久化状态。在本项目中，它被用来更新与线程关联的文件列表。
    -   **代码位置**: `src/app/hooks/useChat.ts` 中的 `setFiles` 函数。

### 3. 发送和接收消息 (WebSocket)

所有实时的聊天交互都通过 `useStream` hook 管理的 WebSocket 连接进行。

-   **API 调用**: `stream.submit(payload, options)`
-   **场景**:
    1.  **发送用户消息**:
        -   `payload`: `{ messages: [{ id: "...", type: "human", content: "..." }] }`
        -   **描述**: 将用户输入的新消息发送到后端进行处理。
    2.  **继续执行**:
        -   `payload`: `undefined`
        -   `options`: `{ interruptBefore: ["tools"] }` 或 `{ interruptAfter: ["tools"] }`
        -   **描述**: 当后端执行被中断（例如，等待用户确认工具调用）时，此调用用于继续执行流程。
    3.  **恢复中断**:
        -   `payload`: `null`
        -   `options`: `{ command: { resume: value } }`
        -   **描述**: 从一个中断状态恢复，并将一个值（`value`）传递回给图。
    4.  **结束线程**:
        -   `payload`: `null`
        -   `options`: `{ command: { goto: "__end__", update: null } }`
        -   **描述**: 强制将线程状态设置到结束节点，通常用于“标记为已解决”。
-   **接收消息**:
    -   后端通过 WebSocket 连接将一系列事件和数据块流式传输回前端。
    -   `useStream` hook 监听这些数据，将其解析为消息（`Message`）、状态更新（`StateType`）和中断信号（`Interrupt`），并更新相应的 React 状态，从而驱动 UI 的变化。
