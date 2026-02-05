# UI 设计文档

## 1. 界面布局 (Layout)

DeepAgent UI 采用了响应式的三栏式设计，旨在提供高效的多任务协作环境。

### 1.1 三栏结构

- **左侧：线程列表 (ThreadList)**
  - 管理历史对话，支持按状态（待办、运行中、已完成）过滤。
  - 显示线程摘要、更新时间和状态指示灯。
- **中间：主对话区 (ChatInterface)**
  - 核心交互区，显示消息流、工具调用详情、代码块及多模态输出。
  - 底部包含自适应输入框。
- **右侧：任务与文件侧边栏 (TasksFilesSidebar)**
  - **任务看板**: 实时显示智能体拆解的任务及其完成状态（待办、进行中、已完成）。
  - **文件管理器**: 显示当前会话涉及的文件列表，支持预览。

## 2. 核心组件 (Key Components)

### 2.1 ChatMessage

- 支持 Markdown 渲染。
- 针对 AI 消息中的工具调用（Tool Calls）提供特殊的可视化展示（ToolCallBox）。
- 支持子智能体指示器（SubAgentIndicator），展示复杂任务的分解执行。

### 2.2 ToolApprovalInterrupt

- 专门用于处理“人工在环”的组件。
- 当 API 返回中断状态时，自动弹出审批界面，展示工具调用的参数及影响。

### 2.3 ConfigDialog

- 应用配置入口，允许用户动态修改 `deploymentUrl`, `assistantId` 和 `langsmithApiKey`。

## 3. 交互细节

- **乐观 UI (Optimistic UI)**: 用户发送消息后立即在界面展示，随后等待流式反馈更新。
- **自适应面板**: 使用 `react-resizable-panels` 允许用户自由调整三栏宽度。
- **状态感知**: 根据线程的 `status` 字段，界面会实时切换状态指示色（如：橙色表示需要人工介入）。

## 4. 技术栈

- **框架**: Next.js 15 (App Router)
- **样式**: Tailwind CSS + shadcn/ui
- **图标**: Lucide React
- **状态管理**:
  - `swr` (数据获取与缓存)
  - `nuqs` (基于 URL 查询字符串的状态管理，如 `threadId`)
  - React Context (全局 Client 和 Chat 状态)
