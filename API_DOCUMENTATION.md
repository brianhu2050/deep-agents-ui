# Deep Agent UI API 文档

## 1. 概述

Deep Agent UI 通过 `@langchain/langgraph-sdk` 库与作为 LangGraph 部署的后端进行通信。这种集成促进了两种主要的交互模式：

1.  **RESTful API 调用**：用于管理会话（线程）等资源。
2.  **WebSocket 通信**：用于在聊天界面内进行实时、双向的交互。

前端不直接调用 REST 端点，而是通过 SDK 的 `Client` 类进行抽象，该类处理底层的 HTTP 请求。同样，实时通信由 SDK 的 `useStream` React 钩子管理，该钩子封装了 WebSocket 的连接和事件处理。

## 2. 认证

所有对后端的 API 请求都必须使用 LangSmith API 密钥进行认证。该密钥在 `X-Api-Key` HTTP 头中提供。

SDK 客户端在初始化时配置此密钥，确保所有后续请求都包含正确的认证信息。

```typescript
const client = new Client({
  apiUrl: deploymentUrl,
  defaultHeaders: { "X-Api-Key": apiKey },
});
```

## 3. 核心 API 交互

### 3.1. 线程管理 (RESTful)

线程代表与 AI 助手的单个对话会话。这些是通过 `client.threads` 对象进行管理的。

#### **搜索线程**

此操作检索一个分页的、可过滤的线程列表。这对于显示用户的对话历史非常有用。

-   **SDK 方法**: `client.threads.search(options)`
-   **前端实现**: `src/app/hooks/useThreads.ts`
-   **参数**:
    -   `limit`: `number` - 每页返回的线程数。
    -   `offset`: `number` - 用于分页的偏移量。
    -   `sortBy`: `"updated_at"` - 排序字段。
    -   `sortOrder`: `"desc" | "asc"` - 排序顺序。
    -   `status`: `string` (可选) - 根据状态（例如 `pending`、`running`）过滤线程。
    -   `metadata`: `object` (可选) - 根据元数据字段（例如 `assistant_id`）过滤线程。
-   **返回**: 一个 `Thread` 对象数组。

### 3.2. 聊天交互 (WebSocket)

实时聊天功能由 `useStream` 钩子驱动，该钩子打开一个到 LangGraph 后端的持久 WebSocket 连接。

-   **SDK 钩子**: `useStream<StateType>`
-   **前端实现**: `src/app/hooks/useChat.ts`

#### **发送消息和命令 (`stream.submit`)**

`submit` 函数是将信息从 UI 发送到后端的通用方法。它可以发送：

1.  **新消息**: 将新的人类消息添加到对话中以启动或继续运行。
    ```typescript
    stream.submit(
      { messages: [newMessage] },
      { config: { recursion_limit: 100 } }
    );
    ```
2.  **检查点导航**: 从特定检查点恢复运行，这对于调试和分步执行至关重要。
    ```typescript
    stream.submit(undefined, {
      checkpoint: checkpoint,
      interruptBefore: ["tools"],
    });
    ```
3.  **命令**: 指示图执行特定操作，例如直接跳转到结束状态。
    ```typescript
    stream.submit(null, { command: { goto: "__end__" } });
    ```

#### **接收实时状态更新**

后端通过 WebSocket 连接流式传输状态更新。`useStream` 钩子实时接收这些更新，并将其呈现在 UI 中。

-   **`stream.messages`**: `Message[]` - 对话中消息的有序列表（包括人类和 AI 的消息）。
-   **`stream.values`**: `StateType` - 从 LangGraph 状态返回的自定义数据结构。对于此 UI，它包括：
    -   `todos`: `TodoItem[]` - AI 生成的待办事项列表。
    -   `files`: `Record<string, string>` - AI 访问或生成的文件及其内容。
    -   `email`: `object` - 与电子邮件相关的详细信息。
    -   `ui`: `any` - 用于呈现动态 UI 组件的通用数据。
-   **`stream.interrupt`**: `Checkpoint | null` - 当图的执行在某个中断点（例如工具使用前）暂停时，此字段会被填充。

## 4. 数据模型

### `StateType`

这是为 Deep Agent UI 定义的自定义状态对象，通过 WebSocket 流式传输。

```typescript
export type StateType = {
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

### `Thread` (由 SDK 定义)

```typescript
export interface Thread {
  thread_id: string;
  status: "pending" | "running" | "interrupt" | "done" | "error";
  values: Record<string, any>;
  created_at: string;
  updated_at: string;
}
```

### `Message` (由 SDK 定义)

```typescript
export interface Message {
  id: string;
  type: "human" | "ai" | "system" | "tool";
  content: string | any[];
}
```
