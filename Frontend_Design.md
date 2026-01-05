# Deep Agent UI - Frontend Design

## Introduction

This document outlines the frontend design of the `deep-agent-ui`. The application is built with Next.js and React, and it uses a component-based architecture to manage its functionality. The design is centered around providing a real-time, interactive chat experience.

## Core Components and Hooks

The frontend is composed of several key components and hooks that work together to manage the application's state and UI.

### `ClientProvider`

-   **Purpose**: This is a React Context provider that initializes and manages the `@langchain/langgraph-sdk` `Client` instance.
-   **Functionality**: It takes the `deploymentUrl` and `apiKey` as props and creates a `Client` that is then made available to all child components. This ensures that the application has a single, consistent way of interacting with the backend.

### `ChatProvider`

-   **Purpose**: This provider manages the chat-specific state and logic.
-   **Functionality**: It wraps the main chat interface and uses the `useChat` hook to manage the real-time message stream. It takes the active `assistant` and the current `thread` as props and provides the chat state and actions to its children.

### `useChat` Hook

-   **Purpose**: This is the core custom hook that encapsulates the logic for the real-time chat.
-   **Functionality**: It uses the `useStream` hook from the `@langchain/langgraph-sdk/react` to establish and manage the WebSocket connection. It handles sending messages, receiving stream events, and managing the overall chat state, including messages, to-do lists, and other shared data.

### `ChatInterface`

-   **Purpose**: This is the main component that renders the chat UI.
-   **Functionality**: It consumes the `ChatContext` to get the chat state and functions. It displays the message history, provides an input field for the user to send new messages, and renders any other UI elements based on the current state (e.g., to-do lists, files).

### `ThreadList`

-   **Purpose**: This component displays the list of chat threads.
-   **Functionality**: It fetches the list of threads from the backend and allows the user to select a thread to view. It interacts with the `useQueryState` hook to manage the `threadId` in the URL, which in turn triggers the `ChatProvider` to load the selected thread.

## UI Flow

The user interface flow is designed to be intuitive and responsive.

1.  **Configuration**: On the first visit, the user is prompted to configure the `deploymentUrl` and `apiKey`. This information is saved to local storage for future sessions.
2.  **Thread Selection**: The `ThreadList` component is displayed, showing the user's chat history. The user can select a thread to continue a conversation or start a new one.
3.  **Chatting**: Once a thread is selected, the `ChatInterface` is displayed. The user can send messages, and the agent's responses are streamed back in real-time.
4.  **State Synchronization**: The UI automatically updates as new messages or state changes are received from the backend, ensuring a seamless and interactive experience.

This component-based architecture makes the application modular and easy to maintain. Each component has a clear responsibility, and the use of React hooks and Context allows for clean and efficient state management.
