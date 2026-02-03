# Deep Agent UI API 对接分析

## 1. 概述

Deep Agent UI 是一个基于 Next.js 开发的前端应用，旨在为用户提供与基于 LangGraph 构建的智能体（Agents）进行交互的界面。它通过官方提供的 `@langchain/langgraph-sdk` 与后端服务进行高效通信。

## 2. 核心 API 协议

UI 与后端的交互采用了混合模式：

- **RESTful API**: 用于无状态的管理操作。例如获取 Assistant 的配置、搜索历史会话线程、以及手动更新会话状态。
- **Streaming API (基于 WebSocket 或 SSE)**: 用于核心的对话体验。通过流式传输，前端可以实时接收智能体生成的响应，包括消息片段、工具调用状态以及中间思考过程。

## 3. 身份验证与配置

系统通过以下方式确保安全和灵活的连接：

- **部署地址 (Deployment URL)**: 指向 LangGraph 后端的 API 基地址。
- **API Key**: 通过 `X-Api-Key` 自定义 HTTP 请求头传递，确保只有授权用户能访问特定的部署环境。
- **存储机制**: 用户在 UI 中设置的连接信息（URL、Key、Assistant ID）会持久化存储在浏览器的 `localStorage` 中。

## 4. 关键实体模型

- **Assistants (助手)**: 定义了智能体的行为、图结构（Graph）和配置。UI 会在启动时通过 `client.assistants.get` 或 `search` 确认助手的可用性。
- **Threads (线程)**: 代表一个独立的会话上下文。所有消息、状态数据和运行历史都绑定在特定的 `thread_id` 下。
- **Runs (运行)**: 代表在某个线程上的一次执行过程。UI 触发 `stream.submit` 即开启一个新的 Run。
- **State (状态)**: LangGraph 的核心概念。UI 维护的状态包括：
  - `messages`: 消息历史。
  - `todos`: 待办事项列表。
  - `files`: 会话中涉及的文件映射。
  - `ui`: 动态 UI 配置。

## 5. 通信逻辑流程

1. **引导阶段**: UI 检查本地配置，初始化 `Client` 实例。
2. **列表加载**: 使用 `useThreads` (基于 SWR) 调用 `client.threads.search` 获取用户的历史会话。
3. **实时会话**:
   - 发送消息时，调用 `stream.submit` 传入新消息。
   - 监听流式返回，实时更新本地的 `messages` 和 `values` (如 `todos`)。
   - 当遇到 `interrupt` (人工干预点) 时，流会暂停，UI 显示交互组件引导用户输入，之后调用 `resumeInterrupt` 继续运行。
