# API 接口定义文档

## 1. 助手接口 (Assistants)

### 获取助手详情

- **接口**: `GET /assistants/{assistant_id}`
- **描述**: 获取指定助手的配置信息。

### 搜索助手

- **接口**: `POST /assistants/search`
- **描述**: 根据 graph_id 搜索默认助手。

## 2. 线程接口 (Threads)

### 搜索线程

- **接口**: `POST /threads/search`
- **描述**: 分页获取当前助手的历史对话列表。
- **参数**:
  - `limit`: 每页数量
  - `offset`: 偏移量
  - `metadata`: 过滤元数据（如 `assistant_id`）

### 更新线程状态

- **接口**: `PATCH /threads/{thread_id}/state`
- **描述**: 修改线程的状态数据，如手动更新 `files` 字段。

## 3. 运行与流式接口 (Runs)

### 创建流式运行

- **接口**: `POST /threads/{thread_id}/runs/stream` (由 SDK `useStream` 封装)
- **描述**: 发送消息并启动 Agent 执行流。
- **输入**:
  - `input`: 包含消息列表的对象
  - `assistant_id`: 目标助手 ID
  - `interrupt_before/after`: 中断设置
- **响应**: SSE (Server-Sent Events) 流，包含 `metadata`, `values`, `messages`, `tasks` 等事件。

## 4. 数据模型 (UI 侧定义)

### ThreadItem

```typescript
interface ThreadItem {
  id: string;
  updatedAt: Date;
  status: string;
  title: string;
  description: string;
}
```

### StateType (LangGraph State)

```typescript
export type StateType = {
  messages: Message[];
  todos: TodoItem[];
  files: Record<string, string>;
  email?: { ... };
  ui?: any;
};
```
