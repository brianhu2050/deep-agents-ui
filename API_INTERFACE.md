# Deep Agent UI - API 接口定义

## 1. 简介

本文档为 Deep Agent UI 使用的后端 LangGraph API 提供了正式的接口定义。所有交互都通过 `@langchain/langgraph-sdk` 进行，该库抽象了底层的 HTTP 和 WebSocket 通信。

-   **根 URL**: `[deploymentUrl]`
-   **认证**: `X-Api-Key: [langsmithApiKey]`

---

## 2. REST API: 线程

这些端点用于管理会话（线程）。

### **Threads**

#### `GET /threads/search`

检索一个分页的线程列表。

**查询参数**

| 名称        | 类型     | 描述                                     | 示例               |
| :---------- | :------- | :--------------------------------------- | :----------------- |
| `limit`     | `integer`| 要返回的线程数。默认为 20。             | `20`               |
| `offset`    | `integer`| 用于分页的偏移量。                       | `0`                |
| `sortBy`    | `string` | 用于排序的字段。                         | `"updated_at"`     |
| `sortOrder` | `string` | 排序顺序 (`"desc"` 或 `"asc"`)。         | `"desc"`           |
| `status`    | `string` | (可选) 按状态过滤 (`"pending"`, `"running"`, etc.)。 | `"done"`           |
| `metadata`  | `object` | (可选) 基于元数据键值对进行过滤。    | `{"assistant_id": "..."}` |

**响应 (200 OK)**

`Content-Type: application/json`

```json
[
  {
    "thread_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    "status": "done",
    "values": {
      "messages": [
        {
          "id": "msg-1",
          "type": "human",
          "content": "研究一下 langgraph"
        },
        {
          "id": "msg-2",
          "type": "ai",
          "content": "LangGraph 是一个用于构建有状态、多角色代理应用的库..."
        }
      ]
    },
    "created_at": "2023-11-17T13:10:00Z",
    "updated_at": "2023-11-17T13:11:00Z"
  }
]
```

---

## 3. WebSocket API: 实时流

实时聊天功能通过一个 WebSocket 连接进行处理，该连接在 UI 加载时建立。

-   **连接 URL**: `wss://[deploymentUrl]/...` (由 SDK 处理)
-   **协议**: WSS

### **出站事件 (Client -> Server)**

#### `submit`

向图发送数据或命令。这是从客户端到服务器的主要通信方式。

**载荷结构**

```json
{
  "values": {
    "messages": [
      { "type": "human", "content": "你的能力是什么？" }
    ]
  },
  "config": {
    "recursion_limit": 100
  },
  "checkpoint": null, // 或者一个检查点字符串
  "interruptBefore": [], // 例如 ["tools"]
  "interruptAfter": [],
  "command": null // 例如 { "goto": "__end__" }
}
```

### **入站事件 (Server -> Client)**

服务器以一系列事件的形式流式传输状态更新。

#### `stream_start`

表示一个新的流已经开始。

#### `stream_chunk`

包含图状态的增量更新。

**载荷结构 (`StateType`)**

```json
{
  "values": {
    "messages": [
      // ... 消息列表 ...
    ],
    "todos": [
      // ... 待办事项列表 ...
    ],
    "files": {
      "file1.py": "print('hello')"
    },
    "ui": {
      // ... 用于动态 UI 渲染的数据 ...
    }
  }
}
```

#### `stream_end`

表示流已成功完成。

#### `interrupt`

表示图的执行已在预定义的中断点暂停。

**载荷结构**

```json
{
  "checkpoint": "checkpoint-string-id",
  "values": {
    // ... 在中断时的当前图状态 ...
  }
}
```

---

## 4. 数据模型

### `Thread`

| 字段         | 类型     | 描述                                       |
| :----------- | :------- | :----------------------------------------- |
| `thread_id`  | `string` | 线程的唯一标识符。                         |
| `status`     | `string` | 当前状态 (`pending`, `running`, `done`, etc.)。 |
| `values`     | `object` | 图的当前状态值。                           |
| `created_at` | `string` | ISO 8601 时间戳。                          |
| `updated_at` | `string` | ISO 8601 时间戳。                          |

### `Message`

| 字段      | 类型     | 描述                                     |
| :-------- | :------- | :--------------------------------------- |
| `id`      | `string` | 消息的唯一标识符。                       |
| `type`    | `string` | 消息类型 (`human`, `ai`, `system`, `tool`)。 |
| `content` | `string | any[]` | 消息内容。                       |

### `StateType`

| 字段    | 类型                  | 描述                                           |
| :------ | :-------------------- | :--------------------------------------------- |
| `messages` | `Message[]`         | 对话中的消息列表。                             |
| `todos`    | `TodoItem[]`        | 由 AI 生成的待办事项列表。                     |
| `files`    | `Record<string, string>` | AI 访问或生成的文件及其内容。              |
| `email`    | `object`              | (可选) 与电子邮件相关的详细信息。            |
| `ui`       | `any`                 | (可选) 用于呈现动态 UI 组件的通用数据。      |
