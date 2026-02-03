# 系统架构设计

本文档介绍了 Deep Agent UI 的整体技术架构与核心组件设计。

## 1. 逻辑架构图

系统采用分层架构设计，前端作为智能体的交互终端，通过 SDK 与后端图执行引擎进行实时同步。

![系统架构](architecture.svg)

```mermaid
graph TD
    subgraph "前端层 (Next.js Application)"
        UI[UI 组件库 - Shadcn/UI]
        Hooks[自定义 Hooks - useChat/useThreads]
        Providers[Context Providers]
        SDK[@langchain/langgraph-sdk]
    end

    subgraph "通信层"
        REST[REST API - 管理操作]
        WS[WebSocket - 实时流]
    end

    subgraph "后端层 (LangGraph Backend)"
        Server[LangGraph API Server]
        Engine[Graph Execution Engine]
        Persistence[持久化层 - Checkpoints]
    end

    UI --> Hooks
    Hooks --> Providers
    Providers --> SDK
    SDK --> REST
    SDK --> WS
    REST --> Server
    WS --> Server
    Server --> Engine
    Engine --> Persistence
```

## 2. 核心技术选型

- **框架**: [Next.js](https://nextjs.org/) (App Router)
- **样式**: [Tailwind CSS](https://tailwindcss.com/) + [Shadcn/UI](https://ui.shadcn.com/)
- **SDK**: [@langchain/langgraph-sdk](https://github.com/langchain-ai/langgraphjs)
- **状态管理**: React Context + [SWR](https://swr.vercel.app/) (用于缓存和无限滚动)
- **实时性**: 基于 WebSocket 的流式更新

## 3. 关键模块职责

### 3.1 ClientProvider

- **职责**: 管理 SDK Client 实例。
- **功能**: 处理基础 URL 配置、API 鉴权头注入。

### 3.2 ChatProvider & useChat

- **职责**: 封装复杂的实时通信与业务逻辑。
- **功能**:
  - 管理消息列表的乐观更新。
  - 处理 `useStream` 返回的各种事件（metadata, values, messages）。
  - 提供 `sendMessage`、`resumeInterrupt` 等操作接口。

### 3.3 ThreadList & useThreads

- **职责**: 处理会话历史的管理。
- **功能**: 实现分页加载、按状态过滤（Idle, Busy, Interrupted）以及侧边栏与主窗体的联动。

### 3.4 ChatInterface

- **职责**: 消息渲染与用户交互。
- **功能**:
  - 支持多轮对话展示。
  - 智能识别并展示工具调用状态（Tool Calls）。
  - 渲染 Markdown 内容及语法高亮。
  - 动态展示中断（Interrupt）确认组件。
