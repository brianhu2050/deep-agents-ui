# API 端点定义

本文档详细定义了 Deep Agent UI 所使用的后端 API 端点。这些定义是基于对前端代码库的分析得出的。

## 线程 (Threads) API

### 搜索线程

- **端点**: `/threads/search`
- **方法**: `POST`
- **描述**: 此端点用于根据特定条件搜索和检索对话线程列表。它支持分页和元数据过滤。

#### 请求体

```json
{
  "limit": 20,
  "offset": 0,
  "sort_by": "updated_at",
  "sort_order": "desc",
  "status": "active",
  "metadata": {
    "assistant_id": "your-assistant-id"
  }
}
```

- `limit` (整数, 可选): 返回的线程数量上限，默认为 20。
- `offset` (整数, 可选): 用于分页的偏移量，默认为 0。
- `sort_by` (字符串, 可选): 排序字段，默认为 `"updated_at"`。
- `sort_order` (字符串, 可选): 排序顺序 (`"asc"` 或 `"desc"`), 默认为 `"desc"`。
- `status` (字符串, 可选): 根据线程状态进行过滤 (例如, `"active"`, `"completed"`)。
- `metadata` (对象, 可选): 根据元数据字段进行过滤。

#### 响应体 (成功)

```json
[
  {
    "thread_id": "uuid-string-1",
    "status": "active",
    "updated_at": "2023-10-01T12:00:00Z",
    "values": {
      "messages": [
        {
          "type": "human",
          "content": "你好，世界！"
        },
        {
          "type": "ai",
          "content": "你好！有什么可以帮你的吗？"
        }
      ]
    },
    "metadata": {
      "assistant_id": "your-assistant-id"
    }
  },
  {
    "thread_id": "uuid-string-2",
    "status": "completed",
    "updated_at": "2023-09-30T18:30:00Z",
    "values": {
      "messages": [
        {
          "type": "human",
          "content": "之前的对话。"
        }
      ]
    },
    "metadata": {
      "assistant_id": "your-assistant-id"
    }
  }
]
```

- `thread_id` (字符串): 线程的唯一标识符。
- `status` (字符串): 线程的当前状态。
- `updated_at` (字符串, ISO 8601): 线程最后更新的时间戳。
- `values` (对象): 包含线程状态的任意数据，通常包括消息历史。
- `metadata` (对象): 与线程关联的元数据。

---

## WebSocket API

WebSocket 连接用于实时聊天功能，其交互不遵循传统的请求-响应模式。连接建立后，客户端和服务器通过 JSON 对象流进行通信。底层的 API 由 `@langchain/langgraph-sdk` 管理。
