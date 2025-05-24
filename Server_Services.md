# 🌐 Server

This backend is built with Spring Boot and exposes a RESTful API for mushroom identification.

## Features

- Anonymous mushroom request submission with image upload  
- Admin endpoints for classification and messaging  
- JWT‐based authentication  
- Statistics, CSV and PDF export  
- Swagger‐based API documentation (Dev profile only)  
- WebSocket endpoints for real‐time chat and notifications  

## API Overview

### Authentication Endpoints
| Method | Endpoint            | Description       |
|--------|---------------------|-------------------|
| POST   | /auth/admin/login   | Admin login       |
| POST   | /auth/user/login    | User login        |

### User Endpoints
| Method | Endpoint                                   | Description                          |
|--------|--------------------------------------------|--------------------------------------|
| POST   | /api/requests/create                       | Submit new mushroom request          |
| GET    | /api/requests/me                           | Retrieve current user’s request      |
| GET    | /api/messages/{userRequestId}              | Fetch messages for a request         |
| GET    | /api/images                                | Download image (query param `path`)  |
| GET    | /api/mushrooms/{userRequestId}             | Get mushrooms for a request          |
| POST   | /api/mushrooms/{userRequestId}/image       | Upload image for a mushroom          |
| POST   | /api/stats/registration-button-press       | Log registration button press        |

### Admin Endpoints
| Method | Endpoint                                           | Description                                  |
|--------|----------------------------------------------------|----------------------------------------------|
| GET    | /api/admin/me                                      | Get current admin profile                    |
| PUT    | /api/admin/profile                                 | Update admin profile                         |
| PUT    | /api/admin/password                                | Change admin password                        |
| DELETE | /api/admin/delete                                  | Delete own admin account                     |
| DELETE | /api/admin/superuser/delete/{username}             | Delete a user account                        |
| POST   | /api/admin/superuser/create                        | Create a new superuser                       |
| GET    | /api/admin/requests/count                          | Count total requests                         |
| GET    | /api/admin/requests/next                           | Get next request in queue                    |
| GET    | /api/admin/requests/{userRequestId}                | Get specific user request                    |
| POST   | /api/admin/requests/change-status                  | Change status of a request                   |
| POST   | /api/admin/mushrooms/{userRequestId}/status        | Update mushroom classification               |
| GET    | /api/admin/stats/overview                          | Overview statistics                          |
| GET    | /api/admin/stats/rate                              | Request‐rate statistics                      |
| GET    | /api/admin/stats/categories                        | Statistics by mushroom categories            |
| GET    | /api/admin/stats/export/csv                        | Export statistics as CSV                     |
| GET    | /api/admin/stats/export/pdf                        | Export statistics as PDF                     |

### WebSocket Endpoints
| Type  | Destination                        | Description                         |
|-------|------------------------------------|-------------------------------------|
| STOMP | /chat/{userRequestId}              | Send and receive chat messages      |
| GET   | /api/websocket/admins/online-count | Get count of online admins via HTTP |

## Swagger Access

Swagger UI and OpenAPI docs are only enabled in the **dev** profile.  
Start your Spring Boot application with:
--spring.profiles.active=dev

then browse to:
- `http://localhost:8080/swagger-ui.html`
- `http://localhost:8080/v3/api-docs`
