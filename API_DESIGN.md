# Deep Agent UI - 后端 API 设计文档

本文档详细描述了 `deep-agent-ui` 前端应用所期望的后端 API。后端应是一个基于 `@langchain/langgraph-sdk` 构建的服务器，该服务器同时提供 RESTful API 用于资源管理和 WebSocket 用于实时通信。

## 1. 架构概述

后端 API 采用混合模型架构：

- **RESTful API**: 用于处理无状态、一次性的 HTTP 请求，主要负责线程（Threads）的查询和状态更新。
- **WebSocket**: 用于处理需要持久连接的实时、双向通信，主要负责聊天消息的流式传输和实时状态同步。

## 2. 认证机制

所有对后端 API 的请求，无论是 HTTP 还是 WebSocket，都必须包含一个有效的 API 密钥以进行认证。

- **认证方式**: 通过 HTTP 请求头传递 API 密钥。
- **请求头**: `X-Api-Key: <YOUR_API_KEY>`

## 3. REST API 端点定义

以下是前端应用所需的 RESTful API 端点。

### 3.1. 线程（Threads）资源

#### `GET /threads`

根据指定条件搜索并分页返回线程列表。

- **方法**: `GET`
- **路径**: `/threads`
- **查询参数**:
  - `limit` (可选, `integer`): 每页返回的线程数量，默认为 `20`。
  - `offset` (可选, `integer`): 分页查询的起始位置，默认为 `0`。
  - `sort_by` (可选, `string`): 排序字段，前端固定使用 `updated_at`。
  - `sort_order` (可选, `string`): 排序顺序，`asc` 或 `desc`，前端固定使用 `desc`。
  - `status` (可选, `string`): 根据线程状态进行筛选。
  - `metadata` (可选, `object`): 根据元数据进行筛选，例如 `{"assistant_id": "..."}`。
- **成功响应 (200 OK)**:
  ```json
  [
    {
      "thread_id": "uuid-string-1",
      "status": "string",
      "updated_at": "datetime-string",
      "values": {
        "messages": [
          // ... Message 对象列表 ...
        ]
      },
      "metadata": {
        "assistant_id": "uuid-string"
      }
    }
  ]
  ```

#### `PATCH /threads/{thread_id}/state`

更新指定线程的状态。前端主要用此接口来更新与线程关联的文件。

- **方法**: `PATCH`
- **路径**: `/threads/{thread_id}/state`
- **路径参数**:
  - `thread_id` (必填, `string`): 目标线程的唯一标识符。
- **请求体 (JSON)**:
  ```json
  {
    "values": {
      "files": {
        "filename1.txt": "file_content_base64_encoded",
        "filename2.jpg": "file_content_base64_encoded"
      }
    }
  }
  ```
- **成功响应 (200 OK)**:
  ```json
  {
    // ... 更新后的线程状态 ...
  }
  ```

## 4. WebSocket 通信

WebSocket 连接是实现实时聊天功能的核心。

- **连接端点**: `ws://<your-api-url>/ws`
- **子协议**: `wamp.2.json` (由`@langchain/langgraph-sdk`内部管理)

### 4.1. 消息流 (Stream)

一旦 WebSocket 连接建立，客户端（前端）和服务器（后端）之间就可以通过 JSON 格式的消息进行双向通信。

#### 客户端 -> 服务器

客户端通过 `submit` 操作向服务器发送消息或指令。

- **发送新消息**:
  ```json
  {
    "input": {
      "messages": [
        { "type": "human", "content": "用户输入的消息" }
      ]
    },
    "config": { "recursion_limit": 100, ... },
    ...
  }
  ```
- **从断点处继续执行**:
  ```json
  {
    "input": null,
    "command": { "resume": "tool_output_value" }
  }
  ```
- **中断后继续**:
  ```json
  {
    "input": null,
    "command": { "continue": null }
  }
  ```

#### 服务器 -> 客户端

服务器通过 WebSocket 连接向客户端流式推送事件。这些事件包括新消息的生成、工具调用请求、状态更新等。前端的 `useStream` 钩子负责监听和处理这些事件。

- **新消息块**:
  ```json
  {
    "event": "data",
    "data": {
      "messages": [
        // ... 完整的 Message 对象列表 ...
      ]
    }
  }
  ```
- **工具调用中断**:
  ```json
  {
    "event": "interrupt",
    "data": {
      "messages": [
         {
           "type": "tool",
           "content": [
             { "type": "tool_call", "name": "tool_name", "args": { ... }, "id": "tool-call-id" }
           ]
         }
      ]
    }
  }
  ```
- **流结束**:
  ```json
  {
    "event": "end"
  }
  ```

## 5. 核心数据模型

- **Message**:
  ```typescript
  interface Message {
    id: string; // 消息的唯一标识符
    type: "human" | "ai" | "tool"; // 消息类型
    content: string | ToolCall[]; // 消息内容
  }
  ```
- **ToolCall**:
  ```typescript
  interface ToolCall {
    type: "tool_call";
    name: string; // 工具名称
    args: Record<string, any>; // 工具参数
    id: string; // 工具调用的唯一标识符
  }
  ```
- **Thread**:
  ```typescript
  interface Thread {
    thread_id: string;
    status: "running" | "suspended" | "done";
    updated_at: string; // ISO 8601 格式的日期字符串
    values: {
      messages: Message[];
      files?: Record<string, string>;
      // ... 其他状态字段 ...
    };
    metadata: Record<string, any>;
  }
  ```
