# 系统架构设计

```mermaid
graph TD
    User((用户))
    UI[React 界面层]
    Hooks[useChat / useStream Hooks]
    SDK[LangGraph SDK Client]
    API[REST / SSE API]
    Engine[LangGraph Engine]
    Persistence[(Checkpoints DB)]

    User <--> UI
    UI <--> Hooks
    Hooks <--> SDK
    SDK <--> API
    API <--> Engine
    Engine <--> Persistence
```
