# 架构设计文档

## 系统整体架构

系统由前端 React 应用和后端 LangGraph 部署组成。

![架构图](architecture.svg)

```mermaid
graph TD
    subgraph Frontend [前端 (Next.js)]
        UI[UI Components]
        Providers[Context Providers]
        Hooks[Custom Hooks]
        SDK[LangGraph SDK Client]
    end

    subgraph Backend [后端 (LangGraph API)]
        Gateway[API Gateway]
        Assistants[Assistants Service]
        Threads[Threads Service]
        Engine[LangGraph Engine]
        DB[(State Store / Checkpoints)]
    end

    UI --> Providers
    Providers --> Hooks
    Hooks --> SDK
    SDK -- REST/SSE --> Gateway
    Gateway --> Assistants
    Gateway --> Threads
    Gateway --> Engine
    Engine --> DB
```

## 技术栈

- **框架**: Next.js 15 (App Router)
- **语言**: TypeScript
- **样式**: Tailwind CSS + shadcn/ui
- **通信**: `@langchain/langgraph-sdk` (基于 Fetch 和 SSE)
- **状态管理**: React Context + SWR (用于线程列表分页) + nuqs (URL 状态)

## 数据流向

1. **配置流**: 用户输入配置 -> `localStorage` -> `ClientProvider` -> 实例化 SDK。
2. **对话流**: 用户输入 -> `useChat` -> `stream.submit` -> SDK 发起 SSE 请求 -> 接收 chunk 并更新 React 状态 -> UI 重新渲染。
3. **持久化**: 所有的对话状态都保存在后端的 Checkpoints 中，前端通过 `thread_id` 进行恢复。
