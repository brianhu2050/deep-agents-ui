# API 定义

本文档为 `deep-agent-ui` 使用的后端 API 提供了详细的定义。

## WebSocket API

WebSocket API 用于 UI 和后端之间的实时双向通信。

### 消息格式

所有 WebSocket 消息都采用 JSON 格式。

#### 客户端到服务器

-   **`submit`**：向后端发送输入。
    -   **`input`** (object)：包含要处理的数据。
        -   **`messages`** (array)：要发送到线程的消息数组。
    -   **`config`** (object, optional)：调用的配置选项。
        -   **`recursion_limit`** (number, optional)：在中止之前允许的递归深度。

#### 服务器到客户端

-   **`stream`**：来自后端的流式更新。
    -   **`messages`** (array)：线程中消息的完整列表。
    -   **`values`** (object)：应用程序的当前状态。
        -   **`todos`** (array)：待办事项列表。
        -   **`files`** (object)：与线程关联的文件的字典。
        -   **`email`** (object)：电子邮件草稿。
    -   **`interrupt`** (object, optional)：当流被中断时，此对象包含有关中断的信息。

## RESTful API

RESTful API 用于一次性请求，例如更新线程状态。

### `PATCH /threads/{threadId}`

更新现有线程的状态。

#### 参数

-   **`threadId`** (string, required)：要更新的线程的 ID。

#### 请求体

-   **`values`** (object, required)：要更新的状态值的字典。
    -   **`files`** (object, optional)：要添加到线程或在线程中更新的文件的字典，其中键是文件名，值是文件内容。

#### 响应

-   **`200 OK`**：线程状态已成功更新。