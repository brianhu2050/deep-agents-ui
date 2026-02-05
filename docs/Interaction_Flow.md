# 交互流程设计

本文档详细描述了 DeepAgent UI 与后端 API 之间的关键交互流程。

## 1. 初始化流程 (Initialization)

当用户打开应用时，系统会执行配置加载和助理获取流程。

```mermaid
sequenceDiagram
    participant UI as DeepAgent UI
    participant Local as LocalStorage
    participant API as LangGraph API

    UI->>Local: 读取配置 (deploymentUrl, assistantId)
    alt 无配置
        UI->>UI: 显示配置对话框
        UI->>Local: 保存用户输入配置
    end
    UI->>API: GET /assistants/{assistantId}
    API-->>UI: 返回助理配置信息
    UI->>API: POST /threads/search (获取历史列表)
    API-->>UI: 返回线程列表
    UI->>UI: 初始化完成，渲染界面
```

## 2. 消息发送与流式响应 (Chat Streaming)

用户发送消息后，UI 与后端建立流式连接。

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as DeepAgent UI
    participant API as LangGraph API

    User->>UI: 输入消息并发送
    UI->>UI: 乐观更新 (Optimistic UI)
    UI->>API: POST /threads/{id}/runs/stream
    loop 流式反馈
        API-->>UI: 推送消息内容块 (Chunks)
        UI->>UI: 实时渲染消息
        API-->>UI: 推送内部状态更新 (StateType)
        UI->>UI: 更新侧边栏 (任务/文件)
    end
    API-->>UI: 运行完成 (End)
    UI->>API: POST /threads/search (刷新列表预览)
```

## 3. 中断与人工介入 (Interrupts & Human-in-the-loop)

当智能体执行敏感操作（如调用特定工具）时，会触发中断等待人工审批。

```mermaid
sequenceDiagram
    participant UI as DeepAgent UI
    participant API as LangGraph API
    participant User as 用户

    API-->>UI: 推送中断信号 (Interrupt: "approval_required")
    UI->>UI: 显示审批对话框 (Approve/Reject)
    User->>UI: 点击 "批准"
    UI->>API: POST /threads/{id}/runs/{runId}/resume (带有 resume 信号)
    API-->>UI: 继续执行并流式输出结果
```

## 4. 状态同步 (State Sync)

UI 可以直接修改线程状态，例如上传文件或修改待办事项。

```mermaid
sequenceDiagram
    participant UI as DeepAgent UI
    participant API as LangGraph API

    UI->>UI: 用户修改任务列表/上传文件
    UI->>API: PATCH /threads/{id}/state (更新 values.files/values.todos)
    API-->>UI: 状态更新成功
    UI->>API: POST /threads/{id}/runs/stream (触发智能体感知新状态)
```
