```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant Backend (LangGraph SDK Compatible)

    User->>Frontend UI: 1. 打开页面 / 选择会话
    Frontend UI->>Backend (LangGraph SDK Compatible): 2. [HTTP GET] /threads (获取历史会话列表)
    Backend (LangGraph SDK Compatible)-->>Frontend UI: 3. 返回会话列表
    Frontend UI->>User: 4. 显示会话列表

    User->>Frontend UI: 5. 输入并发送消息
    Frontend UI->>Backend (LangGraph SDK Compatible): 6. [WebSocket] 建立连接 (如果尚未连接)
    Frontend UI->>Backend (LangGraph SDK Compatible): 7. [WebSocket] 发送消息 (submit)
    Backend (LangGraph SDK Compatible)-->>Frontend UI: 8. [WebSocket] 流式返回处理过程 (chunks)
    Frontend UI->>User: 9. 实时显示AI思考过程和回复

    alt 需要用户确认或工具调用
        Backend (LangGraph SDK Compatible)-->>Frontend UI: 10. [WebSocket] 发送中断信号 (interrupt)
        Frontend UI->>User: 11. 显示确认请求或工具调用界面
        User->>Frontend UI: 12. 提供输入或确认
        Frontend UI->>Backend (LangGraph SDK Compatible): 13. [WebSocket] 发送继续指令 (resume)
        Backend (LangGraph SDK Compatible)-->>Frontend UI: 14. [WebSocket] 继续流式返回处理过程
        Frontend UI->>User: 15. 继续显示后续结果
    end

    User->>Frontend UI: 16. 刷新或切换会话
    Frontend UI->>Backend (LangGraph SDK Compatible): 17. [HTTP GET] /threads (再次获取最新列表)
    Backend (LangGraph SDK Compatible)-->>Frontend UI: 18. 返回更新后的列表
    Frontend UI->>User: 19. 显示更新后的界面
```
