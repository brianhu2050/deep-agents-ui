# Deep Agent UI - Backend API Documentation

## Overview

The Deep Agent UI communicates with a backend built on LangGraph. The communication is handled by the `@langchain/langgraph-sdk`, which abstracts the direct API calls. The SDK uses a combination of WebSockets for real-time chat streams and RESTful API calls for other operations.

## Authentication

All API requests are authenticated using an API key. The key is sent in the `X-Api-Key` header of each request.

```json
{
  "X-Api-Key": "YOUR_API_KEY"
}
```

## Configuration

The frontend application requires the following configuration parameters to connect to the backend:

*   `deploymentUrl`: The base URL of the LangGraph backend deployment.
*   `assistantId`: The ID of the assistant to interact with.
*   `langsmithApiKey`: The API key for authentication.

This configuration is stored in the browser's `localStorage` under the key `deep-agent-config`.

## API Endpoints

The `@langchain/langgraph-sdk` interacts with a set of RESTful endpoints and a WebSocket endpoint on the LangGraph server. While the SDK handles the direct calls, understanding the underlying API is useful.

### Threads

#### `POST /threads`

*   **Description:** Creates a new thread.
*   **Request Body:** The initial state of the thread.
*   **Response Body:** The created thread object.

#### `GET /threads`

*   **Description:** Searches for existing threads.
*   **Query Parameters:**
    *   `limit`: The maximum number of threads to return.
    *   `offset`: The number of threads to skip.
    *   `sort_by`: The field to sort by (e.g., `updated_at`).
    *   `sort_order`: The sort order (`asc` or `desc`).
    *   `status`: Filter by thread status.
    *   `metadata`: Filter by metadata fields.
*   **Response Body:** A list of thread objects.

#### `GET /threads/{thread_id}`

*   **Description:** Retrieves a specific thread by its ID.
*   **Path Parameters:**
    *   `thread_id`: The ID of the thread to retrieve.
*   **Response Body:** The thread object.

#### `PUT /threads/{thread_id}`

*   **Description:** Updates the state of a thread.
*   **Path Parameters:**
    *   `thread_id`: The ID of the thread to update.
*   **Request Body:** The new state values for the thread.
*   **Response Body:** The updated thread object.

### WebSocket Endpoint

#### `ws://<deploymentUrl>/ws`

*   **Description:** The WebSocket endpoint for real-time chat communication. The `useStream` hook from the SDK manages the connection and message passing over this endpoint. It handles sending user messages, receiving AI responses, and managing the state of the chat stream.
