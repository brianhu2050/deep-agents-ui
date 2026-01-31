# UI 与后端交互架构

本文档描述了 DeepAgent UI 与后端 LangGraph Server 之间的交互形态。

## 1. 交互形态图

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as 前端页面 (React)
    participant SDK as LangGraph SDK
    participant Server as LangGraph Server

    User->>UI: 输入消息并发送
    UI->>SDK: 调用 stream.submit({messages})
    SDK->>Server: POST /assistants/{id}/runs/stream (SSE)

    loop 流式响应
        Server-->>SDK: 发送消息块/状态更新 (Events)
        SDK-->>UI: 更新流状态 (stream.values/messages)
        UI-->>User: 实时展示消息内容
    end

    Note over UI, Server: 人为介入 (Interrupt)
    Server-->>SDK: 返回中断状态 (Interrupt)
    SDK-->>UI: 触发 interrupt UI
    UI-->>User: 显示工具调用审批界面
    User->>UI: 点击“批准”
    UI->>SDK: 调用 stream.submit(null, {command: {resume: true}})
    SDK->>Server: 恢复运行
    Server-->>User: 继续执行并返回结果
```

## 2. 数据交互形态说明

### 2.1 实时流 (Streaming)

前端使用 `useStream` 钩子维持一个与后端的长连接。当后端执行图节点时，会将产生的消息内容和状态变更通过 Server-Sent Events (SSE) 协议实时推送到前端。这种形态保证了用户能立即看到智能体的思考过程和中间结果。

### 2.2 状态同步 (State Synchronization)

- **内部状态**: 由 `useStream` 自动管理的消息列表和状态值。
- **外部同步**: 对于文件列表、Todo 任务等特定状态，前端会根据流返回的 `values` 更新侧边栏显示。
- **手动更新**: 当用户手动修改某些状态（如上传文件）时，会通过 `client.threads.updateState` 进行异步更新。

### 2.3 线程管理 (Thread Management)

UI 采用典型的列表-详情模式。

- **列表侧**: 使用 SWR 轮询或按需触发 `client.threads.search` 获取线程概要。
- **详情侧**: 切换线程时，`useStream` 会根据新的 `threadId` 重新建立连接并获取历史检查点。
