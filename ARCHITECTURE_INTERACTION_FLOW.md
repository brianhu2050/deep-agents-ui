```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant LangGraph SDK
    participant Backend API

    User->>Frontend UI: 1. 输入消息并发送
    Frontend UI->>LangGraph SDK: 2. 调用 stream.submit({ messages: [...] })
    LangGraph SDK->>Backend API: 3. 建立 WebSocket 连接 (携带 Assistant ID 和 Thread ID)
    activate Backend API
    Backend API-->>LangGraph SDK: 4. WebSocket 连接成功
    LangGraph SDK->>Backend API: 5. 发送消息流 (Stream)
    Backend API->>Backend API: 6. 处理业务逻辑 (LLM, Tools)
    Backend API-->>LangGraph SDK: 7. 返回实时消息块 (Stream Chunks)
    LangGraph SDK-->>Frontend UI: 8. 更新 UI (useStream hook)
    Frontend UI-->>User: 9. 实时显示助手响应

    alt 更新线程状态 (例如：上传文件)
        User->>Frontend UI: 10. 执行上传文件操作
        Frontend UI->>LangGraph SDK: 11. 调用 client.threads.updateState(threadId, { values: { files } })
        LangGraph SDK->>Backend API: 12. 发送 REST API 请求 (PUT /threads/{threadId}/state)
        activate Backend API
        Backend API->>Backend API: 13. 更新线程状态
        Backend API-->>LangGraph SDK: 14. 返回成功响应 (200 OK)
        deactivate Backend API
        LangGraph SDK-->>Frontend UI: 15. Promise 解析成功
        Frontend UI-->>User: 16. 显示操作成功提示
    end

    alt 获取历史线程
        User->>Frontend UI: 17. 访问或刷新页面
        Frontend UI->>LangGraph SDK: 18. 调用 client.threads.list()
        LangGraph SDK->>Backend API: 19. 发送 REST API 请求 (GET /threads)
        activate Backend API
        Backend API-->>LangGraph SDK: 20. 返回线程列表
        deactivate Backend API
        LangGraph SDK-->>Frontend UI: 21. 返回线程数据
        Frontend UI-->>User: 22. 显示历史对话列表
    end

```
