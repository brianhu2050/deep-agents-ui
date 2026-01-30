# Deep Agent UI - API 定义

本文档为 `deep-agent-ui` 的后端 API 提供了详细的规范，包括数据模型、RESTful 端点和 WebSocket 事件。

## 数据模型

### `Assistant`

```typescript
interface Assistant {
  assistant_id: string;
  graph_id: string;
  created_at: string; // ISO 8601 date-time
  updated_at: string; // ISO 8601 date-time
  config: Record<string, any>;
  metadata: Record<string, any>;
  version: number;
  name: string;
  context: Record<string, any>;
}
```

### `Thread`

```typescript
interface Thread {
  thread_id: string;
  // ... 其他与线程相关的元数据
}
```

### `Message`

```typescript
interface Message {
  id: string;
  type: "human" | "ai" | "system" | "tool";
  content: string;
}
```

### `StateType` (WebSocket 数据)

```typescript
interface StateType {
  messages: Message[];
  todos: TodoItem[];
  files: Record<string, string>;
  email?: {
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any; // 用于动态 UI 渲染的任意数据
}

interface TodoItem {
  id: string;
  text: string;
  completed: boolean;
}
```

---

## RESTful API

- **根 URL**: `{deploymentUrl}`
- **认证**: `X-Api-Key: {apiKey}` (所有请求的头)

---

### `GET /assistants/{assistant_id}`

- **描述**: 检索单个 `Assistant`。
- **响应 (`200 OK`)**:
  - **类型**: `application/json`
  - **Body**: `Assistant` 对象。

---

### `POST /assistants/search`

- **描述**: 搜索 `Assistant`。
- **请求 (`application/json`)**:
  ```json
  {
    "graphId": "example-graph",
    "limit": 10
  }
  ```
- **响应 (`200 OK`)**:
  - **类型**: `application/json`
  - **Body**: `Assistant` 对象数组。

---

### `PATCH /threads/{thread_id}`

- **描述**: 更新 `Thread` 的状态。
- **请求 (`application/json`)**:
  ```json
  {
    "values": {
      "files": {
        "example.txt": "SGVsbG8sIFdvcmxkIQ==" // Base64 编码的文件内容
      }
    }
  }
  ```
- **响应 (`200 OK`)**:
  - **类型**: `application/json`
  - **Body**:
    ```json
    {
      "status": "success",
      "updated_state": { ... }
    }
    ```

---

## WebSocket API

- **描述**: 用于实时聊天功能。

### 客户端事件: `submit`

- **发送消息**:
  ```json
  {
    "messages": [{ "id": "...", "type": "human", "content": "..." }],
    "config": { "recursion_limit": 100 }
  }
  ```
- **从中断恢复**:
  ```json
  {
    "command": {
      "resume": { "tool_output": "..." }
    }
  }
  ```

### 服务器事件

- **状态更新**:
  - 服务器定期或在状态更改时发送完整的 `StateType` 对象。
  - **Payload**: `StateType` 对象。
- **中断**:
  - 服务器在需要用户输入时发送此事件。
  - **Payload**:
    ```json
    {
      "type": "interrupt",
      "checkpoint": "...", // 可用于恢复的状态快照
      "details": { ... }
    }
    ```
