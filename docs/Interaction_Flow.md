# 交互流程设计

本节详细描述了 Deep Agent UI 与后端之间的关键交互流程。

## 1. 初始化流程

当应用启动时，前端会尝试连接后端并确认 Assistant 信息。

![初始化流程](init_flow.svg)

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as Frontend (React)
    participant SDK as LangGraph SDK
    participant BE as LangGraph Backend

    User->>UI: 打开应用
    UI->>UI: 从 localStorage 读取配置
    alt 配置不存在
        UI->>User: 显示配置对话框
        User->>UI: 输入 Deployment URL & API Key
        UI->>UI: 保存配置
    end
    UI->>SDK: 初始化 Client
    UI->>SDK: client.assistants.get(assistantId)
    SDK->>BE: GET /assistants/{assistantId}
    BE-->>SDK: 返回 Assistant 配置
    SDK-->>UI: 更新 Assistant 状态
```

## 2. 消息发送与流式响应流程

这是用户与智能体交互的核心流程，利用实时流来提升用户体验。

![消息发送与流式响应流程](chat_flow.svg)

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as Frontend (React)
    participant SDK as LangGraph SDK
    participant BE as LangGraph Backend

    User->>UI: 输入消息并发送
    UI->>SDK: stream.submit({messages: [...]})
    SDK->>BE: POST /threads/{tid}/runs/stream (WebSocket)
    BE-->>SDK: 发送消息片段 (metadata/values)
    loop 流式更新
        SDK-->>UI: 实时触发 onUpdate
        UI->>UI: 渲染新的消息片段或状态
    end
    BE-->>SDK: 发送 finish 信号
    SDK-->>UI: 触发 onFinish
    UI->>UI: 重新验证 Thread 列表 (刷新侧边栏)
```

## 3. 中断处理流程 (Interrupt & Resume)

当智能体需要人工确认（如调用敏感工具或需要补充信息）时，流程会进入中断状态。

![中断处理流程](interrupt_flow.svg)

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as Frontend (React)
    participant BE as LangGraph Backend

    BE-->>UI: 推送 interrupt 事件 (包含描述信息)
    UI->>UI: 识别中断状态，渲染交互界面
    User->>UI: 点击“确认”或输入补全信息
    UI->>BE: 调用 resumeInterrupt (command: {resume: value})
    BE->>BE: 继续执行后续流程节点
    BE-->>UI: 继续推送后续流式响应
```

## 4. 状态同步流程

前端可以通过手动更新 Thread 状态来干预智能体。

![状态同步流程](state_sync_flow.svg)

```mermaid
sequenceDiagram
    participant UI as Frontend (React)
    participant SDK as LangGraph SDK
    participant BE as LangGraph Backend

    UI->>SDK: client.threads.updateState(tid, {values: ...})
    SDK->>BE: PATCH /threads/{tid}/state
    BE-->>SDK: 状态更新确认
    Note over UI, BE: 常用于在侧边栏手动勾选 Todo 或上传文件映射
```
