# 交互流程设计

本文档详细描述了 DeepAgent UI 与后端 API 之间的交互流程。

## 1. 系统初始化流程

当用户打开应用时，系统会进行配置加载和助手状态同步。

![Initialization Flow](init_flow.svg)

```mermaid
sequenceDiagram
    participant User as "用户"
    participant UI as "前端页面"
    participant LS as "LocalStorage"
    participant API as "LangGraph API"

    UI->>LS: "获取配置 (URL, AssistantID)"
    alt "配置不存在"
        UI->>User: "显示配置对话框"
        User->>UI: "输入配置并保存"
        UI->>LS: "持久化配置"
    end
    UI->>API: "GET /assistants/{id} (获取助手信息)"
    API-->>UI: "返回助手元数据"
    UI->>API: "POST /threads/search (获取历史线程)"
    API-->>UI: "返回线程列表"
    UI->>User: "渲染主界面"
```

## 2. 聊天流式交互流程

聊天是核心交互过程，涉及实时消息流和状态更新。

![Chat Flow](chat_flow.svg)

```mermaid
sequenceDiagram
    participant User as "用户"
    participant UI as "前端 (useStream)"
    participant API as "LangGraph API (Runs)"

    User->>UI: "输入消息并发送"
    UI->>UI: "乐观更新 UI (显示用户消息)"
    UI->>API: "POST /threads/{id}/runs/stream (启动运行)"
    loop "流式输出"
        API-->>UI: "发送消息块 (messages)"
        API-->>UI: "发送元数据 (metadata)"
        UI->>UI: "实时渲染增量内容"
    end
    API-->>UI: "发送最终状态 (values: todos, files)"
    UI->>UI: "同步侧边栏状态"
```

## 3. 中断与恢复流程 (Interrupt/Resume)

当 Agent 执行到需要人工审批或输入的节点时。

![Interrupt Flow](interrupt_flow.svg)

```mermaid
sequenceDiagram
    participant UI as "前端 (useStream)"
    participant API as "LangGraph API (Runs)"
    participant User as "用户"

    API-->>UI: "发送中断信号 (interrupt)"
    UI->>UI: "渲染审批界面/输入框"
    User->>UI: "做出决策 (Approve/Input)"
    UI->>API: "POST /threads/{id}/runs/resume (回复指令)"
    API-->>UI: "继续流式输出"
```

## 4. 状态同步流程 (文件管理)

用户修改状态（如手动编辑文件或任务）。

![State Sync Flow](state_sync_flow.svg)

```mermaid
sequenceDiagram
    participant User as "用户"
    participant UI as "前端"
    participant API as "LangGraph API (Threads)"

    User->>UI: "修改文件内容/任务"
    UI->>API: "PATCH /threads/{id}/state (更新 values)"
    API-->>UI: "确认状态更新"
    UI->>UI: "重新验证本地状态"
```
