```mermaid
sequenceDiagram
    participant User
    participant DeepAgentUI as Frontend
    participant LangGraphSDK as SDK
    participant LangGraph as Backend

    %% Initialization and Setup %%
    User->>DeepAgentUI: 1. 输入配置 (URL, Assistant ID)
    DeepAgentUI->>LangGraphSDK: 2. 初始化 API Client
    DeepAgentUI->>LangGraphSDK: 3. 获取助手信息 (assistants.search)
    LangGraphSDK->>LangGraph: 4. GET /assistants (REST)
    LangGraph-->>LangGraphSDK: 5. 返回助手列表
    LangGraphSDK-->>DeepAgentUI: 6. 返回助手数据
    DeepAgentUI->>User: 7. 渲染主聊天界面

    %% Real-time Chat Interaction %%
    User->>DeepAgentUI: 8. 发送消息
    DeepAgentUI->>LangGraphSDK: 9. 调用 stream.submit()
    LangGraphSDK->>LangGraph: 10. 建立 WebSocket 连接 <br> (/threads/{id}/stream)
    activate LangGraph
    Note over LangGraph: 处理消息, <br>执行 Agent...
    LangGraph-->>LangGraphSDK: 11. 推送流式事件 (chunks)
    LangGraphSDK-->>DeepAgentUI: 12. 实时更新数据
    DeepAgentUI-->>User: 13. 界面上显示流式响应
    deactivate LangGraph

    %% State Update Interaction %%
    User->>DeepAgentUI: 14. 在 UI 中修改文件
    DeepAgentUI->>LangGraphSDK: 15. 更新线程状态 (threads.updateState)
    LangGraphSDK->>LangGraph: 16. PATCH /threads/{id}/state (REST)
    LangGraph-->>LangGraphSDK: 17. 返回成功响应
    LangGraphSDK-->>DeepAgentUI: 18. 确认状态已更新

```
