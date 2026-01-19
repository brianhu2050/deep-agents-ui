```mermaid
sequenceDiagram
    participant User as 用户
    participant FrontendUI as 前端 UI
    participant BackendAPI as 后端 API (LangGraph)

    User->>FrontendUI: 1. 打开应用并配置API密钥
    activate FrontendUI

    FrontendUI->>BackendAPI: 2. 请求线程列表 (GET /threads)
    activate BackendAPI
    BackendAPI-->>FrontendUI: 3. 返回线程数据
    deactivate BackendAPI
    FrontendUI->>User: 4. 显示历史线程列表

    User->>FrontendUI: 5. 发送一条新消息
    FrontendUI->>BackendAPI: 6. 建立 WebSocket 连接
    activate BackendAPI
    BackendAPI-->>FrontendUI: 7. WebSocket 连接确认

    FrontendUI->>BackendAPI: 8. 通过WebSocket发送消息 (stream.submit)
    note right of BackendAPI: LangGraph开始处理输入

    BackendAPI-->>FrontendUI: 9. 流式返回AI生成的消息 (event: data)
    FrontendUI->>User: 10. 实时在界面上显示AI响应

    BackendAPI-->>FrontendUI: 11. 遇到工具调用，发送中断信号 (event: interrupt)
    note right of BackendAPI: 暂停执行，等待用户确认
    deactivate BackendAPI

    FrontendUI->>User: 12. 弹出工具调用确认框
    User->>FrontendUI: 13. 点击“批准”按钮

    FrontendUI->>BackendAPI: 14. 发送“继续”指令 (stream.submit with resume)
    activate BackendAPI
    note right of BackendAPI: 执行工具并继续Graph的流程

    BackendAPI-->>FrontendUI: 15. 流式返回工具执行后的最终结果 (event: data)
    FrontendUI->>User: 16. 显示最终响应

    BackendAPI-->>FrontendUI: 17. 发送流结束信号 (event: end)
    deactivate BackendAPI
    deactivate FrontendUI

```
