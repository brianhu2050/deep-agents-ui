# Deep Agent UI - 前端设计文档

## 1. 概述

`deep-agent-ui` 的前端设计旨在为与 LangGraph 代理的交互提供一个清晰、响应迅速的界面。它主要由几个核心组件构成，这些组件共同协作，以显示数据并促进用户交互。

## 2. 核心组件和数据流

### 2.1. 设置和认证

- **组件**: `Settings` (对话框)
- **数据**:
  - `deploymentUrl`: LangGraph 部署的 URL。
  - `assistantId`: 要使用的助手的 ID。
  - `langsmithApiKey`: 用于认证的 API 密钥。
- **行为**:
  - 用户在设置对话框中输入这些值。
  - 这些值存储在 `localStorage` 中，以便在会话之间持久化。
  - 这些值被提供给 `ClientProvider`，以配置 `@langchain/langgraph-sdk` 客户端。

### 2.2. 线程列表 (聊天历史)

- **组件**: `ThreadList`, `ThreadItem`
- **数据**:
  - `threads`: 一个 `ThreadItem` 对象的数组，每个对象代表一个聊天线程。
- **数据获取**:
  - `useThreads` hook 使用 `swr/infinite` 从 `/threads/search` RESTful API 端点获取线程的分页列表。
- **显示**:
  - 每个 `ThreadItem` 显示线程的标题、描述、更新时间和状态。
  - 标题和描述是根据线程中的第一条人类和 AI 消息生成的。

### 2.3. 聊天界面

- **组件**: `Chat`, `MessageList`, `MessageInput`
- **数据**:
  - `messages`: 当前线程中的消息数组。
  - `todos`: 任务项列表。
  - `files`: 与线程关联的文件。
  - `email`: 电子邮件内容。
  - `interrupt`: 当前的中断状态，用于调试。
- **数据流**:
  - `useChat` hook 管理与 WebSocket 的实时连接。
  - `stream.messages` 提供了通过 WebSocket 接收的消息数组。
  - `stream.values` 包含了 `todos`, `files`, `email`, 和 `ui` 的状态。
  - 用户通过 `MessageInput` 组件输入消息，这会调用 `sendMessage` 函数将消息发送到后端。

### 2.4. 文件和电子邮件预览

- **组件**: `FilePreview`, `EmailPreview`
- **数据**:
  - `files`: 从 `stream.values.files` 获取的文件数据。
  - `email`: 从 `stream.values.email` 获取的电子邮件数据。
- **显示**:
  - 在聊天界面中以结构化格式显示文件内容和电子邮件。

### 2.5. 调试模式

- **组件**: `DebugControls`, `InterruptPanel`
- **数据**:
  - `interrupt`: 从 `stream.interrupt` 获取的中断对象。
- **行为**:
  - 当代理执行暂停时，`InterruptPanel` 会显示，允许用户检查状态并逐步执行代码。
  - `DebugControls` 提供了继续、停止和重新运行代理步骤的按钮。

## 3. 状态管理

- **客户端状态**:
  - **SWR**: 用于管理 RESTful API 数据获取 (例如, 线程列表)。
  - **React Context**: `ClientProvider` 和 `ChatProvider` 用于将客户端实例和聊天状态注入到组件树中。
- **服务器状态**:
  - 大部分应用程序状态 (消息, 文件, todos) 都由 LangGraph 后端管理。
  - UI 通过 WebSocket 实时反映服务器的状态。
