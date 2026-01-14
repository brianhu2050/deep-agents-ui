```mermaid
sequenceDiagram
    participant User as "用户"
    participant DeepAgentUI as "Deep Agent UI (浏览器)"
    participant LangGraphSDK as "@langchain/langgraph-sdk"
    participant Backend as "LangGraph 后端服务"

    User->>DeepAgentUI: 打开应用
    DeepAgentUI->>DeepAgentUI: 加载本地配置 (deploymentUrl, apiKey)
    DeepAgentUI->>LangGraphSDK: 初始化 Client(config)

    alt 加载历史会話 (REST API)
        DeepAgentUI->>LangGraphSDK: useThreads Hook 调用 client.threads.search()
        LangGraphSDK->>Backend: GET /threads (REST API 请求)
        Backend-->>LangGraphSDK: 返回会话列表 (JSON)
        LangGraphSDK-->>DeepAgentUI: 提供处理后的会话数据
        DeepAgentUI->>User: 显示历史会话列表
    end

    User->>DeepAgentUI: 选择或新建一个会话
    DeepAgentUI->>LangGraphSDK: useStream Hook 建立连接
    LangGraphSDK-->>Backend: 发起 WebSocket 连接请求
    Backend-->>LangGraphSDK: WebSocket 连接成功建立

    User->>DeepAgentUI: 输入并发送消息
    DeepAgentUI->>LangGraphSDK: 调用 stream.submit({ messages: [...] })
    LangGraphSDK->>Backend: 通过 WebSocket 发送消息数据包

    Backend->>Backend: LangGraph Agent 开始处理请求

    loop 实时流式响应
        Backend-->>LangGraphSDK: 通过 WebSocket 推送流式更新 (消息块, 状态变更)
        LangGraphSDK-->>DeepAgentUI: 实时更新内部状态 (stream.messages 等)
        DeepAgentUI->>User: 实时渲染UI (打字机效果, 显示新信息)
    end

    alt 工具调用中断处理
        Backend-->>LangGraphSDK: 通过 WebSocket 发送 'interrupt' 事件
        LangGraphSDK-->>DeepAgentUI: 更新 stream.interrupt 状态
        DeepAgentUI->>User: 显示工具调用批准 UI
        User->>DeepAgentUI: 点击 "批准"
        DeepAgentUI->>LangGraphSDK: 调用 stream.submit(null, { command: { resume: ... } })
        LangGraphSDK->>Backend: 通过 WebSocket 发送 'resume' 命令
        Backend->>Backend: LangGraph Agent 继续执行
        Backend-->>LangGraphSDK: 继续推送后续的流式更新...
    end

    Backend-->>LangGraphSDK: 发送最终状态更新
    LangGraphSDK-->>DeepAgentUI: 更新至最终状态
    DeepAgentUI->>User: 显示完整的 AI 回复
```
