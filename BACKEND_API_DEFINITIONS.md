# Deep Agent UI - 后端 API 接口定义

## 1. 简介

本文档定义了 Deep Agent UI 后端服务所需的 API 接口。前端通过 `@langchain/langgraph-sdk` 与这些接口进行交互。API 分为两部分：一组用于管理资源（如助手和线程）的 RESTful HTTP 接口，以及一个用于实时聊天的 WebSocket 接口。

**基础 URL**: 所有 RESTful API 的路径都相对于部署时的基础 URL (`deploymentUrl`)。

**认证**: 所有 API 请求（包括 WebSocket 连接）都需要在 HTTP 头中包含 `X-Api-Key` 字段进行认证。

---

## 2. RESTful API

### 2.1 助手 (Assistants)

助手是预配置的 AI 代理。

#### **获取单个助手**

-   **Endpoint**: `GET /assistants/{assistant_id}`
-   **描述**: 根据指定的 ID 获取单个助手的详细信息。
-   **URL 参数**:
    -   `assistant_id` (string, required): 助手的唯一标识符 (UUID)。
-   **成功响应 (200 OK)**:
    ```json
    {
      "assistant_id": "unique-assistant-uuid",
      "graph_id": "graph-name-or-id",
      "name": "My Assistant",
      "config": {
        /* 助手的具体配置 */
      },
      "metadata": {
        /* 元数据 */
      },
      "created_at": "2023-01-01T12:00:00Z",
      "updated_at": "2023-01-01T12:00:00Z"
    }
    ```

#### **搜索助手**

-   **Endpoint**: `GET /assistants`
-   **描述**: 根据查询条件搜索助手。
-   **查询参数**:
    -   `graphId` (string, optional): 根据图 ID 进行过滤。
    -   `limit` (integer, optional, default: 100): 返回结果的最大数量。
    -   `offset` (integer, optional, default: 0): 分页偏移量。
-   **成功响应 (200 OK)**:
    ```json
    [
      {
        "assistant_id": "unique-assistant-uuid",
        "graph_id": "graph-name-or-id",
        "name": "My Assistant",
        // ... 其他字段
      }
    ]
    ```

### 2.2 线程 (Threads)

线程代表一个完整的对话历史。

#### **获取单个线程**

-   **Endpoint**: `GET /threads/{thread_id}`
-   **描述**: 获取指定线程的详细信息及其所有消息。
-   **URL 参数**:
    -   `thread_id` (string, required): 线程的唯一标识符 (UUID)。
-   **成功响应 (200 OK)**:
    ```json
    {
      "thread_id": "unique-thread-uuid",
      "messages": [
        /* 消息对象列表 */
      ],
      "metadata": {
        /* 元数据 */
      },
      "created_at": "2023-01-01T12:00:00Z"
    }
    ```

#### **创建线程**

-   **Endpoint**: `POST /threads`
-   **描述**: 创建一个新的空线程。
-   **请求体** (JSON, optional):
    ```json
    {
      "metadata": { "user_id": "some-user" }
    }
    ```
-   **成功响应 (201 Created)**:
    ```json
    {
      "thread_id": "newly-created-thread-uuid",
      "metadata": { "user_id": "some-user" },
      "created_at": "2023-01-01T12:00:00Z"
    }
    ```

---

## 3. WebSocket API

### **聊天流 (Chat Stream)**

-   **Endpoint**: `WS /threads/{thread_id}/stream`
-   **描述**:
    这是实现实时聊天功能的核心接口。客户端首先与此端点建立 WebSocket 连接。连接成功后，客户端发送一个初始 JSON 消息来触发代理执行，随后服务器会通过此连接以流式方式返回一系列事件。
-   **URL 参数**:
    -   `thread_id` (string, required): 聊天所在的线程 ID。
-   **客户端初始消息 (Client -> Server)**:
    客户端连接成功后，会发送一个包含消息内容和助手 ID 的 JSON 对象。
    ```json
    {
      "assistant_id": "unique-assistant-uuid",
      "messages": [
        {
          "role": "user",
          "content": "用户输入的消息"
        }
      ]
    }
    ```
-   **服务器事件流 (Server -> Client)**:
    服务器会以 JSON 对象流的形式发送一系列事件。每个事件都有一个 `event` 字段来表示其类型。`@langchain/langgraph-sdk` 会处理这些事件并将其解析为相应的对象和状态。
    -   **事件类型示例**:
        -   `chunk`: 表示 AI 生成的部分消息内容。
        -   `metadata`: 包含流的元数据。
        -   `state`: 反映代理内部状态的变化。
        -   `end`: 标志着本次交互的结束。
    -   **消息示例**:
        ```json
        // 示例 1: 内容块
        { "event": "chunk", "data": "Hello, how can I " }
        ```
        ```json
        // 示例 2: 状态更新
        { "event": "state", "data": { "status": "thinking" } }
        ```
        ```json
        // 示例 3: 结束
        { "event": "end" }
        ```
