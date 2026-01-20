# Deep Agent UI - 后端 API 接口定义

## 1. 概述

本文档定义了 Deep Agent UI 与其后端（基于 LangGraph）进行通信时所使用的 API 接口和数据结构。通信主要通过两种方式进行：**WebSocket** 用于实时数据流，**RESTful API** 用于状态管理。

---

## 2. WebSocket API (实时通信)

通过 `useStream` 钩子建立 WebSocket 连接，用于实时的双向通信。

### 2.1 连接参数

| 参数           | 类型               | 描述                                                               |
| -------------- | ------------------ | ------------------------------------------------------------------ |
| `assistant_id` | `string`           | **必须**。要连接的智能助理的唯一标识。                             |
| `thread_id`    | `string` \| `null` | _可选_。要加载的对话线程 ID。如果为 `null`，则会创建一个新的线程。 |

### 2.2 从后端到前端的数据流 (Server-to-Client)

连接建立后，后端会实时向前端推送一系列事件和数据。

#### **核心数据结构：`Message` (消息)**

| 字段       | 类型                            | 描述                         |
| ---------- | ------------------------------- | ---------------------------- |
| `id`       | `string`                        | 消息的唯一 ID。              |
| `type`     | `"human"` \| `"ai"` \| `"tool"` | 消息类型。                   |
| `content`  | `string` \| `Array<object>`     | 消息内容。                   |
| `metadata` | `object`                        | _可选_。与消息相关的元数据。 |

#### **核心数据结构：`State` (线程状态)**

| 字段       | 类型                     | 描述                                         |
| ---------- | ------------------------ | -------------------------------------------- |
| `messages` | `Array<Message>`         | 当前对话中的所有消息。                       |
| `todos`    | `Array<TodoItem>`        | 待办事项列表。                               |
| `files`    | `Record<string, string>` | 与线程关联的文件，键是文件名，值是文件内容。 |
| `email`    | `object`                 | _可选_。邮件相关信息。                       |
| `ui`       | `any`                    | _可选_。用于渲染自定义 UI 的数据。           |

#### **核心数据结构：`Interrupt` (中断)**

当需要用户输入（如工具调用批准）时，后端会发送此对象。

| 字段   | 类型              | 描述                                       |
| ------ | ----------------- | ------------------------------------------ |
| `type` | `"tool_approval"` | 中断类型。                                 |
| `data` | `object`          | 与中断相关的具体数据，例如工具调用的详情。 |

### 2.3 从前端到后端的数据提交 (Client-to-Server)

前端通过 `stream.submit()` 方法向后端发送数据。

#### **发送新消息**

```json
{
  "messages": [
    {
      "id": "...",
      "type": "human",
      "content": "用户输入的内容"
    }
  ]
}
```

#### **批准工具调用 (恢复中断)**

```json
null,
{
  "command": {
    "resume": "批准工具调用的结果或数据"
  }
}
```

#### **结束对话**

```json
null,
{
  "command": {
    "goto": "__end__"
  }
}
```

---

## 3. RESTful API (状态管理)

### 3.1 获取线程列表

- **Endpoint**: `GET /threads`
- **描述**: 分页获取历史对话线程。
- **查询参数**:
  | 参数 | 类型 | 描述 |
  | --- | --- | --- |
  | `limit` | `number` | 每页返回的数量，默认为 20。 |
  | `offset` | `number` | 分页偏移量。 |
  | `sortBy` | `"updated_at"` | 排序字段。 |
  | `sortOrder` | `"asc"` \| `"desc"` | 排序顺序。 |
  | `status` | `"open"` \| `"resolved"` | _可选_。按状态筛选。 |
  | `metadata` | `object` | _可选_。按元数据筛选，例如 `{"assistant_id": "..."}`。 |
- **响应**: `Array<ThreadItem>`
  | 字段 | 类型 | 描述 |
  | --- | --- | --- |
  | `id` | `string` | 线程的唯一 ID。 |
  | `updatedAt` | `Date` | 最后更新时间。 |
  | `status` | `"open"` \| `"resolved"` | 线程状态。 |
  | `title` | `string` | 线程标题（通常是第一条用户消息的摘要）。 |
  | `description`| `string` | 线程描述（通常是第一条 AI 消息的摘要）。 |
  | `assistantId`| `string` | 智能助理 ID。 |

### 3.2 更新线程状态

- **Endpoint**: `POST /threads/{thread_id}/state`
- **描述**: 更新指定线程的状态值。
- **路径参数**:
  | 参数 | 类型 | 描述 |
  | --- | --- | --- |
  | `thread_id` | `string` | **必须**。要更新的线程 ID。 |
- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "filename.txt": "文件内容"
      }
    }
  }
  ```
- **响应**: `200 OK`

---
