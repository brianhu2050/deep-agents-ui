# DeepAgent 后端 API 接口定义

## 1. 认证

所有 API 请求必须在 HTTP Header 中包含 API Key：

- `X-Api-Key: <your_api_key>`

## 2. 核心接口列表

### 2.1 获取助手信息

- **Endpoint**: `GET /assistants/{assistant_id}`
- **说明**: 获取特定助手的详细配置和元数据。

### 2.2 搜索助手

- **Endpoint**: `POST /assistants/search`
- **Body**:
  ```json
  {
    "graph_id": "string",
    "limit": 100,
    "offset": 0
  }
  ```

### 2.3 搜索线程 (对话列表)

- **Endpoint**: `POST /threads/search`
- **Body**:
  ```json
  {
    "limit": 20,
    "offset": 0,
    "sort_by": "updated_at",
    "sort_order": "desc",
    "metadata": { "assistant_id": "string" }
  }
  ```

### 2.4 流式运行 (Chat)

- **Endpoint**: `POST /threads/{thread_id}/runs/stream`
- **说明**: 发起流式对话。
- **Body**:
  ```json
  {
    "assistant_id": "string",
    "input": {
      "messages": [{ "role": "user", "content": "string" }]
    },
    "stream_mode": ["values", "messages", "metadata", "debug"],
    "config": { "recursion_limit": 100 },
    "interrupt_before": ["tools"]
  }
  ```

### 2.5 更新线程状态 (上传文件/修改数据)

- **Endpoint**: `PATCH /threads/{thread_id}/state`
- **Body**:
  ```json
  {
    "values": {
      "files": { "filename": "content/id" },
      "todos": []
    }
  }
  ```

## 3. 状态定义 (StateType)

前端与后端共享的状态结构如下：

| 字段       | 类型                     | 说明                                      |
| :--------- | :----------------------- | :---------------------------------------- |
| `messages` | `Message[]`              | 对话消息数组（human, ai, system, tool）   |
| `todos`    | `TodoItem[]`             | 任务列表，包含 `id`, `content`, `status`  |
| `files`    | `Record<string, string>` | 文件映射，Key 为文件名，Value 为内容或 ID |
| `email`    | `Object`                 | 可选的邮件上下文信息                      |
| `ui`       | `any`                    | 供前端渲染的自定义 UI 元数据              |

### 3.1 TodoItem 状态

- `pending`: 待处理
- `in_progress`: 进行中
- `completed`: 已完成

### 3.2 消息类型

- `human`: 用户发送的消息
- `ai`: 代理回复的消息（可能包含 `tool_calls`）
- `tool`: 工具调用的输出结果
