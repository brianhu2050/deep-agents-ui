# Deep Agent UI 后端 API 定义

## 概述

本篇文档定义了 `deep-agent-ui` 前端所依赖的后端API接口。这些接口是根据 `@langchain/langgraph-sdk` 的行为推断出来的。

---

## 认证

所有API请求都必须在HTTP头部包含一个API密钥，以进行认证。

- **Header**: `X-Api-Key: <YOUR_API_KEY>`

---

## WebSocket API

### 终端

`ws://<deploymentUrl>/`

### 描述

此WebSocket终端用于实时聊天功能。连接建立后，客户端和服务器可以通过JSON格式的消息进行双向通信。

### 消息格式

- **客户端到服务器 (发送消息)**:
  ```json
  {
    "type": "submit",
    "payload": {
      "messages": [
        {
          "id": "uuid",
          "type": "human",
          "content": "用户输入的消息"
        }
      ]
    },
    "config": {
      "recursion_limit": 100
    }
  }
  ```

- **服务器到客户端 (数据流)**:
  服务器将实时返回一系列JSON对象，这些对象代表了AI的思考过程，包括：
  - AI生成的消息
  - 工具调用与返回结果
  - 状态更新

---

## RESTful API

### 1. 检索对话线程

- **HTTP方法**: `GET`
- **路径**: `/threads/search`
- **查询参数**:
  - `limit` (可选): 每页返回的线程数 (e.g., `20`)
  - `offset` (可选): 分页偏移量 (e.g., `0`)
  - `status` (可选): 按状态筛选线程 (e.g., `active`, `completed`)
  - `sort_by` (可选): 排序字段 (e.g., `updated_at`)
  - `sort_order` (可选): 排序顺序 (e.g., `desc`)
  - `metadata` (可选): 按元数据进行筛选 (e.g., `{"assistant_id": "your-assistant-id"}`)
- **成功响应 (200 OK)**:
  ```json
  [
    {
      "thread_id": "uuid",
      "updated_at": "timestamp",
      "status": "active",
      "values": {
        "messages": [
          { "type": "human", "content": "..." },
          { "type": "ai", "content": "..." }
        ]
      }
    }
  ]
  ```

### 2. 更新线程状态

- **HTTP方法**: `POST`
- **路径**: `/threads/<thread_id>/state`
- **请求体**:
  ```json
  {
    "values": {
      "files": {
        "filename.txt": "文件内容"
      }
    }
  }
  ```
- **成功响应 (200 OK)**:
  ```json
  {
    "status": "success"
  }
  ```
