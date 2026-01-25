# Deep Agent UI 设计文档

本文档详细介绍了 Deep Agent UI 的前后端交互 API、UI 设计和整体架构。

## 1. API 分析

Deep Agent UI 使用 `@langchain/langgraph-sdk` 与后端 LangGraph REST API 进行通信。API 的核心围绕以下三个概念展开：

*   **Assistants**: 代表一个配置好的 AI 代理或图。UI 需要根据配置的 `assistant_id` 或 `graph_id` 来获取对应的 Assistant 信息。
*   **Threads**: 代表一个对话，包含多条消息。UI 中的每个对话窗口都对应一个独立的 Thread。
*   **Runs**: 代表在一个 Thread 中执行 Assistant 的一次操作。Run 会接收输入消息，并以流式（stream）的方式返回 Assistant 生成的消息和事件。

前端通过 `Client` SDK 与后端 API 进行交互，其主要的数据结构和接口如下：

### 1.1 主要数据结构

*   **Assistant**:
    *   `assistant_id`: 字符串 (UUID)
    *   `graph_id`: 字符串
    *   `name`: 字符串
    *   `config`: 对象
    *   `metadata`: 对象
*   **Thread**:
    *   `thread_id`: 字符串 (UUID)
    *   `created_at`: 字符串 (ISO 8601 日期时间)
    *   `updated_at`: 字符串 (ISO 8601 日期时间)
    *   `metadata`: 对象
*   **Message**:
    *   `role`: "human" | "ai" | "system" | "tool"
    *   `content`: 字符串
    *   `tool_calls`: 数组（可选）
*   **Run**:
    *   `run_id`: 字符串 (UUID)
    *   `thread_id`: 字符串 (UUID)
    *   `assistant_id`: 字符串 (UUID)
    *   `status`: "running" | "completed" | "failed" | "interrupted"
    *   `input`: 对象
    *   `output`: 对象
    *   `created_at`: 字符串 (ISO 8601 日期时间)
    *   `updated_at`: 字符串 (ISO 8601 日期时间)

### 1.2 核心 API 端点

所有 API 请求都基于一个基础 URL（`deploymentUrl`），并通过 HTTP Header 中的 `X-Api-Key` 进行认证。

*   **Assistants API**:
    *   `GET /assistants/{assistant_id}`: 获取指定 ID 的 Assistant。
    *   `GET /assistants/`: 搜索或列出 Assistants，支持通过 `graph_id` 进行过滤。
*   **Threads API**:
    *   `POST /threads`: 创建一个新的 Thread。
    *   `GET /threads/{thread_id}`: 获取指定 ID 的 Thread 信息。
    *   `POST /threads/search`: 搜索 Threads。
*   **Runs API**:
    *   `POST /threads/{thread_id}/runs`: 在指定的 Thread 中创建一个新的 Run。
    *   `GET /threads/{thread_id}/runs/{run_id}`: 获取指定 Run 的状态。
    *   `POST /threads/{thread_id}/runs/stream`: 以流式方式执行一个 Run，这是实现实时聊天体验的核心接口。

## 2. UI 与后端 API 交互图

下图展示了用户在界面发送一条新消息时的主要交互流程。

```mermaid
sequenceDiagram
    participant User
    participant ChatInterface as Chat UI
    participant ClientProvider as API Client
    participant LangGraphAPI as Backend API
    participant WebSocket

    User->>ChatInterface: 输入并发送消息 "Hello"
    ChatInterface->>+ClientProvider: 调用 useChat().sendMessage("Hello")
    ClientProvider->>+LangGraphAPI: POST /threads/{thread_id}/runs/stream (请求 stream)
    LangGraphAPI-->>-ClientProvider: 返回 WebSocket 连接 URL
    ClientProvider->>+WebSocket: 建立 WebSocket 连接
    WebSocket-->>-ClientProvider: 推送 stream events (e.g., on_chat_model_stream)
    loop 实时更新
        ClientProvider->>ChatInterface: 更新消息状态 (e.g., "AI is typing...")
        ChatInterface->>User: 界面显示 AI 正在输入
    end
    WebSocket-->>ClientProvider: 推送 stream end event
    ClientProvider->>ChatInterface: 更新最终消息
    ChatInterface->>User: 显示完整的 AI 回复
```

## 3. 后端 API 接口定义

本节详细定义了 UI 与后端 API 交互时使用的主要接口。

### 3.1 Assistants

#### 3.1.1 获取 Assistant

*   **Endpoint**: `GET /assistants/{assistant_id}`
*   **Method**: `GET`
*   **Description**: 根据 ID 获取单个 Assistant 的详细信息。
*   **Response (200 OK)**:
    ```json
    {
      "assistant_id": "8b2a4c6e-5d2f-4a7b-b3e1-1f9c8d7a6b54",
      "graph_id": "my-graph",
      "name": "My Assistant",
      "config": {},
      "metadata": {},
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-01T00:00:00Z"
    }
    ```

#### 3.1.2 搜索 Assistants

*   **Endpoint**: `GET /assistants/`
*   **Method**: `GET`
*   **Description**: 搜索 Assistants，可按 `graph_id` 过滤。
*   **Query Parameters**:
    *   `graph_id` (string, optional): 用于过滤的 graph_id。
    *   `limit` (integer, optional): 返回数量，默认为 100。
    *   `offset` (integer, optional): 偏移量，默认为 0。
*   **Response (200 OK)**:
    ```json
    [
      {
        "assistant_id": "8b2a4c6e-5d2f-4a7b-b3e1-1f9c8d7a6b54",
        "graph_id": "my-graph",
        "name": "My Assistant",
        ...
      }
    ]
    ```

### 3.2 Threads

#### 3.2.1 创建 Thread

*   **Endpoint**: `POST /threads`
*   **Method**: `POST`
*   **Description**: 创建一个新的对话 Thread。
*   **Response (200 OK)**:
    ```json
    {
      "thread_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
      "created_at": "2024-05-22T10:00:00Z",
      "updated_at": "2024-05-22T10:00:00Z",
      "metadata": {}
    }
    ```

#### 3.2.2 搜索 Threads

*   **Endpoint**: `POST /threads/search`
*   **Method**: `POST`
*   **Description**: 搜索对话 Threads。
*   **Response (200 OK)**:
    ```json
    [
        {
            "thread_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
            ...
        }
    ]
    ```

### 3.3 Runs

#### 3.3.1 执行 Run (Stream)

*   **Endpoint**: `POST /threads/{thread_id}/runs/stream`
*   **Method**: `POST`
*   **Description**: 在一个 Thread 中以流式方式执行一个 Run，用于实时聊天。
*   **Path Parameters**:
    *   `thread_id` (string, required): 对话的 Thread ID。
*   **Request Body**:
    ```json
    {
      "input": {
        "messages": [
          {
            "role": "human",
            "content": "Hello, how are you?"
          }
        ]
      },
      "assistant_id": "8b2a4c6e-5d2f-4a7b-b3e1-1f9c8d7a6b54"
    }
    ```
*   **Response**: 这是一个 `text/event-stream` 响应，会持续推送 JSON 事件，直到 Run 完成。

## 4. 前端显示信息设计

本节描述了 Deep Agent UI 主要界面的信息设计。

### 4.1 主界面 (`HomePage`)

主界面由一个可调整大小的三栏式布局构成，包括头部、线程列表（侧边栏）和聊天窗口。

#### 4.1.1 头部 (`Header`)

*   **Logo/Title**: 显示 "Deep Agent UI" 标题。
*   **Threads 按钮**: 当侧边栏收起时显示，点击可展开线程列表。当有需要用户注意的线程时，会显示一个角标（interruptCount）。
*   **Assistant 信息**: 显示当前正在使用的 Assistant ID。
*   **Settings 按钮**: 点击打开配置对话框 (`ConfigDialog`)。
*   **New Thread 按钮**: 点击创建一个新的聊天线程，清除当前 `threadId`。

#### 4.1.2 线程列表 (`ThreadList`)

*   **功能**:
    *   显示最近的对话线程列表。
    *   每个线程项显示最后一条消息的预览和时间戳。
    *   点击某个线程可以切换到对应的对话。
    *   当某个线程有需要用户处理的事件时（例如工具调用需要确认），会显示一个提示。
*   **显示信息**:
    *   线程标题（如果没有则为预览）
    *   最后更新时间
    *   中断提示角标

#### 4.1.3 聊天界面 (`ChatInterface`)

*   **功能**:
    *   显示当前线程的所有消息。
    *   提供一个输入框供用户发送新消息。
    *   支持文件上传。
*   **显示信息**:
    *   **消息列表**:
        *   **Human 消息**: 用户发送的消息，靠右对齐。
        *   **AI 消息**: Assistant 回复的消息，靠左对齐，支持 Markdown 格式渲染。
        *   **系统/工具消息**: 显示工具调用、返回结果等系统级信息。
    *   **输入框**:
        *   文本输入区域。
        *   发送按钮。
        *   文件上传按钮。

### 4.2 配置对话框 (`ConfigDialog`)

*   **功能**: 用于配置连接后端 API 所需的参数。
*   **显示信息/输入字段**:
    *   **Deployment URL**: 后端 LangGraph API 的 URL。
    *   **Assistant ID**: 要交互的 Assistant ID 或 Graph ID。
    *   **LangSmith API Key**: （可选）用于连接 LangSmith 进行调试和追踪。
    *   **Save 按钮**: 保存配置。
