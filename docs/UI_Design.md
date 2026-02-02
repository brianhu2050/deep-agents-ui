# DeepAgent UI 设计文档

## 1. 界面布局 (Layout)

DeepAgent UI 采用响应式分栏设计，主要分为三个区域：

### 1.1 侧边栏 (Sidebar) - 线程历史

- **功能**: 显示历史对话列表，支持搜索和分页。
- **关键组件**: `ThreadList.tsx`
- **状态显示**: 显示线程标题（通常是首条消息的摘要）和最后更新时间。

### 1.2 主界面 (Main Chat Area)

- **功能**: 核心对话区域。
- **关键组件**: `ChatInterface.tsx`, `ChatMessage.tsx`
- **特性**:
  - **自动滚动**: 使用 `use-stick-to-bottom` 确保新消息可见。
  - **Markdown 渲染**: 使用 `MarkdownContent.tsx` 渲染 AI 回复。
  - **工具调用展示**: `ToolCallBox.tsx` 显示中间处理步骤。

### 1.3 状态栏 (Meta Bar)

- **位置**: 输入框上方。
- **功能**: 实时显示当前线程的 `todos` 和 `files`。
- **交互**: 点击可展开查看详细的任务列表或文件列表。

## 2. 关键交互组件

### 2.1 任务列表 (Tasks)

- 根据 `todos` 状态展示。
- **图标指示**:
  - 绿色打勾: `completed`
  - 黄色时钟: `in_progress`
  - 灰色圆圈: `pending`

### 2.2 审批对话框 (Interrupt Handling)

- **组件**: `ToolApprovalInterrupt.tsx`
- **触发**: 当后端返回 `interrupt` 类型的数据流时弹出。
- **操作**: 用户可以选择“批准”或“拒绝”特定的工具调用。

### 2.3 配置对话框 (Settings)

- **组件**: `ConfigDialog.tsx`
- **存储**: 使用 `localStorage` 持久化 `deploymentUrl` 和 `assistantId`。

## 3. 视觉风格 (UI/UX)

- **框架**: Tailwind CSS + shadcn/ui。
- **配色**:
  - 主色调: 深色系背景 (#2F6868 辅助色)。
  - 字体: 标准无衬线字体系统。
- **响应式**: 支持侧边栏折叠，适配不同屏幕尺寸。

## 4. 状态流转 (State Management)

- 使用 `ChatProvider` 通过 React Context 提供全局聊天状态。
- `useChat` 钩子封装了与 LangGraph SDK 的流式交互逻辑，将后端推送的 `values` 实时同步到前端 UI。
