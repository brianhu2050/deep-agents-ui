# API Interface Definitions

This document provides a detailed definition of the API interfaces, including data structures and endpoint specifications.

## Data Structures

### `Thread`

Represents a conversation thread.

| Field | Type | Description |
| --- | --- | --- |
| `thread_id` | string | The unique identifier for the thread. |
| `status` | string | The current status of the thread (e.g., `active`, `completed`). |
| `created_at` | string | The ISO timestamp when the thread was created. |
| `updated_at` | string | The ISO timestamp when the thread was last updated. |
| `values` | object | An object containing the current state of the thread, including messages and other data. |
| `config` | object | The configuration associated with the thread. |

### `Message`

Represents a single message within a thread.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | The unique identifier for the message. |
| `type` | string | The type of the message (e.g., `human`, `ai`). |
| `content` | string or array | The content of the message. |

### `Assistant`

Represents an AI assistant.

| Field | Type | Description |
| --- | --- | --- |
| `assistant_id` | string | The unique identifier for the assistant. |
| `name` | string | The name of the assistant. |
| `config` | object | The configuration for the assistant. |

## API Endpoints

### `POST /threads`

*   **Description:** Creates a new conversation thread.
*   **Request Body:**
    ```json
    {
      "values": {
        "messages": [
          {
            "type": "human",
            "content": "Initial message"
          }
        ]
      }
    }
    ```
*   **Response (200 OK):**
    ```json
    {
      "thread_id": "thread_abc123",
      "status": "active",
      "created_at": "2024-01-01T12:00:00Z",
      "updated_at": "2024-01-01T12:00:00Z",
      "values": {
        "messages": [
          {
            "id": "msg_xyz456",
            "type": "human",
            "content": "Initial message"
          }
        ]
      },
      "config": {}
    }
    ```

### `GET /threads`

*   **Description:** Searches for threads.
*   **Query Parameters:**
    *   `limit` (integer, optional): Number of threads to return.
    *   `offset` (integer, optional): Number of threads to skip.
    *   `status` (string, optional): Filter by thread status.
*   **Response (200 OK):**
    ```json
    [
      {
        "thread_id": "thread_abc123",
        "status": "active",
        "updated_at": "2024-01-01T12:00:00Z",
        "values": { ... },
        "config": { ... }
      }
    ]
    ```

### `PUT /threads/{thread_id}`

*   **Description:** Updates the state of a thread.
*   **Path Parameters:**
    *   `thread_id` (string, required): The ID of the thread.
*   **Request Body:**
    ```json
    {
      "values": {
        "files": {
          "file.txt": "File content"
        }
      }
    }
    ```
*   **Response (200 OK):** The updated thread object.
