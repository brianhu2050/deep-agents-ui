# 前端设计文档

本文档概述了 `deep-agent-ui` 应用程序中关键前端组件的架构和设计。

## 核心技术

- **框架**: Next.js (React)
- **语言**: TypeScript
- **状态管理**: React Hooks (useState, useMemo) 和 Context API
- **API 通信**: `@langchain/langgraph-sdk` 和 `swr`
- **样式**: Tailwind CSS 和 `shadcn/ui`

## 组件概览

### 1. `src/app/page.tsx` (主页)

这是应用程序的主要入口点。它负责：

- 布局和结构：设置整体页面布局，包括侧边栏和主聊天区域。
- 状态管理：管理活动线程和助手。
- 数据获取：使用 `useThreads` 钩子获取和显示线程列表。

### 2. `src/app/components/ChatInterface.tsx`

这是核心聊天组件，负责：

- **消息显示**: 渲染 `ChatMessage` 组件列表。
- **用户输入**: 提供一个文本区域供用户输入消息。
- **发送消息**: 调用 `useChat` 钩子的 `sendMessage` 函数。
- **处理中断**: 当 `useChat` 钩子指示中断时，渲染 `ToolApprovalInterrupt` 组件。

### 3. `src/app/components/ThreadList.tsx`

该组件在侧边栏中显示可用聊天线程的列表。

- **数据获取**: 使用 `useSWRInfinite` (通过 `useThreads` 钩子) 来支持线程的无限滚动。
- **导航**: 允许用户通过更新 `threadId` 查询参数在不同线程之间切换。

### 4. `src/app/hooks/useThreads.ts`

这个自定义钩子封装了获取和管理线程列表的逻辑。

- **数据获取**: 使用 `useSWRInfinite` 与 `@langchain/langgraph-sdk` 的 `client.threads.search` 方法相结合。
- **数据转换**: 将从 API 返回的原始线程数据映射到 `ThreadItem` 对象，以便在 UI 中轻松使用。
- **分页**: 处理分页逻辑。

### 5. `src/app/hooks/useChat.ts`

这个自定义钩子是聊天功能的核心。它负责：

- **WebSocket 连接**: 使用 `@langchain/langgraph-sdk/react` 中的 `useStream` 钩子来管理与后端的 WebSocket 连接。
- **状态管理**: 维护当前聊天会话的状态，包括 `messages`, `todos`, `files` 等。
- **API 交互**: 封装了向 WebSocket 发送消息 (`sendMessage`, `submit`) 和通过 REST API 更新线程状态 (`setFiles`) 的逻辑。
- **中断处理**: 公开 `interrupt` 状态和 `resumeInterrupt` 函数，以允许 UI 处理代理中断。

### 6. `src/providers/ClientProvider.tsx`

这个 React Context 提供程序实例化并提供 `@langchain/langgraph-sdk` 的 `Client` 实例。

- **客户端配置**: 根据 `deploymentUrl` 和 `apiKey` 创建一个配置好的客户端。
- **依赖注入**: 使 `Client` 实例对应用程序中的任何组件都可用 (通过 `useClient` 钩子)。

### 7. `src/providers/ChatProvider.tsx`

该提供程序管理与聊天相关的全局状态，例如活动助手。
```