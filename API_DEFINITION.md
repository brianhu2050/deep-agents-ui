# Deep Agent UI API 定义

## 概述

UI与后端的通信由 `@langchain/langgraph-sdk` 库抽象和管理。该库在底层使用了RESTful API和WebSocket的组合。

- **RESTful API**: 用于无状态的、一次性的操作，如获取助手（Assistant）信息、列出和更新会话（Thread）。
- **WebSocket**: 用于有状态的、实时的聊天流，处理消息的发送和接收以及状态的实时更新。

---

## RESTful API 端点

这些端点由SDK中的 `Client` 对象调用。

### 1. 获取助手信息

- **描述**: 根据助手ID（`assistant_id`）或图ID（`graph_id`）检索助手的配置和元数据。
- **端点**:
  - `GET /assistants/{assistant_id}`
  - `GET /assistants/?graph_id={graph_id}`
- **认证**: `X-Api-Key` 请求头
- **响应体 (示例)**:
  ```json
  {
    "assistant_id": "uuid-...",
    "graph_id": "research-agent",
    "name": "Research Agent",
    "config": { ... },
    "metadata": { ... },
    ...
  }
  ```

### 2. 列出所有会话

- **描述**: 获取所有可用的会话（threads）。这被 `ThreadList` 组件用来显示历史对话。
- **端点**: `GET /threads/`
- **认证**: `X-Api-Key` 请求头
- **响应体 (示例)**:
  ```json
  [
    {
      "thread_id": "uuid-...",
      "updated_at": "2024-01-01T00:00:00Z",
      "metadata": { "name": "My first research" },
      ...
    }
  ]
  ```

### 3. 更新会话状态

- **描述**: 直接修改一个会话的持久化状态。例如，在UI中上传或修改文件时使用。
- **端点**: `PUT /threads/{thread_id}/state`
- **认证**: `X-Api-Key` 请求头
- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "file1.txt": "content..."
      }
    }
  }
  ```
- **响应体**: 确认更新成功的状态码。

---

## WebSocket API

WebSocket连接由 `useStream` 钩子管理，用于实时聊天。

- **连接端点**: SDK会根据 `deploymentUrl`, `assistant_id` 和 `thread_id` 自动构建WebSocket连接URL。
- **认证**: 在连接握手时通过请求头提供 `X-Api-Key`。

### UI到后端的消息 (Outgoing)

当调用 `stream.submit()` 时，会向后端发送以下类型的消息。

1.  **发送新消息**:
    - **触发**: 用户在聊天框中发送新消息。
    - **载荷 (Payload) 示例**:
      ```json
      {
        "input": {
          "messages": [
            { "type": "human", "content": "Hello, world!" }
          ]
        },
        "config": { "recursion_limit": 100 }
      }
      ```

2.  **从断点继续**:
    - **触发**: 在调试模式下，用户点击“继续”按钮以执行下一步。
    - **载荷 (Payload) 示例**:
      ```json
      {
        "input": null,
        "checkpoint": { ... }, // 从哪个检查点继续
        "interruptBefore": ["tools"] // 在下一个工具调用前暂停
      }
      ```

3.  **恢复中断 (提供工具输出)**:
    - **触发**: 当代理等待用户输入（Human-in-the-loop）时，用户提供了所需信息。
    - **载荷 (Payload) 示例**:
      ```json
      {
        "input": null,
        "command": {
          "resume": { "tool_output": "user provided value" }
        }
      }
      ```

### 后端到UI的消息 (Incoming)

后端通过WebSocket流式传输更新。

1.  **状态更新块 (State Chunks)**:
    - **描述**: 代理在执行过程中，会实时发回部分或完整的状态更新。UI将这些数据块聚合起来，以反映最新的状态。
    - **载荷 (Payload) 示例**:
      ```json
      // 消息1: AI开始回复
      { "messages": [{ "type": "ai", "content": "I am thinking..." }] }
      // 消息2: 发现一个待办事项
      { "todos": [{ "task": "Search for X", "done": false }] }
      // 消息3: AI消息更新
      { "messages": [{ "type": "ai", "content": "I found something..." }] }
      ```

2.  **中断通知 (Interrupt)**:
    - **描述**: 当代理执行到预设的断点时，会向UI发送一个中断通知。
    - **载荷 (Payload)**: 包含当前检查点（checkpoint）信息，UI可利用这些信息来决定下一步的操作。
