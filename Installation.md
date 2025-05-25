# 🔧 Installation Guide

This guide will help you set up both the **frontend** and **backend** for the Mushroom Identification Platform.

---
## 🧠 Prerequisites

Before running the system, ensure the following tools are installed:

- Java 21 or higher
- Node.js (v18 or higher recommended)
- Maven
- Docker + Docker Compose (for containerized execution)
- PostgreSQL (optional, unless using Docker)

---

## 📆 Database Setup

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

## 📜 Notes

- The frontend expects the backend to be running on `localhost:8080`. You can change this via the `VITE_API_URL` variable.
- The backend uses a PostgreSQL database by default. For development/testing, you can switch to H2 by activating the `dev` Spring profile.
- Both frontend and backend require their own `.env` files.
- CORS origin must be explicitly allowed via `application.properties`.

---

## 📌 Reference

- [Latest Backend Release](https://github.com/jensmjahle/mushroom-identification-backend/releases)
- [Latest Frontend Release](https://github.com/jensmjahle/mushroom-identification-frontend/releases)
