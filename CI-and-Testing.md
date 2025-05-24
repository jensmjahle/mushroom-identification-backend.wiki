# CI and Testing

The development process incorporates a CI/CD pipeline to ensure consistent build quality and rapid delivery.

### CI Pipeline Overview
- **Tools used:** GitHub Actions
- **Stages:**
  - Install dependencies
  - Lint and format check (ESLint for Vue, Checkstyle for Java)
  - Unit test execution (Vitest for frontend, JUnit for backend)
  - Integration testing
  - Build and deploy (if all steps pass)

### Testing Approach
- **Frontend:**
  - Unit tests for each component using [Vitest](https://vitest.dev/)
  - Integration tests covering user flows with Cypress
- **Backend:**
  - Unit tests for services and controllers using [JUnit](https://junit.org/)
  - Integration tests using Spring Boot’s `@SpringBootTest`

### Links to Tests
- [Frontend unit tests](https://github.com/jensmjahle/mushroom-identification-frontend/tree/main/src/__tests__)
- [Backend tests](https://github.com/jensmjahle/mushroom-identification-backend/tree/main/src/test)
