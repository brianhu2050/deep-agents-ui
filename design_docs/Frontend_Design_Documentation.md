# 前端设计文档

## 1. 概述

本文件详细说明了 `deep-agent-ui` 前端应用的设计。该应用是使用 Next.js、React、TypeScript 和 Tailwind CSS 构建的，旨在为 LangGraph 后端提供一个用户友好的聊天界面。

## 2. 核心技术栈

-   **框架**: [Next.js](https://nextjs.org/) (App Router)
-   **语言**: [TypeScript](https://www.typescriptlang.org/)
-   **UI库**: [shadcn/ui](https://ui.shadcn.com/)
-   **状态管理**: React Context API 和 `nuqs` (用于URL查询参数状态)
-   **数据获取**: `@langchain/langgraph-sdk` 和 SWR (`useSWRInfinite` 用于线程列表)

## 3. 架构和组件设计

应用的核心架构围绕 Provider 和 Component 构建。

### 3.1. Providers (提供者)

Providers 用于在组件树中共享全局状态和逻辑。

-   **`ClientProvider`**:
    -   **作用**: 初始化并提供 `@langchain/langgraph-sdk` 的 `Client` 实例。
    -   **依赖**: `deploymentUrl` 和 `apiKey`。
    -   **用法**: 包裹整个应用，使得任何子组件都可以通过 `useClient()` hook 访问到SDK客户端。

-   **`ChatProvider`**:
    -   **作用**: 管理单个聊天会话的状态，包括消息历史、流式响应处理和输入状态。
    -   **依赖**: `activeAssistant`。
    -   **用法**: 包裹 `ChatInterface` 组件，为其提供聊天相关的所有上下文。

### 3.2. 主要页面和组件

#### **3.2.1. `HomePage` (`src/app/page.tsx`)**

这是应用的入口页面，负责整体布局和状态协调。

-   **职责**:
    1.  **配置管理**: 通过 `getConfig` 和 `saveConfig` 从 LocalStorage 加载和保存后端配置。如果配置不存在，则弹出 `ConfigDialog`。
    2.  **布局**: 使用 `ResizablePanelGroup` 构建可调整大小的侧边栏和主聊天窗口布局。
    3.  **状态协调**: 管理 `threadId` 和 `sidebar` 的状态（通过 `useQueryState` 同步到URL）。
    4.  **Assistant 获取**: 在 `HomePageInner` 中，根据配置的 `assistantId` 或 `graphId` 获取当前的 Assistant 信息。

#### **3.2.2. `ConfigDialog`**

-   **作用**: 一个模态框，用于输入和保存后端服务的URL、API密钥和Assistant ID。
-   **交互**:
    -   用户输入信息后，点击“Save”。
    -   `onSave` 回调被触发，将配置保存到 LocalStorage 并更新应用状态。

#### **3.2.3. `ThreadList`**

-   **作用**: 显示在侧边栏的对话线程列表。
-   **功能**:
    1.  **数据获取**: 使用 `useSWRInfinite` 分页加载线程列表。
    2.  **线程选择**: 用户点击一个线程时，通过 `onThreadSelect` 回调更新全局的 `threadId`。
    3.  **新线程**: 提供了创建新线程的入口。
    4.  **实时更新**: 当 `ChatProvider` 中的对话历史发生变化时，可以通过 `onHistoryRevalidate` 回调来触发线程列表的刷新。

#### **3.2.4. `ChatInterface`**

-   **作用**: 核心的聊天界面，负责消息的显示和用户输入的处理。
-   **功能**:
    1.  **消息显示**: 渲染来自 `useStream` hook 的消息列表，包括用户消息、AI消息以及中间步骤（如工具调用）。
    2.  **输入框**: 提供一个文本输入区域和发送按钮。当用户发送消息时，调用 `useStream` 提供的 `sendMessage` 方法。
    3.  **流式处理**: 实时渲染从 `useStream` hook接收到的数据块，实现打字机效果。
    4.  **状态显示**: 显示当前AI的思考状态（例如，“Assistant is typing...”、“Tool in progress...”)。

## 4. 数据流和状态管理

1.  **应用启动**: `HomePage` 尝试从 LocalStorage 加载配置。
2.  **配置加载**:
    -   如果成功，配置被设置到 state 中，`ClientProvider` 被初始化。
    -   如果失败，`ConfigDialog` 被打开。
3.  **Assistant 加载**: `HomePageInner` 使用 `useClient` hook 获取SDK客户端，并调用 `client.assistants.search` 或 `get` 来获取 Assistant 信息。
4.  **线程交互**:
    -   `ThreadList` 使用 `useSWRInfinite` 和 `client.threads.search` 加载线程。
    -   用户选择一个线程后，`threadId` 在URL中被更新。
    -   `ChatInterface` 根据 `threadId` 从 `useStream` hook 获取并显示该线程的消息。
5.  **聊天交互**:
    -   用户在 `ChatInterface` 中输入消息。
    -   `sendMessage` (来自 `useStream`) 被调用，它内部使用 `client.runs.stream`。
    -   `useStream` hook 负责处理底层的流式数据，并将更新后的消息列表和运行状态暴露给 `ChatInterface` 进行渲染。
    -   聊天结束后，`onHistoryRevalidate` 被调用，触发 `ThreadList` 刷新。

---
