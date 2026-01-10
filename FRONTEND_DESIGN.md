# 前端显示设计文档

## 概述

`deep-agent-ui` 的前端界面采用了一种简洁、以聊天为中心的设计。整个应用可以被看作是一个单页面应用（SPA），其核心功能是与AI助手进行实时对话。

## 顶层组件

### `HomePage`

`HomePage` (`src/app/page.tsx`) 是应用的根组件。它负责：

- **配置管理**: 通过`ConfigDialog`组件，处理与后端服务的连接配置。
- **整体布局**: 使用`ResizablePanelGroup`组件，将屏幕划分为可调整大小的侧边栏和主内容区。
- **数据提供**: 通过`ClientProvider`和`ChatProvider`，为下层组件提供API客户端实例和聊天相关的状态。

## 主要UI组件

### `ThreadList` (`src/app/components/ThreadList.tsx`)

此组件位于应用的侧边栏，用于显示和管理用户的聊天会
话（threads）。

- **功能**:
  - 列出所有历史会话。
  - 允许用户通过点击，切换到不同的会话。
  - 显示需要用户注意的会话（例如，有未处理中断的会话）。

### `ChatInterface` (`src/app/components/ChatInterface.tsx`)

这是用户与AI助手进行交互的主界面。

- **功能**:
  - **消息流**: 使用`ChatMessage`组件，展示用户和AI之间的对话历史。
  - **用户输入**: 提供一个文本输入框，让用户可以发送新消息。
  - **处理中断**: 当AI需要用户批准才能执行某个工具（tool）时，会显示`ToolApprovalInterrupt`组件。
  - **任务和文件**: 通过`TasksFilesSidebar`组件，展示当前会话相关的待办事项和文件。

### `ConfigDialog` (`src/app/components/ConfigDialog.tsx`)

这是一个模态对话框，用于配置应用。

- **功能**:
  - **Deployment URL**: 设置后端服务的URL。
  - **LangSmith API Key**: 设置用于认证的API密钥。
  - **Assistant ID**: 设置要与之交互的AI助手的ID。

## 原子组件

除了上述的主要组件，项目中还包含了一些用于构建UI的原子组件。

- **`ChatMessage`**: 用于渲染单条聊天消息，能够区分人类用户和AI助手的消息。
- **`MarkdownContent`**: 用于将Markdown格式的文本渲染为HTML。
- **`ToolCallBox`**: 当AI决定使用某个工具时，用于显示工具调用的相关信息。

## 总结

`deep-agent-ui` 的前端设计清晰、模块化。通过组合不同的React组件，实现了一个功能丰富且易于使用的聊天界面。
