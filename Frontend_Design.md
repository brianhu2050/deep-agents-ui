# Deep Agent UI - Frontend Design

This document outlines the frontend architecture of the `deep-agent-ui` application.

## 1. Technology Stack

-   **Framework**: Next.js (React)
-   **Language**: TypeScript
-   **Styling**: Tailwind CSS with shadcn/ui components
-   **API Communication**: `@langchain/langgraph-sdk`
-   **State Management**: React Context, `nuqs` for URL query state

## 2. Project Structure

```
src/
├── app/         # Main application pages and components
│   ├── components/
│   ├── hooks/
│   └── page.tsx # Main entry point
├── components/  # Reusable UI components
├── lib/         # Utility functions and configuration
└── providers/   # React Context providers
```

## 3. Core Components and Logic

### 3.1. Configuration (`lib/config.ts`)

-   Handles saving and retrieving the backend configuration (`deploymentUrl`, `assistantId`, `langsmithApiKey`) from `localStorage`.
-   The `ConfigDialog` component provides a UI for users to input and save this configuration.

### 3.2. API Client (`providers/ClientProvider.tsx`)

-   Initializes the `@langchain/langgraph-sdk` `Client` instance.
-   Wraps the application in a `ClientContext`, making the client instance available to all child components via the `useClient` hook.
-   Handles the inclusion of the `X-Api-Key` header for authentication.

### 3.3. Chat State Management (`app/hooks/useChat.ts`)

-   The `useChat` hook is the core of the chat functionality.
-   It wraps the `@langchain/langgraph-sdk/react` `useStream` hook, which manages the WebSocket connection and message stream.
-   It provides functions for:
    -   Sending messages (`sendMessage`).
    -   Handling interruptions (`interrupt`, `resumeInterrupt`).
    -   Managing the stream's lifecycle (`continueStream`, `stopStream`).
-   The chat state (messages, todos, files, etc.) is derived from the `useStream` hook's values.

### 3.4. UI Components

-   `HomePage` (`app/page.tsx`): The main application component. It orchestrates the configuration, client provider, and chat interface.
-   `ChatInterface` (`app/components/ChatInterface.tsx`): Renders the chat messages, input form, and handles user interactions.
-   `ThreadList` (`app/components/ThreadList.tsx`): Displays the list of conversation threads and allows switching between them.
-   `ResizablePanelGroup`: From `shadcn/ui`, this component creates a resizable layout for the thread list and chat interface.

## 4. State Management Strategy

-   **Global State**:
    -   API client instance is managed by `ClientProvider`.
    -   Chat state is managed by `ChatProvider` and the `useChat` hook.
-   **URL State**:
    -   The active `threadId` and `assistantId` are stored in the URL query parameters using the `nuqs` library. This allows for bookmarking and sharing specific conversations.
-   **Local State**:
    -   Component-level state (e.g., dialog visibility) is managed using `useState`.

## 5. User Interaction Flow

1.  **Initial Load**: The app checks for a saved configuration in `localStorage`. If not found, it prompts the user with the `ConfigDialog`.
2.  **Configuration**: The user enters the backend URL and API key.
3.  **Assistant Fetching**: The app fetches the assistant details based on the configured `assistantId`.
4.  **Chat Interface**: The main chat interface is displayed.
5.  **Thread Selection**: The user can select an existing thread from the `ThreadList` or start a new one.
6.  **Sending Messages**: The user types a message and submits it. The `sendMessage` function in `useChat` sends the message to the backend via the WebSocket stream.
7.  **Receiving Messages**: The UI updates in real-time as new messages and data are received from the WebSocket stream.
8.  **Handling Interrupts**: If the backend sends an `interrupt`, the UI may display a prompt or tool form, allowing the user to provide input and resume the stream.
