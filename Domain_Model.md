# 🧠 Domain Model

This page describes the main entities (User, Mushroom, Request, Review) and their relationships.

```mermaid
classDiagram
  class UserRequest {
    - String id
    - Date createdAt
    - Date updatedAt
    - UserRequestStatus status
    - String comment
  }

  class Mushroom {
    - String id
    - List<Image> images
    - MushroomStatus status
    - String userRequestId
  }

  class Image {
    - String filename
    - String contentType
    - Date uploadedAt
  }

  class Message {
    - String id
    - String content
    - MessageSenderType senderType
    - Date createdAt
    - String userRequestId
  }

  class Statistics {
    - String monthYear
    - int totalPsilocybinIdentified
    - int totalNonPsilocybinIdentified
    - int totalToxicIdentified
    - int totalUnknownIdentified
    - int totalUnidentifiableIdentified
    - long ftrClicks
  }

  UserRequest "1" --> "*" Mushroom
  UserRequest "1" --> "*" Message
  Mushroom "*" --> "*" Image
```
