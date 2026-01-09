# Deep Agent UI 后端 API 定义

## 1. 概述

本文档定义了 Deep Agent UI 所需的后端 API 接口。这些定义是基于对前端代码的分析推断出来的，旨在为后端开发提供清晰、准确的规范。所有 API 请求都应在 HTTP 头中包含 `X-Api-Key` 以进行身份验证。

## 2. RESTful API

### 2.1. 对话线程 (Threads)

#### GET /threads

获取对话线程列表，支持分页、排序和过滤。

- **查询参数**:
    - `limit` (integer, optional, default: 20): 每页返回的线程数量。
    - `offset` (integer, optional, default: 0): 数据偏移量，用于分页。
    - `sortBy` (string, optional, default: 'updated_at'): 排序字段。
    - `sortOrder` (string, optional, default: 'desc'): 排序顺序 ('asc' 或 'desc')。
    - `status` (string, optional): 按状态过滤线程 (例如 'open', 'resolved')。
    - `metadata` (object, optional): 根据元数据进行过滤 (例如 `{ "assistant_id": "..." }`)。

- **成功响应 (200 OK)**:
    ```json
    [
      {
        "thread_id": "string (uuid)",
        "status": "string",
        "updated_at": "string (ISO 8601)",
        "values": {
          "messages": [
            // ... 消息对象 ...
          ]
        },
        "metadata": {
          "assistant_id": "string (uuid)"
        }
      }
    ]
    ```

#### POST /threads

创建一个新的对话线程。

- **请求体**:
    - 根据 `@langchain/langgraph-sdk` 的实现，创建线程可能是在第一次发送消息时隐式完成的，也可能需要一个特定的端点。如果需要显式创建，请求体可能为空或包含初始元数据。

- **成功响应 (201 Created)**:
    - 返回新创建的线程对象，结构与 `GET /threads` 中的单个线程对象相同。

#### POST /threads/{thread_id}/state

更新特定线程的状态。

- **路径参数**:
    - `thread_id` (string, required): 要更新的线程的唯一标识符。

- **请求体**:
    ```json
    {
      "values": {
        "files": {
          "filename.txt": "file_content_base64_encoded"
        }
        // ... 其他可更新的状态 ...
      }
    }
    ```

- **成功响应 (200 OK)**:
    - 返回更新后的线程对象。

## 3. WebSocket API

WebSocket API 用于实时通信，其端点通常以 `/ws` 或类似的路径结尾。连接建立后，客户端和服务器通过 JSON 格式的消息进行交互。

### 3.1. 连接

客户端通过提供 `assistant_id` 和 `thread_id`（可选）来发起连接。

### 3.2. 客户端 -> 服务器消息

#### 'submit'

提交新的输入或指令到聊天流。

- **消息格式**:
    ```json
    {
      "event": "submit",
      "data": {
        "messages": [
          { "type": "human", "content": "你好！" }
        ]
      },
      "config": {
        "recursion_limit": 100
        // ... 其他配置 ...
      },
      "checkpoint": "string (optional)", // 从某个检查点恢复
      "interruptBefore": ["tools"], // 在工具调用前中断
      "interruptAfter": ["tools"] // 在工具调用后中断
    }
    ```

#### 'resume'

在中断后恢复执行。

- **消息格式**:
    ```json
    {
      "event": "command",
      "data": {
        "resume": {
          // ... 工具调用的结果 ...
        }
      }
    }
    ```

### 3.3. 服务器 -> 客户端消息

服务器向客户端发送流式数据，每个消息代表流程中的一个事件或一个状态更新。

- **消息格式示例 (消息块)**:
    ```json
    {
      "event": "data",
      "chunk": {
        "messages": [
          { "type": "ai", "content": "你好！有什么可以帮您的吗？" }
        ]
      }
    }
    ```

- **消息格式示例 (中断)**:
    ```json
    {
      "event": "interrupt",
      "for": ["tools"],
      "checkpoint": "string (checkpoint_id)"
    }
    ```
