# Deep Agent UI - 前后端交互

本文档通过一个序列图，展示了 Deep Agent UI 前端与后端 API 在一个典型的聊天会话中的交互流程。

## 交互序列图

下图描述了从用户发送消息到接收 AI 回复的完整通信过程。

```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant LangGraph SDK
    participant Backend API

    User->>Frontend UI: 输入消息并点击发送
    Frontend UI->>LangGraph SDK: 调用 sendMessage(content)
    LangGraph SDK->>Backend API: 通过 WebSocket 发送消息 (stream.submit)
    Backend API-->>LangGraph SDK: 返回确认并开始处理
    Backend API-->>LangGraph SDK: 流式返回状态更新 (State Patch)
    LangGraph SDK-->>Frontend UI: 更新 UI 状态 (e.g., messages, values)
    Backend API-->>LangGraph SDK: 流式返回 AI 消息
    LangGraph SDK-->>Frontend UI: 将新消息追加到聊天记录
    Backend API-->>LangGraph SDK: 流式传输完成 (Finish)
    LangGraph SDK-->>Frontend UI: 更新加载状态 (isLoading = false)
    Frontend UI-->>User: 显示完整的 AI 回复
```

## 交互流程详解

1.  **用户操作**: 用户在前端界面的输入框中输入消息，然后点击“发送”按钮。

2.  **前端处理**:
    -   UI 捕捉到用户的发送操作，并调用 `useChat` hook 中返回的 `sendMessage` 函数。
    -   `sendMessage` 函数会构造一个 `Message` 对象，并立即通过 `optimisticValues` 更新本地 UI，将用户消息显示在聊天记录中。

3.  **SDK 通信**:
    -   `sendMessage` 函数内部调用 `@langchain/langgraph-sdk` 的 `stream.submit` 方法。
    -   SDK 通过已建立的 WebSocket 连接，将用户的消息和相关配置（如 `recursion_limit`）发送到后端 API。

4.  **后端处理**:
    -   后端 API 接收到 WebSocket 消息，并开始执行 LangGraph 中的逻辑。
    -   在执行过程中，后端会通过 WebSocket 连接，以流式（streaming）的方式将一系列事件发送回客户端。

5.  **实时更新**:
    -   **状态更新**: 后端发回对线程状态的增量更新（patches），例如工具使用情况、待办事项列表的变更等。SDK 接收到这些更新后，会相应地更新 `stream.values`，从而触发 UI 的重新渲染。
    -   **AI 消息**: AI 生成的回复会以流式的方式逐块发送回来。SDK 将这些消息块拼接起来，并更新 `stream.messages`。
    -   UI 组件会订阅 `stream.messages` 的变化，并将新的 AI 消息实时展示给用户。

6.  **流程结束**:
    -   当后端逻辑执行完毕后，会发送一个 `Finish` 事件。
    -   SDK 接收到此事件后，会将 `stream.isLoading` 设置为 `false`，UI 可以据此隐藏加载指示器。

7.  **用户接收**: 用户在 UI 上看到完整的 AI 回复，整个交互流程完成。
