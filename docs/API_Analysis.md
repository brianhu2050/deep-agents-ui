# DeepAgent UI API 对接分析

## 1. 概述

DeepAgent UI 是一个为 LangGraph 代理设计的通用前端界面。它主要通过 `@langchain/langgraph-sdk` 与后端进行通信。后端 API 遵循 LangGraph 云端（或本地部署的 LangGraph 开发服务器）的标准接口规范。

## 2. 核心 API 类型

DeepAgent UI 涉及两种主要的交互方式：

### 2.1 REST API (Stateless/Management)

用于管理助手（Assistants）、线程（Threads）和运行（Runs）的基本元数据。

- **Assistants API**: 用于获取代理的配置、图结构和元数据。
- **Threads API**: 用于创建、获取和搜索对话上下文。
- **State API**: 用于获取或修补（Patch）特定线程的状态（State）。

### 2.2 Streaming API (Stateful/Real-time)

这是 UI 的核心，用于实时获取代理生成的回复、中间步骤和状态更新。

- **Runs Stream**: 通过 `POST /threads/{thread_id}/runs/stream` 发起，使用 Server-Sent Events (SSE) 协议。
- 它允许 UI 在代理执行过程中实时更新“任务列表”、“文件列表”和“聊天消息”。

## 3. 核心概念对接

### 3.1 Assistant (助手)

UI 在启动时会根据配置（`assistant_id`）获取助手信息。助手定义了底层使用的 LangGraph 图（Graph）以及相关的配置参数。

### 3.2 Thread (线程)

每个对话都被视为一个线程。UI 通过 `thread_id` 维护会话的持久性。线程存储了完整的历史消息和当前的图状态。

### 3.3 State (状态)

LangGraph 的核心是“状态机”。UI 不仅仅显示消息，还直接反映后端的 `StateType`。

- **Messages**: 聊天记录。
- **Todos/Tasks**: 代理计划或执行的任务。
- **Files**: 代理生成或处理的文件。
- **UI Metadata**: 代理指示 UI 显示的特定组件信息。

### 3.4 Interrupts (中断)

当代理遇到需要人类确认的步骤（如敏感工具调用）时，后端会触发 `interrupt`。UI 通过 Streaming API 接收到中断信号，并显示相应的审批界面（`ToolApprovalInterrupt`）。

## 4. 技术栈实现

- **Client**: `src/providers/ClientProvider.tsx` 初始化 `Client`。
- **Streaming Hook**: `src/app/hooks/useChat.ts` 使用 `useStream` 钩子处理所有实时逻辑。
- **Pagination**: `src/app/hooks/useThreads.ts` 使用 `useSWRInfinite` 结合 `client.threads.search` 实现分页加载历史记录。
