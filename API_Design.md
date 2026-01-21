# Deep Agent UI API 定义

本文档定义了 `deep-agent-ui` 所依赖的后端 API 接口。由于前端通过 `@langchain/langgraph-sdk` 与后端通信，此处的 API 定义是基于 SDK 提供的方法和数据模型反向推导而来，旨在描述一个与 LangGraph 兼容的后端服务需要实现的接口规范。

## 认证

所有 API 请求都应在 HTTP Header 中包含 `X-Api-Key` 字段，用于认证。

```
X-Api-Key: YOUR_LANGSMITH_API_KEY
```

---

## 资源: Assistants

代表在 LangGraph 中创建和部署的代理（Agents）。

### 1. 获取助手信息

- **SDK 方法**: `client.assistants.get(assistant_id: string)`
- **HTTP 等效**: `GET /assistants/{assistant_id}`
- **描述**: 根据指定的 `assistant_id` 检索一个助手的详细信息。
- **URL 参数**:
  - `assistant_id` (string, required): 助手的唯一标识符。
- **响应 (200 OK)**:
  ```json
  {
    "assistant_id": "string",
    "graph_id": "string",
    "name": "string",
    "config": "object",
    "metadata": "object",
    "created_at": "string (ISO 8601)",
    "updated_at": "string (ISO 8601)"
  }
  ```

### 2. 搜索助手

- **SDK 方法**: `client.assistants.search({ graphId: string, limit: number })`
- **HTTP 等效**: `GET /assistants?graph_id={graph_id}&limit={limit}`
- **描述**: 根据 `graph_id` 搜索匹配的助手。UI 使用此方法来查找与用户提供的 `assistant_id`（在 LangGraph 中可能是一个 `graph_id`）相关联的默认助手。
- **查询参数**:
  - `graph_id` (string, required): 要搜索的图（Graph）的 ID。
  - `limit` (number, optional): 返回结果的最大数量。
- **响应 (200 OK)**:
  ```json
  [
    {
      "assistant_id": "string",
      "graph_id": "string",
      "name": "string"
      // ... 其他助手属性
    }
  ]
  ```

---

## 资源: Threads

代表用户与助手之间的一次完整对话。

### 1. 创建对话线程

- **SDK 方法**: `client.threads.create()`
- **HTTP 等效**: `POST /threads`
- **描述**: 创建一个新的、空的对话线程。
- **请求体**: (空)
- **响应 (200 OK)**:
  ```json
  {
    "thread_id": "string",
    "status": "string",
    "created_at": "string (ISO 8601)",
    "updated_at": "string (ISO 8601)",
    "metadata": "object"
  }
  ```

### 2. 搜索对话线程

- **SDK 方法**: `client.threads.search({ assistantId: string, limit: number, offset: number })`
- **HTTP 等效**: `GET /threads?assistant_id={assistant_id}&limit={limit}&offset={offset}`
- **描述**: 检索与指定 `assistant_id` 关联的所有对话线程，支持分页。
- **查询参数**:
  - `assistant_id` (string, required): 助手的 ID。
  - `limit` (number, optional): 每页返回的数量。
  - `offset` (number, optional): 偏移量。
- **响应 (200 OK)**:
  ```json
  [
    {
      "thread_id": "string",
      "status": "string",
      "updated_at": "string (ISO 8601)"
      // ... 其他线程属性
    }
  ]
  ```

---

## 资源: Runs

代表在一个对话线程中执行的一次完整的消息处理流程。

### 1. 创建并流式传输运行

- **SDK 方法**: `client.runs.stream(thread_id: string, { input: any })`
- **WebSocket 等效**: 建立一个 WebSocket 连接到 `/runs/stream` (路径可能因实现而异)。
- **描述**: 这是应用的核心方法。它向指定的对话线程添加一条新消息，并触发助手开始处理。后端通过建立的 WebSocket 连接实时地将处理过程中的事件流式传输回客户端。
- **请求**:
  - `thread_id` (string): 目标对话线程的 ID。
  - `input` (object): 包含用户输入的消息内容。通常格式为：
    ```json
    {
      "messages": [
        {
          "role": "user",
          "content": "用户的输入文本"
        }
      ]
    }
    ```
- **流式响应 (WebSocket Events)**:
  后端会发送一系列 JSON 对象，每个对象代表一个事件。常见的事件类型包括：
  - `on_chat_model_stream`: LLM 生成的部分文本。
  - `on_tool_start`: 工具开始执行。
  - `on_tool_end`: 工具执行结束。
  - `on_interrupt`: 需要用户干预。
  - `on_final_stream_part`: 最终的 AI 回复。

### 2. 更新运行状态 (用于工具批准)

- **SDK 方法**: `client.runs.update(thread_id: string, run_id: string, { actions: any[] })`
- **HTTP 等效**: `POST /runs/{run_id}/update` (注意：此处的 `update` 是一个自定义动作，具体路径可能不同)。
- **描述**: 当一个运行因 `on_interrupt` 事件暂停时，客户端使用此方法将用户的批准（或工具的输出）发送回后端，以继续运行。
- **请求**:
  - `thread_id` (string): 对话线程 ID。
  - `run_id` (string): 当前运行的 ID (从 `on_interrupt` 事件中获取)。
  - `actions` (array): 包含要执行的操作或工具输出的数组。
- **响应**: (通常是确认成功，无特定内容)

---

## 资源: State

代表一个对话线程在某个时间点的完整状态。

### 1. 获取线程状态

- **SDK 方法**: `client.threads.getState(thread_id: string)`
- **HTTP 等效**: `GET /threads/{thread_id}/state`
- **描述**: 检索指定对话线程的完整状态，包括所有消息、文件和中间步骤的值。
- **URL 参数**:
  - `thread_id` (string, required): 对话线程的 ID。
- **响应 (200 OK)**:
  ```json
  {
    "values": {
      // 线程状态的键值对，例如：
      "messages": [
        { "role": "user", "content": "..." },
        { "role": "assistant", "content": "..." }
      ]
    },
    "config": {
      // 运行配置
    }
  }
  ```
