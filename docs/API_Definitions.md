# API 接口定义

本文档详述了 Deep Agent UI 与 LangGraph 后端通信所涉及的所有核心 API 接口定义。

## 1. Assistants (助手管理)

### 获取单个助手信息

- **Endpoint**: `GET /assistants/{assistant_id}`
- **说明**: 获取助手的元数据、默认配置信息以及所关联的图（Graph）定义。
- **UI 使用点**: 页面初始化时，验证用户配置的 `assistant_id` 是否有效并拉取其基本信息。

### 搜索助手

- **Endpoint**: `POST /assistants/search`
- **Payload**:
  ```json
  {
    "graph_id": "string",
    "limit": 100
  }
  ```
- **UI 使用点**: 当用户在配置中仅提供 Graph ID 时，UI 会搜索该图下由系统创建的默认助手。

## 2. Threads (会话线程管理)

### 搜索线程列表

- **Endpoint**: `POST /threads/search`
- **Payload**:
  ```json
  {
    "limit": 20,
    "offset": 0,
    "status": "idle | busy | interrupted | error",
    "metadata": { "assistant_id": "string" },
    "sort_by": "updated_at",
    "sort_order": "desc"
  }
  ```
- **UI 使用点**: 左侧历史记录面板的分页加载。

### 更新线程状态

- **Endpoint**: `PATCH /threads/{thread_id}`
- **Payload**:
  ```json
  {
    "values": {
      "files": "Record<string, string>",
      "todos": "TodoItem[]"
    }
  }
  ```
- **UI 使用点**: 手动同步文件映射或更新待办事项状态。

## 3. Runs (执行任务管理)

### 流式运行接口

- **Endpoint**: `POST /threads/{thread_id}/runs/stream`
- **协议**: 支持 WebSocket (推荐) 或 SSE。
- **核心 Payload 参数**:
  ```json
  {
    "assistant_id": "string",
    "input": { "messages": "Message[]" },
    "stream_mode": ["metadata", "values", "messages"],
    "interrupt_before": ["tools"],
    "config": { "recursion_limit": 100 }
  }
  ```
- **UI 使用点**: 发送消息时触发实时对话流。

### 恢复/继续运行

- **Endpoint**: `POST /threads/{thread_id}/runs/{run_id}/resume`
- **说明**: 用于向处于中断状态的运行发送信号。
- **Payload**:
  ```json
  {
    "command": {
      "resume": "any",
      "goto": "string"
    }
  }
  ```
- **UI 使用点**: 处理中断（Interrupt）逻辑，如确认工具调用或提交表单。

## 4. UI 状态定义 (State Schema)

前端通过以下 TypeScript 类型定义与 API 返回的 `values` 字段进行映射：

```typescript
export type StateType = {
  messages: Message[]; // 消息列表
  todos: TodoItem[]; // 待办事项
  files: Record<string, string>; // 文件路径映射
  email?: {
    // 邮件数据 (特定 Agent 使用)
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any; // 动态 UI 元数据
};
```
