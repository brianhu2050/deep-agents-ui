# Deep Agent UI 前端设计文档

本文档旨在详细阐述 `deep-agent-ui` 的前端 UI 设计，分析其核心组件的构成、功能以及与后端数据的交互方式。

## 总体架构

`deep-agent-ui` 是一个基于 Next.js 和 React 构建的单页应用 (SPA)。其前端架构的核心特点是：

- **组件化**: UI 被拆分为一系列可复用的 React 组件，存放于 `src/app/components`。
- **状态管理**: 全局状态和与后端 API 的交互逻辑被封装在自定义 Hooks (`useChat`, `useThreads`) 和 React Context Providers (`ClientProvider`, `ChatProvider`) 中。
- **实时通信**: 核心聊天功能通过 WebSocket 实现，由 `@langchain/langgraph-sdk` 的 `useStream` hook 驱动。

## 核心 UI 组件分析

以下是对 `src/app/page.tsx` 中整合的几个核心 UI 组件的详细分析。

### 1. `ThreadList` - 会话列表

- **位置**: 通常显示在侧边栏。
- **功能**:
  - 展示用户的历史会话列表。
  - 允许用户选择、切换或创建新的会话。
- **数据来源**:
  - 此组件通过 `useThreads` hook 获取数据。
  - `useThreads` hook 内部使用 `useSWRInfinite` 来实现无限滚动加载，并调用 `client.threads.search` API 来分页获取会话数据。
- **显示信息**:
  - **会话标题**: 通常是用户第一条消息的摘要。
  - **会话描述**: AI 第一条回复的摘要。
  - **更新时间**: 会话的最后活跃时间。
  - **状态**: 会话的当前状态（例如，进行中、已完成）。
- **用户交互**:
  - 点击列表中的某一项会更新 URL 中的 `threadId` 查询参数，从而触发 `ChatInterface` 组件加载对应的会话。

### 2. `ChatInterface` - 聊天主界面

- **位置**: 应用的主内容区域。
- **功能**:
  - 管理整个聊天交互的核心容器。
  - 整合了消息显示区、用户输入框以及其他与聊天相关的 UI 元素。
- **数据来源**:
  - 此组件是 `useChat` hook 的主要消费者。
  - 通过 `useChat` hook，它接入了由 WebSocket 驱动的实时数据流 (`stream`)，从而获取消息历史、实时状态更新等。
- **显示信息**:
  - 当前会话的所有消息（`ChatMessage` 组件列表）。
  - 加载状态指示器。
  - 由后端推送的 UI 元素或中断请求（例如 `ToolApprovalInterrupt`）。
- **用户交互**:
  - 包含一个文本输入框，用户在此输入消息并发送。发送操作会调用 `useChat` hook 中的 `sendMessage` 函数。

### 3. `ChatMessage` - 聊天消息

- **位置**: 在 `ChatInterface` 组件内部，用于渲染单条消息。
- **功能**:
  - 根据消息的类型（`human`, `ai`, `tool`）和内容，以不同的样式展示消息。
  - 能够渲染 Markdown 格式的内容（通过 `MarkdownContent` 组件）。
  - 能够展示工具调用和其返回结果（通过 `ToolCallBox` 组件）。
- **数据来源**:
  - 从 `useChat` hook 提供的 `stream.messages` 数组中获取其数据。
- **显示信息**:
  - 消息发送者（用户或 AI）。
  - 消息内容（文本、代码块、列表等）。
  - AI 思考过程中的中间步骤，如工具调用详情。

### 4. `TasksFilesSidebar` - 任务与文件侧边栏

- **位置**: 通常位于主聊天界面的右侧。
- **功能**:
  - 显示当前会话中由 AI 生成或需要用户处理的任务列表（Todos）。
  - 显示与当前会话关联的文件列表。
  - 允许用户上传新文件。
- **数据来源**:
  - **任务 (Todos)**: 直接从 `useChat` hook 返回的 `stream.values.todos` 获取实时数据。
  - **文件 (Files)**: 从 `stream.values.files` 获取实时文件列表。文件上传操作则通过调用 `useChat` hook 中的 `setFiles` 函数，该函数进一步调用 `client.threads.updateState` RESTful API 来持久化文件。
- **显示信息**:
  - 待办事项列表。
  - 文件名列表，可能包含下载链接或预览功能。
- **用户交互**:
  - 勾选或取消勾选任务。
  - 点击上传按钮以添加新文件。

### 5. `ToolApprovalInterrupt` - 工具批准请求

- **位置**: 在 `ChatInterface` 中，当 AI 执行需要用户批准的工具时，会模态地或内联地显示此组件。
- **功能**:
  - 向用户展示一个需要批准才能执行的工具调用请求。
- **数据来源**:
  - 当 `useChat` hook 的 `stream.interrupt` 字段包含需要批准的工具调用时，此组件会被渲染。
- **显示信息**:
  - 将要被调用的工具名称。
  - 传递给该工具的参数。
- **用户交互**:
  - 提供“批准”和“拒绝”按钮。用户的选择会调用 `resumeInterrupt` 函数，将决策发送回后端，以便工作流可以继续或中止。

## 数据流总结

1.  **应用启动**: `ClientProvider` 初始化 API 客户端。`ThreadList` 通过 `useThreads` hook 调用 `POST /threads/search` (REST API) 加载会话列表。
2.  **进入聊天**: 用户选择一个会话，`threadId` 改变。`ChatInterface` 通过 `useChat` hook 建立到后端的 WebSocket 连接。
3.  **实时交互**: 用户发送消息，`sendMessage` 通过 WebSocket 推送数据。后端通过同一连接以流式方式返回 AI 响应和状态更新 (`todos`, `files` 等)。
4.  **状态更新**: 用户上传文件，`setFiles` 调用 `PATCH /threads/{thread_id}` (REST API) 更新会话的持久化状态。后端可能会通过 WebSocket 推送一个确认更新。
5.  **中断处理**: AI 需要批准，后端通过 WebSocket 发送一个 `interrupt` 事件。`ToolApprovalInterrupt` 组件显示，用户决策后通过 WebSocket 将结果发回。
