# Deep Agent UI - API Definition

This document defines the API endpoints and data structures used for communication between the `deepagent-ui` and the LangGraph backend. The API is exposed via the `@langchain/langgraph-sdk` and follows a RESTful architecture.

## Base URL

The base URL for all API endpoints is determined by the `deploymentUrl` provided in the UI's configuration.

- **URL**: `{deploymentUrl}`

## Authentication

All requests to the API must include an API key in the `X-Api-Key` header.

## Endpoints

### Assistants

The Assistants API provides methods for retrieving information about the available agents.

#### `GET /assistants`

Retrieves a list of all available assistants.

- **Method**: `GET`
- **Path**: `/assistants`
- **Query Parameters**:
    - `limit` (optional, number): The maximum number of assistants to return. Defaults to `10`.
    - `offset` (optional, number): The number of assistants to skip. Defaults to `0`.
- **Response**: A JSON array of `Assistant` objects.

#### `GET /assistants/{assistant_id}`

Retrieves a single assistant by its ID.

- **Method**: `GET`
- **Path**: `/assistants/{assistant_id}`
- **Response**: A JSON `Assistant` object.

### Threads

The Threads API is used to create and manage conversation threads.

#### `POST /threads`

Creates a new conversation thread.

- **Method**: `POST`
- **Path**: `/threads`
- **Response**: A JSON `Thread` object.

### Runs

The Runs API is used to execute an assistant within a thread and stream the results.

#### `POST /runs/stream`

Executes a new run within a thread and streams the output.

- **Method**: `POST`
- **Path**: `/runs/stream`
- **Request Body**: A JSON object containing the `thread_id`, `assistant_id`, and `input` messages.
- **Response**: A server-sent event stream of run chunks.

## Data Structures

### `Assistant`

| Field          | Type     | Description                                |
|----------------|----------|--------------------------------------------|
| `assistant_id` | `string` | The unique identifier for the assistant.   |
| `graph_id`     | `string` | The ID of the graph associated with the assistant. |
| `name`         | `string` | The name of the assistant.                 |
| `created_at`   | `string` | The ISO 8601 timestamp of when the assistant was created. |
| `updated_at`   | `string` | The ISO 8601 timestamp of when the assistant was last updated. |

### `Thread`

| Field       | Type     | Description                              |
|-------------|----------|------------------------------------------|
| `thread_id` | `string` | The unique identifier for the thread.    |

### `Message`

| Field     | Type     | Description                                |
|-----------|----------|--------------------------------------------|
| `role`    | `string` | The role of the message sender (`"human"`, `"ai"`, etc.). |
| `content` | `string` | The content of the message.                |
