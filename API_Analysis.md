# Deep Agent UI API 分析

本文档分析了 `deep-agent-ui` 前端应用与其后端服务之间的 API 交互。前端应用基于 Next.js 和 `@langchain/langgraph-sdk` 构建，后端服务应为兼容 LangGraph 的 API。

## 1. 概述

前端通过 RESTful API 和 WebSocket 与后端进行通信。主要功能包括：

- **配置管理**：用户提供后端部署 URL 和 API 密钥。
- **助手（Assistant）管理**：获取助手信息。
- **对话线程（Thread）管理**：创建、获取和管理对话线程。
- **实时聊天**：通过 WebSocket 进行实时消息流传输。

## 2. API 客户端初始化

前端使用 `@langchain/langgraph-sdk` 中的 `Client` 类来与后端 API 进行交互。客户端初始化如下：

```typescript
const client = new Client({
  apiUrl: deploymentUrl,
  defaultHeaders: {
    "Content-Type": "application/json",
    "X-Api-Key": apiKey,
  },
});
```

- `deploymentUrl`：后端 API 的根 URL。
- `apiKey`：用于认证的 API 密钥，通过 `X-Api-Key` 请求头发送。

## 3. 主要 API 交互

### 3.1. 获取助手信息

前端通过两种方式获取助手信息：

1.  **直接获取**：如果配置中的 `assistantId` 是 UUID，则直接调用 `client.assistants.get(assistantId)`。
    -   **Endpoint**: `GET /assistants/{assistant_id}`
    -   **用途**: 获取指定 ID 的助手详细信息。

2.  **搜索获取**：如果 `assistantId` 不是 UUID，则假定其为 `graphId`，并调用 `client.assistants.search({ graphId: config.assistantId, limit: 100 })`。
    -   **Endpoint**: `GET /assistants`
    -   **查询参数**: `graph_id={graphId}`
    -   **用途**: 搜索具有特定 `graph_id` 的助手列表，并查找其中由 `"system"` 创建的默认助手。

### 3.2. 对话线程管理

前端使用 `useStream` 钩子来管理对话线程的状态和消息流。

-   **获取线程状态**：`useStream` 内部会获取并维护线程的当前状态。
    -   **Endpoint**: `GET /threads/{thread_id}/state`
    -   **用途**: 获取指定线程的当前状态，包括消息、todos、文件等。

-   **更新线程状态**：前端可以通过 `client.threads.updateState` 更新线程状态。
    -   **Endpoint**: `PATCH /threads/{thread_id}/state`
    -   **用途**: 更新线程的状态，例如，添加文件。

### 3.3. 实时聊天 (WebSocket)

`useStream` 钩子通过 WebSocket 处理实时消息流。

-   **连接**: WebSocket 连接到后端的流式端点。URL 结构通常为 `wss://<deploymentUrl>/...`。
-   **消息格式**: 消息格式遵循 LangGraph 的流式协议，包含 `event` 和 `data` 字段。
-   **交互**:
    -   `submit`：向流中提交新的用户消息或输入。
    -   `interrupt`：处理流中的中断，等待用户输入。
    -   `resume`：从中断处恢复流。

## 4. 数据模型

### 4.1. Assistant

```typescript
interface Assistant {
  assistant_id: string;
  graph_id: string;
  created_at: string;
  updated_at: string;
  config: Record<string, any>;
  metadata: Record<string, any>;
  version: number;
  name: string;
  context: Record<string, any>;
}
```

### 4.2. StateType

前端定义的线程状态类型：

```typescript
type StateType = {
  messages: Message[];
  todos: TodoItem[];
  files: Record<string, string>;
  email?: {
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any;
};
```

### 4.3. Message

```typescript
interface Message {
  id: string;
  type: "human" | "ai" | "tool";
  content: string;
}
```

## 5. 结论

`deep-agent-ui` 的后端必须是一个与 `@langchain/langgraph-sdk` 兼容的 LangGraph 服务。它需要提供以下核心功能：

-   助手管理 API (`/assistants`)。
-   线程状态管理 API (`/threads`)。
-   用于实时通信的 WebSocket 端点。
-   通过 `X-Api-Key` 请求头进行身份验证。

理解这些 API 交互是与 `deep-agent-ui` 对接和进行二次开发的关键。
