# 🔧 Installation Guide

This guide will help you set up both the **frontend** and **backend** for the Mushroom Identification Platform.

---
## 🧠 Prerequisites

Before running the system, ensure the following tools are installed:

- Java 21 or higher
- Node.js (v18 or higher recommended)
- Maven
- Docker + Docker Compose (for containerized execution)
- PostgreSQL (required)

---
## 🗐 Database Setup

The backend requires a PostgreSQL database to store user requests and related data.

If you are not using Docker Compose, make sure to:

1. Install PostgreSQL.
2. Create a database:

```sql
CREATE DATABASE mushroomdb;
```

3. Update your `.env` file accordingly:

```env
DB_URL=jdbc:postgresql://localhost:5432/mushroomdb
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password
```

> ⚠️ The backend expects the database to be reachable and initialized before booting up.

Also, don't forget to define allowed origins for CORS in `application.properties`:

```properties
app.cors.allowed-origins=http://localhost:5173
```

---
## 🕒 Cron Job Configuration

The backend schedules a recurring task to delete expired user data using a cron job. You can change this schedule in `application.properties`:

```properties
cleanup.cron=0 0 0 1 * *
```

This example runs the cleanup on the **first day of every month at midnight**.

Valid formats follow Spring cron expressions. **Do not set a schedule more frequent than once per month**, or you risk violating data retention requirements.

Example alternatives:

- Every second month:
  ```properties
  cleanup.cron=0 0 0 1 */2 *
  ```
- Every January 1st:
  ```properties
  cleanup.cron=0 0 0 1 1 *
  ```

To change how often the backend checks for expired files and how old files must be to be deleted, add these to `application.properties`:

```properties
cleanup.file-check-interval=PT24H
cleanup.expiry-threshold=P30D
```

- `file-check-interval`: how often to scan for deletable files (e.g., `PT24H` = once every 24 hours).
- `expiry-threshold`: how old a file must be before deletion (e.g., `P30D` = 30 days).

---
## 👤 Creating the First Admin

When no admin accounts exist, you can manually create the first administrator by:

1. Running the backend.
2. Sending a POST request to `/api/admin/superuser/create` with a hashed password.

Use the included helper method to generate a secure hash. Example using the `PasswordHasher` utility:

```java
String hash = PasswordHasher.hash("yourPasswordHere");
```

Then send a JSON payload like this:

```json
{
  "username": "admin",
  "password": "<your-hashed-password>",
  "email": "admin@example.com",
  "role": "SUPERUSER"
}
```

> 🛡️ This endpoint is disabled after the first superuser is created. Use it responsibly.

---
## 📆 Developer Mode (H2)

For quick development or testing without setting up PostgreSQL, you can run the backend in developer mode using the in-memory H2 database.

### Activate Dev Profile

```bash
SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
```

Or with Docker:

```bash
SPRING_PROFILES_ACTIVE=dev docker-compose up --build
```

This mode also disables authentication and allows unrestricted testing.

---
## 📦 Backend Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jensmjahle/mushroom-identification-backend.git
cd mushroom-identification-backend
```

### 2. Environment Configuration

Copy the example environment file and fill in the values:

```bash
cp .env.example .env
```

Edit `.env`:

```env
DB_URL=jdbc:postgresql://<HOST>:<PORT>/<DB_NAME>
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password
SECRET_KEY=your-256-bit-secret
LOOKUP_SALT=your-256-bit-lookup-salt
```

### 3. Run the Backend

#### Option A: With Maven

Make sure environment variables are exported if you're not using Docker:

```bash
mvn spring-boot:run
```

#### Option B: With Docker

```bash
docker-compose --env-file .env up --build
```

The backend will be available at:  
```
http://localhost:8080
```

---
## 🎨 Frontend Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jensmjahle/mushroom-identification-frontend.git
cd mushroom-identification-frontend
```

### 2. Environment Configuration

Create a `.env` file in the frontend root with the following content:

```env
VITE_API_URL=http://localhost:8080
```

This URL should match the address of the backend.

### 3. Install Dependencies and Run

```bash
npm install
npm run dev
```

The frontend will be available at:  
```
http://localhost:5173
```

---
## 📜 Deployment

To deploy the system in production, you should:

1. Use a production PostgreSQL instance.
2. Set environment variables securely via your hosting platform or a `.env` file.
3. Use HTTPS with proper SSL certificates.
4. Build frontend assets:

```bash
npm run build
```

5. Serve the built frontend using Nginx, Apache, or any static file server.
6. Host the backend on a Java-supporting server or container platform.
7. Set `spring.profiles.active=prod` in production environments.
8. Update `app.cors.allowed-origins` to reflect your deployed frontend domain.

---
## 📜 Notes

- The frontend expects the backend to be running on `localhost:8080`. You can change this via the `VITE_API_URL` variable.
- The backend uses a PostgreSQL database by default.
- Both frontend and backend require their own `.env` files.
- CORS origin must be explicitly allowed via `application.properties`.
- Deletion cron job must not run more frequently than once per month.

---
## 📌 Reference

- [Latest Backend Release](https://github.com/jensmjahle/mushroom-identification-backend/releases)
- [Latest Frontend Release](https://github.com/jensmjahle/mushroom-identification-frontend/releases)
