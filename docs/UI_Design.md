# UI 设计文档

## 设计理念

Deepagents UI 旨在提供一个透明、可交互的 Agent 执行环境。它不仅展示对话内容，还实时展示 Agent 的内部状态（任务列表、文件系统）。

## 布局设计 (Responsive Three-Column)

### 1. 左侧栏：线程列表 (Thread List)

- **功能**: 管理历史对话。
- **组件**: `ThreadList.tsx`
- **主要元素**:
  - "New Thread" 按钮。
  - 搜索/过滤功能（按状态）。
  - 分页加载历史线程。
  - 显示线程标题和摘要（取自第一条对话）。

### 2. 中间区域：对话主界面 (Chat Interface)

- **功能**: 核心交互区域。
- **组件**: `ChatInterface.tsx`, `ChatMessage.tsx`
- **主要元素**:
  - 消息流：支持 Markdown、代码高亮。
  - 工具调用展示：透明展示 Agent 正在使用的工具及其输入输出。
  - 输入框：支持自动伸缩、快捷键发送。
  - 停止/重试按钮：控制流式执行。

### 3. 右侧栏/底部浮层：任务与文件 (Tasks & Files)

- **功能**: 展示 Agent 的执行进度和中间产物。
- **组件**: `TasksFilesSidebar.tsx`, `FileViewDialog.tsx`
- **主要元素**:
  - **任务看板**: 展示 `todos` 列表（Pending, In Progress, Completed）。
  - **文件系统**: 展示 `files` 字典，支持点击预览和编辑文件内容。

## 关键交互组件

### 工具审批 (ToolApprovalInterrupt)

当 Agent 请求执行敏感操作时弹出，显示操作详情并提供“批准”或“拒绝”按钮。

### 子代理指示器 (SubAgentIndicator)

当主 Agent 调用子代理时，通过缩进或特定图标标识执行层级。

## 状态管理

- **URL 状态同步**: 使用 `nuqs` 将 `threadId`、`assistantId` 等状态存储在 URL 中，支持页面刷新不丢失上下文。
- **全局 Context**:
  - `ClientProvider`: 提供 LangGraph SDK 实例。
  - `ChatProvider`: 维护当前对话的所有实时数据。
