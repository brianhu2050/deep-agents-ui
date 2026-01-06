# Deep Agent UI 后端 API 定义

## 1. 概述

`Deep Agent UI` 与其后端 `LangGraph` 服务的交互，并非通过传统的 `RESTful API`，而是依赖于 `@langchain/langgraph-sdk` 提供的一套通信协议。这套协议结合了 `HTTP` 请求和 `WebSocket` 实时消息，形成了一种高效、事件驱动的交互模式。

从前端 `UI` 的视角来看，我们可以将这套协议理解为一种特殊的 `API`，它主要由两部分组成：

1.  **客户端操作 (Client Actions)**: 前端通过调用 `SDK` 提供的方法，向后端发送指令。这些操作通常是**触发性**的，用于启动或推进智能体的任务。
2.  **服务端事件 (Server Events)**: 后端通过 `WebSocket` 连接，向前端实时推送智能体的状态更新。这些事件是**响应性**的，用于驱动前端 `UI` 的刷新。

## 2. 通信端点

所有通信都基于一个基础的 `URL`，即在 `Client` 初始化时传入的 `deploymentUrl`。

- **HTTP 请求端点**: `SDK` 内部会将客户端操作（如 `stream.submit()`）转换为针对 `{deploymentUrl}` 的 `HTTP` `POST` 或 `PATCH` 请求。
- **WebSocket 连接端点**: `SDK` 会在 `{deploymentUrl}` 的基础上，建立一个 `WebSocket` 持久连接，用于接收服务端事件。

## 3. 核心数据结构: StateType

所有通信的核心，是围绕着 `StateType` 对象进行的。这是前后端之间共享的状态模型。

```typescript
export type StateType = {
  // 消息列表，包含了人与智能体的所有对话历史
  messages: Array<{
    id: string; // 消息的唯一标识
    type: "human" | "ai" | "tool"; // 消息类型
    content: string; // 消息内容
  }>;

  // 待办事项列表
  todos: Array<{
    id: string; // 待办事项的唯一标识
    task: string; // 任务描述
    done: boolean; // 是否完成
  }>;

  // 文件系统状态，一个键值对，键为文件名，值为文件内容
  files: Record<string, string>;

  // 邮件相关信息 (可选)
  email?: {
    id?: string;
    subject?: string;
    page_content?: string;
  };

  // 其他用于驱动 UI 渲染的动态数据 (可选)
  ui?: any;
};
```

## 4. 客户端操作 (Client Actions)

以下是前端 `UI` 可以发起的主要操作，这些操作最终会由 `SDK` 转换为对后端的请求。

### 4.1. `stream.submit(payload, config)`

- **功能**: 提交用户输入或启动/继续智能体的执行流程。这是最核心的操作。
- **参数**:
    - `payload` (`object` | `undefined`):
        - 当提供 `{ messages: [newMessage] }` 时，表示用户发送了一条新消息。
        - 当为 `undefined` 时，通常用于在某个断点后继续执行。
    - `config` (`object`):
        - `config`: 智能体执行的配置，如 `{ recursion_limit: 100 }`。
        - `interruptBefore`: 在哪些步骤之前暂停，如 `["tools"]`。
        - `interruptAfter`: 在哪些步骤之后暂停，如 `["tools"]`。
        - `checkpoint`: 从指定的历史快照（`Checkpoint`）恢复执行。
- **触发时机**: 用户发送消息、点击“继续”按钮、重试某个步骤等。

### 4.2. `client.threads.updateState(threadId, { values: { files } })`

- **功能**: 直接更新指定对话线程（`Thread`）的状态。
- **参数**:
    - `threadId` (`string`): 要更新状态的线程 `ID`。
    - `values` (`object`): 一个包含要更新的状态片段的对象。在当前 `UI` 中，主要用于更新 `files` 字段。
- **触发时机**: 用户在前端修改了文件内容后。

## 5. 服务端事件 (Server Events)

当客户端操作触发了后端智能体的执行后，后端会通过 `WebSocket` 连接，实时地向前端推送一个或多个事件。

### 5.1. 状态更新事件

- **事件名**: (无特定事件名，表现为 `useStream` 钩子 `values` 属性的更新)
- **负载 (Payload)**: 一个完整的、最新的 `StateType` 对象。
- **描述**: 这是最主要的事件。每当后端智能体的状态发生任何变化（例如，收到新消息、工具执行完成、文件被修改等），后端都会将**整个 `StateType`** 的最新快照推送给前端。前端收到后，用这个新状态完全替换旧状态，并据此重新渲染界面。
- **触发时机**: 智能体执行过程中的任何状态变更点。

### 5.2. 中断事件 (`interrupt`)

- **事件名**: (无特定事件名，表现为 `useStream` 钩子 `interrupt` 属性变为非 `null`)
- **负载 (Payload)**: 一个包含了中断信息的对象，告知前端为何中断，以及提供了哪些可行的后续操作。
- **描述**: 当智能体的执行流程根据 `interruptBefore` 或 `interruptAfter` 配置暂停时，会触发此事件。`UI` 可以利用这个事件，向用户展示调试选项，如“单步执行”、“修改后重试”等。
- **触发时机**: 智能体执行到达预设的断点时。
