# Deep Agent UI 后端 API 定义

本文档定义了与 Deep Agent UI 前端配套的后端服务所需实现的 API 接口。

## 1. 全局约定

- **Base URL**: 所有 API 路径都相对于部署的后端服务根地址。
- **Authentication**: 所有需要认证的端点都必须在 HTTP 请求头中包含 `X-Api-Key: <YOUR_API_KEY>`。
- **Data Format**: 所有请求和响应体均为 `application/json` 格式。

---

## 2. RESTful API Endpoints

### 2.1 线程管理 (Thread Management)

#### 2.1.1 搜索/查询线程列表

- **Endpoint**: `GET /threads/search`
- **Description**: 根据指定条件分页查询线程列表。
- **Auth**: Required.

**Query Parameters**:

| 参数名      | 类型    | 是否必需 | 描述                                                 | 示例                      |
| :---------- | :------ | :------- | :--------------------------------------------------- | :------------------------ |
| `limit`     | integer | 否       | 每页返回的条目数。默认为 20。                        | `20`                      |
| `offset`    | integer | 否       | 查询结果的偏移量，用于分页。默认为 0。               | `40`                      |
| `sortBy`    | string  | 否       | 排序字段。必须是 `updated_at`。                      | `updated_at`              |
| `sortOrder` | string  | 否       | 排序顺序。可选值为 `asc` (升序) 或 `desc` (降序)。   | `desc`                    |
| `status`    | string  | 否       | 根据线程状态进行过滤。                               | `open`                    |
| `metadata`  | object  | 否       | 根据元数据进行过滤。前端用于按 `assistant_id` 过滤。 | `{"assistant_id": "..."}` |

**Success Response (200 OK)**:

```json
[
  {
    "thread_id": "thread_abc123",
    "status": "open",
    "created_at": "2023-10-27T10:00:00Z",
    "updated_at": "2023-10-27T12:30:00Z",
    "values": {
      "messages": [
        {
          "type": "human",
          "content": "你好，世界！"
        },
        {
          "type": "ai",
          "content": "你好！有什么可以帮助你的吗？"
        }
      ],
      "todos": [],
      "files": {}
    },
    "metadata": {
      "assistant_id": "asst_xyz789"
    }
  }
]
```

---

#### 2.1.2 更新线程状态

- **Endpoint**: `POST /threads/{thread_id}/state`
- **Description**: 更新指定线程的内部状态 (`values`)。常用于非对话类操作，如上传文件。
- **Auth**: Required.

**Path Parameters**:

| 参数名      | 类型   | 描述                  |
| :---------- | :----- | :-------------------- |
| `thread_id` | string | 要更新的目标线程 ID。 |

**Request Body**:

```json
{
  "values": {
    "files": {
      "file1.txt": "<base64_encoded_content>"
    }
  }
}
```

- `values` 对象的内容会与线程现有的 `values` 进行合并/覆盖。

**Success Response (200 OK)**:

```json
{
  "status": "success"
}
```

---

## 3. WebSocket API

### 3.1 线程实时数据流

- **Endpoint**: `ws/threads/{thread_id}/stream` (或 `wss/` for secure connection)
- **Description**: 为指定的线程建立一个全双工的实时通信通道。
- **Auth**: WebSocket 的升级请求 (HTTP GET) 同样需要在请求头中包含 `X-Api-Key`。

**Path Parameters**:

| 参数名      | 类型   | 描述                      |
| :---------- | :----- | :------------------------ |
| `thread_id` | string | 要进行实时通信的线程 ID。 |

#### 3.1.1 客户端 -> 服务端消息格式

客户端通过 `@langchain/langgraph-sdk` 的 `submit` 函数发送消息。SDK 会将其打包成如下格式的 JSON 字符串：

**发送新消息**:

```json
{
  "input": {
    "messages": [
      {
        "id": "msg_uuid_123",
        "type": "human",
        "content": "这是用户的新消息"
      }
    ]
  },
  "config": {
    "recursion_limit": 100
    // ... 其他 assistant 配置
  }
}
```

**从断点继续 (Continue)**:

```json
{
  "input": null,
  "config": {
    /* ... */
  },
  "interruptBefore": ["tools"]
}
```

#### 3.1.2 服务端 -> 客户端消息格式

服务端在 Agent 执行过程中，会不断地以流式（Streaming）方式推送 JSON 对象。每个对象代表一个事件或状态更新。

**示例：状态快照更新**:

```json
{
  "event": "values",
  "data": {
    "messages": [
      /* ... 消息列表 ... */
    ],
    "todos": [
      /* ... 待办事项 ... */
    ],
    "files": {
      /* ... 文件 ... */
    }
  }
}
```

**示例：新消息块 (Streamed content)**:

```json
{
  "event": "messages_chunk",
  "data": {
    "type": "ai",
    "content": "这是AI生成的部分回复..."
  }
}
```

- _注意_: 服务端推送的具体事件类型和数据结构由 `langgraph` 的流式输出定义。前端 SDK (`useStream`) 会自动处理这些事件并更新相应的状态。后端实现需要确保其流式输出与 SDK 的期望格式兼容。
