```mermaid
sequenceDiagram
    participant User
    participant DeepAgentUI as Frontend
    participant BackendAPI as Backend

    User->>DeepAgentUI: 1. 输入消息并发送
    DeepAgentUI->>BackendAPI: 2. 建立 WebSocket 连接
    DeepAgentUI->>BackendAPI: 3. 发送 `submit` 事件 (含消息)
    BackendAPI-->>DeepAgentUI: 4. 流式传输状态更新 (e.g., `messages`, `ui`)
    DeepAgentUI-->>User: 5. 实时显示 AI 响应

    loop Tools & Interruptions
        BackendAPI-->>DeepAgentUI: 6. 发送 `interrupt` 事件
        DeepAgentUI-->>User: 7. 显示需要用户操作的 UI
        User->>DeepAgentUI: 8. 提供输入 (e.g., 点击按钮)
        DeepAgentUI->>BackendAPI: 9. 发送 `submit` 事件 (含 `resume` 命令)
        BackendAPI-->>DeepAgentUI: 10. 继续流式传输状态更新
    end

    User->>DeepAgentUI: 11. 上传文件
    DeepAgentUI->>BackendAPI: 12. 发送 `PATCH /threads/{id}` 请求
    BackendAPI-->>DeepAgentUI: 13. 返回 `200 OK`
```
