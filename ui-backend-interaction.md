```mermaid
sequenceDiagram
    participant UI as 用户界面 (Frontend)
    participant SDK as @langchain/langgraph-sdk
    participant Backend as 后端 API (LangGraph)

    UI->>SDK: 初始化 useStream (提供 assistant_id)
    SDK->>Backend: 建立 WebSocket 连接
    Backend-->>SDK: 连接成功，创建新线程 (thread_id)
    SDK-->>UI: 返回 stream 对象和 thread_id

    loop 对话交互
        UI->>SDK: 调用 stream.submit() (发送用户消息)
        SDK->>Backend: 通过 WebSocket 发送消息
        Backend-->>SDK: 实时推送状态更新 (新消息, 工具调用等)
        SDK-->>UI: 更新 UI 状态 (messages, todos, files)
    end

    opt 工具调用与批准
        Backend-->>SDK: 推送中断请求 (interrupt for tool call)
        SDK-->>UI: 显示工具调用批准界面 (interrupt object)
        UI->>SDK: 用户批准工具调用 (resumeInterrupt)
        SDK->>Backend: 发送继续执行指令
        Backend-->>SDK: 继续推送状态更新
        SDK-->>UI: UI 状态再次更新
    end

    participant ThreadsList as 线程列表 (UI)
    participant SWR as useSWRInfinite

    ThreadsList->>SWR: 请求加载历史线程
    SWR->>SDK: client.threads.search()
    SDK->>Backend: 发起 REST API 请求 (GET /threads)
    Backend-->>SDK: 返回线程列表数据
    SDK-->>SWR: 返回数据
    SWR-->>ThreadsList: 更新并显示线程列表
```
