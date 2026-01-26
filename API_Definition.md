# Deep Agent UI - 后端 API 接口定义

## 1. 概述

本文档定义了 `deep-agent-ui` 前端应用所依赖的后端 API 接口。该 API 采用混合模式，结合了 RESTful 接口用于资源管理，以及 WebSocket 接口用于实时聊天通信。所有接口均基于 LangGraph SDK 的标准实现。

## 2. 认证

所有对后端 API 的 HTTP 请求都必须在请求头中包含有效的 API 密钥。

- **Header**: `X-Api-Key`
- **Value**: `{your_api_key}`

## 3. RESTful API 端点

### 3.1 助手 (Assistants)

#### 获取助手信息

根据指定的 ID 获取单个助手（Agent）的详细配置和元数据。

- **Endpoint**: `GET /assistants/{assistant_id}`
- **Parameters**:
  - `assistant_id` (string, path): 助手的唯一标识符。
- **Success Response (200 OK)**:
  ```json
  {
    "assistant_id": "...",
    "graph_id": "...",
    "name": "...",
    "config": {
      /* 助手配置 */
    },
    "metadata": {
      /* 助手元数据 */
    },
    "created_at": "...",
    "updated_at": "..."
  }
  ```

#### 搜索助手

根据指定条件搜索助手。`deep-agent-ui` 主要使用此接口根据 `graph_id` 查找默认助手。

- **Endpoint**: `POST /assistants/search`
- **Request Body**:
  ```json
  {
    "graphId": "...", // 要搜索的图 ID
    "limit": 100 // 返回数量限制
  }
  ```
- **Success Response (200 OK)**:
  ```json
  [
    {
      "assistant_id": "...",
      "graph_id": "...",
      "name": "..."
      /* ... 其他助手属性 ... */
    }
  ]
  ```

### 3.2 对话 (Threads)

#### 搜索/列出对话

查询符合条件的对话历史列表。

- **Endpoint**: `POST /threads/search`
- **Request Body**:
  - `limit` (number, optional): 返回的对话数量上限。
  - `offset` (number, optional): 分页查询的偏移量。
  - `filter` (object, optional): 其他过滤条件。
- **Success Response (200 OK)**:
  ```json
  [
    {
      "thread_id": "...",
      "assistant_id": "...",
      "name": "...",
      "status": "...", // "open", "resolved", etc.
      "metadata": {
        /* 对话元数据 */
      },
      "created_at": "...",
      "updated_at": "..."
    }
  ]
  ```

#### 更新对话状态

直接修改指定对话的状态。`deep-agent-ui` 使用此接口来同步文件上传等操作的结果。

- **Endpoint**: `PATCH /threads/{thread_id}/state`
- **Parameters**:
  - `thread_id` (string, path): 对话的唯一标识符。
- **Request Body**:
  ```json
  {
    "values": {
      "files": {
        "file1.txt": "content...",
        "file2.py": "content..."
      }
      /* ... 其他要更新的状态值 ... */
    }
  }
  ```
- **Success Response (200 OK)**:
  ```json
  {
    "status": "success"
  }
  ```

## 4. WebSocket API

WebSocket API 用于处理实时的、双向的聊天通信。

### 4.1 连接端点

客户端通过 LangGraph SDK (`useStream` 钩子) 与后端建立 WebSocket 连接。连接端点通常遵循以下模式：

- **Endpoint**: `wss://{deploymentUrl}/threads/{thread_id}/stream`
- **Parameters**:
  - `{deploymentUrl}`: 部署的基地址。
  - `{thread_id}`: 要连接的对话 ID。如果是新对话，SDK 会在首次提交消息时自动创建一个。

### 4.2 客户端 -> 服务器消息

客户端通过 `stream.submit()` 方法向服务器发送消息。该方法封装了复杂的指令结构。

- **主要指令类型**:
  1.  **提交新消息**:
      ```json
      {
        "input": { "messages": [{ "type": "human", "content": "..." }] },
        "config": {
          /* 运行配置 */
        }
      }
      ```
  2.  **从断点继续**:
      ```json
      {
        "input": null,
        "config": {
          /* ... */
        },
        "checkpoint": "..." // 要恢复的检查点 ID
      }
      ```
  3.  **发送控制命令**:
      ```json
      {
        "input": null,
        "command": { "goto": "__end__" } // 例如，强制结束运行
      }
      ```

### 4.3 服务器 -> 客户端事件流

连接建立后，服务器会向客户端实时推送一系列事件，前端根据这些事件的类型来更新 UI。

- **事件流格式**: `data: {event_json}\n\n`
- **主要事件类型 (`event`)**:
  - **`metadata`**: 包含运行元数据，如 `run_id`。
  - **`values`**: 状态的完整快照或增量更新。
  - **`messages`**: 包含完整的消息列表。
  - **`messages_patch`**: 消息列表的增量更新（例如，流式生成文本）。
  - **`interrupt`**: 当运行中断并需要用户输入时触发。
  - **`end`**: 标志着一次运行的正常结束。
  - **`error`**: 发生错误时触发。
