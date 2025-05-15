# 🔧 Installation

## Backend

```bash
cd backend
mvn spring-boot:run
```

### Environment Variables
```env
DB_URL=jdbc:postgresql://.../...
DB_USERNAME=...
DB_PASSWORD=...
SECRET_KEY=...
LOOKUP_SALT=...
```

Or set via `.env` file and Docker:
```bash
docker-compose --env-file .env up --build
```

## Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.