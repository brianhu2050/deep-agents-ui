```mermaid
sequenceDiagram
    participant User
    participant Frontend UI
    participant Backend API

    User->>Frontend UI: 1. Configure (Deployment URL, API Key)
    Frontend UI->>Backend API: 2. Get Assistant Info (GET /assistants/{id} or /assistants?graph_id={id})
    Backend API-->>Frontend UI: 3. Return Assistant Details
    User->>Frontend UI: 4. Select/Create a Thread
    Frontend UI->>Backend API: 5. Establish WebSocket Connection (wss://...)
    User->>Frontend UI: 6. Send Message
    Frontend UI->>Backend API: 7. Submit Message via WebSocket
    Backend API-->>Frontend UI: 8. Stream Responses (e.g., new messages, tool calls)
    Frontend UI->>Frontend UI: 9. Update UI with new messages
    loop Tool Interrupt
        Backend API-->>Frontend UI: 10. Interrupt (Waiting for tool result)
        User->>Frontend UI: 11. Provide Tool Input/Confirmation
        Frontend UI->>Backend API: 12. Resume with tool result
    end
    Backend API-->>Frontend UI: 13. Final Response / Stream End
    Frontend UI->>Frontend UI: 14. Update UI
```
