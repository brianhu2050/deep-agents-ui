```mermaid
sequenceDiagram
    participant User
    participant DeepAgentUI as "Deep Agent UI (Frontend)"
    participant LangGraphSDK as "LangGraph SDK"
    participant LangGraphBackend as "LangGraph Backend"

    User->>DeepAgentUI: 访问应用并提供配置（URL, Assistant ID, API Key）
    DeepAgentUI->>LangGraphSDK: 初始化 Client
    Note over DeepAgentUI, LangGraphBackend: 初始加载和线程历史记录 (REST API)
    DeepAgentUI->>LangGraphSDK: 调用 useThreads() hook
    LangGraphSDK->>LangGraphBackend: GET /threads/search (请求线程列表)
    LangGraphBackend-->>LangGraphSDK: 返回线程列表
    LangGraphSDK-->>DeepAgentUI: 提供线程数据
    DeepAgentUI-->>User: 显示聊天历史记录

    User->>DeepAgentUI: 创建新聊天或选择现有聊天
    DeepAgentUI->>LangGraphSDK: 调用 useStream() hook
    Note over DeepAgentUI, LangGraphBackend: 建立实时聊天会话 (WebSocket)
    LangGraphSDK->>LangGraphBackend: 建立 WebSocket 连接
    LangGraphBackend-->>LangGraphSDK: 确认连接

    User->>DeepAgentUI: 发送消息 ("你好")
    DeepAgentUI->>LangGraphSDK: 调用 stream.submit({ messages: [...] })
    LangGraphSDK-->>LangGraphBackend: 通过 WebSocket 发送消息
    LangGraphBackend-->>LangGraphSDK: 通过 WebSocket 流式传输响应 (AI 消息, 状态更新)
    LangGraphSDK-->>DeepAgentUI: 实时更新 UI
    DeepAgentUI-->>User: 显示 AI 的响应

    Note over DeepAgentUI, LangGraphBackend: 更新线程状态 (REST API)
    User->>DeepAgentUI: 在 UI 中执行操作 (例如, 修改文件)
    DeepAgentUI->>LangGraphSDK: 调用 client.threads.updateState({ files: {...} })
    LangGraphSDK->>LangGraphBackend: PUT /threads/{thread_id}/state (更新线程状态)
    LangGraphBackend-->>LangGraphSDK: 返回成功响应
    LangGraphSDK-->>DeepAgentUI: 确认状态更新
```
