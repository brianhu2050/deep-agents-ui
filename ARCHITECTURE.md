```mermaid
sequenceDiagram
    participant User
    participant DeepAgentUI as Deep Agent UI (Frontend)
    participant LangGraphSDK as @langchain/langgraph-sdk
    participant LangGraphAPI as LangGraph API (Backend)

    User->>DeepAgentUI: 1. 输入消息并点击发送
    activate DeepAgentUI

    DeepAgentUI->>LangGraphSDK: 2. 调用 `stream.submit()` 方法
    activate LangGraphSDK

    LangGraphSDK->>LangGraphAPI: 3. 发送 HTTP POST 请求 (触发智能体运行)
    activate LangGraphAPI
    Note over LangGraphAPI: 智能体开始处理任务...
    LangGraphAPI-->>LangGraphSDK: 4. HTTP 响应 (200 OK)
    deactivate LangGraphAPI

    Note over LangGraphSDK: 此时，WebSocket 连接已建立

    LangGraphAPI-->>LangGraphSDK: 5. 通过 WebSocket 实时推送状态更新 (StateType)
    activate LangGraphAPI
    LangGraphSDK-->>DeepAgentUI: 6. `useStream` Hook 接收到新的状态
    deactivate LangGraphSDK

    DeepAgentUI->>DeepAgentUI: 7. 更新内部状态并重新渲染 UI
    deactivate DeepAgentUI

    loop 任务执行中
        LangGraphAPI-->>LangGraphSDK: 5.1. 持续推送状态更新...
        LangGraphSDK-->>DeepAgentUI: 6.1. UI 持续接收并渲染...
    end

    LangGraphAPI-->>LangGraphSDK: 8. 推送任务结束信号
    deactivate LangGraphAPI

    DeepAgentUI->>User: 9. 显示最终结果
```
