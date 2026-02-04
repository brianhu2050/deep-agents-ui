# API 分析报告

本文档对 DeepAgent UI 与后端 LangGraph 服务的对接 API 进行详细分析。

## 1. 技术栈概述

DeepAgent UI 采用以下技术与后端交互：

- **SDK**: `@langchain/langgraph-sdk`
- **通信协议**: 混合模式。RESTful API 用于资源管理（线程、助手、状态更新），WebSocket/Server-Sent Events (SSE) 用于实时聊天流式输出。
- **核心库**: `useStream` 钩子来自 `@langchain/langgraph-sdk/react`，用于处理复杂的流式交互和状态同步。

## 2. 核心概念对接

### 2.1 助手 (Assistants)

助手是 LangGraph 中的核心逻辑单元。UI 通过 `assistant_id` 或 `graph_id` 来定位具体的 Agent。

- **获取助手**: UI 在启动时会根据配置调用 `client.assistants.get()` 或 `client.assistants.search()` 来获取助手的元数据和配置。

### 2.2 线程 (Threads)

线程代表一个对话会话，持久化存储了对话的状态。

- **创建与检索**: UI 支持通过 `client.threads.search()` 搜索历史线程。
- **状态管理**: 每个线程包含一个 `values` 对象，存储了当前的图状态（Messages, Todos, Files 等）。

### 2.3 运行 (Runs)

运行是对某个线程执行助手的过程。

- **流式运行**: 通过 `useStream` 触发，支持流式返回中间步骤、工具调用和最终回复。
- **中断与恢复**: LangGraph 支持 `interrupt`。当 Agent 需要人工介入或遇到特定节点时会挂起。UI 通过 `stream.submit` 配合 `command: { resume: value }` 来恢复执行。

### 2.4 检查点 (Checkpoints)

检查点允许 UI 回溯到特定的历史状态。

- **单步执行**: UI 提供了 `runSingleStep` 功能，可以基于特定的 `checkpoint` 重新开始运行。

## 3. 数据同步机制

UI 与后端的状态同步主要通过以下方式实现：

1. **全量同步**: 在流式输出结束后或切换线程时，同步整个线程的 `values`。
2. **增量更新**: 流式输出过程中，UI 实时解析 `messages` 数组的增量变化。
3. **主动更新**: UI 可以通过 `client.threads.updateState()` 直接修改后端的状态（如上传文件后更新 `files` 字段）。

## 4. 认证与配置

- **API Key**: 通过 `X-Api-Key` 请求头传递。
- **Deployment URL**: 动态配置，指向部署的 LangGraph 服务地址。
