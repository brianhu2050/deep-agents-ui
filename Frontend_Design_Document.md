# Frontend Design Document

This document outlines the design of the frontend UI, including the components and the information they display.

## Main Components

### 1. Configuration Modal

*   **Purpose:** Allows the user to configure the connection to the backend.
*   **Displayed Information:**
    *   **Deployment URL:** Input field for the backend URL.
    *   **Assistant ID:** Input field for the assistant ID.
    *   **LangSmith API Key:** Input field for the authentication key.
*   **Actions:**
    *   `Save`: Saves the configuration to `localStorage`.
    *   `Cancel`: Closes the modal without saving.

### 2. Thread List

*   **Purpose:** Displays a list of conversation threads.
*   **Displayed Information (for each thread):**
    *   **Title:** The title of the thread (derived from the first human message).
    *   **Description:** a summary of the first ai message.
    *   **Last Updated:** The timestamp of the last update.
    *   **Status:** The current status of the thread.
*   **Actions:**
    *   `Click`: Selects a thread to view in the chat view.
    *   `New Thread`: Creates a new conversation thread.

### 3. Chat View

*   **Purpose:** Displays the messages of a selected thread and allows the user to interact with the assistant.
*   **Displayed Information:**
    *   **Messages:** A list of messages, with clear distinction between human and AI messages.
    *   **Message Content:** The text content of each message.
    *   **Timestamps:** The time each message was sent.
    *   **Status Indicator:** Shows the current status of the chat stream (e.g., `connected`, `disconnected`, `loading`).
*   **Actions:**
    *   `Send Message`: Sends a new message to the assistant.
    *   `Attach File`: Allows the user to attach files to the conversation.

### 4. Input Area

*   **Purpose:** Provides a text input for the user to type messages.
*   **Displayed Information:**
    *   **Placeholder Text:** "Type a message..."
*   **Actions:**
    *   `Submit`: Sends the message when the user presses Enter or clicks the send button.

## Data Flow

1.  **Configuration:** The user provides the backend configuration, which is stored in `localStorage`.
2.  **Thread Loading:** The `useThreads` hook fetches the list of threads from the backend and displays them in the thread list.
3.  **Chat Interaction:** When a thread is selected, the `useChat` hook is initialized with the thread ID. It establishes a WebSocket connection and manages the real-time message flow, updating the chat view as new messages are sent and received.

This design ensures a clear separation of concerns, with dedicated components for configuration, thread management, and chat interaction, providing a smooth and intuitive user experience.
