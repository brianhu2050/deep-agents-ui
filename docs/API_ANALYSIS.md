# API 分析

本文档分析了 `deep-agent-ui` 与其后端 LangGraph 服务之间的 API 交互。

## 概述

UI 使用 `@langchain/langgraph-sdk` 与后端进行通信。该 SDK 结合使用了 WebSocket 进行实时双向通信和 RESTful API 进行标准 HTTP 请求。

## WebSocket 交互

大部分的实时交互，例如发送消息和接收更新，都是通过 WebSocket 连接处理的。`useStream` 钩子负责管理这种通信。

### 发送事件

-   **`stream.submit(input, { config })`**：此函数用于向后端发送消息。
    -   `input`：一个包含 `messages` 数组的对象。
    -   `config`：一个包含 `recursion_limit` 等参数的配置对象。

### 接收事件

UI 侦听多个事件以接收来自后端的数据流。这些事件提供了有关流状态、消息和中断的实时更新。

-   **`stream.messages`**：包含当前线程中所有消息的数组。
-   **`stream.values`**：一个包含应用程序状态的对象，包括 `todos`、`files` 和 `email`。
-   **`stream.interrupt`**：一个包含有关中断信息（例如需要工具调用）的对象。

## RESTful API 端点

除了 WebSocket 通信外，该应用程序还使用 RESTful API 端点进行特定操作。

### 更新线程状态

-   **`client.threads.updateState(threadId, { values: { files } })`**
    -   **方法**：`PATCH`
    -   **路径**：`/threads/{threadId}`
    -   **请求体**：
        ```json
        {
          "values": {
            "files": {
              "filename.ext": "file_content"
            }
          }
        }
        ```
    -   **描述**：此端点用于更新线程的状态，特别是用于上传或修改与线程关联的文件。