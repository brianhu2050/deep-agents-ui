# Deep Agent UI - API 接口定义

## 1. 简介

本文档详细定义了 `deep-agent-ui` 前端应用所依赖的后端 API 接口。所有接口的设计都严格遵循 `@langchain/langgraph-sdk` 的规范。后端服务必须完整实现这些接口，才能与 UI 正常通信。

**版本**: 1.0.0
**基础 URL**: 由用户在前端配置中提供 (e.g., `http://localhost:8000`)

---

## 2. 认证

所有 API 请求，包括 WebSocket 连接，都必须通过 HTTP Header 进行认证。

*   **类型**: API Key
*   **Header 名称**: `X-Api-Key`
*   **位置**: Header

如果认证失败，API 应返回 `401 Unauthorized` 或 `403 Forbidden`。

---

## 3. REST API 端点

### 3.1 助手 (Assistants)

#### `GET /assistants`

根据条件搜索或列出可用的助手。

*   **摘要**: 搜索助手
*   **参数**:
    *   `graph_id` (string, query): 根据 Graph ID 进行过滤。UI 使用此参数查找与特定 Agent 关联的助手。
    *   `limit` (integer, query, optional, default: 100): 返回的最大记录数。
*   **响应**:
    *   `200 OK`: 成功获取助手列表。
        *   **内容**: `application/json`
        *   **Schema**: `array` of `Assistant` objects.

*   **`Assistant` 对象 Schema**:
    ```json
    {
      "assistant_id": "string (uuid)",
      "graph_id": "string",
      "name": "string",
      "config": "object",
      "created_at": "string (date-time)",
      "updated_at": "string (date-time)",
      "metadata": "object",
      "version": "integer"
    }
    ```

#### `GET /assistants/{assistant_id}`

获取指定 ID 的助手的详细信息。

*   **摘要**: 获取单个助手
*   **参数**:
    *   `assistant_id` (string, path, required): 助手的唯一标识符 (UUID)。
*   **响应**:
    *   `200 OK`: 成功获取助手信息。
        *   **内容**: `application/json`
        *   **Schema**: `Assistant` object (同上).
    *   `404 Not Found`: 指定 `assistant_id` 的助手不存在。

---

### 3.2 会话 (Threads)

#### `GET /threads`

分页搜索或列出历史会话。

*   **摘要**: 搜索会话
*   **参数**:
    *   `limit` (integer, query, optional, default: 20): 每页返回的记录数。
    *   `offset` (integer, query, optional, default: 0): 查询的偏移量。
    *   `sort_by` (string, query, optional, enum: ["updated_at"]): 排序字段。UI 固定使用 `updated_at`。
    *   `sort_order` (string, query, optional, enum: ["asc", "desc"]): 排序顺序。UI 固定使用 `desc`。
    *   `status` (string, query, optional, enum: ["pending", "done"]): 根据状态过滤。
    *   `metadata` (object, query, optional): 根据元数据进行过滤。UI 使用 `metadata[assistant_id]` 来筛选特定助手创建的会话。
*   **响应**:
    *   `200 OK`: 成功获取会话列表。
        *   **内容**: `application/json`
        *   **Schema**: `array` of `Thread` objects.

*   **`Thread` 对象 Schema**:
    ```json
    {
      "thread_id": "string (uuid)",
      "status": "string",
      "created_at": "string (date-time)",
      "updated_at": "string (date-time)",
      "metadata": "object",
      "values": {
        "messages": [
          {
            "id": "string (uuid)",
            "type": "string (e.g., 'human', 'ai')",
            "content": "string | array"
          }
        ]
        // ... 其他状态字段，需与 LangGraph State 一致
      }
    }
    ```

#### `PATCH /threads/{thread_id}/state`

更新一个会话的内部状态。

*   **摘要**: 更新会话状态
*   **参数**:
    *   `thread_id` (string, path, required): 会话的唯一标识符 (UUID)。
*   **请求体**:
    *   **内容**: `application/json`
    *   **Schema**:
        ```json
        {
          "values": {
            // 需要更新的状态字段
            // 例如，UI 用它来上传文件:
            "files": {
              "filename.txt": "file content"
            }
          }
        }
        ```
*   **响应**:
    *   `200 OK`: 状态更新成功。
        *   **内容**: `application/json`
        *   **Schema**: 返回更新后的完整会话状态对象。
    *   `404 Not Found`: 指定 `thread_id` 的会话不存在。

---

## 4. WebSocket 实时流 API

### `WS /threads/{thread_id}/stream`

为指定的会话建立一个实时的、双向的通信通道。

*   **摘要**: 会话实时流
*   **参数**:
    *   `thread_id` (string, path, required): 会话的唯一标识符 (UUID)。
*   **协议**: WebSocket

#### 4.1 客户端 -> 服务端 消息

客户端（UI）通过 `@langchain/langgraph-sdk` 的 `stream.submit()` 方法向服务端发送消息。消息格式为 JSON。

*   **发送新消息**:
    ```json
    {
      "values": {
        "messages": [
          { "id": "uuid", "type": "human", "content": "用户输入的消息" }
        ]
      },
      "config": { "recursion_limit": 100, ... },
      "optimisticValues": { ... } // 用于 UI 立即更新的乐观数据
    }
    ```

*   **从中断中恢复 (Resume)**:
    ```json
    {
      "command": {
        "resume": "批准工具调用的返回值或信息"
      }
    }
    ```

*   **将会话标记为已解决**:
    ```json
    {
      "command": {
        "goto": "__end__",
        "update": null
      }
    }
    ```

#### 4.2 服务端 -> 客户端 消息

服务端（LangGraph Agent）在执行过程中，会以流的形式向客户端推送一系列 JSON 对象。`@langchain/langgraph-sdk` 的 `useStream` Hook 会解析这些事件并更新 UI。

*   **状态更新 (State Update)**:
    每次 LangGraph 状态图中的状态发生变化时发送。
    ```json
    {
      "event": "state",
      "data": {
        "messages": [ ... ], // 最新的完整消息列表
        "todos": [ ... ],
        "files": { ... },
        // ... 其他所有状态字段
      }
    }
    ```

*   **消息块 (Message Chunk)**:
    当 AI 生成回复时，以 token 流的形式发送，用于实现打字机效果。
    ```json
    {
      "event": "messages_chunk",
      "data": { "content": "AI 回复的一小部分文本" }
    }
    ```

*   **中断 (Interrupt)**:
    当 Agent 执行到需要人类输入的节点时发送。
    ```json
    {
      "event": "interrupt",
      "data": {
        "checkpoint": "string", // 内部检查点信息
        "messages": [ // 触发中断的消息，通常是工具调用
          {
            "id": "uuid",
            "type": "tool",
            "content": [
              { "type": "tool_call", "id": "tool_id", "tool_name": "...", "input": { ... } }
            ]
          }
        ]
      }
    }
    ```
*   **流结束 (Stream End)**:
    当一次完整的 `submit` 流程执行完毕时发送。
    ```json
    { "event": "end" }
    ```
