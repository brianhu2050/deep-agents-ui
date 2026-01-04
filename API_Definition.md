# deep-agent-ui API 定义

本文档定义了 `deep-agent-ui` 前端所期望的后端 API 规范。这些 API 基于 `@langchain/langgraph-sdk` 提供，并结合了 RESTful 端点和 WebSocket 通信。

## 认证

所有对后端 API 的 HTTP 请求都必须在请求头中包含 API 密钥进行认证。

-   **Header**: `X-Api-Key`
-   **Value**: `YOUR_API_KEY`

## 数据模型

### `Assistant`

表示一个后端的代理（Assistant）。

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

### `Message`

表示对话中的一条消息。

```typescript
interface Message {
  id: string;
  type: "human" | "ai" | "tool";
  content: string;
  // ... 其他可能的字段
}
```

### `StateType`

表示在整个线程中共享和持久化的状态。

```typescript
type StateType = {
  messages: Message[];
  todos: { id: string; text: string; completed: boolean }[];
  files: Record<string, string>;
  email?: {
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any; // 用于动态 UI 渲染
};
```

## REST API

### 1. 获取助手信息

-   **Endpoint**: `GET /assistants/{assistant_id}`
-   **描述**: 根据 ID 获取单个助手的详细信息。
-   **UI 调用**: `client.assistants.get(assistant_id)`

---

-   **Endpoint**: `GET /assistants/search?graphId={graph_id}`
-   **描述**: 根据图（Graph）ID 搜索助手。
-   **UI 调用**: `client.assistants.search({ graphId: config.assistantId })`

### 2. 更新线程状态

-   **Endpoint**: `POST /threads/{thread_id}/state`
-   **描述**: 更新指定线程的共享状态 (`StateType`)。
-   **UI 调用**: `client.threads.updateState(threadId, { values: { files } })`
-   **请求体**:
    ```json
    {
      "values": {
        "files": {
          "file1.txt": "content..."
        }
      }
    }
    ```

## WebSocket API

WebSocket 用于处理所有实时的双向通信，包括发送消息、接收更新和处理中断。

-   **连接**: 通过 `useStream` hook 建立。连接时需要 `assistantId` 和 `threadId`。
-   **通信核心**: `stream.submit(payload, options)`

### 从客户端发送的消息 (`stream.submit`)

1.  **发送用户输入**:
    -   **Payload**: `{ messages: [Message] }`
    -   **描述**: 向后端发送新的用户消息以进行处理。

2.  **控制指令**:
    -   **Payload**: `undefined` 或 `null`
    -   **Options**:
        -   `{ interruptBefore: ["tools"] }`: 在工具执行前中断。
        -   `{ interruptAfter: ["tools"] }`: 在工具执行后中断。
        -   `{ command: { resume: any } }`: 从中断处恢复执行，并传入一个值。
        -   `{ command: { goto: "__end__" } }`: 将线程标记为已结束。

### 从服务器接收的消息

服务器通过 WebSocket 连接流式传输一系列 JSON 对象，每个对象代表一个事件或数据块。`useStream` hook 负责解析这些数据。

-   **消息流**: 包含 `Message` 对象的更新。
-   **状态流**: 包含 `StateType` 的部分或全部更新。
-   **中断信号**: 当流程需要用户输入或确认时，服务器会发送一个 `Interrupt` 对象。
-   **错误信息**: 当发生错误时，会发送错误对象。
