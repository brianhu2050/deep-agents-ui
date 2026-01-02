```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant Backend API
    participant LangGraph Agent

    User->>Frontend UI: 打开应用
    activate Frontend UI
    Frontend UI->>Backend API: [REST] GET /threads (获取线程列表)
    activate Backend API
    Backend API-->>Frontend UI: 返回线程列表
    deactivate Backend API
    Frontend UI->>User: 显示历史会话列表

    User->>Frontend UI: 发起新聊天或选择旧会话
    Frontend UI->>Backend API: [WebSocket] 建立连接 (携带 assistant_id, thread_id)
    activate Backend API
    Backend API->>LangGraph Agent: 初始化 Agent (状态)
    activate LangGraph Agent
    Backend API-->>Frontend UI: 连接已建立
    deactivate Backend API

    User->>Frontend UI: 输入并发送消息
    Frontend UI->>Backend API: [WebSocket] submit (新消息)
    activate Backend API
    Backend API->>LangGraph Agent: 执行 (传入新消息)
    Note over LangGraph Agent: Agent 开始处理...<br/>(调用工具、生成回复等)

    loop 实时流式更新
        LangGraph Agent-->>Backend API: 返回中间状态/数据块 (chunk)
        Backend API-->>Frontend UI: [WebSocket] stream (数据块)
        Frontend UI->>Frontend UI: 更新UI (显示新消息、工具调用等)
    end

    alt 需要用户输入 (Interrupt)
        LangGraph Agent->>Backend API: 发送 interrupt 信号
        Backend API->>Frontend UI: [WebSocket] interrupt (等待用户操作)
        Frontend UI->>User: 显示工具批准请求
        User->>Frontend UI: 批准或拒绝
        Frontend UI->>Backend API: [WebSocket] resume (用户决定)
        Backend API->>LangGraph Agent: 继续执行
    end

    LangGraph Agent-->>Backend API: 返回最终结果
    deactivate LangGraph Agent
    Backend API-->>Frontend UI: [WebSocket] stream (最终消息)

    Backend API-->>Frontend UI: [WebSocket] finish (执行完成)
    deactivate Backend API
    Frontend UI->>User: 显示完整对话
    deactivate Frontend UI

    User->>Frontend UI: 上传文件
    activate Frontend UI
    Frontend UI->>Backend API: [REST] PUT /threads/{id}/state (更新文件状态)
    activate Backend API
    Backend API-->>Frontend UI: 确认状态更新
    deactivate Backend API
    deactivate Frontend UI

```
