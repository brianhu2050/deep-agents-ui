# UI 与 API 交互图

下图描绘了 `deep-agent-ui` 前端、`@langchain/langgraph-sdk` 以及后端服务之间的交互流程。

```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant LangGraph SDK
    participant Backend API

    User->>Frontend UI: 输入消息
    Frontend UI->>LangGraph SDK: 调用 `sendMessage` 函数，并传入消息内容
    LangGraph SDK->>Backend API: 通过WebSocket发送消息
    Backend API-->>LangGraph SDK: 通过WebSocket推送状态更新 (例如：messages, todos)
    LangGraph SDK-->>Frontend UI: 更新React状态
    Frontend UI-->>User: 显示新消息和更新后的UI组件
```
