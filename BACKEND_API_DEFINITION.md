# Deep Agent UI 后端 API 接口定义

## 概述

本文件详细定义了 Deep Agent UI 后端所需的 API 接口。这些接口是根据 `@langchain/langgraph-sdk` 的标准行为和前端代码的调用方式推断出来的。后端 API 分为两部分：WebSocket 接口用于实时通信，RESTful API 用于数据查询。

---

## 1. WebSocket API

WebSocket API 是实现实时聊天功能的核心，它允许前端和后端之间进行全双工通信。

-   **Endpoint**: `/ws/{assistant_id}/stream`
-   **协议**: WebSocket (WSS)

### 1.1 消息 (Messages)

#### **客户端 -> 服务器**

客户端通过 WebSocket 发送消息以与 AI 助手进行交互。

-   **`type: 'update'`**: 用于提交新的用户输入。
    -   **`payload`**:
        -   **`messages`** (array): 包含一个或多个消息对象。
            -   **`id`** (string, uuid): 消息的唯一标识符。
            -   **`type`** (string): 消息类型，通常为 `'human'`。
            -   **`content`** (string): 消息内容。
        -   **`config`** (object, optional): LangGraph 的配置选项，如 `recursion_limit`。

-   **`type: 'interrupt'`**: 用于中断正在进行的操作。

-   **`type: 'resume'`**: 用于在中断后恢复操作。

#### **服务器 -> 客户端**

服务器通过 WebSocket 向客户端发送实时更新。

-   **`type: 'data'`**: 表示 AI 助手状态的更新。
    -   **`payload`**:
        -   **`values`** (object): 包含当前状态的各种值，例如：
            -   **`messages`** (array): 对话中的所有消息。
            -   **`todos`** (array): 待办事项列表。
            -   **`files`** (object): 文件列表。
        -   **`checkpoint`** (object): 当前执行状态的快照。

-   **`type: 'error'`**: 当发生错误时发送。
    -   **`payload`**:
        -   **`message`** (string): 错误信息。

---

## 2. RESTful API

RESTful API 用于处理无状态的 HTTP 请求，主要用于查询线程信息。

-   **Base URL**: `/{deploymentUrl}`
-   **认证**: 所有请求都需要在请求头中提供 `X-Api-Key`。

### 2.1 对话线程 (Threads)

#### `GET /threads`

-   **说明**: 检索对话线程列表，支持分页和筛选。
-   **查询参数**:
    -   `limit` (integer, optional): 返回的线程数量上限，默认为 20。
    -   `offset` (integer, optional): 查询的起始位置，用于分页。
    -   `sort_by` (string, optional): 排序字段，例如 `updated_at`。
    -   `sort_order` (string, optional): `asc` 或 `desc`。
    -   `status` (string, optional): 按状态筛选 (`active`, `resolved` 等)。
-   **成功响应 (200 OK)**:
    -   **`Content-Type: application/json`**
    -   **Body**:
        ```json
        [
          {
            "thread_id": "string",
            "updated_at": "datetime",
            "status": "string",
            "values": {
              "messages": [
                {
                  "type": "human" | "ai",
                  "content": "string"
                }
              ]
            }
          }
        ]
        ```

#### `POST /threads/{thread_id}/state`

-   **说明**: 更新特定线程的状态。前端使用此接口来更新文件等状态。
-   **路径参数**:
    -   `thread_id` (string, required): 要更新的线程 ID。
-   **请求体**:
    -   **`Content-Type: application/json`**
    -   **Body**:
        ```json
        {
          "values": {
            "files": {
              "filename.txt": "file content"
            }
          }
        }
        ```
-   **成功响应 (200 OK)**:
    -   **`Content-Type: application/json`**
    -   **Body**:
        ```json
        {
          "thread_id": "string",
          "updated_at": "datetime",
          "status": "string"
        }
        ```
---
