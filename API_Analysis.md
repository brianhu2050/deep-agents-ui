# Deep Agent UI API Analysis

## 1. 概述

`deep-agent-ui` 前端通过 `@langchain/langgraph-sdk` 库与 LangGraph 后端进行通信。这种通信是双模式的：

- **RESTful API**: 用于管理操作，如获取线程历史记录和更新线程状态。
- **WebSocket**: 用于在聊天界面内进行实时、双向通信。

所有 API 请求都需要通过 `X-Api-Key` HTTP 头进行认证。

## 2. 通信协议

### 2.1. RESTful API

RESTful API 用于非实时、基于请求-响应的交互。

- **获取线程**:
  - **SDK 方法**: `client.threads.search()`
  - **描述**: 此方法用于检索一个分页的线程列表。它支持按更新时间排序和按状态过滤。
  - **用例**: 在主页上显示聊天历史记录。

- **更新线程状态**:
  - **SDK 方法**: `client.threads.updateState()`
  - **描述**: 此方法用于修改特定线程的状态。例如，它可以用来更新与线程关联的文件。
  - **用例**: 当用户在聊天中上传或修改文件时。

### 2.2. WebSocket

WebSocket 用于在聊天会话期间进行实时通信。

- **SDK Hook**: `useStream()`
  - **描述**: 这个来自 `@langchain/langgraph-sdk/react` 的 React hook 建立了一个到后端的持久 WebSocket 连接。它处理聊天消息的流式传输、状态更新和其他实时事件。
  - **用例**:
    - 将用户的消息发送到后端。
    - 从后端接收 AI 生成的消息和状态更新。
    - 处理中断，以便在代理执行过程中进行逐步调试。
