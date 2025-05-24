# 🧪 CI and Testing

Our platform uses a CI/CD pipeline to ensure quality, consistency, and fast iteration speed throughout the development lifecycle. All code must pass unit tests and integration tests before being merged into the main branch.

---

## 🔁 CI Pipeline Overview

- **Tool:** [GitHub Actions](https://docs.github.com/en/actions)
- **Pipeline Stages:**
  1. **Install dependencies:** `npm install` (frontend) and `mvn clean install` (backend)
  2. **Unit testing:** 
     - Frontend: Vitest (`npm run test:unit`)
     - Backend: JUnit (`mvn test`)
  3. **Code coverage enforcement**
  4. **Integration testing:** 
     - Frontend: Cypress (triggered manually or on release branches)
     - Backend: Spring Boot integration tests with `@SpringBootTest`

<img width="983" alt="Screenshot 2025-05-24 at 17 56 06" src="https://github.com/user-attachments/assets/d6e99ab5-b24a-4294-ae60-36d1082b5aa0" />


---

## 🧪 Testing Approach

### Frontend

- **Unit tests:** Written with [Vitest](https://vitest.dev/), colocated with components under `src/__tests__`.
- **E2E/Integration tests:** Written in [Cypress](https://www.cypress.io/). Located under `cypress/e2e`.

### Backend

- **Unit tests:** Use [JUnit 5](https://junit.org/junit5/) and Mockito for service and controller logic.
- **Integration tests:** Based on `@SpringBootTest`, testing REST API endpoints and service wiring.

---

## ▶️ Running Tests

### Frontend (Vue + Vite)

```bash
# Install dependencies
npm install

# Run unit tests
npm run test:unit

# View coverage
npm run coverage
```

![image](https://github.com/user-attachments/assets/3339ab70-9afb-4bf9-b018-7904b2a62144)

### Cypress (E2E Tests)

Cypress is not included in the default install. Follow these steps:

```bash
# Step 1: Install Cypress
npm install cypress --save-dev

# Step 2: Open Cypress UI
npx cypress open

# Step 3: Run tests in terminal
npx cypress run
```

Cypress tests are located in: `cypress/e2e`

![image](https://github.com/user-attachments/assets/b24ff380-4a95-440c-afb2-a7509e8c5021)

---

### Backend (Spring Boot)

```bash
# Run unit and integration tests
mvn test

# To generate coverage report (JaCoCo)
mvn jacoco:report
```
## Test Coverage Backend
![image](https://github.com/user-attachments/assets/e92c7815-7fc4-49be-bac3-d0c249309a4a)

## Test Coverage Backend Service
![image](https://github.com/user-attachments/assets/756e3af7-923c-454d-a649-04873cc0de00)



---

## 🔗 Links to Test Code

- [Frontend unit tests](https://github.com/jensmjahle/mushroom-identification-frontend/tree/main/src/__tests__)
- [Backend tests](https://github.com/jensmjahle/mushroom-identification-backend/tree/main/src/test)
