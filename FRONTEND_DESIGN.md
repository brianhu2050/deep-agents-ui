# Deep Agent UI - 前端设计文档

本文档概述了 `deep-agent-ui` 应用程序的前端架构、组件、状态管理和数据流。

## 技术栈

- **框架**: Next.js (React)
- **语言**: TypeScript
- **样式**: Tailwind CSS, shadcn/ui
- **API 通信**: `@langchain/langgraph-sdk`
- **状态管理**: React Context, `nuqs` (用于 URL 查询状态)

## 核心架构

应用程序围绕一个分层的 Provider 模式构建，该模式将不同的关注点分离开来：

1.  **`ClientProvider`**: 位于最顶层，负责初始化和提供与后端 API 通信的 `@langchain/langgraph-sdk` 客户端实例。
2.  **`ChatProvider`**: 封装了与聊天相关的状态和逻辑，利用 `useChat` 钩子来管理 WebSocket 连接和消息流。
3.  **UI 组件**: 使用来自 providers 的数据和函数来渲染 UI 并处理用户交互。

## 组件细分

### 1. `HomePage` (`/src/app/page.tsx`)

- **职责**: 应用程序的主入口点。管理应用程序级的状态，例如配置加载和对话框的可见性。
- **子组件**:
  - **`ConfigDialog`**: 允许用户输入和保存后端配置 (`deploymentUrl`, `assistantId`, `langsmithApiKey`)。
  - **`ClientProvider`**: 为其所有子组件提供 API 客户端。
  - **`HomePageInner`**: 渲染主聊天布局。

### 2. `HomePageInner` (`/src/app/page.tsx`)

- **职责**: 包含核心的聊天界面布局。管理 `threadId` 和侧边栏的可见性。
- **数据流**:
  - 从 `useClient` 钩子获取 API 客户端。
  - 使用 `useQueryState` 将 `threadId` 同步到 URL 查询参数。
  - 获取并显示当前的 `Assistant` 信息。

### 3. `ThreadList` (`/src/app/components/ThreadList.tsx`)

- **职责**: 在侧边栏中显示一个可滚动的对话线程列表。
- **功能**:
  - 获取和显示线程历史记录。
  - 允许用户选择一个线程以在主聊天视图中打开。
  - 显示需要注意的线程（有中断的线程）。
- **数据流**:
  - 使用 `swr` (可能是通过 `@langchain/langgraph-sdk` 的抽象) 来获取分页的线程数据。
  - 当用户选择一个线程时，调用 `onThreadSelect` 回调函数。

### 4. `ChatInterface` (`/src/app/components/ChatInterface.tsx`)

- **职责**: 渲染核心的聊天和交互区域。
- **子组件**:
  - **`MessageList`**: 显示聊天消息流。
  - **`MessageInput`**: 提供一个文本区域供用户输入消息。
  - **`InterruptPanel`**: 当 `useChat` 的 `interrupt` 状态为激活时，显示中断信息和操作。
  - **Dynamic UI Renderer**: 根据 `useChat` 返回的 `ui` 状态动态渲染自定义组件。
- **数据流**:
  - 从 `useChatContext` 钩子消费 `stream`、`messages`、`interrupt` 和其他聊天状态。
  - 调用 `sendMessage`、`resumeInterrupt` 等函数来与后端交互。

## 状态管理

### `useChat` (`/src/app/hooks/useChat.ts`)

这是应用程序中最重要的状态管理钩子。

- **职责**:
  - 封装 `@langchain/langgraph-sdk/react` 中的 `useStream` 钩子。
  - 管理 WebSocket 连接的整个生命周期。
  - 提供一个统一的接口 (`stream`, `messages`, `sendMessage`, `interrupt` 等) 供 UI 组件使用。
- **核心状态**:
  - `stream.messages`: 聊天消息数组。
  - `stream.values`: 包含 `todos`, `files`, `email`, `ui` 等的应用状态。
  - `stream.isLoading`: 一个布尔值，指示流是否正在等待来自后端的第一条消息。
  - `stream.interrupt`: 一个对象，包含有关当前执行中断的信息。

## 数据流总结

1.  **应用启动**: `HomePage` 加载配置，并使用该配置初始化 `ClientProvider`。
2.  **Assistant 获取**: `HomePageInner` 使用 `client.assistants.get` 或 `client.assistants.search` 来获取当前的 assistant 信息。
3.  **线程加载**: `ThreadList` 获取并显示对话线程。用户可以选择一个现有的线程，或者通过发送新消息来创建一个新线程。
4.  **聊天交互**:
    - 用户在 `MessageInput` 中输入消息并点击发送。
    - `sendMessage` 被调用，该函数通过 WebSocket 的 `submit` 事件将消息发送到后端。
    - 后端处理消息，并通过 WebSocket 将 `StateType` 的更新流式传输回前端。
    - `useStream` 钩子接收这些更新，并重新渲染 `ChatInterface` 及其子组件。
5.  **中断处理**:
    - 如果后端遇到中断，它会通过 WebSocket 发送一个 `interrupt` 事件。
    - `useChat` 的 `interrupt` 状态被更新。
    - `InterruptPanel` 显示中断信息和所需的操作。
    - 用户与 `InterruptPanel` 交互，触发 `resumeInterrupt`，然后通过 WebSocket 将 `resume` 命令发送回后端。
