# DermaTrack Wiki

Welcome to the **DermaTrack** project documentation. This wiki contains shared documentation for the skin health tracking application.

## Main Documentation

### [Software Requirements Specification (SRS)](./SRS)

Requirements documentation including scope, product context, functional requirements, non-functional requirements, and supporting references. Some requirements describe target or future behavior; verify implementation status against the current code and SAD.

### [Software Architecture Document (SAD)](./SAD)

Current architecture and implementation documentation including:

- Architectural views: use-case, logical, process, deployment, implementation, and data view.
- Implemented API and component boundaries.
- Current deployment and storage assumptions.
- Quality attributes, known risks, and follow-up architecture work.

### [Architecture Significant Requirements (ASR)](./ASR-Architecture-Significant-Requirements)

Architecture drivers and quality requirements including:

- Quality attribute scenarios.
- Implemented architecture tactics.
- Key architecture decisions.
- Current gaps that affect architecture risk.

## Detailed Functional Requirements

### User Management

- [FR-001: User Registration](./FR-001-User-Registration)
- [FR-002: User Authentication](./FR-002-User-Authentication)
- [FR-003: Profile Management](./FR-003-Profile-Management)
- [FR-004: Logout](./FR-004-Logout)

### Tracking and Monitoring

- [FR-005: Dashboard](./FR-005-Dashboard)
- [FR-006: Timeline Visualization](./FR-006-Timeline-Visualization)
- [FR-007: Daily Tracking](./FR-007-Daily-Tracking)
- [FR-008: Viewing Statistics](./FR-008-Viewing-Statistics)

## Use Case Realizations

- [UCRS: Daily Tracking](./UCRS-Daily-Tracking)
- [UCRS: Timeline](./UCRS-Timeline)
- [UCRS: Statistics](./UCRS-Statistics)

## Refactoring and Quality

- [Clean Code Refactoring Summary](./Clean-Code-Refactor)
- [Software Metrics](./Software-Metrics)
- [Technical Review Report](./technical-review-report)

## Test Documentation

- [Test Plan](./Test-Plan)

## Appendices

- [Appendix B: Use Case Diagrams](./Appendix-B-Use-Case-Diagrams)
- [Appendix C: UI Mockups](./Appendix-C-UI-Mockups)
- [Appendix D: Database Schema](./Appendix-D-Database-Schema)
- [Appendix E: Architecture Diagrams](./Appendix-E-Architecture-Diagrams)

## Project Resources

- **Repository:** [DermaTrack on GitHub](https://github.com/Bauli29/DermaTrack)
- **Project Planning:** [YouTrack Board](https://dermatrack.youtrack.cloud)
- **API Documentation:** Swagger UI is available in the running application at `/swagger`; backend OpenAPI is provided by Springdoc.
- **Current Technology Stack:**
  - Frontend: Next.js 16.2.4, React 19.2.0, TypeScript 5.9.3, styled-components, Zod, Highcharts.
  - Backend: Spring Boot 4.0.5, Java 25, Spring Security, Spring Data JPA, Springdoc OpenAPI.
  - Database: PostgreSQL for deployed/runtime use, H2 for local/test profiles.
  - Deployment targets: Vercel frontend, Render/Docker backend, managed PostgreSQL.

## Project Status

**Current Phase:** Development
**Last Updated:** 2026-06-30
**Team:** DermaTrack Development Team

## Quick Links

- [Getting Started](https://github.com/Bauli29/DermaTrack#readme)
- [Contributing Guidelines](https://github.com/Bauli29/DermaTrack/blob/main/CONTRIBUTING.md)
- [Issue Tracker](https://dermatrack.youtrack.cloud)
