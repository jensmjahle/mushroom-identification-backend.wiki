# 🧠 Domain Model

This page describes the main entities (User, Mushroom, Request, Review) and their relationships.

```mermaid
classDiagram
  class Admin {
    - username : String <<PK>>
    - password_hash : String
    - email : String
    - created_at : Date
    - firstname : String
    - lastname : String
    - role : String
  }

  class UserRequest {
    - user_request_id : String <<PK>>
    - reference_code : String
    - created_at : Date
    - updated_at : Date
    - status : String
    - username : String <<FK>>
  }

  class Message {
    - message_id : String <<PK>>
    - sender_type : String
    - content : String
    - created_at : Date
    - user_request_id : String <<FK>>
  }

  class Mushroom {
    - mushroom_id : String <<PK>>
    - created_at : Date
    - updated_at : Date
    - mushroom_status : String
    - user_request_id : String <<FK>>
  }

  class Image {
    - imageUrl : String <<PK>>
    - mushroom_id : String <<FK>>
  }

  class Statistics {
    - month_year : String <<PK>>
    - total_new_requests : int
    - total_requests_completed : int
    - ftr_clicks : long
    - total_psilocybin_identified : int
    - total_non_psilocybin_identified : int
    - total_toxic_identified : int
    - total_unknown_identified : int
    - total_unidentifiable_identified : int
  }

  Admin "1" <-- "0..*" UserRequest
  UserRequest "1" --> "0..*" Message
  UserRequest "1" --> "0..*" Mushroom
  Mushroom "1" --> "0..*" Image
```
