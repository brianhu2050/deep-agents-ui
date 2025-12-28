# Deep Agent UI - 完整设计文档

## 1. 概述

本文件详细介绍了 Deep Agent UI 项目的设计与架构，旨在为开发人员提供全面的参考。文档内容涵盖了后端 API、前后端交互、API 接口定义以及前端 UI 设计。

## 2. 系统架构

Deep Agent UI 是一个前端应用程序，用于与基于 LangGraph 构建的后端代理进行交互。其核心通信机制依赖于 `@langchain/langgraph-sdk`，该库同时支持用于实时聊天的 WebSocket 和用于其他数据操作的 RESTful API。

### 主要特点：

*   **实时通信**：通过 WebSocket 实现与后端代理的实时聊天功能。
*   **配置灵活**：支持通过 UI 界面配置后端服务的 URL、代理 ID 和 API 密钥。
*   **线程管理**：提供对会话线程的创建、搜索和状态更新功能。

## 3. 前后端交互

下面的序列图清晰地展示了前端 UI 与后端 API 之间的主要交互流程：

![交互流程图](Interaction_Diagram.svg)

## 4. 后端 API 文档

### 4.1. 认证机制

所有对后端 API 的请求都必须通过 API 密钥进行认证。密钥需包含在 HTTP 请求的 `X-Api-Key` 头中。

```json
{
  "X-Api-Key": "YOUR_API_KEY"
}
```

### 4.2. 配置信息

前端应用依赖以下配置信息与后端建立连接：

*   `deploymentUrl`: 后端服务的部署 URL。
*   `assistantId`: 要交互的代理 ID。
*   `langsmithApiKey`: 用于认证的 API 密钥。

此配置存储在浏览器的 `localStorage` 中，键为 `deep-agent-config`。

### 4.3. API 端点

#### 线程 (Threads)

*   **`POST /threads`**
    *   **描述**: 创建一个新的会话线程。
    *   **请求体**: 线程的初始状态。
    *   **响应**: 已创建的线程对象。

*   **`GET /threads`**
    *   **描述**: 搜索并获取线程列表。
    *   **查询参数**:
        *   `limit`: 返回的线程数量上限。
        *   `offset`: 跳过的线程数量。
        *   `status`: 根据状态筛选线程。
    *   **响应**: 线程对象数组。

*   **`PUT /threads/{thread_id}`**
    *   **描述**: 更新指定线程的状态。
    *   **路径参数**: `thread_id` - 线程的唯一标识。
    *   **请求体**: 需要更新的状态值。
    *   **响应**: 更新后的线程对象。

#### WebSocket

*   **`ws://<deploymentUrl>/ws`**
    *   **描述**: 用于实时聊天的 WebSocket 端点。SDK 中的 `useStream` 钩子负责管理连接和消息传输。

## 5. API 接口定义

### 5.1. 数据结构

#### `Thread`

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `thread_id` | string | 线程的唯一标识符。 |
| `status` | string | 线程状态，如 `active`。 |
| `values` | object | 包含线程当前状态的对象。 |

#### `Message`

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `id` | string | 消息的唯一标识符。 |
| `type` | string | 消息类型，如 `human` 或 `ai`。 |
| `content` | string | 消息内容。 |

### 5.2. 端点详情

#### `GET /threads`

*   **描述**: 搜索线程。
*   **响应 (200 OK)**:
    ```json
    [
      {
        "thread_id": "thread_abc123",
        "status": "active",
        "values": { ... }
      }
    ]
    ```

## 6. 前端设计文档

### 6.1. 主要组件

#### 1. 配置弹窗 (Configuration Modal)

*   **用途**: 让用户输入连接后端所需的信息。
*   **显示信息**:
    *   后端部署 URL 输入框。
    *   代理 ID 输入框。
    *   API 密钥输入框。

#### 2. 线程列表 (Thread List)

*   **用途**: 展示用户的会话线程。
*   **显示信息**:
    *   **标题**: 根据首条消息生成。
    *   **最后更新时间**。
    *   **状态**。

#### 3. 聊天视图 (Chat View)

*   **用途**: 显示选定线程的消息并进行交互。
*   **显示信息**:
    *   **消息列表**: 区分用户和 AI 的消息。
    *   **输入区域**: 用于发送新消息。
    *   **状态指示**: 显示连接状态。

### 6.2. 数据流

1.  **配置**: 用户提供后端配置，保存至 `localStorage`。
2.  **加载线程**: `useThreads` 钩子从后端获取线程列表。
3.  **实时聊天**: `useChat` 钩子通过 WebSocket 管理实时消息流，并更新聊天视图。
