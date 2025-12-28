```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant useChat Hook
    participant LangGraph SDK
    participant Backend API

    Note over User, Backend API: Initial Setup & Configuration

    User->>Frontend UI: Enters API URL, Assistant ID, and API Key
    Frontend UI->>localStorage: Saves configuration
    Frontend UI->>useThreads Hook: Initializes to fetch threads

    Note over User, Backend API: Fetching Threads

    participant useThreads Hook
    useThreads Hook->>LangGraph SDK: client.threads.search()
    LangGraph SDK->>Backend API: GET /threads
    Backend API-->>LangGraph SDK: Returns list of threads
    LangGraph SDK-->>useThreads Hook: Returns threads
    useThreads Hook-->>Frontend UI: Displays threads
    Frontend UI-->>User: Shows list of conversation threads

    Note over User, Backend API: Real-time Chat Interaction

    User->>Frontend UI: Types and sends a message
    Frontend UI->>useChat Hook: sendMessage(content)
    useChat Hook->>LangGraph SDK: stream.submit({ messages: [...] })

    alt WebSocket Connection already open
        LangGraph SDK->>Backend API: Sends message over WebSocket
    else WebSocket Connection not open
        LangGraph SDK->>Backend API: Establishes WebSocket connection
        Backend API-->>LangGraph SDK: Connection established
        LangGraph SDK->>Backend API: Sends message over WebSocket
    end

    Backend API-->>LangGraph SDK: Streams back AI response chunks
    LangGraph SDK-->>useChat Hook: Updates stream values
    useChat Hook-->>Frontend UI: Re-renders with new message
    Frontend UI-->>User: Displays AI response in real-time

    Note over User, Backend API: Updating Thread State (Example: Adding a file)

    User->>Frontend UI: Attaches a file
    Frontend UI->>useChat Hook: setFiles({ "file.txt": "content" })
    useChat Hook->>LangGraph SDK: client.threads.updateState(threadId, { values: { files } })
    LangGraph SDK->>Backend API: PUT /threads/{thread_id}
    Backend API-->>LangGraph SDK: Returns updated thread state
    LangGraph SDK-->>useChat Hook: (State is updated on the backend)
```
