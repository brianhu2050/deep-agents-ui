# DeepAgent UI 系统架构设计

## 1. 整体架构图

DeepAgent UI 作为一个前端应用，连接用户与 LangGraph 智能代理后端。

![架构设计](architecture.svg)

## 2. 数据流架构

1. **用户输入**: 用户通过 UI 输入信息。
2. **状态触发**: `useChat` 钩子调用 SDK 发起请求。
3. **流式传输**: 后端处理并实时通过 SSE 推送状态更新。
4. **状态同步**: UI 接收到更新，通过 React Context 触发组件重绘。

## 3. 部署架构

![架构设计](architecture.svg)
