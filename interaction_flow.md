
```mermaid
sequenceDiagram
    actor User
    participant Frontend as Deep Agent UI
    participant Backend as Backend API

    User->>Frontend: 打开应用
    Frontend->>Backend: [REST] GET /threads (useThreads)
    Backend-->>Frontend: 返回线程列表
    Frontend->>User: 显示线程列表

    User->>Frontend: 选择一个线程或开始新聊天
    Frontend->>Backend: [WebSocket] 建立连接 (useChat)
    Backend-->>Frontend: 连接已建立

    User->>Frontend: 输入并发送消息
    Frontend->>Backend: [WebSocket] stream.submit(message)
    Backend-->>Frontend: [WebSocket] 返回AI响应流
    Frontend->>User: 实时显示AI响应

    User->>Frontend: 结束聊天
    Frontend->>Backend: [WebSocket] stream.submit(command: "__end__")
    Frontend->>Backend: [REST] GET /threads (重新验证)
    Backend-->>Frontend: 返回更新后的线程列表
    Frontend->>User: 更新并显示线程列表
```
