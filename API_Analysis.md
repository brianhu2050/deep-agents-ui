# Deep Agent UI - 后端 API 分析文档

## 1. 引言

本文档旨在深入分析 `deep-agent-ui` 前端应用与后端服务之间的应用程序接口（API）交互。通过对前端代码库的分析，我们揭示了其通信协议、认证机制和核心技术栈，为后端开发和整体系统理解提供清晰的指引。

## 2. 核心技术：@langchain/langgraph-sdk

`deep-agent-ui` 与后端的所有通信都通过 `@langchain/langgraph-sdk` 这个强大的软件开发工具包来完成。该 SDK 抽象了底层的网络请求细节，为前端提供了一套简洁、高效的接口，用于处理实时数据流和状态管理。

SDK 的使用意味着后端 API 的设计必须与 `@langchain/langgraph-sdk` 的规范兼容。

## 3. 通信协议

`deep-agent-ui` 采用了一种混合通信模型，结合了 WebSocket 的实时性和 RESTful API 的灵活性。

### 3.1. WebSocket 实时通信

前端应用的核心交互——实时聊天，是通过 WebSocket 实现的。

- **建立连接**: 前端使用 `@langchain/langgraph-sdk/react` 提供的 `useStream` hook 来初始化并管理与后端 WebSocket 服务器的持久连接。
- **数据流**: 连接建立后，后端可以通过此连接向前端实时推送更新，包括：
    - 新的聊天消息
    - 状态更新（例如，待办事项 `todos`、文件 `files` 等）
    - UI 控制指令
- **发送数据**: 前端通过调用 `stream.submit()` 函数向后端发送数据。此函数封装了发送消息、传递用户输入和控制流程的逻辑。这不仅限于发送用户的聊天内容，还包括执行中断、恢复等高级操作。

这种设计确保了聊天界面的即时响应和动态更新，为用户提供了流畅的交互体验。

### 3.2. RESTful API 状态管理

除了实时的 WebSocket 通信，应用还会在特定场景下使用传统的 RESTful API 请求来处理非实时性的、原子性的操作。

- **状态更新**: 代码分析显示，前端通过调用 `client.threads.updateState()` 方法来更新一个“线程”（thread）的持久化状态。这很可能对应于一个后端的 `PUT` 或 `PATCH` 请求。
- **其他操作**: 虽然代码中未明确显示，但可以合理推断，其他如获取历史线程列表、创建新线程等操作，也都是通过标准的 RESTful API 端点完成的。

这种混合模式的设计，使得实时性要求高的功能（如聊天）和事务性要求高的功能（如状态管理）都能得到高效处理。

## 4. 认证机制

API 的安全性通过 API 密钥（API Key）来保证。

- **请求头**: 每个发送到后端的请求（无论是 WebSocket 升级请求还是 RESTful API 请求）都必须在 HTTP 请求头中包含一个 `X-Api-Key` 字段。
- **密钥提供**: 该密钥由前端在初始化 `Client` 实例时提供，并由 SDK 自动附加到所有后续请求中。

后端服务需要实现相应的中间件或逻辑，来验证这个密钥的有效性。

## 5. 数据格式

所有在前端和后端之间交换的数据都采用 **JSON (JavaScript Object Notation)** 格式。这确保了跨语言和平台的兼容性，并且易于解析和生成。

## 6. 总结

`deep-agent-ui` 的后端 API 是一个现代化的、为实时应用量身定制的接口。它以 `@langchain/langgraph-sdk` 为核心，巧妙地结合了 WebSocket 和 RESTful API，实现了高效的实时通信和可靠的状态管理。

任何为 `deep-agent-ui` 开发或集成的后端服务，都必须遵循以下核心原则：

- **提供兼容 `@langchain/langgraph-sdk` 的 WebSocket 端点**，用于处理实时数据流。
- **提供一系列 RESTful API 端点**，用于管理线程（threads）的生命周期和状态。
- **实现基于 `X-Api-Key` 请求头的认证机制**。
- **所有数据交换均使用 JSON 格式**。
