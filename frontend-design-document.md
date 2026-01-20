# Deep Agent UI - 前端设计文档

## 1. 设计理念

Deep Agent UI 的核心设计理念是提供一个**透明、可控、对开发者友好**的界面，用于与复杂的 AI 智能代理（Deep Agents）进行交互。用户不仅能进行常规的聊天对话，还能深入了解代理的内部状态、单步调试其执行过程，并直接管理其文件系统。

## 2. 整体布局

界面采用经典的三栏式布局：

- **左侧边栏 (Resizable)**：显示历史对话线程列表，方便用户快速切换和回顾。
- **主内容区 (Main)**：当前的对话界面，是用户与 AI 交互的核心区域。
- **右侧边栏 (Resizable)**：展示当前对话线程的上下文信息，包括**任务列表 (Todos)** 和**文件系统 (Files)**。

## 3. 核心组件与功能

### 3.1 配置对话框 (`ConfigDialog`)

- **触发方式**：页面加载时自动弹出（如果未配置），或通过顶部的 "Settings" 按钮手动打开。
- **功能**：
  1.  **Deployment URL**: 设置后端 LangGraph 服务的地址。
  2.  **Assistant ID**: 指定要交互的智能助理 ID。
  3.  **LangSmith API Key** (可选): 提供 LangSmith 的 API 密钥，用于访问需要认证的服务。
- **数据流**：用户输入的值会被保存在浏览器的 `localStorage` 中，并通过 `ClientProvider` 初始化 API 客户端。

### 3.2 线程列表 (`ThreadList`)

- **位置**：左侧边栏。
- **功能**：
  1.  显示最近的对话线程，按更新时间倒序排列。
  2.  每个条目显示线程的**标题**（第一句用户消息的摘要）和**描述**（第一句 AI 回复的摘要）。
  3.  点击某个线程，可以切换到该对话。
  4.  顶部提供 "New Chat" 按钮，用于创建新的对话线程。
- **数据流**：通过 `useThreads` 钩子（内部使用 `useSWRInfinite`）从后端的 `GET /threads` 接口分页加载数据。

### 3.3 聊天界面 (`ChatInterface`)

- **位置**：主内容区。
- **功能**：
  1.  **消息展示 (`ChatMessage`)**:
      - 区分并展示不同角色（`human`, `ai`, `tool`）的消息。
      - AI 消息内容支持 Markdown 渲染 (`MarkdownContent`)。
      - 工具调用（`tool_code`）和其输出（`tool_result`）会以结构化的形式（`ToolCallBox`）展示。
  2.  **用户输入框**:
      - 用户在此输入文本信息。
      - 支持发送多行消息。
  3.  **调试与控制**:
      - 提供 "Debug Mode" 开关，允许用户单步执行代理。
      - 在中断（Interrupt）时，会显示 `ToolApprovalInterrupt` 组件，让用户可以批准或拒绝工具调用。
- **数据流**：核心逻辑由 `useChat` 钩子驱动，通过 WebSocket (`useStream`) 与后端实时同步状态。用户发送消息调用 `sendMessage`，批准工具调用则调用 `resumeInterrupt`。

### 3.4 任务与文件侧边栏 (`TasksFilesSidebar`)

- **位置**：右侧边栏。
- **功能**：
  1.  **任务列表 (Todos)**:
      - 实时显示从后端同步的待办事项列表。
      - 通常由 AI 代理在执行规划时填充。
  2.  **文件浏览器 (Files)**:
      - 实时展示 AI 代理工作目录中的文件列表。
      - 用户可以点击文件名，通过 `FileViewDialog` 查看文件内容。
- **数据流**：`todos` 和 `files` 数据直接从 `useChat` -> `stream.values` 中获取，由后端通过 WebSocket 实时推送更新。

## 4. 架构与数据流图

为了更直观地展示前端内部的架构，我将创建一个简化的组件关系和数据流图。

```mermaid
graph TD
    subgraph "Providers"
        ClientProvider
        ChatProvider
    end

    subgraph "UI Components"
        ConfigDialog
        Layout
        ThreadList
        ChatInterface
        TasksFilesSidebar
    end

    subgraph "Hooks"
        useClient
        useThreads
        useChat
    end

    %% Data Flow
    ConfigDialog -- Sets Config --> ClientProvider
    ClientProvider -- Provides Client --> useClient
    useClient -- Used By --> useThreads
    useClient -- Used By --> useChat

    useThreads -- Fetches Data --> ThreadList
    useChat -- Provides Data & Actions --> ChatInterface
    useChat -- Provides Data --> TasksFilesSidebar

    %% Component Hierarchy
    Layout --> ThreadList
    Layout --> ChatInterface
    Layout --> TasksFilesSidebar
```

我将把这个图也转换为 SVG，以便于查阅。
