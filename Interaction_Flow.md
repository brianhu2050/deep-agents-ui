```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as 前端UI (React App)
    participant SDK as "@langchain/langgraph-sdk"
    participant Backend as 后端API (LangGraph)

    title UI与后端API交互流程图

    User->>UI: 打开应用
    UI->>SDK: 调用 useThreads() Hook
    SDK->>Backend: 发送 REST 请求: POST /threads/search (分页, 排序)
    Backend-->>SDK: 返回对话线程列表 (JSON)
    SDK-->>UI: 返回格式化后的对话数据
    UI-->>User: 显示对话列表

    alt 创建新对话
        User->>UI: 点击“创建新对话”
        UI->>SDK: 清除当前 threadId
        SDK->>Backend: (在首次发送消息时) 建立 WebSocket 连接
        UI-->>User: 显示空白聊天界面
    else 选择现有对话
        User->>UI: 点击某个历史对话
        UI->>SDK: 设置当前 threadId
        SDK->>Backend: (如果需要) 发送 REST 请求获取对话详情
        Backend-->>SDK: 返回对话历史消息和状态
        SDK-->>UI: 更新当前对话状态
        UI-->>User: 显示所选对话的聊天记录
    end

    User->>UI: 输入消息并点击“发送”
    UI->>SDK: 调用 stream.submit({ messages: [...] })
    SDK->>Backend: 通过 WebSocket 发送消息数据
    activate Backend
    Note over Backend: 创建一个新的 Run, <br/>开始处理消息
    loop 流式响应
        Backend-->>SDK: 通过 WebSocket 推送事件 (e.g., on_chat_model_stream)
        SDK-->>UI: 触发 on.chunk 回调, 传递数据块
        UI-->>User: 实时更新聊天界面 (打字机效果)
    end
    Backend-->>SDK: 推送结束事件 (on_stream_end)
    deactivate Backend
    SDK-->>UI: 触发 on.end 回调
    UI->>SDK: (可选) 调用 onHistoryRevalidate() 刷新对话列表
    SDK->>Backend: 发送 REST 请求: POST /threads/search
    Backend-->>SDK: 返回最新的对话列表
    SDK-->>UI: 更新对话列表状态
    UI-->>User: 刷新侧边栏对话列表顺序

    User->>UI: 上传文件
    UI->>Backend: 发送 REST 请求: PATCH /threads/{threadId} (或其他特定上传接口) <br/> Content-Type: multipart/form-data
    activate Backend
    Backend-->>UI: 返回操作成功的响应
    deactivate Backend
    UI->>SDK: 调用 client.threads.updateState()
    SDK->>Backend: 发送 REST 请求: PATCH /threads/{threadId}/state
    Backend-->>SDK: 确认状态更新
    SDK-->>UI: 返回更新后的状态
    UI-->>User: 在UI上显示已上传的文件
```
