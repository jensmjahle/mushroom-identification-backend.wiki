# 🌐 Server

This backend is built with Spring Boot and exposes a RESTful API for mushroom identification.

## Features

- Anonymous mushroom request submission with image upload
- Admin endpoints for classification and messaging
- JWT-based authentication
- Statistics and CSV export
- Swagger-based API documentation

## API Overview

### User Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | /api/requests/create | Submit new request |
| GET    | /api/requests/{code} | View status by reference code |

### Admin Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | /api/admin/auth/login | Login |
| GET    | /api/admin/requests/queue | Next in queue |
| PUT    | /api/admin/requests/status | Update status |
| POST   | /api/admin/messages | Send user message |
| GET    | /api/admin/stats/overview | Statistics |
| GET    | /api/admin/requests/export | Export CSV |

## Swagger Access

- `http://localhost:8080/swagger-ui.html`
- `http://localhost:8080/v3/api-docs`

Swagger is enabled under the `dev` profile only.