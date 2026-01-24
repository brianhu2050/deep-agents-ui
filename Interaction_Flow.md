# UI 与后端 API 交互流程

本文档描述了 `deep-agent-ui` 前端与后端 API 之间的交互流程，包括初始化、数据获取和实时聊天。

## 交互流程图

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as Deep Agent UI
    participant LangGraphSDK as @langchain/langgraph-sdk
    participant BackendAPI as 后端 API

    User->>UI: 打开应用
    UI->>UI: 调用 getConfig() 从 localStorage 加载配置
    alt 无配置
        UI->>User: 显示配置对话框
        User->>UI: 输入部署 URL 和 API 密钥
        UI->>UI: 调用 saveConfig() 保存到 localStorage
    end
    UI->>LangGraphSDK: new Client(apiUrl, headers)
    UI->>BackendAPI: REST: GET /assistants/{id} 或 /assistants/?graph_id={id}
    BackendAPI-->>UI: 返回 Assistant 信息
    UI->>BackendAPI: REST: POST /threads/search
    BackendAPI-->>UI: 返回 Thread 列表
    UI->>User: 显示包含 Thread 列表的主界面

    User->>UI: 选择一个 Thread 或开始新聊天
    User->>UI: 输入并发送消息
    UI->>LangGraphSDK: stream.submit({ messages: [...] })
    LangGraphSDK->>BackendAPI: WebSocket: Connect(threadId?)
    LangGraphSDK->>BackendAPI: WebSocket: 发送消息
    BackendAPI-->>LangGraphSDK: WebSocket: 流式返回 AI 响应和状态更新
    LangGraphSDK-->>UI: 更新 UI 状态 (消息, UI 组件)
    UI-->>User: 显示实时更新

    alt 数据流中断
        BackendAPI-->>LangGraphSDK: WebSocket: 中断信号
        LangGraphSDK-->>UI: 更新 UI 为中断状态
        UI-->>User: 显示需要用户操作的 UI (例如表单)
        User->>UI: 提交表单
        UI->>LangGraphSDK: stream.submit(null, { command: { resume: ... } })
        LangGraphSDK->>BackendAPI: WebSocket: 发送恢复指令
        BackendAPI-->>LangGraphSDK: WebSocket: 继续流式传输
    end

    LangGraphSDK->>BackendAPI: WebSocket: 关闭连接 (完成或错误时)
    UI->>UI: onFinish() 回调
    UI->>BackendAPI: REST: POST /threads/search (重新验证 Thread 列表)
    BackendAPI-->>UI: 返回更新后的 Thread 列表
    UI-->>User: 刷新 Thread 列表
```

## 流程说明

1.  **初始化**:

    - 用户打开应用，UI 从 `localStorage` 加载配置。
    - 如果没有配置，则提示用户输入 `deploymentUrl` 和 `apiKey`。
    - 使用配置初始化 `@langchain/langgraph-sdk` 的 `Client`。
    - UI 通过 RESTful API 获取 `Assistant` 信息和 `Thread` 列表，并渲染主界面。

2.  **实时聊天**:

    - 用户发送消息，UI 调用 `useStream` hook 的 `submit` 方法。
    - `submit` 方法通过 WebSocket 将消息发送到后端。
    - 后端处理消息，并通过 WebSocket 将 AI 响应和状态更新以流式方式返回。
    - UI 实时接收并渲染更新。

3.  **中断处理**:

    - 如果后端需要用户输入或执行特定操作，会发送一个 `Interrupt` 信号。
    - UI 暂停数据流，并根据中断信息渲染相应的 UI 组件 (例如表单)。
    - 用户完成操作后，UI 发送一个 `resume` 指令，后端继续处理。

4.  **数据同步**:
    - 聊天会话结束后 (`onFinish` 回调)，UI 会重新调用 `threads.search` API，以确保 `Thread` 列表的状态与后端同步。
