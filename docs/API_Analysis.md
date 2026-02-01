# DeepAgent UI API 对接分析报告

## 1. 概述

DeepAgent UI 是一个用于与基于 LangGraph 的 AI Agent 后端交互的前端界面。它通过 `@langchain/langgraph-sdk` 与后端进行通信，采用混合交互模式：对于配置和历史查询使用 RESTful API，对于核心的对话和代理执行过程则使用 WebSocket（通过流式接口实现）。

## 2. 核心技术栈

- **SDK**: `@langchain/langgraph-sdk`
- **React Hook**: `useStream` (来自 `@langchain/langgraph-sdk/react`)
- **通信协议**: HTTP (REST) + WebSocket (Streaming)

## 3. 核心概念对接

### 3.1 Assistant (助手)

- **定义**: 对应后端定义的图（Graph）或特定的助手配置。
- **对接逻辑**: 前端在初始化时通过 `assistant_id` 获取助手信息。如果提供的是 `graph_id`，则会搜索该图下的默认助手。

### 3.2 Thread (线程/会话)

- **定义**: 代表一个独立的对话上下文。
- **对接逻辑**: 前端支持搜索历史线程、创建新线程。每个线程都有其独立的状态（State）。

### 3.3 State (状态)

- **定义**: 线程中存储的数据，包括 `messages`、`todos`、`files` 等。
- **对接逻辑**: 前端不仅读取状态，还可以通过 `updateState` 接口主动修改状态（例如上传文件信息）。

### 3.4 Runs (执行)

- **定义**: 在特定线程上执行助手的过程。
- **对接逻辑**: 主要通过 `stream` 接口进行，支持实时获取代理的执行步骤、工具调用和输出结果。

## 4. 交互模式分析

### 4.1 实时流式交互 (The Stream Loop)

UI 的核心是 `useStream` 钩子。它建立了一个持续的连接：

1. **输入**: 用户发送消息。
2. **触发**: `stream.submit` 向后端发送运行请求。
3. **输出**: 后端通过流返回事件（如 `onMessage`、`onMetadata`、`onValues`）。
4. **中断 (Interrupt)**: 当代理需要人工审批或输入时，后端会进入中断状态，UI 会渲染审批组件。

### 4.2 状态同步

- **乐观更新**: 发送消息时，UI 会立即在本地插入消息（Optimistic UI）。
- **完全同步**: 运行结束或中断时，UI 会拉取最新的状态，确保 `todos` 和 `files` 与后端一致。

## 5. 身份验证

前端通过 `X-Api-Key` 请求头进行身份验证，该密钥通常由用户在 UI 设置中配置并存储在 `localStorage` 中。
