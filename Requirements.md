# ✍️ Requirements


  - [User Stories](User_Stories)
  - [Domain Model](Domain_Model)
  - [Requirements Document](Requirements_Document)
  - [Functional Requirements](Functional_Requirements)
  - [Non-functional Requirements](Non-Functional_Requirements)



# Functional and Non-Functional Requirements

This page outlines the **functional** and **non-functional** requirements for the anonymous web-based platform for psychoactive mushroom identification. These are based on the platform's goals of reducing harm through expert-verified identification and anonymous communication.

---
## Requirements Document
Complete set of business requirements and constraints for implementation.

[Requirements Document v1.2.pdf](https://github.com/user-attachments/files/20422067/Requirements.Document.v1.2.pdf)



## Functional Requirements

| Feature | Description |
|--------|-------------|
| **Anonymous Image Upload** | Users can upload images without creating an account. |
| **Metadata Stripping** | Uploaded images are automatically stripped of metadata. |
| **AI-Assisted Identification** | Images are preliminarily assessed using an AI-based model (e.g., Artsorakel). |
| **Expert Review System** | Mycologists verify or correct AI results and respond to users. |
| **Chat Functionality** | Real-time encrypted chat between users and experts. |
| **Additional Image Requests** | Experts can request more photos if needed for accurate identification. |
| **Guided Submission Form** | Users are guided through a step-by-step submission flow. |
| **Request Queue System** | Submissions are placed in a queue for structured expert review. |
| **Request Tracking** | Users can check the real-time status of their submission using a reference code. |
| **Export of Completed Requests** | Experts can export history to CSV or Excel. |
| **Harm Reduction Resources** | Users access educational content on safe usage and poisoning risks. |
| **Admin Dashboard** | Experts use a dashboard to manage and complete requests efficiently. |
| **Mobile Compatibility** | Fully responsive interface for desktop and mobile use. |
| **Tor Browser Support** | Platform is accessible via Tor to enhance anonymity. |
| **FTR Recruitment Prompt** | After identification, users are invited to join the FTR community. |

---

## Non-Functional Requirements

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


