# Deep Agent UI - 后端 API 参考

本文档提供了与 `deep-agent-ui` 前端交互的后端 API 的详细说明。后端应遵循 LangGraph API 规范。

## 认证

所有 API 请求都必须在 `X-Api-Key` HTTP 标头中包含一个有效的 API 密钥。

```
X-Api-Key: YOUR_API_KEY
```

## REST API

REST API 用于管理线程的生命周期和持久状态。

### 线程对象

线程对象表示一个对话。

```typescript
interface Thread {
  thread_id: string;      // 线程的唯一标识符
  status: 'human' | 'tool' | 'interrupt' | 'done'; // 线程的当前状态
  values: Record<string, any>; // 线程的任意状态
  updated_at: string;     // ISO 8601 格式的最后更新时间戳
  //... 其他与 langgraph-sdk 相关的字段
}
```

---

### 端点

#### `POST /threads`

创建一个新线程。

- **请求正文**: (可选) 初始线程状态。
- **响应**:
  - `200 OK`: 成功
  - **正文**: 新创建的 `Thread` 对象。

#### `GET /threads`

搜索并列出线程。

- **查询参数**:
  - `limit` (可选, `integer`, 默认: 20): 返回的线程数上限。
  - `offset` (可选, `integer`, 默认: 0): 用于分页的起始索引。
  - `sort_by` (可选, `string`, 默认: "updated_at"): 用于排序的字段。
  - `sort_order` (可选, `string`, 默认: "desc"): 排序顺序 (`"asc"` 或 `"desc"`)。
  - `status` (可选, `string`): 按线程状态筛选 (例如, `"interrupt"`)。
  - `metadata` (可选, `object`): 按元数据字段筛选 (例如, `{"assistant_id": "..."}`)。
- **响应**:
  - `200 OK`: 成功
  - **正文**: `Thread` 对象数组。

#### `PUT /threads/{thread_id}/state`

更新特定线程的状态。

- **路径参数**:
  - `thread_id` (`string`, **必需**): 目标线程的 ID。
- **请求正文**:
  - 包含要更新的状态值的对象。例如: `{"values": {"files": {"file1.txt": "content"}}}`。
- **响应**:
  - `200 OK`: 成功
  - **正文**: 更新后的线程状态。

---

## WebSocket API

WebSocket API 用于在单个线程内进行实时、双向的通信。它由 `@langchain/langgraph-sdk` 处理。

### 连接

客户端通过向服务器发起 WebSocket 连接来建立通信。URL 方案通常是 `wss://`。

### 消息 (客户端 -> 服务器)

#### `submit`

向聊天流发送输入或命令。

- **有效负载** (`object`):
  - `messages` (可选, `Message[]`): 要添加到线程中的消息数组。
  - `config` (可选, `object`): 用于此请求的特定配置。
  - `checkpoint` (可选, `object`): 从中恢复的检查点。
  - `interruptBefore` (可选, `string[]`): 在哪些节点之前中断。
  - `interruptAfter` (可选, `string[]`): 在哪些节点之后中断。
  - `command` (可选, `object`): 要执行的命令 (例如, `{"resume": ...}`, `{"goto": "__end__"}`)。

```typescript
interface Message {
  id: string;
  type: 'human' | 'ai' | 'tool';
  content: string | any[];
}
```

### 消息 (服务器 -> 客户端)

服务器通过 WebSocket 发送事件流，表示聊天状态的变化。

#### 流式事件

- **`messages`**: 当新消息可用时发送。
- **`values`**: 当线程的整体状态 (`todos`, `files`, `email`, 等) 更新时发送。
- **`interrupt`**: 当代理需要用户输入时 (例如，批准工具调用) 发送。
- **`error`**: 当发生错误时发送。
- **`finish`**: 当流完成时发送。
```