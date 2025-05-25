# 🔧 Installation Guide – Mushroom Identification Platform

This document provides setup instructions for running the **Mushroom Identification** project locally, including both the **Spring Boot backend** and the **Vue frontend**.

---

## 🧱 Prerequisites

- **Java 21+**
- **Node.js 18+**
- **PostgreSQL** (optional if using Docker)
- **Docker + Docker Compose** (recommended)
- **Git**

---

## 📦 Clone the Repository

```bash
git clone https://github.com/<your-org>/mushroom-identification.git
cd mushroom-identification
```

---

## 🐘 Backend

### 1. Environment Configuration

Copy the sample `.env`:

```bash
cp .env.example .env
```

Edit `.env` to match your local setup:

```env
DB_URL=jdbc:postgresql://localhost:5432/mushroomdb
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password
SECRET_KEY=your-256-bit-secret
LOOKUP_SALT=your-256-bit-lookup-salt
```

Alternatively, export manually in your shell:

```bash
export DB_URL=...
export DB_USERNAME=...
...
```

### 2. Run the Backend

#### 🐳 Option A: With Docker Compose

```bash
docker-compose --env-file .env up --build
```

This starts the backend and a PostgreSQL container.

#### 💻 Option B: Manually with PostgreSQL

Ensure PostgreSQL is running and the `.env` variables match:

```bash
cd backend
mvn spring-boot:run
```

To run with H2 (no PostgreSQL required):

```bash
SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
```

---

## 🌐 Frontend

### 1. Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Then open your browser and go to:

```
http://localhost:5173
```

---

## ⚙️ Notes

- CORS origin must be allowed: `http://localhost:5173`
- The backend runs on port `8080`
- The frontend proxies `/api` and `/auth` to the backend

---

## ✅ You’re Ready!

Once the backend and frontend are both running, you can submit mushroom identification requests through the web interface and manage them via the admin panel.
