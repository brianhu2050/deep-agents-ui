```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant WebSocket API
    participant RESTful API
    participant Backend

    User->>Frontend UI: 1.输入消息并发送
    Frontend UI->>WebSocket API: 2. stream.submit(newMessage)
    note right of Frontend UI: (乐观更新，立刻显示用户消息)
    WebSocket API->>Backend: 3. 建立持久连接并发送消息
    Backend-->>WebSocket API: 4. 推送实时更新 (例如，AI正在输入...)
    WebSocket API-->>Frontend UI: 5. useStream 接收更新并刷新UI
    Backend-->>WebSocket API: 6. 推送最终消息块
    WebSocket API-->>Frontend UI: 7. useStream 接收消息并刷新UI

    User->>Frontend UI: 8. 访问或刷新页面
    Frontend UI->>RESTful API: 9. client.threads.search()
    RESTful API->>Backend: 10. GET /threads (分页查询)
    Backend-->>RESTful API: 11. 返回线程列表 (JSON)
    RESTful API-->>Frontend UI: 12. 返回数据
    Frontend UI->>User: 13. 显示历史对话列表

    User->>Frontend UI: 14. 上传文件
    Frontend UI->>RESTful API: 15. client.threads.updateState(threadId, { files })
    RESTful API->>Backend: 16. POST /threads/{threadId}/state
    Backend-->>RESTful API: 17. 返回成功响应
    RESTful API-->>Frontend UI: 18. 通知UI更新成功
```
