```mermaid
sequenceDiagram
    participant User
    participant UI (Frontend)
    participant SDK (@langchain/langgraph-sdk)
    participant Backend (LangGraph Server)

    User->>UI: 提供 Deployment URL 和 Assistant ID
    UI->>SDK: 初始化 Client (deploymentUrl, apiKey)
    SDK->>Backend: REST: GET /assistants/{assistant_id} 或 /assistants/?graph_id={graph_id}
    Backend-->>SDK: 返回 Assistant 信息
    SDK-->>UI: 提供 Assistant 信息
    UI-->>User: 显示聊天界面

    User->>UI: 输入并发送消息
    UI->>SDK: 调用 stream.submit({ messages: [...] })
    SDK->>Backend: WebSocket: 发送消息和当前状态
    Backend->>Backend: LangGraph Agent 处理消息
    Backend-->>SDK: WebSocket: 流式传输状态更新 (新消息, UI变更等)
    SDK-->>UI: 接收实时更新
    UI-->>User: 实时显示AI响应和UI变化

    %% 独立的线程状态更新流程
    User->>UI: (例如) 更新一个文件
    UI->>SDK: 调用 client.threads.updateState(threadId, { values: { files: ... } })
    SDK->>Backend: REST: PUT /threads/{thread_id}/state
    Backend-->>SDK: 确认状态更新
    SDK-->>UI: 返回确认信息
    UI-->>User: 显示更新成功
```
