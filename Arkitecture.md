# 🏛️ Architecture

Architecture diagram and layered overview.

```mermaid
flowchart TD
  subgraph UserSide[User Side]
    user[User]
  end

  subgraph ExpertSide[Admin / Expert Side]
    admin[Admin]
  end

  subgraph Platform[Platform]
    web[Vue Web Interface]
    backend[Spring Boot Backend]
    queue[Request Queue]
    chat[STOMP over WebSocket]
    storage[(Image, Mushroom, Message, UserRequest)]
    stats[(Statistics)]
  end

  user --> web
  admin --> web
  web --> backend
  backend --> queue
  backend --> chat
  backend --> storage
  backend --> stats
```
