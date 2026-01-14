# Deep Agent UI - 前端显示信息设计文档

## 1. 概述

本文档旨在详细说明 `deep-agent-ui` 应用的用户界面（UI）构成、各组件显示的信息来源以及用户的交互行为。

整个 UI 围绕着一个核心交互模式：**“会话列表（Threads）- 聊天界面（Chat Interface）- 任务/文件侧边栏（Tasks/Files Sidebar）”** 的三栏布局模式。

---

## 2. 主要 UI 组件详解

### 2.1 顶部导航栏 (`Header`)

*   **文件**: `src/app/page.tsx`
*   **构成元素**:
    *   **应用标题**: "Deep Agent UI"，静态文本。
    *   **"Threads" 按钮**:
        *   **显示逻辑**: 当左侧会话列表隐藏时显示。
        *   **信息来源**: URL 查询参数 `sidebar` 的状态。
        *   **交互行为**: 点击后，设置 URL 查询参数 `sidebar=1`，显示会话列表。
        *   **中断计数器**: 按钮旁会显示一个红色徽章，展示当前需要用户干预的会话数量 (`interruptCount`)。
    *   **当前助手信息**:
        *   **显示逻辑**: 显示 "Assistant: [assistant_id]"。
        *   **信息来源**: 从 `localStorage` 加载的应用配置 (`config.assistantId`)。
    *   **"Settings" 按钮**:
        *   **交互行为**: 点击后，打开 `ConfigDialog` 组件。
    *   **"New Thread" 按钮**:
        *   **交互行为**: 点击后，清空 URL 查询参数 `threadId`，触发 `useStream` Hook 创建一个新的、空的会话。

### 2.2 配置对话框 (`ConfigDialog`)

*   **文件**: `src/app/components/ConfigDialog.tsx`
*   **功能**: 用于设置和持久化连接后端服务所需的所有配置。
*   **构成元素**:
    *   **Deployment URL 输入框**: 后端 LangGraph 服务的根 URL。
    *   **Assistant ID 输入框**: 要交互的 Agent 的 `assistant_id` 或 `graph_id`。
    *   **LangSmith API Key 输入框**: 用于认证的 API Key。
*   **信息来源与存储**:
    *   **读取**: 组件初始化时，通过 `getConfig()` 从浏览器的 `localStorage` 读取已保存的配置。
    *   **写入**: 用户点击 "Save" 后，通过 `saveConfig()` 将输入的配置项加密存储到 `localStorage`。

### 2.3 会话列表 (`ThreadList`)

*   **文件**: `src/app/components/ThreadList.tsx`
*   **功能**: 展示历史聊天会话，并允许用户切换。
*   **信息来源**:
    *   **Hook**: `useThreads` (`src/app/hooks/useThreads.ts`)
    *   **API 端点**: `GET /threads`
    *   **数据流**: `useThreads` Hook 使用 `useSWRInfinite` 库调用后端 API 进行分页加载。API 返回的 `Thread` 对象数组被处理成 `ThreadItem` 格式用于显示。
*   **构成元素**:
    *   **会话项 (Thread Item)**: 列表中的每一项代表一个历史会话。
        *   **标题**: 从会话的第一个用户消息内容中截取。
        *   **描述**: 从会话的第一个 AI 消息内容中截取。
        *   **更新时间**: 显示会た话的 `updated_at` 时间戳。
        *   **状态指示器**: 如果会话状态为 `pending` (即有中断需要处理)，会显示一个特殊的视觉提示。
*   **交互行为**:
    *   **选择会话**: 用户点击某个会话项后，会更新 URL 查询参数 `threadId` 为所选会话的 ID。
    *   **无限滚动**: 滚动到列表底部时，会自动触发 `useSWRInfinite` 加载下一页数据。

### 2.4 聊天主界面 (`ChatInterface`)

*   **文件**: `src/app/components/ChatInterface.tsx`
*   **功能**: 核心的聊天交互区域，展示消息流并接收用户输入。
*   **信息来源**:
    *   **Hook**: `useChatContext` (`src/providers/ChatProvider.tsx`)，它从 `useChat` Hook (`src/app/hooks/useChat.ts`) 获取数据。
    *   **数据源**: `useChat` Hook 封装的 `useStream` Hook 提供的实时 WebSocket 数据流。
*   **构成元素**:
    *   **消息列表**:
        *   **数据**: `stream.messages` 数组。
        *   **渲染**: 遍历 `messages` 数组，为每条消息渲染一个 `ChatMessage` 组件。AI 消息的内容会以 Markdown 格式进行渲染，并支持打字机流式效果。
    *   **工具调用批准卡片 (`ToolApprovalInterrupt`)**:
        *   **显示逻辑**: 当 `stream.interrupt` 状态变为非 `null` 时显示。
        *   **数据**: `stream.interrupt` 对象，其中包含了需要批准的工具调用的详细信息（工具名称、输入参数等）。
        *   **交互行为**:
            *   点击 "Approve": 调用 `resumeInterrupt()`，将批准结果发送回后端，Agent 继续执行。
            *   点击 "Reject" (或类似操作): 可以触发其他逻辑，例如终止流程。
    *   **消息输入框**:
        *   **交互行为**: 用户输入消息并按回车或点击发送按钮后，调用 `sendMessage()` 方法。此方法会将新消息通过 WebSocket 发送到后端。
    *   **任务与文件侧边栏 (`TasksFilesSidebar`)**:
        *   **显示逻辑**: 默认显示在聊天界面的右侧。
        *   **数据来源**:
            *   **任务 (`Todos`)**: `stream.values.todos` 数组。
            *   **文件 (`Files`)**: `stream.values.files` 对象。
        *   **交互行为**:
            *   **文件上传**: 用户可以通过拖拽或点击上传文件，触发 `setFiles()` 方法，通过 `PATCH /threads/{thread_id}/state` API 将文件信息更新到会话状态中。
            *   **查看文件**: 点击文件列表中的文件，会弹出 `FileViewDialog` 显示文件内容。

## 3. 总结：数据驱动的 UI

`deep-agent-ui` 的前端设计是高度**数据驱动**和**状态驱动**的。

*   **URL 作为状态源**: 使用 `nuqs` 将关键状态（`threadId`, `sidebar`）存储在 URL 中，使得应用状态可预测且易于分享。
*   **配置持久化**: 通过 `localStorage` 保存后端连接配置，提升了用户体验。
*   **分离的通信模式**:
    *   非实时、可分页的数据（会话列表）通过 `SWR` + **REST API** 获取。
    *   核心的、实时的数据（聊天消息、Agent 状态）通过 `useStream` Hook + **WebSocket** 获取。
*   **中心化的状态管理**: 通过自定义 Hooks (`useChat`, `useThreads`) 和 React Context (`ChatProvider`, `ClientProvider`) 将复杂的业务逻辑和状态管理封装起来，使得 UI 组件本身保持简洁，只负责渲染和派发用户事件。
