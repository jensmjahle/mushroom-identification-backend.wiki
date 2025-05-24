# 🏛️ Architecture

Architecture diagram and layered overview.

```mermaid
flowchart TD
  subgraph UserSide[User Side]
    user[User]
  end

  subgraph Platform[Platform]
    web[Vue Web Interface]
    backend[Spring Boot Backend]
    queue[Request Queue]
    chat[STOMP over WebSocket]
    storage[(Image & Data Storage)]
  end

  subgraph ExpertSide[Expert/Admin Side]
    expert[Mycologist / Admin]
  end

  user --> web
  web --> backend
  backend --> queue
  backend --> chat
  backend --> storage
  expert --> web
  expert --> chat
```
