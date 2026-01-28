```mermaid
sequenceDiagram
    participant User
    participant UI (React Components)
    participant SDK (@langchain/langgraph-sdk)
    participant Backend API

    %% Initial Load & Thread List Fetch
    User->>UI (React Components): Opens the application
    UI (React Components)->>SDK (@langchain/langgraph-sdk): Initializes Client with API URL & Key
    UI (React Components)->>SDK (@langchain/langgraph-sdk): Calls useThreads() hook
    SDK (@langchain/langgraph-sdk)->>Backend API: POST /threads/search (RESTful API)
    Backend API-->>SDK (@langchain/langgraph-sdk): Returns list of threads
    SDK (@langchain/langgraph-sdk)-->>UI (React Components): Provides thread list to components
    UI (React Components)-->>User: Displays the list of conversations

    %% Chat Interaction (Real-time via WebSocket)
    User->>UI (React Components): Clicks on a thread to open chat
    UI (React Components)->>SDK (@langchain/langgraph-sdk): Calls useStream() with thread_id
    SDK (@langchain/langgraph-sdk)->>Backend API: Establishes WebSocket Connection
    Backend API-->>SDK (@langchain/langgraph-sdk): WebSocket connection confirmed
    SDK (@langchain/langgraph-sdk)-->>UI (React Components): Connection ready, provides stream object

    User->>UI (React Components): Types and sends a message
    UI (React Components)->>SDK (@langchain/langgraph-sdk): Calls stream.submit({ messages: [...] })
    SDK (@langchain/langgraph-sdk)->>Backend API: Sends message over WebSocket

    loop Real-time Streaming
        Backend API-->>SDK (@langchain/langgraph-sdk): Streams back chunks of data (AI response, state updates)
        SDK (@langchain/langgraph-sdk)-->>UI (React Components): Pushes updates to UI components
        UI (React Components)-->>User: Displays streaming response and updated state
    end

    %% State Update (e.g., File Upload via RESTful API)
    User->>UI (React Components): Attaches a file to the chat
    UI (React Components)->>SDK (@langchain/langgraph-sdk): Calls client.threads.updateState(thread_id, { values: { files: ... } })
    SDK (@langchain/langgraph-sdk)->>Backend API: PATCH /threads/{thread_id} (RESTful API)
    Backend API-->>SDK (@langchain/langgraph-sdk): Confirms state update
    SDK (@langgraph-sdk)-->>UI (React Components): Returns success status

    %% Note: The WebSocket connection remains open and unaffected during the RESTful API call.
    %% The backend might push a confirmation or updated file list through the WebSocket as well.
```
