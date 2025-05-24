# 🫲 Non-Functional Requirements

### Performance
- Handle 100+ concurrent users without performance degradation.
- AI response time must be ≤ 3 seconds.
- Image uploads up to 10MB with no visible delay.

### Security and Privacy
- All communication encrypted with AES-256 and TLS 1.2/1.3.
- Full GDPR compliance: No permanent storage of personally identifiable information.
- Experts log in using OAuth 2.0 (Auth0).
- All user messages treated as untrusted input with sanitation applied.

### Usability and Accessibility
- Interface supports both desktop and mobile.
- WCAG 2.1 Level AA accessibility compliance required.

### Availability and Reliability
- Target uptime of 99.5% with graceful degradation on failure.
- Minimal scheduled downtime.

### Compatibility
- Compatible with all modern browsers (Chrome, Firefox, Safari, Edge).
- Image support for JPEG, PNG, HEIC, and WebP.

### Maintainability and Scalability
- Modular architecture (Spring Boot + Vue.js).
- CI/CD pipeline required for continuous delivery and testing.
- System logs and metrics must be available for error diagnosis.

### Regulatory and Compliance
- AI decisions must follow ethical guidelines to avoid misinformation.
- Regular external security audits to ensure compliance with best practices.


