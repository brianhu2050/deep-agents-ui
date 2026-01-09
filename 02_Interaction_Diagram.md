# UI 与后端 API 交互图

本文档通过序列图（Sequence Diagram）的形式，直观地展示了 Deep Agent UI 前端、`@langchain/langgraph-sdk` 和后端 API 之间的详细交互流程。

```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant LangGraph SDK
    participant Backend API (REST)
    participant Backend API (WebSocket)

    User->>Frontend UI: 打开应用或刷新页面
    Frontend UI->>LangGraph SDK: 初始化 Client (useClient)
    Frontend UI->>LangGraph SDK: 获取对话线程 (useThreads)
    LangGraph SDK->>Backend API (REST): GET /threads (携带 API Key)
    Backend API (REST)-->>LangGraph SDK: 返回线程列表 (JSON)
    LangGraph SDK-->>Frontend UI: 提供线程数据
    Frontend UI->>User: 显示对话线程列表

    User->>Frontend UI: 选择一个线程或创建新线程
    Frontend UI->>LangGraph SDK: 初始化聊天流 (useStream with Thread ID)
    LangGraph SDK->>Backend API (WebSocket): 建立 WebSocket 连接
    Backend API (WebSocket)-->>LangGraph SDK: 连接确认
    LangGraph SDK-->>Frontend UI: 聊天流已就绪

    User->>Frontend UI: 输入并发送消息
    Frontend UI->>LangGraph SDK: 提交消息 (stream.submit)
    LangGraph SDK->>Backend API (WebSocket): 发送消息数据 (JSON)

    Backend API (WebSocket)-->>LangGraph SDK: 开始返回 AI 响应 (流式数据)
    LangGraph SDK-->>Frontend UI: 实时更新消息状态
    Frontend UI->>User: 逐步显示 AI 回复

    Note over Backend API (WebSocket): 处理消息、运行 Agent...

    Backend API (WebSocket)-->>LangGraph SDK: 可能请求工具调用 (Interrupt)
    LangGraph SDK-->>Frontend UI: 触发中断状态
    Frontend UI->>User: 显示工具调用请求，等待批准

    User->>Frontend UI: 批准或拒绝工具调用
    Frontend UI->>LangGraph SDK: 恢复执行 (stream.submit with resume value)
    LangGraph SDK->>Backend API (WebSocket): 发送恢复指令

    Backend API (WebSocket)-->>LangGraph SDK: 继续返回响应流
    LangGraph SDK-->>Frontend UI: 更新消息状态
    Frontend UI->>User: 显示最终的 AI 回复

    Backend API (WebSocket)-->>LangGraph SDK: 消息流结束
    LangGraph SDK-->>Frontend UI: 更新线程状态
    Frontend UI->>User: 整个对话完成
```
