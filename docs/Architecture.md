# 架构设计文档

本文档描述了 DeepAgent UI 的整体系统架构及组件间关系。

## 1. 逻辑架构

系统由前端 UI 层、SDK 抽象层和后端 Agent 服务层组成。

![Architecture](architecture.svg)

```mermaid
graph TD
    UI["Next.js App"]
    State["React Context / useChat"]
    LGSDK["@langchain/langgraph-sdk"]
    WS["WebSocket / SSE Stream"]
    LG["LangGraph Service"]
    Graph["Agent Graph Definition"]
    Persistence["Postgres / Checkpoints"]
    LLM["Large Language Models"]
    Tools["Shell / Search / Filesystem"]

    UI --> State
    State --> LGSDK
    LGSDK --> WS
    WS --> LG
    LG --> Graph
    Graph --> Persistence
    Graph --> LLM
    Graph --> Tools
```

## 2. 组件职责

### 2.1 前端 UI 层 (DeepAgent UI)

- **职责**: 负责用户交互、渲染消息流、展示任务进度和管理文件状态。
- **技术栈**: Next.js, Tailwind CSS, Shadcn UI, Lucide Icons.

### 2.2 接口适配层 (LangGraph SDK)

- **职责**: 封装底层的 HTTP 和 WebSocket 通信，提供类型化的 API 调用。
- **流处理**: 通过 `useStream` 提供稳定的流式连接，处理重连和状态同步逻辑。

### 2.3 后端 Agent 服务层 (LangGraph Service)

- **职责**: 执行 Agent 图逻辑，维护线程持久化，协调工具调用和 LLM 交互。
- **核心能力**: 检查点保存 (Persistence)、多角色委派、人工介入循环 (Human-in-the-loop)。

## 3. 数据流向

1. **输入流**: 用户输入消息 -> 前端状态更新 -> 通过 SDK 发送至后端 -> 触发后端图运行。
2. **输出流**: 后端图执行节点 -> 生成消息块或状态更新 -> 通过流式通道推送至前端 -> 实时渲染 UI。
3. **状态流**: 侧边栏/文件列表 -> 通过定期检索或流结束时的全量同步，确保 UI 与后端 `values` 一致。
