# Deep Agent UI - API Definition

## Introduction

This document provides a detailed definition of the API used by the `deep-agent-ui`. As mentioned in the API Analysis, the interaction is a hybrid of a primary WebSocket-based stream for real-time chat and several auxiliary RESTful endpoints for management tasks.

## WebSocket API

The WebSocket connection is the primary channel for real-time communication. It is managed by the `@langchain/langgraph-sdk`, which handles the event streaming and data parsing.

### Connection

-   **Endpoint**: The WebSocket connection URL is derived from the `deploymentUrl`.
-   **Authentication**: The `apiKey` is sent in the `X-Api-Key` header during the initial handshake.

### Events and Data Structures

The following are the key data structures and events that are transmitted over the WebSocket connection. These are based on the `StateType` defined in `useChat.ts`.

#### `StateType`

This is the main state object that is synchronized between the client and the server.

-   `messages`: `Message[]` - An array of message objects.
-   `todos`: `TodoItem[]` - A list of to-do items.
-   `files`: `Record<string, string>` - A dictionary of files.
-   `email`: `object` - An object containing email details.
-   `ui`: `any` - A flexible field for any other UI-specific data.

#### `Message` Object

-   `id`: `string` (UUID) - A unique identifier for the message.
-   `type`: `string` - The type of message, typically "human" or "assistant".
-   `content`: `string` - The text content of the message.

#### `TodoItem` Object

-   `id`: `string` (UUID) - A unique identifier for the to-do item.
-   `task`: `string` - The description of the task.
-   `completed`: `boolean` - The completion status of the task.

### Main Operations

-   **`stream.submit(payload, options)`**: This is the primary function for sending data to the backend.
    -   `payload`: An object containing the data to send, such as new messages.
    -   `options`: Configuration for the submission, such as optimistic updates and recursion limits.

## RESTful API Endpoints

These are standard HTTPS endpoints used for non-real-time operations. The `@langchain/langgraph-sdk` `Client` class provides methods to interact with these endpoints.

### Assistants

-   **Get Assistant**: `GET /assistants/:assistant_id`
    -   **Description**: Retrieves the details of a specific assistant.
    -   **SDK Method**: `client.assistants.get(assistantId)`

-   **Search Assistants**: `POST /assistants/search`
    -   **Description**: Searches for assistants based on a query.
    -   **SDK Method**: `client.assistants.search(query)`

### Threads

-   **Update Thread State**: `PUT /threads/:thread_id/state`
    -   **Description**: Updates the state of a specific thread.
    -   **SDK Method**: `client.threads.updateState(threadId, { values })`
-   **List Threads**: `GET /threads`
  - **Description**: Retrieves a list of all threads, with support for pagination.
  - **SDK Method**: `client.threads.list()`

- **Get Thread**: `GET /threads/:thread_id`
  - **Description**: Retrieves the details and history of a specific thread.
  - **SDK Method**: `client.threads.get(threadId)`

- **Create Thread**: `POST /threads`
  - **Description**: Creates a new, empty thread.
  - **SDK Method**: `client.threads.create()`
