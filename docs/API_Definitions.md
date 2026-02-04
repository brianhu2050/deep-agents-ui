# API 接口定义

本文档定义了 DeepAgent UI 与后端交互的具体 API 接口和数据结构。

## 1. 核心数据结构

### 1.1 Assistant (助手)

描述 Agent 的基本信息和配置。
| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| assistant_id | string | 唯一标识符 |
| graph_id | string | 对应的图定义 ID |
| config | object | 运行配置（如 recursion_limit） |
| metadata | object | 扩展元数据 |

### 1.2 Thread (线程)

描述对话会话的状态。
| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| thread_id | string | 唯一标识符 |
| values | StateType | 线程的当前状态值 |
| status | string | 状态 (idle, busy, interrupted) |
| updated_at | string | 最后更新时间 (ISO 8601) |

### 1.3 StateType (状态类型)

存储在 `thread.values` 中的业务逻辑状态。

```typescript
{
  messages: Message[];    // 消息列表
  todos: TodoItem[];      // 待办任务列表
  files: Record<string, string>; // 文件名到内容的映射
  email?: {               // 可选邮件状态
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any;               // UI 特有的控制状态
}
```

## 2. API 接口详解

### 2.1 助手管理 (Assistants)

- **获取助手详情**
  - `GET /assistants/{assistant_id}`
  - 返回单一助手对象。
- **搜索助手**
  - `POST /assistants/search`
  - 用于根据 `graph_id` 查找默认助手。

### 2.2 线程管理 (Threads)

- **搜索线程**
  - `POST /threads/search`
  - 负载：`{ limit, offset, metadata: { assistant_id } }`
  - 返回线程列表，用于 UI 侧边栏显示。
- **更新线程状态**
  - `PATCH /threads/{thread_id}/state`
  - 用于直接修改图状态（如同步文件变更）。

### 2.3 运行管理 (Runs)

- **流式启动运行**
  - `POST /threads/{thread_id}/runs/stream`
  - 用于发送新消息并获取 Agent 的实时反馈。
- **恢复运行**
  - `POST /threads/{thread_id}/runs/resume`
  - 当状态为 `interrupted` 时，提交人工指令以继续执行。

## 3. 消息格式 (Message)

采用 LangChain 标准消息格式：
| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| id | string | 消息 ID |
| type | string | 消息类型 (human, ai, tool, system) |
| content | string \| object[] | 消息内容 |
| additional_kwargs | object | 包含 tool_calls 等额外信息 |
