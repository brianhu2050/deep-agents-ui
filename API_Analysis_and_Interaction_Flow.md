# API 分析与交互流程

## 概述

Deep Agent UI 的前端与后端服务通过一种混合通信模型进行交互，该模型结合了传统的 RESTful API 调用和实时的 WebSocket 连接。这种设计旨在同时兼顾状态管理的稳定性和消息交换的即时性。

核心的交互逻辑由 `@langchain/langgraph-sdk` 库在前端进行处理，它封装了与后端通信的复杂性。

## 通信模型

### 1. RESTful API - 用于线程管理

- **目的**: 主要负责处理对话线程（Threads）的生命周期管理，包括创建、检索、更新和查询。
- **特点**:
  - **无状态**: 每个请求都是独立的，包含了处理该请求所需的所有信息。
  - **标准化**: 遵循标准的 HTTP 方法（如 GET, POST），易于理解和调试。
  - **分页与过滤**: 支持对大量线程数据进行分页和条件过滤，如 `useThreads.ts` 中所示，通过 `limit` 和 `offset` 参数来获取线程列表。

### 2. WebSocket - 用于实时聊天

- **目的**: 在用户与助手之间建立一个持久的双向通信通道，用于实时发送和接收消息。
- **特点**:
  - **有状态**: 连接一旦建立，便会保持，直到任一端断开。
  - **低延迟**: 消息可以被服务器主动推送至客户端，无需客户端轮询，极大地降低了延迟。
  - **实时性**: 非常适合需要即时反馈的聊天应用场景，如 `useChat.ts` 中利用 `useStream` hook 实现的功能。

## 认证机制

无论是 RESTful API 请求还是 WebSocket 连接，认证都是通过在 HTTP header 中包含一个 API 密钥来完成的。

- **Header**: `X-Api-Key`
- **值**: 用户的 LangSmith API 密钥

## 交互流程图

下面的图表展示了从用户打开应用到进行实时聊天的完整交互流程。

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend API (RESTful)
    participant Backend (WebSocket)

    User->>Frontend: 打开应用
    Frontend->>Backend API (RESTful): (GET /threads/search) 请求对话线程列表
    Backend API (RESTful)-->>Frontend: 返回线程列表
    Frontend->>User: 显示对话线程列表

    User->>Frontend: 选择一个线程或创建新线程
    Frontend->>Backend (WebSocket): 建立 WebSocket 连接
    Backend (WebSocket)-->>Frontend: 连接已建立

    User->>Frontend: 输入并发送消息
    Frontend->>Backend (WebSocket): (stream.submit) 发送消息数据
    Backend (WebSocket)-->>Frontend: (stream) 推送实时消息更新
    Frontend->>User: 显示新消息

    loop 实时交互
        User->>Frontend: 发送更多消息
        Frontend->>Backend (WebSocket): 发送数据
        Backend (WebSocket)-->>Frontend: 推送更新
        Frontend->>User: 实时显示
    end

    User->>Frontend: 切换或关闭线程
    Frontend->>Backend (WebSocket): 关闭 WebSocket 连接
```
