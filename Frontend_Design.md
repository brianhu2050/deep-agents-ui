# Deep Agent UI 前端设计文档

本文档详细阐述了 `deep-agent-ui` 的前端架构、核心组件及其功能，旨在提供一个清晰的设计蓝图。

## 1. 整体架构

`deep-agent-ui` 是一个使用 **Next.js** 构建的 React 单页应用（SPA），采用 **TypeScript** 以确保代码的类型安全。其架构围绕着清晰的状态管理和组件化设计，核心可以分为三个层次：

1.  **Providers (数据提供层)**: 位于 `src/providers`，负责全局状态的管理和与后端服务的连接。

    - `ClientProvider`: 初始化并提供 `@langchain/langgraph-sdk` 的客户端实例，供整个应用访问。
    - `ChatProvider`: 管理当前聊天会话的状态，包括消息、工具调用、中断等。

2.  **Hooks (逻辑钩子层)**: 位于 `src/app/hooks`，封装了核心的业务逻辑，实现了 UI 与数据的解耦。

    - `useThreads`: 负责获取和管理对话线程列表。
    - `useChat`: 封装了与当前对话线程交互的所有逻辑，包括发送消息、处理流式响应和管理中断。

3.  **Components (UI 视图层)**: 位于 `src/app/components`，负责渲染用户界面，是用户直接交互的部分。

这种分层设计使得代码结构清晰，易于维护和扩展。

## 2. 核心组件分析

### 2.1. `ConfigDialog.tsx`

- **功能**: 提供一个模态对话框，允许用户输入和保存连接 LangGraph 后端所需的配置信息。
- **显示信息**:
  - **Deployment URL**: 后端服务的 URL。
  - **Assistant ID**: 要交互的助手 ID。
  - **LangSmith API Key** (可选): 用于认证的 API 密钥。
- **数据来源**: 用户输入。配置信息通过 `localStorage` 持久化存储在浏览器中。
- **交互**: 用户填写表单后，点击“Save”按钮，配置将被保存并用于初始化 `ClientProvider`。

### 2.2. `ThreadList.tsx`

- **功能**: 在界面左侧的侧边栏中，显示历史对话线程列表。
- **显示信息**:
  - 每个线程的标题 (通常是第一条消息的摘要)。
  - 每个线程的最后更新时间。
  - 需要用户干预（中断）的线程会有一个明显的角标提示。
- **数据来源**: 通过 `useThreads` hook 调用 `client.threads.search()` 方法从后端获取。
- **交互**:
  - 用户可以点击列表中的任何一个线程来加载并显示该对话的历史记录。
  - 提供关闭侧边栏的按钮。

### 2.3. `ChatInterface.tsx`

- **功能**: 这是应用的主界面，包含了完整的聊天交互功能。
- **显示信息**:
  - 当前对话线程中的所有消息列表。
  - 一个文本输入框，供用户输入新消息。
  - “New Thread”按钮，用于创建新的对话。
- **数据来源**: 聊天消息和状态由 `useChat` hook 提供。
- **交互**:
  - 用户在输入框中输入文本并按回车或点击发送按钮，会触发 `useChat` 中的 `sendMessage` 函数。
  - 当 `useChat` hook 监听到来自后端的流式事件时，`ChatInterface` 会实时更新，显示 AI 的响应。

### 2.4. `ChatMessage.tsx`

- **功能**: 负责渲染单条聊天消息。
- **显示信息**:
  - 消息发送者（User 或 Assistant）。
  - 消息内容，支持 **Markdown** 格式，包括代码块、列表、表格等。
  - 如果消息包含工具调用 (`ToolCallBox.tsx`) 或需要用户批准 (`ToolApprovalInterrupt.tsx`)，则会渲染相应的子组件。
- **数据来源**: 从 `ChatInterface` 组件接收单条消息对象作为 props。

### 2.5. `TasksFilesSidebar.tsx`

- **功能**: 在聊天界面右侧，显示当前 LangGraph 状态（State）中包含的文件列表和任务。
- **显示信息**:
  - **Files**: 从 LangGraph 状态中提取的文件列表。
  - **Tasks**: 当前代理正在执行或已完成的任务摘要。
- **数据来源**: 通过 `useChat` hook 获取 LangGraph 的实时状态 (`threadState`)。
- **交互**:
  - 用户可以点击文件列表中的文件，会弹出一个 `FileViewDialog` 来显示文件的内容。

## 3. 数据流

1.  **应用启动**: `HomePage` 组件加载，从 `localStorage` 读取配置。若无配置，则强制弹出 `ConfigDialog`。
2.  **客户端初始化**: 用户保存配置后，`ClientProvider` 使用配置信息创建一个 `langgraph-sdk` 客户端实例。
3.  **加载线程列表**: `ThreadList` 组件挂载后，其内部的 `useThreads` hook 被触发，调用 `client.threads.search()` 从后端拉取对话历史。
4.  **用户发送消息**:
    - 用户在 `ChatInterface` 中输入消息。
    - `sendMessage` 函数 (来自 `useChat` hook) 被调用。
    - `useChat` hook 调用 `client.runs.stream()`，与后端建立 WebSocket 连接。
5.  **接收和渲染响应**:
    - 后端通过 WebSocket 推送事件。
    - `useChat` hook 监听这些事件，并更新其内部状态（例如，将新的文本块追加到当前消息）。
    - 状态的改变导致 `ChatInterface` 和 `ChatMessage` 组件重新渲染，从而在屏幕上实时展示 AI 的响应。
    - `useChat` 同时更新 `threadState`，`TasksFilesSidebar` 监听到变化后，刷新显示的文件和任务列表。
