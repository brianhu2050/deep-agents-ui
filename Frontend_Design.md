# Deep Agent UI - 前端设计文档

本文档旨在阐述 Deep Agent UI 的前端界面设计，详细描述主要 UI 组件的功能、显示信息，并建立这些信息与后端 API 的关联。

## 1. 总体布局

UI 采用经典的三栏式布局，从左到右依次是：

1.  **侧边栏 (Sidebar)**: 用于展示和管理对话线程。
2.  **主聊天窗口 (Main Chat Window)**: 显示当前对话的详细消息记录。
3.  **配置与状态栏 (Config & Status Bar)**: (在某些视图下) 用于显示和修改 `Assistant` 的配置或显示任务状态。

## 2. 主要 UI 组件详解

### **2.1 对话列表 (Thread List)**

- **对应组件**: `src/app/components/ThreadList.tsx`
- **功能**:
  - 展示所有历史对话线程的列表。
  - 允许用户通过点击来切换不同的对话。
  - 提供新建对话的入口。
  - 实现无限滚动加载，以处理大量的历史对话。
- **显示信息**:
  - **标题**: 通常是对话中第一条用户消息的缩略。
  - **摘要**: 对话中第一条 AI 回复的缩略。
  - **更新时间**: 对话的最后活动时间。
- **与 API 的关联**:
  - **数据来源**: 该列表的数据通过 `useThreads` hook 从 `POST /threads/search` RESTful API 端点获取。`limit` 和 `offset` 参数用于实现分页加载。
  - **数据更新**: 当用户发送新消息或完成一次交互后，会重新调用此 API 以刷新列表，确保最新的对话显示在最上方。

### **2.2 聊天界面 (Chat Interface)**

- **对应组件**: `src/app/components/ChatInterface.tsx`
- **功能**:
  - 作为主交互区域，整合了消息显示区和消息输入区。
  - 管理当前激活的对话 (`threadId`)。
- **与 API 的关联**:
  - **核心逻辑**: 由 `useChat` hook 驱动，该 hook 负责管理与后端 WebSocket 的连接。
  - **数据流**:
    1.  当用户选择一个对话，`threadId` 被设置，`useChat` hook 会加载该线程的状态和消息。
    2.  当用户发送消息，`useChat` hook 通过 WebSocket 将消息提交给后端。
    3.  后端通过 WebSocket 实时推送事件流，`useChat` hook 接收并更新 UI。

### **2.3 消息展示区 (Message Display)**

- **对应组件**: `src/app/components/ChatMessage.tsx`, `MarkdownContent.tsx`
- **功能**:
  - 渲染对话中的每一条消息，区分人类用户和 AI 助手的消息。
  - 支持 Markdown 格式，以富文本形式展示代码块、列表、链接等。
  - 实现 AI 回复的打字机（Streaming）效果。
  - 展示工具调用（Tool Call）和中断（Interrupt）等特殊消息类型。
- **显示信息**:
  - 消息内容 (文本、代码等)。
  - 消息发送者 (User/AI)。
  - 工具调用信息 (正在调用哪个工具，输入是什么)。
  - 需要用户确认的交互式组件。
- **与 API 的关联**:
  - **AI 回复流**: `on_chat_model_stream` WebSocket 事件驱动打字机效果，将收到的 `chunk` 实时追加到 UI 上。
  - **工具调用**: `on_tool_start` 和 `on_tool_end` 事件用于显示工具的执行过程。
  - **中断请求**: `interrupt` 事件用于渲染需要用户输入的组件（如批准工具执行）。

### **2.4 消息输入区 (Message Input)**

- **对应组件**: `ChatInterface.tsx` 内部的表单元素
- **功能**:
  - 提供一个文本输入框供用户输入消息。
  - 提供发送按钮和文件上传按钮。
- **与 API 的关联**:
  - **发送消息**: 点击发送按钮后，调用 `sendMessage` 函数，该函数通过 `stream.submit()` 将消息内容封装并通过 WebSocket 发送到后端。这是一个**写操作**。
  - **文件上传**: 点击上传按钮后，触发文件上传流程。这通常会调用一个专门的 RESTful API（如 `PATCH /threads/{threadId}`）来处理文件，成功后再通过 `PATCH /threads/{threadId}/state` 更新线程状态，将文件信息与当前对话关联。

### **2.5 配置对话框 (Config Dialog)**

- **对应组件**: `src/app/components/ConfigDialog.tsx`
- **功能**:
  - 允许用户设置与后端 API 通信所需的凭证和配置。
- **显示信息**:
  - **Deployment URL**: 后端 API 的根地址。
  - **Assistant ID**: 要交互的 AI 助手的 ID。
  - **API Key**: 用于认证的 LangSmith API 密钥。
- **与 API 的关联**:
  - 这些配置信息是所有 API 请求的基础。它们被用于初始化 `@langchain/langgraph-sdk` 的客户端实例，并作为后续所有 **REST 请求头** 和 **WebSocket 连接参数** 的一部分。

## 3. 数据流总结

1.  **应用启动**: UI 通过 REST API (`POST /threads/search`) 拉取对话列表进行展示。
2.  **选择对话**: 用户选择一个现有对话，UI 加载其历史消息；或创建一个新对话。
3.  **发送消息**: 用户输入消息，UI 通过 WebSocket 将消息发送至后端。
4.  **接收响应**: 后端通过 WebSocket 以事件流的形式将 AI 的思考过程、工具调用和最终回复实时推送给 UI。
5.  **状态更新**: UI 根据收到的事件流，实时更新消息展示区。
6.  **列表刷新**: 对话结束后，UI 再次通过 REST API (`POST /threads/search`) 刷新对话列表，以反映最新的对话状态和顺序。
7.  **异步操作**: 文件上传等操作通过独立的 REST API 完成，成功后更新线程状态。
