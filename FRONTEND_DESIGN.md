# Deep Agent UI - 前端设计文档

## 1. 概述

本文档描述了 Deep Agent UI 如何将从后端 LangGraph API 接收到的数据显示给用户。UI 的核心是响应式的，会根据通过 `@langchain/langgraph-sdk` 的 `useStream` 钩子接收到的实时数据进行更新。

主要的 React 钩子是 `useChat` (`src/app/hooks/useChat.ts`)，它提供了所有必要的数据和函数来驱动 UI。

## 2. 核心数据绑定

`useChat` 钩子返回一个 `stream` 对象，其中包含 `messages` 和 `values`。这些是驱动 UI 状态的主要数据源。

-   `stream.messages: Message[]`: 直接绑定到聊天历史记录组件，显示用户和 AI 之间的对话。
-   `stream.values: StateType`: 一个包含 UI 其他部分所需的所有动态数据的对象。

## 3. 主要 UI 组件

### 3.1. 聊天历史 (`ChatHistory.tsx`)

这是显示消息对话的主要组件。

-   **数据源**: `stream.messages`
-   **逻辑**:
    -   遍历 `messages` 数组。
    -   根据消息的 `type` (`human` 或 `ai`) 呈现不同的聊天气泡。
    -   对于 AI 消息，内容可以包含 Markdown，需要进行相应渲染。
    -   当 `stream.isLoading` 为 `true` 时，显示一个加载指示器，表示 AI 正在思考。

### 3.2. 消息输入 (`MessageInput.tsx`)

用户在这里输入他们的消息。

-   **功能**:
    -   一个文本区域，供用户输入。
    -   一个“发送”按钮，在点击时调用 `sendMessage(inputValue)`。
    -   在 `stream.isLoading` 为 `true` 时，输入和按钮应被禁用，以防止重复提交。

### 3.3. 侧边栏 (`Sidebar.tsx`)

侧边栏用于显示附加信息和控件，这些信息源自 `stream.values`。

#### **文件浏览器**

-   **数据源**: `stream.values.files: Record<string, string>`
-   **逻辑**:
    -   将 `files` 对象的键（文件名）呈现为一个列表。
    -   当用户点击一个文件名时，在模态框或单独的视图中显示其内容（`files[fileName]`）。
    -   这是只读的，用于检查 AI 的工作。

#### **待办事项列表**

-   **数据源**: `stream.values.todos: TodoItem[]`
-   **逻辑**:
    -   将 `todos` 数组呈现为一个清单。
    -   每个待办事项都有一个复选框和一个描述。
    -   状态（例如，完成或未完成）直接绑定到 `TodoItem` 对象中的数据。

### 3.4. 调试和逐步执行 (`DebugControls.tsx`)

当应用程序处于调试模式时，会显示一组额外的控件。

-   **数据源**: `stream.interrupt: Checkpoint | null`
-   **逻辑**:
    -   当 `stream.interrupt` 不为 `null` 时，表示执行已暂停。
    -   此时会显示“继续”按钮。
    -   点击“继续”会调用 `continueStream()` 或 `resumeInterrupt(value)`，以从中断点恢复图的执行。
    -   这允许用户逐步执行 AI 的操作，尤其是在工具调用前后。

### 3.5. 动态 UI 渲染

-   **数据源**: `stream.values.ui: any`
-   **逻辑**:
    -   `ui` 对象可以包含来自后端的任意结构化数据，用于在前端动态渲染组件。
    -   例如，如果后端需要用户输入或显示一个特定的表单，它可以在 `ui` 对象中发送一个模式。
    -   前端需要有一个组件，能够解析 `ui` 对象并根据其内容渲染相应的 UI 元素（例如，表单、按钮、信息卡片）。
    -   这是一个强大的机制，用于创建与特定代理任务紧密集成的丰富、上下文感知的 UI。

---

## 4. 状态和配置管理

-   **设置模态框 (`SettingsModal.tsx`)**:
    -   允许用户输入和保存 `deploymentUrl` 和 `assistantId`。
    -   这些配置使用 `src/lib/config.ts` 中的 `saveConfig` 函数持久化到 `localStorage` 中。
    -   配置的更改会触发 `useThreads` 和 `useChat` 钩子的重新验证，从而重新加载相应的数据。
