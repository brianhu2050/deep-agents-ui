# UI 与后端 API 交互流程

## 1. 初始化流程

当用户打开应用时，UI 会首先加载配置并初始化 LangGraph 客户端。

![初始化流程](init_flow.svg)

## 2. 实时聊天交互

聊天是通过流式接口进行的，确保 UI 能实时响应。

![实时聊天交互](chat_flow.svg)

## 3. 中断与审批流程 (Interrupt)

当代理需要人类干预时。

![中断审批流程](interrupt_flow.svg)

## 4. 状态同步 (Files/State)

![状态同步](state_sync_flow.svg)
