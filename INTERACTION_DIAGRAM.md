```mermaid
sequenceDiagram
    participant User as 用户
    participant FrontendUI as 前端 UI
    participant BackendAPI as 后端 API (LangGraph)
    box "Backend"
        participant WebSocket
        participant REST_API as REST API
    end

    User->>FrontendUI: 打开应用或刷新页面
    FrontendUI->>REST_API: GET /threads (请求历史对话列表)
    activate REST_API
    REST_API-->>FrontendUI: 返回对话列表 (JSON)
    deactivate REST_API
    FrontendUI->>User: 显示历史对话列表

    User->>FrontendUI: 输入消息并发送
    FrontendUI->>WebSocket: 建立 WebSocket 连接
    activate WebSocket
    FrontendUI->>WebSocket: stream.submit({ messages: [...] })
    WebSocket->>BackendAPI: 处理消息
    activate BackendAPI
    BackendAPI-->>WebSocket: 实时返回 AI 响应 (stream)
    deactivate BackendAPI
    WebSocket-->>FrontendUI: 接收实时消息
    FrontendUI->>User: 实时显示 AI 响应

    FrontendUI->>REST_API: GET /threads (重新验证，更新列表)
    activate REST_API
    REST_API-->>FrontendUI: 返回更新后的对话列表
    deactivate REST_API
    FrontendUI->>User: 更新对话列表显示
    deactivate WebSocket
```
