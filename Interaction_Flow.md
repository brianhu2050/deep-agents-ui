```mermaid
sequenceDiagram
    actor User
    participant Frontend (Next.js App)
    participant Backend (LangGraph API)

    Note over User, Backend: 初始化与加载
    User->>Frontend: 1. 打开应用
    Frontend->>Frontend: 2. 加载本地配置 (deploymentUrl, assistantId)
    alt 配置不存在
        Frontend->>User: 2a. 弹出配置对话框
        User->>Frontend: 2b. 输入并保存配置
    end
    Frontend->>Backend: 3. [REST] GET /assistants/{assistant_id} (获取助手信息)
    Backend-->>Frontend: 3a. 返回助手配置数据
    Frontend->>Backend: 4. [REST] POST /threads/search (查询历史对话)
    Backend-->>Frontend: 4a. 返回对话列表
    Frontend->>User: 5. 显示主界面 (渲染历史对话列表)

    Note over User, Backend: 实时聊天交互
    User->>Frontend: 6. 在输入框输入消息并点击发送
    Frontend->>Backend: 7. [WebSocket] 建立或重用连接 (useStream)
    Frontend->>Backend: 8. [WebSocket] 提交用户消息 (stream.submit)
    Backend->>Backend: 9. 开始执行图 (Run)
    loop 实时事件流
        Backend-->>Frontend: 10. [WebSocket] 推送事件 (消息片段, 工具调用请求, 状态更新等)
        Frontend->>Frontend: 11. 根据事件实时更新聊天窗口UI
    end
    Backend-->>Frontend: 12. [WebSocket] 推送流结束信号
    Frontend->>Frontend: 13. 更新最终UI状态 (如重新启用输入框)
```
