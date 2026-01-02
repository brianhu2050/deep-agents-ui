# Deep Agent UI - 前端设计文档

本文档详细介绍了 `deep-agent-ui` 项目 `src/app/components` 目录下的核心 UI 组件，阐述了它们各自的功能、职责和显示的信息。

## 1. 总体布局

应用的主界面由一个可调整大小的三栏布局构成，分别是：
*   **左侧边栏 (`TasksFilesSidebar.tsx`)**: 显示任务、文件和配置信息。
*   **中间主区域 (`ChatInterface.tsx`)**: 核心聊天界面。
*   **右侧历史记录 (`ThreadList.tsx`)**: 展示历史会话列表。

---

## 2. 组件详解

### **`ChatInterface.tsx`**

这是用户与 Agent 交互的核心界面。

*   **功能**:
    *   显示完整的消息历史记录，包括用户输入、Agent 回复、工具调用和错误信息。
    *   提供一个输入框，供用户发送新消息。
    *   处理并显示正在进行中的流式响应。
    *   当 Agent 执行被中断时，显示中断提示（如 `ToolApprovalInterrupt.tsx`）。
*   **显示信息**:
    *   **消息列表**: 循环渲染 `ChatMessage.tsx` 组件来展示每一条消息。
    *   **加载状态**: 在等待 Agent 响应时，显示加载指示器。
    *   **中断提示**: 如果 `stream.interrupt` 存在，则渲染 `ToolApprovalInterrupt.tsx`。
    *   **输入区域**: 包含文本输入框和发送按钮。

---

### **`ChatMessage.tsx`**

用于渲染单条聊天消息。

*   **功能**:
    *   根据消息类型（`human`, `ai`, `tool`）和内容，以不同的样式展示消息。
    *   能够渲染 Markdown 格式的内容，包括代码块、列表和表格，这是通过 `MarkdownContent.tsx` 实现的。
    *   如果消息是工具调用 (`tool`)，则渲染 `ToolCallBox.tsx` 来展示工具名称和输入参数。
*   **显示信息**:
    *   消息发送者头像或图标。
    *   消息内容（文本或工具调用信息）。
    *   消息元数据（例如，时间戳，如果可用）。

---

### **`ThreadList.tsx`**

显示在右侧边栏，用于展示和管理历史会话。

*   **功能**:
    *   调用 `useThreads` 挂钩来获取分页的线程列表。
    *   以列表形式展示每个线程的摘要信息。
    *   允许用户点击切换到不同的线程。
    *   支持无限滚动加载更多历史记录。
*   **显示信息**:
    *   **线程标题**: 通常是用户的第一条消息摘要。
    *   **线程描述**: 通常是 Agent 的第一条回复摘要。
    *   **更新时间**: 线程最后一次更新的时间。
    *   **加载状态**: 在获取数据时显示骨架屏（Skeleton）。

---

### **`TasksFilesSidebar.tsx`**

显示在左侧边栏，用于展示 Agent 的内部状态，如任务和文件。

*   **功能**:
    *   分为多个选项卡（Tabs），分别展示 "Tasks" (任务)、"Files" (文件) 和 "Settings" (设置)。
    *   **Tasks**: 显示从 `stream.values.todos` 获取的待办事项列表。
    *   **Files**: 显示从 `stream.values.files` 获取的文件列表，并允许用户查看文件内容（通过 `FileViewDialog.tsx`）。
    *   **Settings**: 渲染 `ConfigDialog.tsx`，允许用户配置后端连接信息。
*   **显示信息**:
    *   任务列表（每个任务包含标题和状态）。
    *   文件列表（每个文件包含文件名）。
    *   配置设置（API URL, Assistant ID, API Key）。

---

### **`ToolApprovalInterrupt.tsx`**

当 Agent 执行需要用户批准工具调用时，会显示此组件。

*   **功能**:
    *   清晰地展示待批准的一个或多个工具调用。
    *   为每个工具调用渲染一个 `ToolCallBox.tsx`。
    *   提供 "Continue" 和 "Stop" 按钮，让用户决定是批准执行还是终止流程。
*   **显示信息**:
    *   中断提示信息。
    *   待执行的工具名称、参数。

---

### **`ToolCallBox.tsx`**

一个专门用于格式化和显示工具调用信息的组件。

*   **功能**:
    *   以清晰的结构化格式（通常是 JSON）展示工具的名称和传递给它的输入参数。
*   **显示信息**:
    *   工具图标和名称。
    *   格式化后的工具输入数据。

---

### **`ConfigDialog.tsx`**

一个弹窗组件，用于配置应用的连接设置。

*   **功能**:
    *   提供输入字段，让用户设置或修改后端的 `deploymentUrl`、`assistantId` 和 `langsmithApiKey`。
    *   将配置信息保存到浏览器的 `localStorage` 中。
*   **显示信息**:
    *   三个输入框及其对应的标签。
    *   一个 "Save" 按钮。

---

### **`FileViewDialog.tsx`**

一个弹窗组件，用于显示文件的内容。

*   **功能**:
    *   接收文件名和文件内容作为 props。
    *   在弹窗中以预格式化的文本展示文件内容。
*   **显示信息**:
    *   文件标题（文件名）。
    *   文件内容。

---

### **`MarkdownContent.tsx`**

负责将 Markdown 字符串渲染为 HTML。

*   **功能**:
    *   使用 `react-markdown` 和相关插件来解析和渲染 Markdown。
    *   支持代码高亮、表格、列表等常见的 Markdown 语法。
*   **显示信息**:
    *   格式化后的富文本内容。

---

### **`SubAgentIndicator.tsx`**

用于在 UI 中显示当前活动的子代理（Sub-Agent）的状态。

*   **功能**:
    *   当 `stream.metadata` 中包含 `sub_agent` 信息时，此组件会显示一个指示器。
    *   指示器会显示当前正在工作的子代理的名称。
*   **显示信息**:
    *   子代理名称。
    *   一个可视化的状态指示灯或图标。
