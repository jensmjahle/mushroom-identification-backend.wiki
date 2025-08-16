# Installation Guide

This guide explains how to set up both the **frontend** and **backend** of the Mushroom Identification Platform.

---
## Prerequisites

Before installing and running the system, ensure you have the following tools installed:

- Java 21 or higher
- Node.js (version 18+ recommended)
- Maven
- Docker and Docker Compose
- PostgreSQL (required)

---
## Database Setup

The backend requires a PostgreSQL database. If not using Docker Compose:

1. Install PostgreSQL.
2. Create a database manually:

```sql
CREATE DATABASE mushroomdb;
```

3. Configure `.env` in the backend:

```env
DB_URL=jdbc:postgresql://localhost:5432/mushroomdb
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password
```

Also define allowed origins in 'application.properties' for frontend access:

```properties
app.cors.allowed-origins=http://localhost:5173
```

---
## Cron Job Configuration

The backend runs several scheduled tasks. You can control them via `application.properties`.

### Garbage Collection (Database)
```properties
garbage.collection.cron.expression=0 0 1 1 * *
```
Runs on the 1st day of each month at 01:00. Deletes outdated requests. The age threshold is hardcoded to **6 months** inside the `GarbageCollectionTask` class.

To **disable database deletion entirely**, comment out the `@Scheduled` annotation in `GarbageCollectionTask` or remove the cron expression.

> ⚠️ You must not set this task to run more frequently than once per month. This is not due to performance, but to ensure statistical data integrity.

### Orphan Image Cleanup
```properties
orphan.images.cron.expression=0 0 2 1 * *
```
Removes image folders not linked to any request, on the 1st of each month at 02:00. **Note:** This only deletes directories whose associated request IDs no longer exist in the database.

### Statistics Archiving
```properties
statistics.archive.cron.expression=0 0 0 1 * *
```
Moves old stats to archive on the 1st of each month at 00:00.

### Customizing Frequency
To adjust how often each task runs, modify the corresponding cron expression. For example:

- Run every week at midnight on Sunday:
  ```properties
  garbage.collection.cron.expression=0 0 0 * * 0
  ```
- Run daily at 3AM:
  ```properties
  orphan.images.cron.expression=0 0 3 * * *
  ```

Again, for database-related jobs, **monthly is the minimum safe interval** due to the way statistics are aggregated.

### Changing Age Threshold for Garbage Collection
The number of months a request must be old before deletion is hardcoded in:
```java
garbageCollectionService.deleteOutdatedData(6);
```
Change `6` to another number if needed (e.g. 12 for one year). This is located in the `GarbageCollectionTask` class. There is currently no configuration property for this – it must be changed in Java code and recompiled.

---
## Creating the First Admin

To create the initial SUPERUSER account:

1. First generate a hashed password using the helper class PasswordHashGenerator located in *ntnu.idi.mushroomidentificationbackend.security.PasswordHashGenerator*.
2. Start the helper class and enter your desired password into the terminal. WARNING: this class does not follow our secure password guidelines, you must make sure you enter a password that follows these guidelines your self
- Must be at least 8 charachters long
- Must have at least one capital letter
- Must have a special charachter like for example !,? or &
3. Copy the string that is generated in the terminal to your clipboard.
4. Then the first admin must be entered into the database manually either using SQL querries or thru a database GUI.

```
INSERT INTO admin (
    username,
    password_hash,
    email,
    created_at,
    firstname,
    lastname,
    role
) VALUES (
    'admin',
    '$2a$10$Dow1xG8eT4f5sLrH7YwLNePqE5UO8u4XrXt7d1zHD1MbJ0zG95OYO',
    'admin@example.com',
    NOW(),
    'Ola',
    'Nordmann',
    'SUPERUSER'
);

```


---
## Backend Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jensmjahle/mushroom-identification-backend.git
cd mushroom-identification-backend
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit the variables:
```env
DB_URL=jdbc:postgresql://<HOST>:<PORT>/<DB_NAME>
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password
SECRET_KEY=your-256-bit-secret
LOOKUP_SALT=your-256-bit-lookup-salt
```

### 3. Run the Backend

#### Option A: Maven
```bash
mvn spring-boot:run
```

#### Option B: Docker Compose
```bash
docker-compose --env-file .env up --build
```

Backend runs at:
```
http://localhost:8080
```

---
## Frontend Setup

### 1. Clone the Repository
```bash
git clone https://github.com/jensmjahle/mushroom-identification-frontend.git
cd mushroom-identification-frontend
```

### 2. Configure Environment
```env
VITE_API_URL=http://localhost:8080
```

### 3. Install & Run
```bash
npm install
npm run dev
```

Frontend runs at:
```
http://localhost:5173
```

---
## Deployment

To deploy the platform in production:

1. Set up a PostgreSQL server in production.
2. Use a secure `.env` configuration (don't commit secrets).
3. Set `spring.profiles.active=prod` in your `application.properties` or via environment variable.
4. Build the frontend for production:

```bash
npm run build
```

5. Serve frontend files using a static file server (e.g., Nginx).
6. Host backend with a Java-supporting server or Docker container (e.g., using Tomcat or cloud instance).
7. Use HTTPS and firewall.
8. In production, update the following property:

```properties
app.cors.allowed-origins=https://your-frontend-domain
```

---
## References

- [Backend Releases](https://github.com/jensmjahle/mushroom-identification-backend/releases)
- [Frontend Releases](https://github.com/jensmjahle/mushroom-identification-frontend/releases)
