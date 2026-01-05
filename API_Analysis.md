# Deep Agent UI - API Analysis

## Introduction

This document provides an analysis of the Application Programming Interface (API) used by the `deep-agent-ui` to communicate with its backend. Unlike traditional web applications that rely heavily on RESTful APIs for client-server interaction, `deep-agent-ui` leverages a real-time, stateful communication model facilitated by the `@langchain/langgraph-sdk`.

## Communication Protocol

The primary communication protocol is not a stateless REST API but a persistent **WebSocket connection**. This allows for real-time, bidirectional communication between the user interface and the LangGraph-based agent backend.

The `@langchain/langgraph-sdk` abstracts the complexity of managing this connection. While the SDK handles the real-time streaming, it also performs some standard HTTPS requests for specific operations like authentication and thread management.

### Key Components

-   **`@langchain/langgraph-sdk`**: This is the core library that enables the frontend to communicate with the LangGraph backend. It provides a `Client` class for making API calls and a `useStream` React hook for managing the real-time chat stream.
-   **`ClientProvider`**: This component initializes the SDK's `Client`. It is configured once with the necessary credentials and base URL, which are then made available to the rest of the application via a React Context.
-   **`useStream` Hook**: This hook from the SDK is the heart of the chat functionality. It establishes and maintains the WebSocket connection, handles sending user messages (`submit`), and receives the stream of events and data from the agent as they are generated.

## Configuration Parameters

The connection to the backend is configured through three main parameters:

1.  **`deploymentUrl`**: This is the base URL of the LangGraph agent backend. The SDK uses this URL to construct the endpoints for both the WebSocket connection and any auxiliary RESTful API calls.
2.  **`apiKey`**: This is the secret key used for authenticating with the backend. The SDK automatically includes this key in the `X-Api-Key` header for all outgoing requests, ensuring secure communication.
3.  **`assistantId`**: This identifier specifies which agent (or "assistant") on the backend the UI should interact with. The application uses this ID to fetch assistant details and initiate chat sessions.

## Interaction Flow

The interaction between the UI and the backend follows this general sequence:

1.  **Initialization**: The application starts, and the `ClientProvider` initializes the LangGraph `Client` with the user-provided `deploymentUrl` and `apiKey`.
2.  **Assistant Fetching**: The UI fetches details about the configured `assistantId` using a standard HTTPS GET request performed by the SDK (`client.assistants.get`).
3.  **WebSocket Connection**: The `useStream` hook is activated, which establishes a WebSocket connection to the backend to manage the chat thread.
4.  **Sending Messages**: When a user sends a message, the `stream.submit()` function is called. This sends the user's input and any other relevant payload to the backend over the WebSocket connection.
5.  **Receiving Real-Time Updates**: The backend processes the input and streams back a series of events, which can include new messages from the agent, tool calls, or state updates. The `useStream` hook receives these events in real-time and updates the UI accordingly.
6.  **Thread Management**: The SDK also makes RESTful calls to manage chat threads, such as creating a new thread, fetching its history, or updating its state (e.g., `client.threads.updateState`).

This hybrid approach, combining a primary WebSocket stream with secondary RESTful calls, provides a responsive, real-time user experience while still leveraging the reliability of HTTPS for critical, non-streaming operations.
