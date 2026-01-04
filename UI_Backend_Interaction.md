# UI 与后端 API 交互图

本图表展示了 `deep-agent-ui` 前端与后端 LangGraph API 之间的主要交互流程。

```mermaid
sequenceDiagram
    participant User as 用户
    participant FrontendUI as 前端 UI
    participant BackendAPI as 后端 API (LangGraph)

    User->>FrontendUI: 输入并发送消息
    activate FrontendUI
    FrontendUI->>BackendAPI: 通过 WebSocket 发送 stream.submit({ messages: [...] })
    activate BackendAPI
    BackendAPI-->>FrontendUI: 流式传输中间步骤（如工具调用）
    FrontendUI-->>User: 显示中间步骤
    BackendAPI-->>FrontendUI: 流式传输最终消息
    deactivate BackendAPI
    FrontendUI->>User: 显示最终消息
    deactivate FrontendUI

    User->>FrontendUI: 选择一个对话线程
    activate FrontendUI
    FrontendUI->>BackendAPI: 使用 thread_id 重新连接 WebSocket
    activate BackendAPI
    BackendAPI-->>FrontendUI: 流式传输该线程的历史消息
    deactivate BackendAPI
    FrontendUI->>User: 显示线程历史记录
    deactivate FrontendUI

    User->>FrontendUI: 配置设置 (deploymentUrl, assistantId)
    activate FrontendUI
    FrontendUI->>FrontendUI: 将配置保存到 localStorage
    FrontendUI->>BackendAPI: 通过 REST 调用 client.assistants.get(assistantId)
    activate BackendAPI
    BackendAPI-->>FrontendUI: 返回助手详情
    deactivate BackendAPI
    FrontendUI->>User: 显示助手信息
    deactivate FrontendUI
```
