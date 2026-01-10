# Deep Agent UI API 分析

## 概述

`deep-agent-ui` 前端应用通过 `@langchain/langgraph-sdk` 与后端服务进行通信。这种方式有别于传统的RESTful API，它采用WebSocket协议，在客户端和服务器之间建立了一个持久性的双向连接。

这种设计使得服务器能够主动向客户端推送更新，从而实现了前端UI的实时刷新。

## 核心技术：`@langchain/langgraph-sdk`

项目中，我们利用了`@langchain/langgraph-sdk/react`中的`useStream`钩子（hook）来处理通信。这个钩子封装了与后端WebSocket连接的复杂性，为我们提供了一个简洁的API，用于发送和接收数据。

### `ClientProvider`

`ClientProvider`是负责配置和实例化SDK客户端的组件。它接收API的URL和认证所需的密钥作为参数，并将创建的客户端实例通过React的上下文（Context）在整个应用中共享。

### `useChat` 钩子

`useChat`钩子是UI与后端API交互的核心。它利用`useStream`钩子来管理聊天会话，其主要功能包括：

- **发送消息**: 通过调用`stream.submit()`函数，将用户的输入（例如，文本消息）发送到后端。
- **接收状态更新**: 实时接收从后端发送的`messages`、`todos`和`files`等状态更新。
- **管理会话**: 处理会话的生命周期，例如创建新会话（thread）以及在页面加载时重新连接。

## 通信协议：WebSocket

所有在前端和后端之间的数据交换都是通过WebSocket连接进行的。当用户发送消息时，SDK会将这些信息打包并通过WebSocket发送。相应地，当后端的状态发生变化时（例如，AI助手生成了新的回复），它会通过同一个WebSocket连接将更新推送到前端。

## 结论

`deep-agent-ui`采用了一种现代的、事件驱动的架构，通过`@langchain/langgraph-sdk`和WebSocket，实现了前端和后端之间高效、实时的通信。这种方式不仅提升了用户体验，也简化了前端的状态管理逻辑。
