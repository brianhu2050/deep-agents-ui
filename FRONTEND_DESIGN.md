# Deep Agent UI 前端设计文档

## 1. 概述

`Deep Agent UI` 的前端设计遵循了现代 `Web` 应用的**“状态驱动视图” (State-Driven View)** 模式。这意味着，整个 `UI` 界面的展示，完全由一个核心的状态对象——`StateType`——来决定。当这个状态对象发生变化时，`UI` 会自动、高效地进行重新渲染，以反映最新的状态。

这种设计模式的核心优势在于其**声明性**：开发者只需关注如何根据当前的状态来渲染界面，而无需编写复杂的代码来手动操作 `DOM` 元素。

## 2. 核心状态对象: `StateType`

前端的所有显示信息，都源自于 `useChat` 钩子返回的 `stream.values` 对象，该对象即为 `StateType` 的实例。

```typescript
export type StateType = {
  messages: Message[]; // 消息列表
  todos: TodoItem[];    // 待办事项列表
  files: Record<string, string>; // 文件系统
  email?: { ... };    // 邮件信息
  ui?: any;             // 其他 UI 状态
};
```

## 3. UI 模块与数据绑定

`Deep Agent UI` 的主界面由以下几个关键模块组成，每个模块都与 `StateType` 的特定部分进行绑定。

### 3.1. 聊天历史区 (Chat History Panel)

- **功能**: 显示用户与智能体之间的完整对话历史。
- **数据源**: `StateType.messages`
- **渲染逻辑**:
    - 遍历 `messages` 数组。
    - 对每个 `message` 对象：
        - 根据 `message.type` (如 `"human"`, `"ai"`, `"tool"`)，应用不同的样式和布局，以区分消息来源。
        - `message.content` 被渲染为消息的主要内容。
        - `UI` 会实时地随着 `messages` 数组的更新而自动滚动到底部，确保最新的消息总是可见的。

### 3.2. 文件浏览器 (File Browser)

- **功能**: 以树状结构或列表形式，展示智能体工作目录中的所有文件。用户可以点击文件名，查看或编辑文件内容。
- **数据源**: `StateType.files`
- **渲染逻辑**:
    - `files` 是一个 `Record<string, string>` 类型的对象，其中键是文件名（包含路径），值是文件内容。
    - `UI` 组件将 `Object.keys(files)` 转换成一个文件列表或树状结构进行展示。
    - 当用户点击某个文件时，会触发一个事件，将 `files[fileName]` 的内容展示在一个模态框或编辑器视图中。
    - 如果用户在编辑器中修改了文件内容，`UI` 会调用 `setFiles` 方法，通过 `client.threads.updateState` 将更新后的 `files` 对象发送回后端。

### 3.3. 待办事项列表 (Todo List)

- **功能**: 展示智能体识别出的、需要执行的任务列表。
- **数据源**: `StateType.todos`
- **渲染逻辑**:
    - 遍历 `todos` 数组。
    - 对每个 `todo` 对象：
        - `todo.task` 作为任务描述被显示。
        - `todo.done` 状态决定了是否在该任务旁显示一个已完成的勾选框。
        - 这为用户提供了一个清晰的任务执行进度视图。

### 3.4. 动态 UI 组件 (Dynamic UI Area)

- **功能**: 渲染由后端指定的、非结构化的动态 `UI` 元素。这是一个高度灵活的模块，允许智能体根据任务需求，动态地改变前端界面。
- **数据源**: `StateType.ui`
- **渲染逻辑**:
    - `StateType.ui` 的具体结构和内容是由后端 `LangGraph` 智能体的实现来决定的。
    - 前端 `UI` 需要实现一个解析器或渲染器，能够根据 `ui` 对象的内容，动态地生成相应的 `React` 组件。
    - **示例**:
        - 如果 `ui` 对象是 `{ type: 'email-viewer', subject: '...', content: '...' }`，前端就会渲染一个邮件查看器组件。
        - 如果 `ui` 对象是 `{ type: 'confirmation-prompt', message: 'Proceed?', options: ['Yes', 'No'] }`，前端就会渲染一个带有是/否按钮的确认对话框。
    - 这种机制极大地增强了 `UI` 的扩展性，使得智能体能够与用户进行更丰富的交互。

## 4. 总结

`Deep Agent UI` 的前端设计，是围绕着一个中心化的、由后端驱动的状态对象 (`StateType`) 构建的。这种清晰、可预测的设计模式，使得 `UI` 的各个模块能够独立地、响应式地工作，同时也为未来功能的扩展提供了坚实的基础。通过将视图与状态进行绑定，`UI` 能够精准、高效地向用户展示智能体任务执行的全过程。
