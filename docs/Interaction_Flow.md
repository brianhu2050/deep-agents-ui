# 交互流程文档

## 1. 系统初始化流程

当用户打开应用时，系统会加载配置并初始化连接。

![初始化流程](init_flow.svg)

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as 前端页面
    participant Config as 配置管理器
    participant API as 后端 API

    User->>UI: 打开页面
    UI->>Config: 获取 localStorage 配置
    alt 配置不存在
        UI->>User: 显示配置对话框
        User->>UI: 输入 Deployment URL & Assistant ID
        UI->>Config: 保存配置
    end
    UI->>API: GET /assistants/{id} (校验连接)
    API-->>UI: 返回助手详情
    UI->>UI: 初始化 ClientProvider
```

## 2. 消息发送与流式交互

核心的对话交互逻辑。

![聊天交互流程](chat_flow.svg)

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as ChatInterface
    participant SDK as useStream (SDK)
    participant API as 后端 API (SSE)

    User->>UI: 输入消息并发送
    UI->>SDK: stream.submit({messages})
    SDK->>API: POST /threads/{id}/runs/stream
    loop SSE 流
        API-->>SDK: 发送事件 (values, messages, metadata)
        SDK-->>UI: 更新本地状态 (state, messages)
        UI-->>User: 实时渲染消息与任务进度
    end
    API-->>SDK: stream_end
    SDK-->>UI: 触发 onFinish (刷新历史列表)
```

## 3. 中断处理流程 (Interrupts)

当 Agent 需要人类确认或输入时。

![中断处理流程](interrupt_flow.svg)

```mermaid
sequenceDiagram
    participant API as 后端 API
    participant SDK as useStream
    participant UI as ToolApproval
    participant User as 用户

    API-->>SDK: 发送 interrupt 事件
    SDK-->>UI: 更新 interrupt 状态
    UI-->>User: 显示审批按钮/表单
    User->>UI: 点击确认/提交数据
    UI->>SDK: resumeInterrupt(value)
    SDK->>API: POST /threads/{id}/runs/stream (command: {resume: value})
    API-->>SDK: 继续执行...
```

## 4. 状态同步流程 (Files/State)

手动修改状态（如文件内容）。

![状态同步流程](state_sync_flow.svg)

```mermaid
sequenceDiagram
    participant UI as FileView
    participant Client as SDK Client
    participant API as 后端 API

    UI->>UI: 修改文件内容
    UI->>Client: threads.updateState(threadId, {values: {files}})
    Client->>API: PATCH /threads/{id}/state
    API-->>Client: 200 OK
    Note over UI, API: 后续 Run 会使用更新后的状态
```
