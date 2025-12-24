# Deep Agent UI - UI Architecture

This document provides an overview of the frontend architecture of the `deepagent-ui`.

## Technology Stack

-   **Framework**: [Next.js](https://nextjs.org/) (React)
-   **Language**: [TypeScript](https://www.typescriptlang.org/)
-   **Styling**: [Tailwind CSS](https://tailwindcss.com/)
-   **UI Components**: [shadcn/ui](https://ui.shadcn.com/)
-   **API Communication**: `@langchain/langgraph-sdk`

## Component Hierarchy

The UI is structured around a main `HomePage` component, which is further divided into a hierarchy of smaller, reusable components.

-   `HomePage`: The root component that manages the overall layout and application state.
    -   `ConfigDialog`: A dialog for configuring the `deploymentUrl` and `assistantId`.
    -   `ResizablePanelGroup`: Manages the resizable layout of the thread list and chat interface.
        -   `ThreadList`: Displays a list of conversation threads and handles thread selection.
        -   `ChatInterface`: The main chat window where users interact with the assistant.
            -   `MessageList`: Renders the list of messages in the current thread.
            -   `MessageInput`: The input field for users to type and send messages.

## State Management

The application's state is managed using a combination of React's built-in state management (`useState`, `useContext`) and the `nuqs` library for managing state in URL query parameters.

-   **Configuration State**: The `deploymentUrl` and `assistantId` are stored in local storage and managed by the `HomePage` component.
-   **Thread State**: The current `threadId` is managed using `useQueryState` from `nuqs`, which keeps the thread ID in the URL's query string.
-   **Chat State**: The `ChatProvider` uses React Context to manage the state of the current chat, including the message history and the active assistant.

## Data Flow

The data flow is unidirectional, following the standard React pattern.

1.  **Configuration**: The `HomePage` component reads the configuration from local storage and provides it to the `ClientProvider`.
2.  **API Client**: The `ClientProvider` creates an API client instance and makes it available to all child components via the `useClient` hook.
3.  **Thread and Chat Data**: The `ThreadList` and `ChatInterface` components use the `useClient` hook to fetch data from the API and render it.
4.  **User Actions**: User actions, such as sending a message, trigger API calls that update the backend data and then re-render the UI with the new state.
