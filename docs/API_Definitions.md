# API 接口定义

## 1. 后端接口 (Backend Endpoints)

以下接口基于 LangGraph Cloud 标准 API，UI 通过 SDK 进行调用。

### 1.1 助理接口 (Assistants)

| 接口名称     | 方法 | 路径                         | 描述                               |
| :----------- | :--- | :--------------------------- | :--------------------------------- |
| 获取助理详情 | GET  | `/assistants/{assistant_id}` | 获取特定助理的配置和图定义         |
| 搜索助理     | POST | `/assistants/search`         | 根据 graph_id 或元数据搜索助理列表 |

### 1.2 线程接口 (Threads)

| 接口名称     | 方法  | 路径                         | 描述                                    |
| :----------- | :---- | :--------------------------- | :-------------------------------------- |
| 创建线程     | POST  | `/threads`                   | 初始化一个新的对话线程                  |
| 搜索线程     | POST  | `/threads/search`            | 分页查询历史线程，支持状态过滤          |
| 获取线程状态 | GET   | `/threads/{thread_id}/state` | 获取线程当前的 Checkpoint 状态          |
| 更新线程状态 | PATCH | `/threads/{thread_id}/state` | 修改线程状态中的变量（如 files, todos） |

### 1.3 运行接口 (Runs)

| 接口名称 | 方法 | 路径                                        | 描述                        |
| :------- | :--- | :------------------------------------------ | :-------------------------- |
| 流式运行 | POST | `/threads/{thread_id}/runs/stream`          | 启动智能体执行并获取 SSE 流 |
| 恢复运行 | POST | `/threads/{thread_id}/runs/{run_id}/resume` | 在中断点恢复执行            |
| 停止运行 | POST | `/threads/{thread_id}/runs/{run_id}/cancel` | 终止当前的运行任务          |

---

## 2. 数据结构定义 (Data Structures)

### 2.1 线程状态 (StateType)

这是存储在 LangGraph 节点中的核心数据结构。

```typescript
export type StateType = {
  messages: Message[]; // 消息历史
  todos: TodoItem[]; // 任务列表
  files: Record<string, string>; // 文件名与 Base64 内容/URL 的映射
  email?: {
    // 邮件处理相关状态
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any; // 动态 UI 组件定义
};
```

### 2.2 消息对象 (Message)

遵循 LangChain 标准消息格式。

```typescript
export interface Message {
  id: string;
  type: "human" | "ai" | "system" | "tool";
  content: string | any[];
  tool_calls?: ToolCall[];
  // ...
}
```

### 2.3 线程预览 (ThreadItem)

用于侧边栏显示的精简对象。

```typescript
export interface ThreadItem {
  id: string;
  updatedAt: Date;
  status: "idle" | "busy" | "interrupted" | "error";
  title: string;
  description: string;
  assistantId?: string;
}
```
