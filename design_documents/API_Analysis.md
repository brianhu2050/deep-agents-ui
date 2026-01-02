# Deep Agent UI 后端 API 分析

## 1. 概述

`deep-agent-ui` 前端应用是基于 `@langchain/langgraph-sdk` 构建的，因此，其后端 API 必须完全兼容该 SDK 的规范。后端需要提供两种核心能力：

1.  **RESTful API**: 用于管理**线程（Threads）**的生命周期，提供持久化会话管理。
2.  **WebSocket 流**: 用于处理实时的、双向的聊天交互和状态更新。

所有 API 请求都通过 API Key 进行身份验证，该 Key 在请求头 `X-Api-Key` 中提供。

## 2. API 核心组件

### 2.1. RESTful API - 线程管理

前端通过 `@langchain/langgraph-sdk` 中的 `Client` 对象与后端的 RESTful 端点进行交互。这些端点主要负责会话（线程）的创建、查询和状态更新。

#### 主要端点：

*   **`GET /threads` (搜索线程)**
    *   **用途**: `useThreads.ts` 中的 `client.threads.search()` 方法调用此端点来获取历史线程列表，支持分页和过滤。
    *   **主要参数**:
        *   `limit`: 每页返回的数量。
        *   `offset`: 分页偏移量。
        *   `sort_by`: 排序字段（例如 `updated_at`）。
        *   `sort_order`: 排序顺序（`desc` 或 `asc`）。
        *   `status`: 按线程状态过滤（例如 `running`, `interrupt`）。
        *   `metadata`: 基于元数据进行过滤（例如 `assistant_id`）。
    *   **响应**: 返回一个包含线程对象的数组，每个对象都包含了线程 ID、状态、更新时间、以及 `values`（线程的完整状态，包括消息历史）。

*   **`POST /threads` (创建线程)**
    *   **用途**: 当用户发起一个新的对话时，`useStream` 挂钩在内部会隐式创建一个新线程。
    *   **请求体**: 通常为空，或包含初始状态。
    *   **响应**: 返回新创建的线程对象，包含唯一的 `thread_id`。

*   **`GET /threads/{thread_id}` (获取单个线程)**
    *   **用途**: 获取特定线程的详细信息和完整状态。
    *   **响应**: 返回指定 `thread_id` 的线程对象。

*   **`PUT /threads/{thread_id}/state` (更新线程状态)**
    *   **用途**: `useChat.ts` 中的 `client.threads.updateState()` 方法调用此端点，用于修改线程的内部状态，例如更新 `files` 对象。
    *   **请求体**: 包含需要更新的 `values`。
    *   **响应**: 返回更新后的线程对象。

### 2.2. WebSocket - 实时交互

实时聊天功能是该应用的核心，它依赖于一个 WebSocket 连接来处理消息流和状态的实时同步。`useChat.ts` 中的 `useStream` 挂钩负责管理这个连接。

#### 工作流程：

1.  **连接建立**: 前端使用指定的 `assistantId` 和 `threadId` (如果存在) 向后端发起 WebSocket 连接。
2.  **客户端提交 (`submit`)**:
    *   当用户发送消息或执行操作时，前端通过 WebSocket 发送一个 `submit` 事件。
    *   这个事件的数据包中包含了要更新的状态（例如，新的用户消息 `[{ "type": "human", "content": "..." }]`）以及配置信息（`config`）。
    *   如果是从一个中断点（interrupt）继续执行，数据包中会包含 `checkpoint` 信息。
3.  **服务器流式响应**:
    *   后端接收到 `submit` 请求后，开始执行 LangGraph Agent。
    *   在执行过程中，后端会通过 WebSocket 连接向前端**流式地**发送多个数据块（chunks）。
    *   每个数据块都代表了图（Graph）执行过程中的一个步骤或状态变更，例如：
        *   `messages`: 新增或更新的消息。
        *   `todos`: 任务列表的变化。
        *   `files`: 文件列表的变化。
        *   `interrupt`: 当 Agent 需要用户输入或批准时，会发送一个中断信号，暂停执行。
4.  **连接结束/错误**: 当执行完成、发生错误或被手动停止时，连接会发送相应的结束或错误信号，并随后关闭。`onFinish` 和 `onError` 回调会被触发。

## 3. 结论

总而言之，`deep-agent-ui` 需要一个遵循 `@langchain/langgraph-sdk` 协议的双模式后端。该后端不仅要提供标准的 RESTful 接口来管理会话状态，还必须实现一个强大的 WebSocket 服务来支持复杂的实时、流式交互。这种架构使得前端能够动态地、响应式地展示 Agent 的完整执行过程，而不仅仅是最终结果。