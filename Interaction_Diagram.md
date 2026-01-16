# UI-后端交互图

下图说明了 `deep-agent-ui` 前端与其 LangGraph 后端 API 之间的典型交互序列。

```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant Backend API (REST)
    participant Backend API (WebSocket)

    User->>Frontend UI: 输入消息并点击发送

    Frontend UI->>Backend API (WebSocket): stream.submit({ messages: [...] })
    note right of Frontend UI: 通过 WebSocket 发送新消息

    Backend API (WebSocket)-->>Frontend UI: stream(messages, values, ...)
    note left of Backend API (WebSocket): 流式响应 - 消息更新

    loop 代理执行
        Backend API (WebSocket)-->>Frontend UI: stream(values, ...)
        note left of Backend API (WebSocket): 状态更新 (例如, todos, files)
    end

    alt 需要工具批准
        Backend API (WebSocket)-->>Frontend UI: stream(interrupt)
        note left of Backend API (WebSocket): 发送中断信号
        Frontend UI->>User: 显示工具批准请求
        User->>Frontend UI: 批准/拒绝工具
        Frontend UI->>Backend API (WebSocket): stream.submit(null, { command: { resume: ... } })
        note right of Frontend UI: 恢复执行
    end

    Backend API (WebSocket)-->>Frontend UI: stream(finish)
    note left of Backend API (WebSocket): 流结束

    Frontend UI->>Backend API (REST): GET /threads
    note right of Frontend UI: 获取更新的线程列表 (重新验证)
    Backend API (REST)-->>Frontend UI: [Thread, ...]
```
```