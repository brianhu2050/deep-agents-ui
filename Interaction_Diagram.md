# Deep Agent UI 交互流程图

本图表使用 Mermaid 语法绘制，旨在清晰地展示 Deep Agent UI 前端、`@langchain/langgraph-sdk` 以及后端服务之间的详细交互流程。

```mermaid
sequenceDiagram
    actor User as 用户
    participant FE as 前端 UI (React Components)
    participant SDK as @langchain/langgraph-sdk
    participant API as 后端 API (RESTful & WebSocket)

    %% 场景一：加载历史对话列表 %%
    User->>FE: 打开应用或刷新历史
    FE->>SDK: 调用 `useThreads` 钩子 (封装 SWR)
    SDK->>API: 发送 GET /threads/search 请求 (携带分页、过滤参数)
    API-->>SDK: 返回线程列表 (JSON 格式)
    SDK-->>FE: 提供格式化后的线程数据
    FE-->>User: 显示历史对话列表

    %% 场景二：进入对话并发送消息 %%
    User->>FE: 点击进入某个对话线程
    FE->>SDK: 调用 `useStream` 钩子，指定 `thread_id`
    SDK->>API: 发起 WebSocket 连接请求 (ws://.../threads/{thread_id}/stream)
    API-->>SDK: 接受连接，WebSocket 通道建立
    SDK-->>FE: 连接成功，返回 `stream` 对象

    User->>FE: 输入消息并点击发送
    FE->>SDK: 调用 `stream.submit({ messages: [...] })`
    SDK->>API: 通过 WebSocket 发送消息数据 (JSON)

    API->>API: (内部) LangGraph Agent 开始处理
    loop 实时状态更新
        API-->>SDK: 通过 WebSocket 推送状态更新流 (JSON)
        SDK-->>FE: 更新 `stream.messages`, `stream.values` 等状态
        FE-->>User: 实时显示 "打字机" 效果、中间步骤或最终结果
    end
    API-->>SDK: 推送任务结束信号
    SDK-->>FE: 更新 `stream.isLoading` 为 false
    FE-->>User: 消息接收完毕

    %% 场景三：在对话中上传文件 %%
    User->>FE: 上传文件
    FE->>SDK: 调用 `client.threads.updateState(thread_id, { values: { files: ... } })`
    SDK->>API: 发送 POST /threads/{thread_id}/state 请求 (携带文件信息)
    API-->>SDK: 返回成功响应 (200 OK)
    SDK-->>FE: Promise 解析，更新成功
    FE-->>User: 提示文件上传成功
```
