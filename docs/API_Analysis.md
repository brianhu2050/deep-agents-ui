# API 分析文档

## 概述

Deepagents UI 是一个用于与基于 LangGraph 的代理（Agent）后端进行交互的前端界面。它利用 `@langchain/langgraph-sdk` 与后端通信。该 UI 采用混合通信模式，结合了 RESTful API 和 服务器发送事件（SSE）流式传输。

## 核心 API 类型

### 1. LangGraph REST API

用于资源管理和状态查询，包括：

- **助手（Assistants）管理**：查询可用助手及其配置。
- **线程（Threads）管理**：创建、搜索和更新对话线程。
- **状态（State）管理**：获取或修改特定线程的状态（例如更新文件）。

### 2. 流式 API (SSE)

用于实时对话和代理执行：

- **Runs Stream**：启动一个执行过程并以流的形式接收事件（如节点执行、工具调用、消息更新）。

## 关键技术点

- **身份验证**：通过 `X-Api-Key` 请求头进行验证。
- **状态同步**：前端通过 `useStream` 钩子实时同步后端状态（如 `todos`、`files`）。
- **中断处理（Interrupts）**：支持 LangGraph 的人类干预功能，当后端遇到 `interrupt` 时，前端会暂停并等待用户输入或确认。
- **并发控制**：通过线程（Thread）确保对话的隔离性和持久性。

## 对接架构说明

UI 层不直接处理复杂的 API 逻辑，而是通过 `ClientProvider` 提供 SDK 实例，并使用 `useChat` 和 `useThreads` 钩子封装具体的 API 调用。
