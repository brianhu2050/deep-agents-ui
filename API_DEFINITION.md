# 后端 API 接口定义

## 概述

`deep-agent-ui` 通过 `@langchain/langgraph-sdk` 与后端服务进行通信。SDK封装了底层的API调用，但我们可以根据其行为推断出后端的API接口。

后端服务主要提供两个核心功能：

1.  **WebSocket**：用于实时的双向通信。
2.  **RESTful API**：用于管理会话（thread）的状态。

## WebSocket API

WebSocket是实现实时通信的关键。

- **URL**: `wss://<deploymentUrl>/...` (具体的WebSocket端点由SDK管理)

### 消息格式

所有通过WebSocket发送和接收的消息都遵循特定的JSON格式。

#### 从客户端到服务器

当客户端需要发送消息或执行操作时，它会发送一个JSON对象，其中包含操作的类型和所需的数据。

**发送消息**:

```json
{
  "type": "submit",
  "values": {
    "messages": [
      {
        "id": "...",
        "type": "human",
        "content": "用户的消息内容"
      }
    ]
  },
  "config": {
    "recursion_limit": 100
  }
}
```

#### 从服务器到客户端

服务器通过WebSocket向客户端推送状态更新。

**状态更新**:

```json
{
  "type": "update",
  "values": {
    "messages": [
      {
        "id": "...",
        "type": "ai",
        "content": "AI的回复"
      }
    ],
    "todos": [
      {
        "id": "...",
        "task": "一个待办事项",
        "done": false
      }
    ]
  }
}
```

## RESTful API

除了WebSocket之外，SDK还会使用RESTful API来管理会话的状态。

### `PATCH /threads/{threadId}`

此接口用于更新一个已存在会话的状态。

- **方法**: `PATCH`
- **路径**: `/threads/{threadId}`
- **路径参数**:
  - `threadId` (string): 目标会话的唯一标识符。
- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "file1.txt": "文件内容"
      }
    }
  }
  ```
- **响应**:
  - **`200 OK`**: 成功更新。
  - **`404 Not Found`**: 未找到指定的会话。

---
**注意**: 这份API定义是基于对`@langchain/langgraph-sdk`行为的分析和推断。实际的API实现可能会有所不同。
