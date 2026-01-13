# Deep Agent UI - 后端API分析

## 1. 概述

本文档旨在详细分析 `deep-agent-ui` 前端应用所需的后端API。通过对前端代码的深入研究，我们得出结论：该UI并非为通用REST API设计，而是 **必须与实现了 `@langchain/langgraph-sdk` 协议的后端服务进行对接**。

## 2. 核心技术：`@langchain/langgraph-sdk`

前端的核心通信逻辑完全由 `@langchain/langgraph-sdk` 这个库驱动。它定义了前端与后端之间的所有交互模式、数据结构和通信协议。因此，后端服务不能被视为一个独立的、传统的RESTful API，而必须是一个与此SDK兼容的服务端实现。

该SDK主要通过两种协议与后端通信：

1.  **WebSocket**：用于实时的、流式的聊天交互。
2.  **HTTP (REST)**：用于异步的、非实时的资源管理，主要是会话（Threads）管理。

## 3. 通信协议详解

### 3.1. WebSocket：实时聊天与流式处理

前端通过 `useStream` Hook (`@langchain/langgraph-sdk/react`) 来处理所有与聊天相关的实时交互。

- **实现位置**: `src/app/hooks/useChat.ts`
- **工作模式**:
    1.  **建立连接**: UI加载后，`useStream`会与后端建立一个持久的WebSocket连接。
    2.  **发送消息**: 用户发送消息时，前端通过WebSocket将数据（例如，`{ "messages": [...] }`）提交到后端 LangGraph 应用。
    3.  **接收流式响应**: 后端在处理请求的每个步骤（`node`）完成后，会通过WebSocket将部分结果（`chunk`）流式传输回前端。这使得前端可以实时显示AI的思考过程、工具调用或最终回复，而无需等待整个流程结束。
    4.  **中断与继续**: SDK支持中断（`interrupt`）操作。例如，当需要用户确认或执行某个工具时，后端可以发送一个中断信号，暂停执行并等待前端通过WebSocket发回继续（`resume`）的指令。
    5.  **状态同步**: 整个会话的状态（`state`）在后端进行管理，并通过WebSocket与前端同步。

**结论**: 后端必须提供一个兼容 `@langchain/langgraph-sdk` 的WebSocket端点，用于处理流式图（Graph）的执行。

### 3.2. HTTP (REST)：会话管理

前端使用 `Client` 类 (`@langchain/langgraph-sdk`) 来管理历史聊天会话。

- **实现位置**: `src/app/hooks/useThreads.ts`
- **工作模式**:
    1.  **获取列表**: `useThreads.ts` 中的 `useSWRInfinite` Hook 调用 `client.threads.search()` 方法。
    2.  **HTTP请求**: 该方法会向后端的特定REST API端点（例如 `/threads`）发送一个 `GET` 或 `POST` 请求，以查询符合条件的会话列表。请求中可以包含分页（`limit`, `offset`）、排序（`sortBy`）和过滤（`metadata`, `status`）等参数。
    3.  **HTTP响应**: 后端返回一个包含会话对象数组的JSON响应。

**结论**: 后端必须提供一套兼容 `@langchain/langgraph-sdk` 的RESTful API，用于对会话（Threads）资源进行增、删、改、查等操作。

## 4. 总结

任何希望与 `deep-agent-ui` 对接的后端服务，都 **必须** 遵循 `@langchain/langgraph-sdk` 所定义的双协议规范：

-   **实现WebSocket接口**：用于处理实时、流式的Agent交互。
-   **实现REST API接口**：用于管理和查询历史会话。

因此，开发后端时，应直接参考 LangGraph 的官方文档，并确保其部署的服务暴露了与SDK兼容的端点。
