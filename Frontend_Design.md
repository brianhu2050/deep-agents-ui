# Deep Agent UI - 前端设计文档

## 1. 概述

本设计文档旨在详细阐述 `deep-agent-ui` 前端应用的架构、核心组件及其功能。该应用是使用 **Next.js**、**React** 和 **TypeScript** 构建的现代化单页应用（SPA），旨在为 LangGraph 后端服务提供一个功能丰富、响应迅速的交互界面。

## 2. 整体架构

前端架构的核心是 **组件化** 和 **Provider 模式**。

- **框架**: Next.js (App Router)
- **UI 库**: shadcn/ui, Tailwind CSS
- **状态管理**: React Context (通过自定义 Provider 实现)

应用通过两个核心的 Provider 来管理全局状态和逻辑：

1.  **`ClientProvider`**: 负责初始化并提供一个配置好的 `@langchain/langgraph-sdk` 客户端实例。它将后端的 `deploymentUrl` 和 `apiKey` 等连接信息注入到整个应用中。
2.  **`ChatProvider`**: 封装了 `useChat` 钩子，管理与特定对话（Thread）相关的状态，包括消息历史、加载状态、中断信息以及与后端 WebSocket 的实时通信。

## 3. 核心 UI 组件

### 3.1 配置对话框 (`ConfigDialog`)

- **用途**: 提供一个图形化界面，用于设置和修改连接后端服务的必要参数。
- **触发条件**:
  - 首次启动应用且本地无任何有效配置时，强制弹出。
  - 用户点击主界面右上角的“Settings”按钮时主动触发。
- **功能**:
  - **输入字段**: 包含部署 URL (`deploymentUrl`)、助手 ID (`assistantId`) 和 LangSmith API 密钥 (`langsmithApiKey`)。
  - **数据持久化**: 配置信息通过 `localStorage` 存储在用户的浏览器中，以便在后续访问时自动加载。

### 3.2 主界面布局 (`HomePageInner`)

- **用途**: 构建应用的主工作区，采用可自由拖拽调整宽度的双栏布局。
- **组件**: 使用 `ResizablePanelGroup` from `react-resizable-panels` 实现。
- **布局**:
  - **左侧面板**: `ThreadList` 组件，用于展示和管理历史对话。
  - **右侧面板**: `ChatInterface` 组件，作为核心的实时聊天区域。
- **响应式设计**: 用户可以根据自己的偏好调整两栏的宽度，该设置会被自动保存。左侧面板也可以被完全隐藏，以提供一个专注的聊天视图。

### 3.3 对话列表 (`ThreadList`)

- **用途**: 展示用户的历史对话，并允许用户在不同对话间快速切换。
- **功能**:
  - **对话加载**: 通过 SDK 的 `client.threads.search()` 方法分页加载对话列表。
  - **对话切换**: 点击列表中的任意一项，会更新 URL 中的 `threadId` 查询参数，从而触发 `ChatInterface` 重新加载并连接到新的对话。
  - **创建新对话**: 顶部提供“New Thread”按钮，点击后会清除 `threadId`，让用户可以开始一个全新的对话。
  - **中断状态指示**: 如果某个对话的最新状态是“中断”（Interrupt），即需要用户进行操作，该对话在列表中会有一个明显的视觉提示（例如，一个彩色角标和提示信息），告知用户此处有待处理的任务。

### 3.4 聊天界面 (`ChatInterface`)

这是应用最核心的交互区域，负责展示对话内容和处理用户输入。

- **功能**:
  - **消息渲染**:
    - **用户消息 (`human`)**: 靠右对齐，样式简洁。
    - **AI 消息 (`ai`)**: 靠左对齐，支持 Markdown 格式渲染（包括代码块、列表等）。对于正在流式生成的消息，会有一个打字机效果。
    - **工具消息 (`tool`)**: 以一种特殊的可折叠卡片形式展示，清晰地标示出工具名称、输入参数和执行结果。
  - **用户输入区**:
    - 位于界面底部，包含一个文本输入框和一个发送按钮。
    - 在 AI 正在响应或等待工具执行时，输入框会被禁用，以防止用户发送新消息。
  - **流式响应处理**:
    - 利用 `useStream` 钩子返回的实时数据，AI 的响应文本会逐字或逐句地添加到界面上，提供了流畅的实时感。
  - **中断（Interrupt）处理**:
    - 当后端 Agent 执行到需要用户输入的步骤时（例如，需要批准一个操作或提供额外信息），`useStream` 钩子的 `interrupt` 状态会被激活。
    - 此时，聊天界面会在最新的消息下方渲染一个特殊的操作区域，提供相应的按钮或输入框（例如，“Continue”、“Approve”、“Reject”），让用户可以对中断的流程做出响应。

## 4. 核心逻辑与状态管理 (`useChat` Hook)

`useChat` 是连接 UI 和后端通信的“大脑”。它是一个自定义的 React 钩子，封装了所有与聊天相关的复杂逻辑。

- **主要职责**:
  - **初始化 `useStream`**: 根据当前的 `assistantId` 和 `threadId` 建立 WebSocket 连接。
  - **管理消息状态**: 维护 `messages` 数组，并根据从 WebSocket 收到的事件（`messages`, `messages_patch`）进行更新。
  - **暴露操作函数**:
    - `sendMessage(content)`: 用于发送用户的新消息。
    - `continueStream()`: 用于在中断后继续执行流程。
    - `resumeInterrupt(value)`: 用于向中断的工具提供用户输入。
  - **管理加载与中断状态**: 暴露 `isLoading` 和 `interrupt` 等布尔值或对象，让 UI 组件可以根据当前状态调整其外观和行为（例如，禁用输入框、显示中断操作按钮）。
