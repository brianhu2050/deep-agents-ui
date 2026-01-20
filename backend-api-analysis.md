# Deep Agent UI 后端 API 设计文档

## 1. 概述

本<em>UI</em>设计用于与基于 `LangGraph` 构建的智能助理（<em>Assistant</em>）后端进行交互。前端通过 `@langchain/langgraph-sdk` 与后端进行通信，该 <em>SDK</em> 抽象了底层的 <em>API</em> 细节，并通过 <em>WebSocket</em> 和 <em>RESTful API</em> 实现了实时数据交换和线程管理。

## 2. 核心概念

后端 <em>API</em> 主要围绕以下几个核心概念构建：

- **智能助理 (<em>Assistant</em>)**：代表一个具体的 <em>AI</em> 代理或图（<em>Graph</em>），是用户交互的主要对象。每个智能助理通过唯一的 `assistant_id` 来标识。
- **对话线程 (<em>Thread</em>)**：代表一次完整的用户对话，包含了从开始到结束的所有消息和状态。每个线程通过唯一的 `thread_id` 来标识。
- **消息 (<em>Message</em>)**：对话中的一条具体信息，可以是用户输入（`human`）或 <em>AI</em> 回复（`ai`）。
- **状态 (<em>State</em>)**：一个对话线程在某个时间点的快照，包含了当前的消息列表、文件、以及其他业务数据（如待办事项 `todos`、邮件 `email` 等）。
- **检查点 (<em>Checkpoint</em>)**：对话过程中的一个可回溯的节点，用于实现中断、继续、单步调试等功能。

## 3. 主要功能与交互流程

前端与后端的交互主要分为两大类：**实时通信**和**状态管理**。

### 3.1 实时通信 (WebSocket)

实时通信是整个系统的核心，前端通过 `useStream` 钩子建立一个持久化的 <em>WebSocket</em> 连接，用于实时接收和发送数据。

- **连接建立**：
  - 前端提供 `assistant_id` 和 `thread_id`（可选），向后端发起连接。
  - 如果 `thread_id` 为空，后端会创建一个新的对话线程并返回其 <em>ID</em>。
- **数据流 (<em>Stream</em>)**：
  - 连接建立后，后端会通过 <em>WebSocket</em> 实时推送（<em>push</em>）对话线程的状态更新。
  - 这些更新包括新消息的产生、工具调用、状态变化等。
- **提交操作 (<em>Submit</em>)**：
  - 前端通过 `stream.submit()` 方法向后端发送用户输入或控制指令。
  - 例如，发送一条新消息、批准一个工具调用、或者从某个检查点继续执行。

### 3.2 状态管理 (RESTful API)

除了实时通信，前端还需要通过常规的 <em>RESTful API</em> 来管理对话线程的元数据和持久化状态。

- **获取线程列表 (`GET /threads`)**：
  - 前端使用 `useSWRInfinite` 钩子，通过分页的方式从后端获取历史对话线程列表。
  - 可以根据状态（如 `open`, `resolved`）进行筛选。
  - 这个功能主要用于在左侧边栏展示历史对话。
- **更新线程状态 (`POST /threads/{thread_id}/state`)**：
  - 前端可以独立地更新一个线程的状态，例如上传或修改文件。
  - `useChat.ts` 中的 `setFiles` 函数就利用了这个接口来管理与对话相关的文件。

## 4. 总结

该后端 <em>API</em> 的设计是事件驱动和状态同步的。通过 <em>WebSocket</em> 实现低延迟的实时交互，同时利用 <em>RESTful API</em> 进行非实时的状态管理，有效地支撑了复杂的智能代理应用场景。前端的 `@langchain/langgraph-sdk` 在其中扮演了关键角色，极大地简化了前端的开发工作。
