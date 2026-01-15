# Deep Agent UI - 前端设计文档

## 1. 引言

本文档旨在详细描述 `deep-agent-ui` 项目的前端设计，包括其整体布局、核心 UI 组件以及信息的展示方式。这为前端的后续开发、维护和迭代提供了清晰的参考。

## 2. 技术栈

- **框架**: [Next.js](https://nextjs.org/) (基于 [React](https://react.dev/))
- **语言**: [TypeScript](https://www.typescriptlang.org/)
- **样式**: [Tailwind CSS](https://tailwindcss.com/)
- **UI 组件库**: [shadcn/ui](https://ui.shadcn.com/)
- **状态管理与数据获取**:
    - 自定义 React Hooks (`useChat`, `useStream`)
    - `@tanstack/react-query` (通过 `swr` 的 `useSWRInfinite` 钩子用于线程历史记录的分页加载)
    - `nuqs` (用于将状态同步到 URL 查询参数)

## 3. 页面布局

应用采用经典的三栏式布局，为用户提供了清晰、直观的操作界面。

- **左侧边栏 (Sidebar)**:
    - **功能**: 展示可用的 `Assistants` (助手) 列表和历史对话 `Threads` (线程) 列表。
    - **信息展示**:
        - 每个助手显示其名称。
        - 每个历史线程显示其标题或摘要。
    - **交互**: 用户可以点击切换不同的助手，或者选择一个历史线程来继续对话。顶部提供创建新对话的按钮。

- **中间主内容区 (Main Content)**:
    - **功能**: 这是核心的对话界面，展示当前选定线程中的所有消息。
    - **信息展示**:
        - **消息列表**: 按照时间顺序，清晰地展示用户（`human`）和助手（`ai`）之间的对话历史。每条消息都包含内容和发送者信息。
        - **加载状态**: 在等待后端响应时，显示加载指示器。
        - **中断提示**: 当对话流程被中断（例如，等待用户输入或工具确认）时，会显示相应的 UI 提示和操作按钮。

- **右侧边栏 (Right Panel)**:
    - **功能**: 展示和管理当前对话线程的附加信息和“状态”(State)，如待办事项、文件等。
    - **信息展示**:
        - **待办事项 (Todos)**: 以列表形式展示需要用户处理的任务，通常包含复选框和任务描述。
        - **文件 (Files)**: 显示与当前对话关联的文件列表，并提供上传新文件的功能。
        - **邮件 (Email)**: 如果适用，展示邮件的相关内容，如主题和正文。
        - **原始数据 (Raw)**: 提供一个开发者视图，用于检查从后端接收到的原始 JSON 状态数据，方便调试。

## 4. 核心组件分析

### 4.1. `Chat` 组件

- **位置**: `src/components/Chat.tsx`
- **功能**: 构成主内容区的核心，负责渲染整个对话流程。
- **显示信息**:
    - `MessagesList`: 渲染消息流。
    - `MessageInput`: 提供用户输入消息的文本框和发送按钮。
    - `Interrupt`: 当 `stream.interrupt` 状态为真时，显示中断信息和“Continue”按钮。

### 4.2. `History` 组件

- **位置**: `src/components/History.tsx`
- **功能**: 构成左侧边栏，用于展示和切换历史线程。
- **显示信息**:
    - 使用 `useSWRInfinite` 分页加载和显示线程列表。
    - 每个条目显示线程的名称和最后更新时间。
    - 当前选中的线程会高亮显示。

### 4.3. `State` 组件

- **位置**: `src/components/State.tsx`
- **功能**: 构成右侧边栏，通过选项卡(`Tabs`)来分类展示不同的状态信息。
- **显示信息**:
    - **Todos**: `stream.values.todos`
    - **Files**: `stream.values.files`
    - **Email**: `stream.values.email`
    - **Raw**: `stream.values` (完整的原始状态对象)

## 5. 状态管理和信息流

前端的状态管理高度依赖于 `@langchain/langgraph-sdk/react` 提供的 `useStream` hook。

1.  **初始化**: 用户选择一个助手和线程后，`useStream` hook 被调用，与后端建立 WebSocket 连接。
2.  **实时更新**: 后端通过 WebSocket 推送数据流。SDK 解析这些数据，并实时更新 `stream` 对象 (`stream.messages`, `stream.values`, `stream.isLoading` 等)。
3.  **UI 响应**: React 组件订阅 `stream` 对象的变化。一旦状态更新，UI 会自动重新渲染，从而将最新的信息（新消息、待办事项更新等）展示给用户。
4.  **用户输入**: 用户通过 `MessageInput` 发送消息，调用 `sendMessage` 函数，该函数内部通过 `stream.submit()` 将消息发送到后端。
5.  **REST API 更新**: 当用户上传文件时，会直接调用 `client.threads.updateState` 方法，通过 REST API 更新线程状态。

这种设计模式，使得 UI 的展示与后端的实时状态保持了高度同步，为用户创造了动态、响应迅速的交互体验。
