# API 分析

本文档详细分析了 `deep-agent-ui` 前端应用与后端 API 之间的交互，主要通过 `@langchain/langgraph-sdk` 库实现。交互包含两部分：RESTful API 调用和 WebSocket 实时通信。

## 1. RESTful API

RESTful API 主要用于获取和更新资源，例如 `Assistants` 和 `Threads`。

### 1.1. `assistants.get`

- **功能**: 根据指定的 `assistant_id` 获取 `Assistant` 的详细信息。
- **调用位置**: `src/app/page.tsx`
- **请求参数**:
  - `assistantId` (string): `Assistant` 的唯一标识符 (UUID)。
- **响应格式**: `Assistant` 对象，包含 `assistant_id`、`graph_id`、`name`、`config` 等信息。
- **代码示例**:
  ```typescript
  const data = await client.assistants.get(config.assistantId);
  ```

### 1.2. `assistants.search`

- **功能**: 根据 `graph_id` 搜索 `Assistants` 列表。
- **调用位置**: `src/app/page.tsx`
- **请求参数**:
  - `graphId` (string): `Graph` 的唯一标识符。
  - `limit` (number, optional): 返回结果数量限制，默认为 100。
- **响应格式**: `Assistant` 对象数组。
- **代码示例**:
  ```typescript
  const assistants = await client.assistants.search({
    graphId: config.assistantId,
    limit: 100,
  });
  ```

### 1.3. `threads.search`

- **功能**: 搜索并分页获取 `Threads` 列表，支持按状态过滤和排序。
- **调用位置**: `src/app/hooks/useThreads.ts`
- **请求参数**:
  - `limit` (number, optional): 每页返回结果数量，默认为 20。
  - `offset` (number, optional): 分页偏移量。
  - `sortBy` (string, optional): 排序字段，例如 `updated_at`。
  - `sortOrder` (string, optional): 排序顺序，`asc` 或 `desc`。
  - `status` (string, optional): 按 `Thread` 状态过滤，例如 `idle`、`busy`、`interrupted`。
  - `metadata` (object, optional): 根据元数据进行过滤。
- **响应格式**: `Thread` 对象数组。
- **代码示例**:
  ```typescript
  const threads = await client.threads.search({
    limit: pageSize,
    offset: pageIndex * pageSize,
    sortBy: "updated_at",
    sortOrder: "desc",
    status,
    metadata: { assistant_id: assistantId },
  });
  ```

### 1.4. `threads.updateState`

- **功能**: 更新指定 `thread_id` 的 `Thread` 状态 (`State`)。
- **调用位置**: `src/app/hooks/useChat.ts`
- **请求参数**:
  - `threadId` (string): `Thread` 的唯一标识符。
  - `values` (object): 需要更新的状态数据，例如 `{ files: { ... } }`。
- **响应格式**: 操作成功或失败的状态。
- **代码示例**:
  ```typescript
  await client.threads.updateState(threadId, { values: { files } });
  ```

## 2. WebSocket API

WebSocket API 用于实现客户端与服务器之间的实时、双向通信，主要通过 `@langchain/langgraph-sdk/react` 的 `useStream` hook 实现。

### 2.1. `useStream`

- **功能**:
  - 建立与后端 WebSocket 的连接。
  - 发送和接收聊天消息 (`Message`)。
  - 实时更新 `Thread` 的状态 (`State`)。
  - 处理流式响应和中断 (`Interrupt`)。
- **调用位置**: `src/app/hooks/useChat.ts`
- **核心参数**:
  - `assistantId` (string): 当前会话使用的 `Assistant` ID。
  - `threadId` (string | null): 当前 `Thread` ID，如果为 `null` 则创建新 `Thread`。
  - `client` (Client): `@langchain/langgraph-sdk` 的 `Client` 实例。
- **交互流程**:
  1. **连接**: `useStream` hook 挂载时，根据 `assistantId` 和 `threadId` 建立 WebSocket 连接。
  2. **发送消息**: 调用 `stream.submit` 方法向后端发送消息或指令。
  3. **接收更新**: 后端通过 WebSocket 推送实时更新，包括新的 `Message`、`State` 变化和 `Interrupt` 信号。
  4. **中断处理**: 当前端收到 `Interrupt` 信号时，可以暂停数据流，并根据业务逻辑决定是继续 (`resume`) 还是停止 (`stop`)。
- **代码示例**:

  ```typescript
  const stream = useStream<StateType>({
    assistantId: activeAssistant?.assistant_id || "",
    client: client ?? undefined,
    threadId: threadId ?? null,
    // ...
  });

  // 发送消息
  stream.submit({ messages: [newMessage] });

  // 恢复中断
  stream.submit(null, { command: { resume: value } });
  ```
