# Deep Agent UI - API Interaction Details

This document details the sequence of API calls for key user actions within the `deepagent-ui`.

## 1. Application Initialization and Configuration

When the user first opens the application, the UI checks for a saved configuration. If no configuration is found, the user is prompted to enter the `deploymentUrl` and `assistantId`.

1.  **UI**: Checks local storage for a saved configuration.
2.  **UI**: If no configuration is found, it displays a settings dialog.
3.  **User**: Enters the `deploymentUrl` and `assistantId`.
4.  **UI**: Saves the configuration to local storage.

## 2. Creating a New Thread

When the user clicks the "New Thread" button, the following sequence occurs:

1.  **UI**: Makes a `POST` request to the `/threads` endpoint to create a new thread.
2.  **API**: Returns a `Thread` object with a new `thread_id`.
3.  **UI**: Clears the chat interface and stores the new `thread_id`.

## 3. Sending a Message

When the user sends a message in the chat interface:

1.  **UI**: Makes a `POST` request to the `/runs/stream` endpoint with the current `thread_id`, `assistant_id`, and a list of messages (including the new one).
2.  **API**: Begins a new run and streams back the response in chunks.
3.  **UI**: Renders the incoming stream of messages in the chat interface.

## 4. Switching Threads

When the user selects a different thread from the thread list:

1.  **UI**: Retrieves the `thread_id` of the selected thread.
2.  **UI**: Makes a `GET` request to `/threads/{thread_id}/history` (or a similar endpoint, depending on the exact API) to fetch the message history for that thread.
3.  **API**: Returns the list of messages for the selected thread.
4.  **UI**: Renders the message history in the chat interface.
