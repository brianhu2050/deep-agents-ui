
# Deep Agent UI API文档

## 概述

Deep Agent UI通过`@langchain/langgraph-sdk`与后端LangGraph API进行通信。所有API请求都应包含`X-Api-Key`头用于认证。

## Assistants API

### 1. 搜索Assistants

搜索并列出可用的assistants。

- **HTTP方法:** `GET`
- **路径:** `/assistants`
- **查询参数:**
  - `metadata` (object, 可选): 根据元数据过滤assistants。
  - `offset` (integer, 可选): 分页偏移量，默认为`0`。
  - `limit` (integer, 可选): 每页返回的结果数量，默认为`10`。
- **响应成功 (200 OK):**
  ```json
  [
    {
      "assistant_id": "uuid",
      "graph_id": "string",
      "created_at": "datetime",
      "updated_at": "datetime",
      "config": "object",
      "metadata": "object",
      "version": "integer",
      "name": "string",
      "context": "object"
    }
  ]
  ```

### 2. 获取Assistant

通过ID获取assistant的详细信息。

- **HTTP方法:** `GET`
- **路径:** `/assistants/{assistant_id}`
- **路径参数:**
  - `assistant_id` (string, 必选): Assistant的唯一标识符。
- **响应成功 (200 OK):**
  ```json
  {
    "assistant_id": "uuid",
    "graph_id": "string",
    "created_at": "datetime",
    "updated_at": "datetime",
    "config": "object",
    "metadata": "object",
    "version": "integer",
    "name": "string",
    "context": "object"
  }
  ```

## Threads API

### 1. 创建Thread

创建一个新的对话线程。

- **HTTP方法:** `POST`
- **路径:** `/threads`
- **请求体:** (空)
- **响应成功 (200 OK):**
  ```json
  {
    "thread_id": "uuid"
  }
  ```

## Runs API

### 1. 流式运行

在指定的线程中启动一个流式运行。

- **HTTP方法:** `POST`
- **路径:** `/threads/{thread_id}/runs/stream`
- **路径参数:**
  - `thread_id` (string, 必选): 线程的唯一标识符。
- **请求体:**
  ```json
  {
    "input": {
      "messages": [
        {
          "role": "human",
          "content": "用户的输入消息"
        }
      ]
    },
    "assistant_id": "uuid"
  }
  ```
- **响应成功 (200 OK):**
  - `Content-Type: text/event-stream`
  - 响应体是一个事件流，每个事件都是一个JSON对象，表示运行中的一个步骤或消息。
  ```json
  {
    // ... 事件数据
  }
  ```
