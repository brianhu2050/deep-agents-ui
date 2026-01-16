# API 和 UI 数据模型定义

本文档提供了 `deep-agent-ui` 应用程序中使用的核心数据结构的 TypeScript 定义。

## 通用数据模型

这些类型在前端和后端之间共享。

```typescript
/**
 * 表示聊天流中的单个消息。
 */
export interface Message {
  id: string;
  type: 'human' | 'ai' | 'tool';
  content: string | any[];
}

/**
 * 表示单个待办事项。
 */
export interface TodoItem {
  id: string;
  text: string;
  completed: boolean;
}
```

## 后端 API 数据模型 (LangGraph SDK)

这些类型由 LangGraph SDK 和后端 API 定义。

```typescript
/**
 * 表示一个对话线程。
 */
export interface Thread {
  thread_id: string;
  status: 'human' | 'tool' | 'interrupt' | 'done';
  values: Record<string, any>;
  updated_at: string;
  // ... 其他与 langgraph-sdk 相关的字段
}

/**
 * 表示一个可用的助手。
 */
export interface Assistant {
  assistant_id: string;
  name: string;
  config: Record<string, any>;
  // ... 其他与 langgraph-sdk 相关的字段
}

/**
 * 表示执行流中的一个检查点。
 */
export interface Checkpoint {
  // ... langgraph-sdk 检查点字段
}
```

## 前端 UI 数据模型

这些类型专门用于前端 UI。

```typescript
/**
 * 表示 useChat 钩子返回的状态。
 */
export type StateType = {
  messages: Message[];
  todos: TodoItem[];
  files: Record<string, string>;
  email?: {
    id?: string;
    subject?: string;
    page_content?: string;
  };
  ui?: any; // 用于动态 UI 组件
};

/**
 * 表示在线程列表中显示的项目。
 */
export interface ThreadItem {
  id: string;
  updatedAt: Date;
  status: Thread['status'];
  title: string;
  description: string;
  assistantId?: string;
}
```
```