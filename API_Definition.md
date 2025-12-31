# Deep Agent UI - API Definition

This document provides a formal definition of the API endpoints that a backend service must implement to be compatible with the `deep-agent-ui`.

## Authentication

All API requests must include an API key in the `X-Api-Key` header.

```
X-Api-Key: YOUR_API_KEY
```

## Endpoints

### Assistants

#### 1. Get Assistant by ID

-   **Description**: Retrieves the details of a specific assistant.
-   **Endpoint**: `GET /assistants/{assistant_id}`
-   **Parameters**:
    -   `assistant_id` (path, string, required): The UUID of the assistant.
-   **Responses**:
    -   `200 OK`:
        ```json
        {
          "assistant_id": "string",
          "graph_id": "string",
          "created_at": "string (ISO 8601)",
          "updated_at": "string (ISO 8601)",
          "config": {},
          "metadata": {},
          "version": "integer",
          "name": "string",
          "context": {}
        }
        ```

#### 2. Search Assistants

-   **Description**: Searches for assistants, typically by `graph_id`.
-   **Endpoint**: `GET /assistants`
-   **Query Parameters**:
    -   `graph_id` (string, required): The ID of the graph to search for.
-   **Responses**:
    -   `200 OK`:
        ```json
        [
          {
            "assistant_id": "string",
            "graph_id": "string",
            "created_at": "string (ISO 8601)",
            "updated_at": "string (ISO 8601)",
            "config": {},
            "metadata": {},
            "version": "integer",
            "name": "string",
            "context": {}
          }
        ]
        ```

### Threads

#### 1. Get Thread State

-   **Description**: Retrieves the current state of a specific thread.
-   **Endpoint**: `GET /threads/{thread_id}/state`
-   **Parameters**:
    -   `thread_id` (path, string, required): The ID of the thread.
-   **Responses**:
    -   `200 OK`:
        ```json
        {
          "values": {
            "messages": [],
            "todos": [],
            "files": {},
            "email": {},
            "ui": {}
          },
          "config": {},
          "checkpoint": {}
        }
        ```

#### 2. Update Thread State

-   **Description**: Updates the state of a specific thread.
-   **Endpoint**: `PATCH /threads/{thread_id}/state`
-   **Parameters**:
    -   `thread_id` (path, string, required): The ID of the thread.
-   **Request Body**:
    ```json
    {
      "values": {
        "files": { "filename.txt": "content" }
      }
    }
    ```
-   **Responses**:
    -   `200 OK`: An updated state object.

### WebSocket (Chat Stream)

-   **Description**: Handles real-time, bidirectional communication for a chat session.
-   **Endpoint**: The WebSocket endpoint is typically derived from the `apiUrl` (e.g., `wss://<your-api-url>/stream`). The exact path may vary based on the backend implementation.
-   **Protocol**: The communication follows the `@langchain/langgraph-sdk` streaming protocol. Messages are sent as JSON objects with `event` and `data` fields.
    -   **Client to Server**:
        -   `submit`: Sends a new message or input to the stream.
        -   `resume`: Resumes the stream from an interruption.
    -   **Server to Client**:
        -   `data`: A new piece of data from the stream (e.g., a message chunk).
        -   `interrupt`: The stream is paused, awaiting client input.
        -   `end`: The stream has finished.
        -   `error`: An error has occurred.
