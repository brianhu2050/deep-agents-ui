```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Backend

    User->>UI: 输入消息
    UI->>Backend: stream.submit({ messages: [...] })
    Backend-->>UI: WebSocket Stream (messages, values, interrupt)
    UI-->>User: 显示消息和更新

    User->>UI: 上传文件
    UI->>Backend: client.threads.updateState(threadId, { values: { files: ... } })
    Backend-->>UI: WebSocket Stream (state update)
    UI-->>User: 显示文件已上传
```
