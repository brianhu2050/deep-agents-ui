```mermaid
sequenceDiagram
    participant User
    participant FrontendUI as 前端 UI
    participant LangGraphSDK as @langchain/langgraph-sdk
    participant BackendAPI as 后端 API

    User->>FrontendUI: 输入消息并发送
    FrontendUI->>LangGraphSDK: 调用 useStream().submit(newMessage)
    LangGraphSDK->>BackendAPI: 通过 WebSocket 发送消息
    BackendAPI-->>LangGraphSDK: 实时返回数据流 (AI消息, 工具调用等)
    LangGraphSDK-->>FrontendUI: 更新UI状态
    FrontendUI-->>User: 显示新消息

    alt 获取历史记录
        FrontendUI->>LangGraphSDK: 调用 useThreads() 钩子
        LangGraphSDK->>BackendAPI: 发送 GET 请求到 /threads/search
        BackendAPI-->>LangGraphSDK: 返回对话线程列表
        LangGraphSDK-->>FrontendUI: 提供线程数据
        FrontendUI-->>User: 展示历史对话列表
    end
```
