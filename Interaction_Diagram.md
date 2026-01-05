```mermaid
sequenceDiagram
    participant User
    participant DeepAgentUI as Deep Agent UI (Frontend)
    participant LangGraphSDK as @langchain/langgraph-sdk
    participant Backend as LangGraph Agent (Backend)

    User->>DeepAgentUI: Enters message
    DeepAgentUI->>LangGraphSDK: Calls stream.submit() with message content
    LangGraphSDK->>Backend: Sends message over WebSocket
    activate Backend

    Backend-->>LangGraphSDK: Streams back agent's response chunks
    LangGraphSDK-->>DeepAgentUI: Updates UI with new message parts
    DeepAgentUI-->>User: Displays real-time response

    deactivate Backend
```
