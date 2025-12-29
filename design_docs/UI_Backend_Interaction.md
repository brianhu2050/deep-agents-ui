# UI-后端交互图

```mermaid
sequenceDiagram
    participant User
    participant DeepAgentUI as UI (Next.js)
    participant LangGraphSDK as SDK
    participant LangGraphAPI as Backend API
    participant LocalStorage

    User->>UI: 打开应用
    UI->>SDK: 初始化Client(deploymentUrl, apiKey)
    SDK->>UI: 返回Client实例

    alt 首次运行或配置丢失
        UI->>User: 显示配置对话框
        User->>UI: 输入配置信息并保存
        UI->>LocalStorage: 保存配置
    end

    UI->>SDK: client.assistants.search()
    SDK->>Backend API: GET /assistants
    Backend API-->>SDK: 返回Assistant列表 (JSON)
    SDK-->>UI: 返回Assistant列表
    UI->>User: 显示Assistant信息

    User->>UI: 点击 "New Thread"
    UI->>SDK: client.threads.create()
    SDK->>Backend API: POST /threads
    Backend API-->>SDK: 返回新Thread (JSON)
    SDK-->>UI: 返回新Thread
    UI->>User: 切换到新的聊天界面

    User->>UI: 输入消息并发送
    UI->>SDK: client.runs.stream(threadId, assistantId, input)
    SDK->>Backend API: POST /threads/{thread_id}/runs (启动运行)
    Note over SDK, Backend API: 建立WebSocket/SSE连接
    Backend API-->>SDK: 通过WebSocket推送实时事件流 (JSON chunks)
    SDK-->>UI: 实时返回数据块
    UI->>User: 实时显示AI生成的消息

```
