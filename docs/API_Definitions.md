# DeepAgent UI 后端 API 接口定义

本文档列出了 DeepAgent UI 使用的主要后端 API 接口及其数据结构。

## 1. 助手接口 (Assistants)

### 1.1 获取助手详情

- **路径**: `GET /assistants/{assistant_id}`
- **描述**: 获取指定助手的配置和元数据。

### 1.2 搜索助手

- **路径**: `POST /assistants/search`
- **请求体**:
  ```json
  {
    "graph_id": "string",
    "limit": 100
  }
  ```
- **描述**: 根据图 ID 搜索相关的助手实例。

## 2. 线程接口 (Threads)

### 2.1 搜索线程

- **路径**: `POST /threads/search`
- **请求体**:
  ```json
  {
    "limit": 20,
    "offset": 0,
    "sort_by": "updated_at",
    "sort_order": "desc",
    "status": "string",
    "metadata": { "assistant_id": "uuid" }
  }
  ```
- **描述**: 分页获取用户的对话历史。

### 2.2 更新线程状态

- **路径**: `POST /threads/{thread_id}/state`
- **请求体**:
  ```json
  {
    "values": {
      "files": { "filename": "content" }
    }
  }
  ```
- **描述**: 手动更新线程中的状态变量。

## 3. 运行接口 (Runs)

### 3.1 流式运行 (Stream Runs)

- **路径**: `POST /threads/{thread_id}/runs/stream`
- **主要参数**:
  ```json
  {
    "assistant_id": "uuid",
    "input": { "messages": [...] },
    "stream_mode": ["messages", "values", "updates"],
    "interrupt_before": ["tools"],
    "config": { "recursion_limit": 100 }
  }
  ```
- **描述**: 启动代理执行并获取实时流输出。

### 3.2 提交命令 (Submit Command)

- **描述**: 用于处理中断（Interrupt）后的操作。
- **Resume**: `POST /threads/{thread_id}/runs` 携带 `command: { resume: value }`
- **Goto**: `POST /threads/{thread_id}/runs` 携带 `command: { goto: "node_name" }`

## 4. 数据结构定义

### 4.1 StateType (线程状态)

```typescript
{
  messages: Message[];    // 消息列表
  todos: TodoItem[];      // 待办任务列表
  files: Record<string, string>; // 文件名 -> 内容映射
  email?: {               // 邮件上下文
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any;               // 动态 UI 配置
}
```

### 4.2 TodoItem

```typescript
{
  id: string;
  content: string;
  status: "pending" | "in_progress" | "completed";
}
```

### 4.3 Message

```typescript
{
  id: string;
  type: "human" | "ai" | "tool";
  content: string | object[];
  additional_kwargs?: object;
  tool_calls?: ToolCall[];
  tool_call_id?: string;
}
```
