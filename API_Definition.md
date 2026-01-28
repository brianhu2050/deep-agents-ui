# Deep Agent UI API 接口定义

本文档定义了 `deep-agent-ui` 前端应用与其后端服务之间的 API 接口，包括 RESTful API 和 WebSocket 通信协议。

## 1. RESTful API

`@langchain/langgraph-sdk` 抽象了底层的 API 调用，但根据 `useThreads.ts` 和 `useChat.ts` 中的代码分析，我们可以推断出以下两个主要的 RESTful API 端点。

### 1.1 获取会话列表

此接口用于检索历史会话（Threads）。

- **Endpoint**: `/threads/search`
- **Method**: `POST`
- **Description**: 搜索并返回符合条件的会话列表，支持分页和筛选。

**Request Body**:

| Field       | Type     | Required | Description                                                        |
| :---------- | :------- | :------- | :----------------------------------------------------------------- |
| `limit`     | `number` | No       | 返回结果的最大数量，用于分页。默认为 `20`。                        |
| `offset`    | `number` | No       | 结果的起始偏移量，用于分页。                                       |
| `sortBy`    | `string` | No       | 排序字段，例如 `updated_at`。                                      |
| `sortOrder` | `string` | No       | 排序顺序，`asc` 或 `desc`。                                        |
| `status`    | `string` | No       | 根据会话状态进行筛选（例如, `running`, `completed`）。             |
| `metadata`  | `object` | No       | 根据元数据进行筛选。在本项目中，用于根据 `assistant_id` 进行过滤。 |

**Response Body**:

一个包含会话对象的数组，每个会话对象包含以下字段：

| Field        | Type     | Description                                   |
| :----------- | :------- | :-------------------------------------------- |
| `thread_id`  | `string` | 会话的唯一标识符。                            |
| `updated_at` | `string` | ISO 格式的最后更新时间戳。                    |
| `status`     | `string` | 会话的当前状态。                              |
| `values`     | `object` | 包含会话状态的对象，例如消息历史 `messages`。 |
| `metadata`   | `object` | 与会话关联的元数据。                          |

---

### 1.2 更新会话状态

此接口用于更新特定会话的状态，例如上传文件。

- **Endpoint**: `/threads/{thread_id}`
- **Method**: `PATCH`
- **Description**: 更新指定 `thread_id` 的会话状态。

**URL Parameters**:

| Parameter   | Type     | Description         |
| :---------- | :------- | :------------------ |
| `thread_id` | `string` | 要更新的会话的 ID。 |

**Request Body**:

| Field    | Type     | Required | Description                                                    |
| :------- | :------- | :------- | :------------------------------------------------------------- |
| `values` | `object` | Yes      | 要更新的会话状态，例如 `{"files": {"file1.txt": "content"}}`。 |

**Response Body**:

成功时返回状态码 `200 OK` 和更新后的会话对象。

## 2. WebSocket API

WebSocket 用于实现客户端和服务器之间的实时、双向通信，是聊天功能的核心。

- **Endpoint**: 由 `@langchain/langgraph-sdk` 的 `Client` 根据 `apiUrl` 自动管理，通常是在 `apiUrl` 的基础上建立 WebSocket 连接。
- **Protocol**: `WSS` (安全的 WebSocket)

### 2.1 连接

- 客户端通过 `useStream` hook 发起连接。
- 连接时需要提供 `assistant_id` 和 `thread_id`（如果是已存在的会话）。如果 `thread_id` 为 `null`，服务器会创建一个新的会话。

### 2.2 消息格式

所有通过 WebSocket 发送和接收的消息都遵循 JSON 格式。

### 2.3 客户端 -> 服务器事件

客户端通过 `stream.submit()` 方法向服务器发送消息。主要事件包括：

1.  **提交新消息**:

    - **Payload**: `{ "messages": [{ "id": "...", "type": "human", "content": "..." }] }`
    - **Description**: 用户发送一条新消息。`messages` 是一个包含一个或多个消息对象的数组。

2.  **继续执行**:

    - **Payload**: `undefined` 或特定配置
    - **Description**: 当工作流因为需要工具输入或其他原因暂停时，客户端发送此消息以继续执行。

3.  **恢复中断**:
    - **Payload**: `{ "command": { "resume": "..." } }`
    - **Description**: 当工作流被中断（例如，等待工具批准）时，客户端发送此消息并提供恢复所需的值。

### 2.4 服务器 -> 客户端事件

服务器通过 WebSocket 连接向客户端推送实时更新。这些更新由 `useStream` hook 自动处理。

1.  **状态更新流**:

    - **Payload**: 包含部分或完整状态更新的 JSON 对象，例如 `{ "values": { "messages": [...] } }` 或 `{ "values": { "todos": [...] } }`。
    - **Description**: 服务器以流式方式发送会话状态的增量更新。前端 UI 根据这些更新实时渲染变化。

2.  **消息流**:

    - **Payload**: 包含消息对象的 JSON，例如 `{ "messages": [{ "id": "...", "type": "ai", "content": "..." }] }`。
    - **Description**: AI 生成的消息以流式方式发送到客户端。

3.  **中断事件**:
    - **Payload**: 包含中断信息的 JSON 对象，例如需要工具批准的请求。
    - **Description**: 当工作流需要用户输入或批准时，服务器会发送一个中断事件，暂停执行。
