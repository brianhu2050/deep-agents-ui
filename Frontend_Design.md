# 前端设计文档

本文档详细描述了 `deep-agent-ui` 前端应用的设计和架构。

## 1. 技术栈

- **框架**: [Next.js](https://nextjs.org/) (App Router)
- **语言**: [TypeScript](https://www.typescriptlang.org/)
- **UI 库**: [React](https://react.dev/)
- **样式**: [Tailwind CSS](https://tailwindcss.com/)
- **UI 组件**: [shadcn/ui](https://ui.shadcn.com/)
- **API 交互**: [@langchain/langgraph-sdk](https://github.com/langchain-ai/langgraphjs)
- **状态管理**: [SWR](https://swr.vercel.app/) (通过 `useSWRInfinite`) 和 React Context
- **URL 状态管理**: [nuqs](https://nuqs.47ng.com/)

## 2. 项目结构

```
src
├── app
│   ├── components  # 页面特定的组件
│   ├── hooks       # 自定义 Hooks
│   ├── types       # TypeScript 类型定义
│   ├── utils       # 工具函数
│   └── page.tsx    # 应用主页面
├── components      # 可复用的 UI 组件
├── lib             # 库和配置
└── providers       # React Context 提供者
```

## 3. 核心组件和逻辑

### 3.1. 状态管理

#### a. `ClientProvider` (`src/providers/ClientProvider.tsx`)

- **功能**:
  - 初始化并提供 `@langchain/langgraph-sdk` 的 `Client` 实例。
  - 接收 `deploymentUrl` 和 `apiKey` 作为 props，并将其配置到 `Client` 中。
- **实现**:
  - 使用 `React.createContext` 创建 `ClientContext`。
  - 在 `ClientProvider` 组件中，使用 `useMemo` 创建 `Client` 实例，以避免不必要的重新渲染。
  - 通过 `useClient` hook 向子组件暴露 `Client` 实例。

#### b. `ChatProvider` (`src/providers/ChatProvider.tsx`)

- **功能**:
  - 封装 `useChat` hook，为聊天界面提供所有必要的状态和操作。
- **实现**:
  - 接收 `activeAssistant` 等 props，并将其传递给 `useChat` hook。
  - 将 `useChat` hook 的返回值通过 `ChatContext` 提供给子组件。
  - `useChatContext` hook 用于在子组件中访问聊天状态。

### 3.2. 自定义 Hooks

#### a. `useChat` (`src/app/hooks/useChat.ts`)

- **功能**:
  - `deep-agent-ui` 的核心 hook，封装了所有与实时聊天相关的逻辑。
  - 使用 `@langchain/langgraph-sdk/react` 的 `useStream` hook 来处理 WebSocket 通信。
  - 提供了 `sendMessage`、`continueStream`、`stopStream` 等操作，用于控制聊天流程。
- **实现**:
  - 从 `useClient` 获取 `Client` 实例。
  - 从 `nuqs` 获取和设置 `threadId` URL 查询参数。
  - 将 `useStream` 返回的 `stream` 对象和相关的状态 (例如 `messages`, `isLoading`) 导出。

#### b. `useThreads` (`src/app/hooks/useThreads.ts`)

- **功能**:
  - 负责获取和管理 `Thread` 列表。
  - 支持分页加载和按状态过滤。
- **实现**:
  - 使用 `useSWRInfinite` 来实现分页数据获取。
  - `getKey` 函数根据页码和过滤器生成唯一的 SWR key。
  - `fetcher` 函数调用 `client.threads.search` API 来获取数据。
  - 对返回的数据进行处理，提取 `title` 和 `description` 等信息，以适应 UI 展示。

### 3.3. UI 组件

#### a. `HomePage` (`src/app/page.tsx`)

- **功能**:
  - 应用的主入口组件。
  - 负责加载配置、初始化 `Provider`，并组合各个 UI 子组件。
- **实现**:
  - 使用 `useState` 和 `useEffect` 管理配置加载和 `ConfigDialog` 的显示。
  - 将 `ClientProvider` 和 `ChatProvider` 包裹在应用的根部，以提供全局状态。

#### b. `ThreadList` (`src/app/components/ThreadList.tsx`)

- **功能**:
  - 显示 `Thread` 列表，支持按状态过滤。
  - 允许用户选择一个 `Thread` 或加载更多。
- **实现**:
  - 使用 `useThreads` hook 获取 `Thread` 数据。
  - 根据 `updatedAt` 将 `Thread` 分组为“今天”、“昨天”、“本周”等。
  - 渲染 `Thread` 列表，并处理加载中、错误和空状态。

#### c. `ChatInterface` (`src/app/components/ChatInterface.tsx`)

- **功能**:
  - 核心聊天界面，包括消息显示、输入框和中断处理。
- **实现**:
  - 从 `useChatContext` 获取聊天状态和操作。
  - 渲染 `Message` 列表。
  - 根据 `interrupt` 状态，动态渲染需要用户交互的 UI 组件。

## 4. 数据流

1.  **应用加载**:

    - `HomePage` -> `getConfig` -> `localStorage`
    - `HomePage` -> `ClientProvider` (初始化 `Client`)
    - `HomePage` -> `ThreadList` -> `useThreads` -> `client.threads.search` -> **API**
    - `HomePage` -> `ChatProvider` -> `useChat` (初始化 `useStream`)

2.  **发送消息**:

    - `ChatInterface` (用户输入) -> `useChatContext.sendMessage` -> `useStream.submit` -> **WebSocket**

3.  **接收消息**:
    - **WebSocket** -> `useStream` (更新 `stream.messages`) -> `ChatInterface` (重新渲染)
