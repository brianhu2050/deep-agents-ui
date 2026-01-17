# Deep Agent UI 前端设计文档

本文档旨在详细阐述 Deep Agent UI 的前端界面设计，包括各个组件的功能、显示的信息以及其数据来源。

## 1. 总体布局

UI 采用经典的三栏式布局，为用户提供了清晰、高效的交互体验：

- **左侧边栏 (Sidebar)**: 主要用于导航和管理对话历史。
- **中间主窗口 (Main Window)**: 当前对话的核心交互区域。
- **右侧边栏 (Right Sidebar / Inspector)**: 提供当前对话的详细信息、状态和工具。

---

## 2. 组件详解

### 2.1 左侧边栏 (Thread History)

- **功能**: 展示用户的对话历史列表，并提供新建对话的入口。
- **显示内容**:
  - **"New Chat" 按钮**: 点击后创建一个新的对话线程。
  - **对话列表**:
    - **标题 (Title)**: 每条对话的标题。通常截取自用户的第一句输入。
    - **描述 (Description)**: 对话的简要描述。通常截取自 AI 的第一句回复。
    - **更新时间 (Updated At)**: 该对话最后一次交互的时间。
- **数据来源**:
  - 通过 `useThreads` 钩子调用 `GET /threads/search` API 获取。
  - `useSWRInfinite` 提供了无限滚动的能力，当用户滚动到底部时会自动加载更多历史记录。

### 2.2 中间主窗口 (Chat Window)

- **功能**: 用户与 AI Agent 进行对话的核心界面。
- **显示内容**:
  - **消息流 (Message Stream)**:
    - **用户消息 (Human Message)**: 显示用户发送的消息内容。
    - **AI 消息 (AI Message)**:
      - 实时显示 AI 的回复，支持 "打字机" 效果的流式输出。
      - 能够渲染 Markdown 格式，包括代码块、列表、表格等。
      - 能够展示 AI 在执行过程中调用的工具 (Tools) 及其结果的可视化表示。
      - 对于需要用户输入的中间步骤 (Interrupts)，会显示提示信息和输入框。
  - **输入框 (Input Bar)**:
    - 文本输入区域，供用户输入消息。
    - "Send" 按钮，用于发送消息。
    - 文件上传按钮，触发文件选择。
- **数据来源**:
  - 主要由 `useChat` 钩子返回的 `stream` 对象驱动。
  - **消息列表 (`stream.messages`)**: WebSocket 推送的 `messages` 和 `messages_chunk` 事件的实时结果。
  - **加载状态 (`stream.isLoading`)**: 表示 AI 是否正在处理中。
  - **中断状态 (`stream.interrupt`)**: 当 AI 执行暂停，需要用户输入时，该状态会被填充。
  - **用户输入**: 通过 `sendMessage` 函数发送给后端。

### 2.3 右侧边栏 (Inspector)

- **功能**: 展示当前对话线程的附加信息、状态和可交互的工具。
- **显示内容**:
  - **用户信息/设置**:
    - 显示当前的 API Key、Deployment URL 等配置信息。
  - **待办事项 (Todos)**:
    - 如果 Agent 的能力包括任务管理，这里会列出当前对话中生成的待办事项列表。
    - 提供勾选完成的功能。
  - **文件列表 (Files)**:
    - 显示当前对话中已上传或生成的文件。
    - 提供下载或查看文件的链接。
  - **邮件预览 (Email)**:
    - 如果 Agent 生成了邮件，这里会提供一个预览窗口。
  - **原始状态视图 (Raw State)**:
    - 以 JSON 格式完整显示当前线程的 `values` 对象，供调试和开发者使用。
- **数据来源**:
  - 同样来自 `useChat` 钩子返回的 `stream` 对象。
  - **待办事项 (`stream.values.todos`)**: 从 WebSocket 推送的状态快照中获取。
  - **文件 (`stream.values.files`)**: 从 WebSocket 推送的状态快照中获取。
  - **邮件 (`stream.values.email`)**: 从 WebSocket 推送的状态快照中获取。

## 3. 核心数据流与状态管理

前端的响应式和实时性，完全建立在以 `useChat` 和 `useThreads` 为核心的状态管理机制之上。

1.  **全局客户端 (`ClientProvider`)**: 在应用顶层初始化 `@langchain/langgraph-sdk` 的 `Client` 实例，为所有后续的 API 调用提供基础。
2.  **线程列表状态 (`useThreads`)**: 独立管理历史列表的数据获取和分页，与单个聊天窗口的状态分离。
3.  **当前聊天状态 (`ChatProvider` & `useChat`)**:
    - 一旦用户选定一个线程，`ChatProvider` 会被激活。
    - `useChat` 内部的 `useStream` 钩子会立即建立 WebSocket 连接。
    - 所有来自 WebSocket 的实时事件都会被 `useStream` 捕获，并转化为响应式的状态（`messages`, `values`, `isLoading` 等）。
    - React 组件订阅这些状态，一旦状态变更，UI 便会自动重新渲染，从而实现了无需手动刷新的实时更新效果。
