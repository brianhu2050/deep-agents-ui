# Deep Agent UI - 前端设计文档

## 1. 概述

本文档旨在详细描述 `deep-agent-ui` 的前端界面设计。UI采用现代化的、以聊天为中心的布局，主要分为三个核心区域：**侧边栏 (Sidebar)**、**聊天窗口 (Chat Window)** 和 **配置面板 (Configuration Panel)**。

## 2. 整体布局

```
+--------------------------------+--------------------------------------+
|                                |                                      |
|  侧边栏 (Sidebar)              |         聊天窗口 (Chat Window)         |
|                                |                                      |
|  - 新建聊天按钮                |         - 消息展示区                 |
|  - 历史会话列表                |         - 用户输入框                 |
|                                |         - 中断/工具调用界面          |
|                                |                                      |
+--------------------------------+--------------------------------------+
|                                                                       |
|                      配置面板 (Configuration Panel)                     |
|                                                                       |
+-----------------------------------------------------------------------+
```

---

## 3. 组件详细设计

### 3.1. 侧边栏 (Sidebar)

- **位置**: 屏幕左侧。
- **功能**: 提供会话管理功能。
- **数据来源**:
  - `useThreads` Hook (`src/app/hooks/useThreads.ts`)。
  - 通过调用后端的 REST API (`/threads`) 获取历史会话列表。

#### 3.1.1. 新建聊天按钮 (New Chat Button)

- **显示信息**: 一个 "New Chat" 或类似的按钮。
- **交互**: 点击后，清除当前 `threadId`，使得 `useChat` Hook 在下次发送消息时创建一个新的会话。
- **状态来源**: 无，为静态组件。

#### 3.1.2. 历史会话列表 (Thread List)

- **显示信息**:
  - **会话标题 (Title)**: 截取用户第一条消息的前50个字符作为标题。如果无消息，则显示 "Untitled Thread"。
  - **会话描述 (Description)**: 截取AI第一条回复的前100个字符。
  - **更新时间 (Updated At)**: 格式化后的最后更新时间。
  - **状态 (Status)**: 会话的当前状态（例如 `active`, `completed`），可以通过不同颜色的图标或文字表示。
- **交互**:
  - 点击某个会话，会更新URL中的 `threadId` 查询参数。
  - `useChat` Hook 会根据新的 `threadId` 重新加载并显示该会话的聊天记录。
- **数据来源**: `useThreads` Hook 返回的会话对象数组。

### 3.2. 聊天窗口 (Chat Window)

- **位置**: 屏幕中央主区域。
- **功能**: 展示当前会话的完整交互内容，并提供用户输入接口。
- **数据来源**:
  - `useChat` Hook (`src/app/hooks/useChat.ts`)。
  - 通过 WebSocket 实时接收和更新聊天状态。

#### 3.2.1. 消息展示区 (Message Display Area)

- **显示信息**:
  - **消息内容**: 循环渲染 `stream.messages` 数组。
  - **消息来源**: 根据消息的 `type`（`human` 或 `ai`）区分为用户消息或AI消息，并采用不同的样式。
  - **流式输出**: AI消息会随着WebSocket流的到达而动态更新，实现打字机效果。
  - **中间步骤/思考过程**: 可以通过解析 `stream.values` 中的特定字段，展示AI的中间思考过程或工具调用日志。
- **状态来源**: `useChat` Hook 中的 `stream.messages` 和 `stream.values`。

#### 3.2.2. 用户输入框 (User Input Bar)

- **显示信息**: 一个文本输入框和一个发送按钮。
- **交互**:
  - 用户输入内容后点击发送。
  - 调用 `sendMessage` 函数，该函数会将消息通过WebSocket发送到后端。
- **状态来源**: 内部组件状态管理用户输入。

#### 3.2.3. 中断/工具调用界面 (Interrupt/Tool Call UI)

- **显示信息**:
  - 当 `stream.interrupt` 状态变为激活时，会覆盖在输入框上方。
  - 显示中断原因，例如 "是否授权执行工具？"
  - 提供输入字段或按钮（"确认"、"取消"）。
- **交互**:
  - 用户操作后，调用 `resumeInterrupt` 函数，将用户的决定发送回后端。
- **状态来源**: `useChat` Hook 中的 `stream.interrupt`。

### 3.3. 配置面板 (Configuration Panel)

- **位置**: 通常位于页面顶部、底部或一个可抽拉的面板中。
- **功能**: 管理与后端服务的连接配置。
- **数据来源**:
  - `localStorage`。
  - `ClientProvider` (`src/providers/ClientProvider.tsx`)。

#### 3.3.1. 配置项

- **显示信息**:
  - **Deployment URL**: 后端服务的URL。
  - **Assistant ID**: 要交互的Agent的ID。
  - **LangSmith API Key**: 用于认证的API密钥。
- **交互**:
  - 用户填写或修改这些值。
  - 点击保存后，配置被写入 `localStorage`。
  - `ClientProvider` 读取这些配置，并重新初始化与后端的连接客户端。
- **状态来源**: `localStorage` 和 `ClientProvider` 的内部状态。

---

## 4. 状态管理总结

- **全局客户端配置**: 由 `ClientProvider` 通过 `localStorage` 管理。
- **会话列表状态**: 由 `useThreads` Hook 通过 `SWR` 管理，实现自动重新验证和无限滚动。
- **当前聊天状态**: 由 `useChat` Hook 通过 `@langchain/langgraph-sdk/react` 的 `useStream` 管理，实现实时、双向的数据同步。
