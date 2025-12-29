# Deep Agent UI - 后端API分析与定义

## 1. 概述

本文档旨在详细说明 `deep-agent-ui` 前端应用所依赖的后端API。该后端是一个基于 **LangGraph** 的服务，它暴露了一组RESTful API和WebSocket接口，用于管理和运行智能代理（Assistants）。

前端通过 `@langchain/langgraph-sdk` 与这些API进行交互。所有的API请求都应遵循本文档定义的规范。

## 2. 认证机制

所有对后端API的请求都必须经过认证。认证通过在HTTP请求头中包含一个API密钥来完成。

-   **Header**: `X-Api-Key`
-   **Value**: `YOUR_API_KEY`

如果请求未提供有效的API密钥，服务器将返回 `401 Unauthorized` 错误。

## 3. 核心概念

API围绕以下三个核心概念构建：

1.  **Assistant (智能代理)**: 代表一个配置好的LangGraph图。每个Assistant都有一个唯一的ID，并且包含了运行特定任务所需的所有逻辑和配置。
2.  **Thread (对话线程)**: 代表一个与Assistant的持续性对话。一个线程包含了从开始到当前的所有消息历史记录。
3.  **Run (运行实例)**: 代表在特定线程上执行Assistant的一次操作。Run接收用户输入，并以流式（streaming）的方式返回Assistant生成的结果。

## 4. API端点分析

`@langchain/langgraph-sdk` 库封装了对以下RESTful API端点的调用。

### 4.1. Assistants API

用于查询和获取可用的智能代理。

#### **4.1.1. 搜索/列出 Assistants**

UI通过此接口获取可用的Assistant列表，以展示给用户选择。

-   **SDK 方法**: `client.assistants.search(...)`
-   **HTTP 请求**: `GET /assistants`
-   **查询参数**:
    -   `graphId` (string, optional): 根据图ID进行过滤。
    -   `limit` (integer, optional): 返回结果的最大数量，默认为100。
    -   `offset` (integer, optional): 分页查询的偏移量。
-   **成功响应 (200 OK)**:
    ```json
    [
      {
        "assistant_id": "8a8b8c8d-...",
        "graph_id": "example-graph",
        "name": "Default Assistant",
        "config": { ... },
        "metadata": { "created_by": "system" },
        ...
      }
    ]
    ```

#### **4.1.2. 获取单个 Assistant**

当UI需要获取特定Assistant的详细信息时调用。

-   **SDK 方法**: `client.assistants.get(assistantId)`
-   **HTTP 请求**: `GET /assistants/{assistant_id}`
-   **成功响应 (200 OK)**:
    ```json
    {
      "assistant_id": "8a8b8c8d-...",
      "graph_id": "example-graph",
      "name": "Default Assistant",
      "config": { ... },
      "metadata": { ... }
    }
    ```

### 4.2. Threads API

用于管理对话线程。

#### **4.2.1. 创建新线程**

当用户点击“New Thread”按钮时，UI会调用此接口创建一个新的对话空间。

-   **SDK 方法**: `client.threads.create()`
-   **HTTP 请求**: `POST /threads`
-   **请求体**: (空)
-   **成功响应 (200 OK)**:
    ```json
    {
      "thread_id": "thd_1a2b3c4d-...",
      "created_at": "2024-01-01T00:00:00Z",
      ...
    }
    ```
#### **4.2.2. 查询线程列表**
-   **SDK 方法**: `client.threads.search(...)`
-   **HTTP 请求**: `GET /threads`
-   **成功响应 (200 OK)**:
    ```json
    [
      {
        "thread_id": "thd_1a2b3c4d-...",
        "created_at": "2024-01-01T00:00:00Z",
        ...
      }
    ]
    ```

### 4.3. Runs API (核心交互)

用于在特定线程中执行Assistant并处理实时消息流。

#### **4.3.1. 创建并流式传输 Run**

这是实现聊天功能的核心。UI发送用户消息并启动一个运行实例，然后通过WebSocket连接接收实时返回的数据块（chunks）。

-   **SDK 方法**: `client.runs.stream(threadId, assistantId, { input })`
-   **此方法封装了两个步骤**:
    1.  **发起运行 (HTTP POST)**: 向服务器发起一个长时间运行的请求，以启动Assistant。
        -   **HTTP 请求**: `POST /threads/{thread_id}/runs`
        -   **请求体**:
            ```json
            {
              "assistant_id": "8a8b8c8d-...",
              "input": {
                "messages": [
                  { "role": "user", "content": "你好！" }
                ]
              }
            }
            ```
    2.  **接收流式数据 (WebSocket/SSE)**: 请求成功后，SDK会建立一个WebSocket或SSE连接来接收实时的事件流。服务器会不断推送JSON数据块，每个数据块代表一个事件（如消息生成、工具调用等）。
        - **数据块示例**:
            ```json
            // 一个消息正在生成的数据块
            {
              "event": "on_chat_model_stream",
              "data": { "chunk": { "content": "你" } },
              "run_id": "run_123..."
            }
            ```
            ```json
            // 工具调用事件
            {
              "event": "on_tool_start",
              "data": { "tool": "search", "input": "..." },
              "run_id": "run_123..."
            }
            ```

## 5. 总结

`deep-agent-ui` 依赖于一个清晰且功能强大的后端API，该API通过LangGraph实现。理解 `Assistant`、`Thread` 和 `Run` 这三个核心概念是理解整个系统交互的关键。前端通过SDK与后端进行解耦，使得交互逻辑更加简洁。
