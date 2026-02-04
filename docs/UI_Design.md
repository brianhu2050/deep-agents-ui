# UI 设计文档

本文档描述了 DeepAgent UI 的前端界面设计、组件构成以及数据展示逻辑。

## 1. 整体布局设计

UI 采用典型的响应式三栏布局（部分栏目可折叠）：

- **Header**: 顶部导航，包含应用标题、当前助手 ID、历史线程开关、设置按钮及新建线程按钮。
- **Sidebar (左侧)**: 线程历史记录列表。
- **Main Chat Area (中间)**: 核心对话区域，包含消息流、状态展示及输入框。
- **State Panel (底部/嵌入)**: 展示 Agent 当前的内部状态（任务、文件）。

## 2. 核心组件说明

### 2.1 线程历史 (ThreadList)

- **展示内容**: 线程标题（首条消息摘要）、更新时间、状态图标。
- **交互**: 点击切换线程，支持按状态过滤。

### 2.2 聊天界面 (ChatInterface)

- **消息流 (ChatMessage)**:
  - 区分人类 (Human) 和助手 (AI) 消息。
  - **Tool Calls**: 以卡片形式展示 Agent 正在调用的工具及其参数、结果。
  - **流式动画**: 实时显示正在生成的文字内容。
- **中断交互 (Interrupt UI)**:
  - 当 Agent 处于 `interrupted` 状态时，在最后一条 AI 消息下方显示操作按钮（如 "继续"、"审批" 或 "取消"）。
- **输入框**:
  - 支持多行文本输入。
  - 状态联动：正在生成时显示 "Stop" 按钮，禁止重复提交。

### 2.3 任务与文件面板 (Tasks & Files)

嵌入在聊天框上方的可折叠区域：

- **任务列表**:
  - 根据 `todos` 状态（Pending, In Progress, Completed）分组展示。
  - 实时反映 Agent 的执行进度。
- **文件管理**:
  - 展示 Agent 生成或使用的文件。
  - 支持点击查看文件内容，或通过 `setFiles` 进行手动编辑。

## 3. 信息展示逻辑

### 3.1 状态颜色映射

- **Success (Green)**: 任务完成、工具执行成功。
- **Warning (Orange)**: 正在执行中、等待人工审批。
- **Error/Destructive (Red)**: 执行失败、流式输出中断。
- **Primary (Blue/Teal)**: 系统信息、主要操作按钮。

### 3.2 响应式策略

- 在窄屏下，侧边栏会自动折叠。
- 采用 `ResizablePanel` 允许用户自由调节各区域宽度。

## 4. 配置对话框 (ConfigDialog)

用户首次进入或点击设置时弹出：

- **Deployment URL**: 指向 LangGraph 后端。
- **Assistant ID**: 指定使用的 Agent。
- **LangSmith API Key**: 可选，用于调试和追踪。
