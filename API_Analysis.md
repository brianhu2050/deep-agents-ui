# DeepAgent UI API 对接方案分析

DeepAgent UI 是一个用于与基于 LangGraph 的智能体（Agent）进行交互的前端界面。它通过集成的 SDK 与后端服务进行通信，实现实时的对话流、状态管理和工具调用。

## 1. 对接 API 类型

DeepAgent UI 主要对接的是 **LangGraph Server API**。这是一个专门为 LangGraph 图（Graphs）设计的后端服务接口，支持复杂的有状态多轮对话。

## 2. 核心技术栈

- **SDK**: `@langchain/langgraph-sdk`
- **React Hook**: `@langchain/langgraph-sdk/react` 中的 `useStream`
- **通信协议**:
  - **REST (HTTPS)**: 用于资源管理（如创建线程、查询助手信息、获取历史记录）。
  - **Server-Sent Events (SSE) / WebSockets**: 用于实时的运行（Run）流输出，支持消息增量更新和中间步骤展示。

## 3. 交互模型说明

### 3.1 助手（Assistants）管理

UI 首先需要确定与之交互的 `assistant_id`。

- 系统通过 `client.assistants.get()` 或 `client.assistants.search()` 获取助手详情。
- 助手包含了图的配置（Config）和元数据（Metadata）。

### 3.2 线程（Threads）与持久化

所有的对话都发生在“线程”中。

- **状态持久化**: 线程记录了对话的历史检查点（Checkpoints）。
- **查询**: 使用 `client.threads.search()` 分页获取历史对话列表。
- **上下文**: UI 通过 `thread_id` 恢复之前的对话状态。

### 3.3 运行（Runs）与流式输出

这是交互的核心部分。

- **创建运行**: 当用户发送消息时，UI 调用流式运行接口。
- **流模式**: 支持 `values`（返回当前状态值）和 `messages`（实时流式传输消息内容）。
- **中断与恢复**: 支持“人为介入”（Human-in-the-loop）。当智能体遇到需要确认的工具调用时会中断，UI 显示审批界面，用户确认后通过提交 `command` 恢复运行。

## 4. 认证机制

- 使用 `X-Api-Key` 请求头进行身份验证。
- 密钥通常由 LangSmith 提供（以 `lsv2_pt_` 开头）。
