# Software Requirements Specification (SRS)
## DermaTrack - Skin Health Tracking Application


## Table of Contents

### 1. [Introduction](#1-introduction)
- 1.1 [Purpose](#11-purpose)
- 1.2 [Scope](#12-scope)  
- 1.3 [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
- 1.4 [References](#14-references)
- 1.5 [Overview](#15-overview)

### 2. [Overall Description](#2-overall-description)
- 2.1 [Product Perspective](#21-product-perspective)
- 2.2 [Product Functions](#22-product-functions)
- 2.3 [User Classes and Characteristics](#23-user-classes-and-characteristics)
- 2.4 [Design and Implementation Constraints](#24-design-and-implementation-constraints)
- 2.5 [Assumptions and Dependencies](#25-assumptions-and-dependencies)

### 3. [Specific Requirements](#3-specific-requirements)
- 3.1 [Functionality](#31-functionality)
- 3.2 [Usability](#32-usability)
- 3.3 [Reliability](#33-reliability)
- 3.4 [Performance](#34-performance)
- 3.5 [Supportability](#35-supportability)
- 3.6 [Design Constraints](#36-design-constraints)
- 3.7 [Online User Documentation](#37-online-user-documentation-and-help-system-requirements)
- 3.8 [Purchased Components](#38-purchased-components)
- 3.9 [Interfaces](#39-interfaces)
- 3.10 [Licensing Requirements](#310-licensing-requirements)
- 3.11 [Legal, Copyright and Other Notices](#311-legal-copyright-and-other-notices)
- 3.12 [Applicable Standards](#312-applicable-standards)

### 4. [Supporting Information](#4-supporting-information)
- 4.1 [Table of Contents](#41-table-of-contents)
- 4.2 [Index](#42-index)
- 4.3 [Appendices](#43-appendices)
- 4.4 [Related Documents and Resources](#44-related-documents-and-resources)

---

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) describes the functional and non-functional requirements for the DermaTrack application. DermaTrack is a web-based skin health tracking system that allows users to monitor, document, and analyze skin conditions over time.

The SRS provides a complete description of the external behavior of the DermaTrack system and serves as a contract between the development team and stakeholders.

## 1.2 Scope

DermaTrack is a web-based application for personal skin condition tracking and analysis. The system consists of:

- **Frontend Web Application:** Built with Next.js and React, providing a responsive user interface for data entry and visualization.
- **Backend API:** Spring Boot-based REST API handling authentication, business logic, and data management.
- **Database System:** PostgreSQL database storing user accounts, tracking entries, and uploaded images.

**Key Features:**
- User registration and authentication
- Profile management (update, password change, account deletion)
- Daily skin condition tracking via questionnaire
- Image upload for documentation
- Timeline-based history visualization
- Statistical analysis of tracked data

## 1.3 Definitions, Acronyms and Abbreviations

| Term | Definition |
|------|------------|
| API | Application Programming Interface |
| SRS | Software Requirements Specification |
| UI | User Interface |
| REST | Representational State Transfer |

## 1.4 References

- IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications
- Next.js Documentation: https://nextjs.org/docs
- Spring Boot Documentation: https://docs.spring.io/spring-boot/
- Spring Security Documentation: https://docs.spring.io/spring-security/
- PostgreSQL Documentation: https://www.postgresql.org/docs/

## 1.5 Overview

This SRS is organized into four main sections:

1. **Introduction:** Provides overview, purpose, and scope
2. **Overall Description:** General system factors and background
3. **Specific Requirements:** Detailed functional and non-functional requirements
4. **Supporting Information:** Appendices and additional documentation

The requirements are structured to enable systematic design and testing of the DermaTrack system.


# 2. Overall Description

## 2.1 Product Perspective

2.1 Product Perspective
DermaTrack is a new, self-contained web-based application designed to help users monitor and track their skin health over time. The system operates as a comprehensive platform consisting of:

System Architecture
- Frontend Application: Next.js (React) web application providing user interface
- Backend API Services: Spring Boot REST API (Java) handling business logic and authentication
- Database Layer: PostgreSQL database for persistent data storage (H2 for local development)
- Authentication: JWT-based token authentication system
- Deployment: 
  - Frontend hosted on Vercel (auto-deploy from main branch)
  - Backend containerized with Docker, deployed on Render
  - CI/CD pipeline via GitHub Actions

Key Technical Details:
- Language: TypeScript (frontend), Java 25+ (backend)
- Build Tools: pnpm (frontend), Maven (backend)
- Testing Framework: Jest + Playwright (frontend), JUnit + JaCoCo (backend)
- Code Quality: SonarCloud integration, 80%+ test coverage requirement

## 2.2 Product Functions

DermaTrack provides the following major functions:

### 2.2.1 User Management
- User registration and profile creation (Verified)
- Secure authentication and authorization J(WT-based auth with use-auth.tsx hook)
- Personal health data management (Diary entries with IDiaryEntry model)

### 2.2.2 Skin Tracking & Documentation
- Skin condition categorization and triggers (Confirmed in code:
    - Itchiness, inflammation, dryness levels (0-10 scale)
    - Symptoms: scratching, weeping skin, skin cracks
    - Contact factors: shower, clothing, animal contact)
- Chronological tracking of skin changes (Timeline view implemented (timeline/utils.ts))

### 2.2.3 Analysis & Monitoring
- Visual comparison of skin conditions (Highcharts charts integrated)
- Progress tracking and trend analysis (Timeline summary implemented)
- Timeline view of skin health journey (Confirmed in code)

### 2.2.4 Data Management
- Secure data storage and retrieval
- [OPTIONAL] Data export functionality (PDF reports) - *Status: Future*
- Data backup and synchronization
- API Documentation (OpenAPI/Swagger)

### 2.2.5 Reporting & Insights
- Real-time progress tracking with visual charts (Highcharts)
- Historical trend analysis
- Before/after skin condition comparisons
- [OPTIONAL] Automated snapshot comparison - *Status: Future*

## 2.3 User Classes and Characteristics

### 2.3.1 Primary Users (End Users)
**Characteristics:**
- Age range: 18-70 years
- Technology comfort: Basic to intermediate
- Health awareness: High (motivated to track skin health)
- Device usage: Primarily smartphone and desktop web browsers
- Privacy concerns: High (dealing with personal health data)

**Needs:**
- Simple, intuitive interface
- Secure data handling
- Clear progress visualization

### 2.3.2 System Administrators
**Characteristics:**
- Technical expertise: Advanced
- Responsibility: System maintenance and user support
- Security focus: High emphasis on data protection

**Needs:**
- System monitoring and maintenance tools
- User management capabilities
- Security and backup controls
- Performance monitoring

## 2.4 Design and Implementation Constraints

### 2.4.1 Regulatory Constraints
- **Data Protection:** Not addressed
- **Healthcare Standards:** Not addressed
- **Accessibility:** Not addressed

### 2.4.2 Technical Constraints
- Browser Compatibility: 
  - Modern browsers (Chrome, Firefox, Safari, Edge - latest 2 versions)
  - Minimum: ES2020 support required
Response Time: 
  - Page load times under 3 seconds (target)
  - [PENDING: Performance optimization & monitoring]
Concurrent Users: 
  - Current architecture supports ~100 concurrent users
  - [FUTURE: Scale to 1000+ requires infrastructure upgrades]

### 2.4.3 Security Constraints
- Authentication: 
  - JWT-based access tokens (15 min expiration)
  - Refresh tokens (7 days expiration)
  - [PLANNED: MFA support in Phase 2]
Data Encryption: 
  - In-transit: HTTPS/TLS encryption
  - [PLANNED: End-to-end encryption for sensitive data]
  - At-rest: Database-level encryption (depends on provider)
HTTPS: All communications use secure protocols
Password Policy: Strong requirements enforced
  - Minimum 12 characters
  - Uppercase + lowercase + number + special character
  
## 2.5 Assumptions and Dependencies

### 2.5.1 Assumptions
- Users have access to devices (with camera capabilities)
- Users have stable internet connection (for uploads)
- Users are willing to provide consent for data storage
- Healthcare integration will be implemented in future versions

### 2.5.2 Dependencies
- **External Libraries:** React, Spring Boot, PostgreSQL drivers
- **SSL Certificates:** Valid certificates for HTTPS

---

# 3. Specific Requirements

## 3.1 Functional Requirements

### 3.1.1 User Management

#### FR-001: User Registration

- Users shall be able to register using an email address and password.
- Registration input shall be validated before account creation.
- Duplicate email addresses shall not be permitted.
- Successfully registered users shall be redirected to the login page.

#### FR-002: User Authentication

- Users shall be able to log in using their email and password.
- Authenticated users shall access protected pages only.
- Invalid credentials shall display an appropriate error message.
- Password reset functionality shall be available.
- User sessions shall be securely maintained until logout or expiration.

#### FR-003: Profile Management

- Users shall be able to update their profile information.
- Users shall be able to change their password.
- Users shall be able to delete their account.
- Profile updates shall be validated before being saved.

#### FR-004: Logout

- Users shall be able to securely log out.
- Logout shall invalidate the current authentication session.
- Protected pages shall no longer be accessible after logout.


### 3.1.2 Tracking

#### FR-005: Dashboard

- The dashboard shall provide an overview of the user's tracking data.
- Users shall be able to start a new tracking entry directly from the dashboard.
- Key statistics and recent activity shall be displayed.
- Dashboard data shall refresh whenever the page is opened.

#### FR-006: Timeline

- Users shall be able to browse previous tracking entries in a calendar/timeline view.
- Days containing entries shall be visually distinguishable.
- Selecting a date shall display the associated tracking information.

#### FR-007: Daily Tracking

- Users shall be able to complete a daily questionnaire.
- Users shall be able to record symptoms, triggers, and other daily factors.
- Users shall be able to upload one or more images.
- Users shall be able to save or discard an entry.

#### FR-008: Statistics

- Users shall be able to view statistics over selectable time periods.
- The system shall visualize symptom trends.
- The system shall display relationships between tracked factors and symptoms.


## 3.2 Usability Requirements

### 3.2.1 User Interface Requirements

#### UR-001: Responsive Design

- The application shall support desktop and mobile browsers.
- The interface shall adapt to different screen sizes.
- Navigation shall remain consistent throughout the application.

#### UR-002: Accessibility

- Forms shall support keyboard navigation.
- Images shall provide alternative text where appropriate.
- Form validation messages shall be clearly visible.

#### UR-003: User Experience

- User actions shall provide immediate visual feedback.
- Loading indicators shall be shown during asynchronous operations.
- Validation and error messages shall clearly explain problems.

#### UR-004: Navigation

- Users shall be able to reach every major feature from the navigation menu.
- Users shall be able to return to the dashboard from every authenticated page.


## 3.3 Reliability Requirements

### 3.3.1 Availability Requirements

#### RR-001: Availability

- The backend API shall return appropriate error responses when services are unavailable.
- Users shall receive meaningful error messages when requests fail.

### 3.3.2 Data Integrity

#### RR-002: Data Integrity

- User data shall only be accessible by the authenticated owner.
- Database operations shall preserve data consistency.
- Invalid input shall not be stored.

### 3.3.3 Error Handling

#### RR-003: Error Handling

- Failed requests shall not crash the application.
- Image upload failures shall return informative error messages.
- Unexpected errors shall be logged by the server.

#### RR-004: Security

- Passwords shall be securely hashed before storage.
- Authentication shall protect all restricted endpoints.
- HTTPS shall be used in deployed environments.
- Authentication tokens shall be validated on every protected request.


## 3.4 Performance

### 3.4.1 Response Time Requirements

#### PR-001: Page Load Performance
- The application shall load pages within an acceptable time under normal network conditions.
- Loading indicators shall be displayed during asynchronous operations.
- Image uploads shall provide visual feedback while files are being uploaded.
- API requests shall return responses within a reasonable time during normal operation.

#### PR-002: Database Performance
- Database queries shall be optimized to support responsive user interactions.
- Appropriate indexing shall be used for frequently queried data.
- User-specific data shall be retrieved efficiently to minimize response times.

#### PR-003: Resource Usage
- The system shall support multiple authenticated users simultaneously.
- The application shall efficiently manage uploaded images and tracking data.
- Pagination or incremental loading shall be used where appropriate for larger datasets.


### 3.4.2 Resource Management

#### PR-004: Client-side Optimization
- Static assets shall be cached by the browser where supported.
- Images shall be optimized for web delivery.
- Components and pages shall be loaded efficiently to reduce unnecessary resource usage.

#### PR-005: Storage Management
- Uploaded images shall be stored securely.
- Database storage shall be organized to support efficient retrieval of tracking data.
- Unused temporary resources shall be cleaned up when no longer needed.

#### PR-006: Request Management
- Invalid or excessive requests shall be handled gracefully.
- Large datasets shall be loaded efficiently to maintain application responsiveness.
- Long-running operations shall provide appropriate user feedback.


## 3.5 Supportability

### 3.5.1 Maintenance Requirements

#### SR-001: Code Standards
- Backend code shall follow Spring Boot best practices.
- Frontend code shall follow React and Next.js best practices.
- ESLint and Prettier shall be used to maintain consistent code formatting.
- Source code shall be organized to promote readability and maintainability.
- Code changes shall be managed through version control.

#### SR-002: Testing
- Core application functionality shall be verified through automated tests where available.
- Manual testing shall be performed before releases.
- Test cases shall validate major user workflows.

#### SR-003: Logging
- Application errors shall be logged by the backend.
- Log messages shall support debugging and issue investigation.
- Logging levels shall be configurable for different environments.


### 3.5.2 Modifiability and Extensibility

#### SR-004: Software Architecture
- The backend shall follow a layered architecture.
- Data access shall be separated from business logic.
- API models shall be separated from database entities using DTOs where appropriate.
- Dependency injection shall be used to improve modularity and testability.

#### SR-005: Code Organization
- Frontend components shall be organized into reusable modules.
- Backend packages shall separate controllers, services, repositories, and models.
- Configuration values shall be externalized from application code.


### 3.5.3 Configuration Management

#### SR-006: Environment Configuration
- The application shall support separate development and production environments.
- Environment-specific configuration shall be managed using environment variables.
- Sensitive configuration values shall not be hardcoded.

#### SR-007: Deployment
- The frontend shall be deployable independently from the backend.
- The backend shall support containerized deployment using Docker.
- Database schema changes shall be managed through migration scripts where applicable.

## 3.6 Design Constraints

### 3.6.1 Technology Constraints

#### DC-001: Frontend Technology Stack
- The frontend shall be implemented using Next.js with React.
- TypeScript shall be used throughout the frontend application.
- Styling shall be implemented using the project's established styling approach.
- Form validation shall use Zod.
- State management shall use React Context API and custom hooks where appropriate.

#### DC-002: Backend Technology Stack
- The backend shall be implemented using Spring Boot with Java.
- Database access shall use Spring Data JPA with Hibernate.
- The backend shall expose a RESTful API.
- API documentation shall be provided using SpringDoc/OpenAPI.
- Authentication and authorization shall be implemented using Spring Security.

#### DC-003: Database Constraints
- PostgreSQL shall be used as the primary database.
- Entities shall use UUIDs as primary keys where applicable.
- Database transactions shall ensure data consistency through ACID-compliant operations.

#### DC-004: API Constraints
- Communication between frontend and backend shall use a REST API.
- JSON shall be used as the data exchange format.
- CORS shall be configured to allow communication between the frontend and backend.


### 3.6.2 Architectural Constraints

#### DC-005: Software Architecture
- The application shall follow a layered architecture consisting of presentation, business logic, and data access layers.
- The system shall be implemented as a modular monolithic application.
- Responsibilities shall be clearly separated between application layers.
- Frontend and backend shall be deployable independently.

#### DC-006: Security Architecture
- Authentication shall be required for protected resources.
- Passwords shall be securely hashed before storage.
- Communication shall use HTTPS in deployed environments.
- Spring Security shall manage authentication and authorization.
- Authentication tokens shall be validated for protected API requests.

#### DC-007: Deployment Constraints
- The frontend shall support deployment as a standalone web application.
- The backend shall support containerized deployment using Docker.
- Environment-specific configuration shall be managed using environment variables.
- The frontend, backend, and database shall be deployable independently.


## 3.7 Online User Documentation and Help System Requirements

#### DR-001: User Guidance
- The application shall provide clear navigation and descriptive user interface elements.
- Validation and error messages shall assist users in correcting invalid input.
- Feedback shall be provided after successful and unsuccessful user actions.

#### DR-002: User Documentation
- A README shall describe how to build, configure, and run the application.
- API documentation shall be available through the OpenAPI/Swagger interface.
- Project documentation shall describe the system architecture and implemented features.

## 3.8 Purchased Components

### PC-001: Third-Party Components

The system depends on the following third-party software components:

- Next.js (MIT License)
- React (MIT License)
- TypeScript (Apache License 2.0)
- Spring Boot (Apache License 2.0)
- Spring Security (Apache License 2.0)
- Spring Data JPA (Apache License 2.0)
- Hibernate ORM (GNU LGPL 2.1)
- PostgreSQL (PostgreSQL License)
- OpenAPI / SpringDoc (Apache License 2.0)
- Zod (MIT License)

All third-party libraries shall be included through standard package managers and maintained using their recommended versions.


## 3.9 Interfaces

### 3.9.1 User Interfaces

#### UI-001: Web Application Interface

- The primary user interface shall be a responsive web application.
- Users shall interact with the system through standard web browsers.
- The interface shall support desktop and mobile devices.
- Navigation shall provide access to authentication, dashboard, tracking, timeline, statistics, and profile management.


### 3.9.2 Hardware Interfaces

#### HI-001: Device Camera and File System

- The application shall support uploading images from the user's device.
- Where supported by the browser, users may capture images using the device camera.
- Image selection shall use the browser's standard file picker interface.


### 3.9.3 Software Interfaces

#### SI-001: Database Interface

- The backend shall communicate with a PostgreSQL database using Spring Data JPA and Hibernate.
- Database access shall be abstracted through repository interfaces.

#### SI-002: REST API

- The frontend shall communicate with the backend exclusively through RESTful HTTP endpoints.
- JSON shall be used for all request and response payloads.
- API documentation shall be available through the OpenAPI (Swagger) interface.


### 3.9.4 Communication Interfaces

#### CI-001: Network Communication

- Client-server communication shall use HTTPS in deployed environments.
- REST endpoints shall use standard HTTP methods (GET, POST, PUT, DELETE).
- Responses shall use standard HTTP status codes to indicate request results.


## 3.10 Licensing Requirements

### LR-001: Open Source Software

- The project shall comply with the licenses of all third-party dependencies.
- License information shall remain available within the project documentation.
- No proprietary software shall be required to build or run the application.


## 3.11 Legal, Copyright and Other Notices

### LN-001: Privacy

- User data shall only be processed for the functionality provided by the application.
- Passwords shall never be stored in plain text.
- Access to personal data shall be restricted to authenticated users.

### LN-002: Copyright

- The source code shall remain subject to the project's selected software license.
- Third-party libraries shall retain their original copyright and license notices.


## 3.12 Applicable Standards

### AS-001: Web Standards

- The application shall conform to HTML5, CSS3, and ECMAScript standards.
- RESTful communication shall use the HTTP/HTTPS protocol.
- JSON shall be used as the standard data exchange format.

### AS-002: Accessibility

- The user interface should follow the principles of WCAG 2.1 Level AA where practical.
- Form controls shall support keyboard navigation.
- Images shall include alternative text where appropriate.

### AS-003: Security

- Authentication shall follow Spring Security best practices.
- Passwords shall be hashed using BCrypt.
- The application should follow the OWASP recommendations for secure web applications.


# 4. Supporting Information

## 4.1 Table of Contents

The complete SRS documentation structure:

### Main Documents
- **[Home](./Home)** - Project overview and navigation
- **[SRS](./SRS)** - This document: Complete Software Requirements Specification
- **[SAD](./SAD)** - Software Architecture Document
- **[ASR](./ASR-Architecture-Significant-Requirements)** - Architecture Significant Requirements

### Functional Requirements Details
- **[FR-001: User Registration](./FR-001-User-Registration)**
- **[FR-002: User Authentication](./FR-002-User-Authentication)**
- **[FR-003: Profile Management](./FR-003-Profile-Management)**
- **[FR-004: Logout](./FR-004-Logout)**
- **[FR-005: Dashboard](./FR-005-Dashboard)**
- **[FR-006: Timeline Visualization](./FR-006-Timeline-Visualization)**
- **[FR-007: Daily Tracking](./FR-007-Daily-Tracking)**
- **[FR-008: Viewing Statistics](./FR-008-Viewing-Statistics)**

### Use Case Realizations
- **[UCRS: Daily Tracking](./UCRS-Daily-Tracking)**
- **[UCRS: Timeline](./UCRS-Timeline)**
- **[UCRS: Statistics](./UCRS-Statistics)**

### Appendices
- **[Appendix B: Use Case and Sequence Diagrams](./Appendix-B-Use-Case-Diagrams)**
- **[Appendix C: User Interface Mockups](./Appendix-C-UI-Mockups)**
- **[Appendix D: Database Schema](./Appendix-D-Database-Schema)**
- **[Appendix E: Architecture Diagrams](./Appendix-E-Architecture-Diagrams)**

## 4.2 Index

### Functional Requirements
| ID | Requirement | Section |
|----|-------------|---------|
| FR-001 | User Registration | 3.1.1 |
| FR-002 | User Authentication | 3.1.1 |
| FR-003 | Profile Management | 3.1.1 |
| FR-004 | Logout | 3.1.1 |
| FR-005 | Dashboard | 3.1.2 |
| FR-006 | Timeline Visualization | 3.1.2 |
| FR-007 | Daily Tracking | 3.1.2 |
| FR-008 | Viewing Statistics | 3.1.2 |

### Non-Functional Requirements
| ID | Requirement | Section |
|----|-------------|---------|
| UR-001 | Responsive Design | 3.2.1 |
| UR-002 | Accessibility | 3.2.1 |
| UR-003 | User Experience | 3.2.1 |
| RR-001 | System Uptime | 3.3.1 |
| RR-002 | Data Backup | 3.3.2 |
| PR-001 | Page Load Times | 3.4.1 |
| PR-002 | Throughput Requirements | 3.4.1 |
| SR-001 | Code Standards | 3.5.1 |
| SR-002 | Logging and Monitoring | 3.5.1 |

### Design Constraints
| ID | Constraint | Section |
|----|------------|---------|
| DC-001 | Frontend Technology Stack | 3.6.1 |
| DC-002 | Backend Technology Stack | 3.6.1 |
| DC-003 | Database Constraints | 3.6.1 |
| DC-004 | Security Architecture | 3.6.2 |

## 4.3 Appendices

### Appendix A: Glossary

Key terms and definitions used throughout the DermaTrack system:

| Term | Definition |
|------|------------|
| API | Application Programming Interface - Set of protocols and tools for building software applications |
| CRUD | Create, Read, Update, Delete - Basic operations for data management |
| JWT | JSON Web Token - Standard for securely transmitting information between parties |
| ORM | Object-Relational Mapping - Programming technique for converting data between incompatible type systems |
| REST | Representational State Transfer - Architectural style for designing networked applications |
| SPA | Single Page Application - Web application that loads a single HTML page and dynamically updates content |
| UI/UX | User Interface/User Experience - Design aspects focusing on user interaction and experience |

### Appendix B: Use Case and Sequence Diagrams

**Note:** *Detailed use case and sequence diagrams to be maintained in [Appendix-B-Use-Case-Diagrams](./Appendix-B-Use-Case-Diagrams)*

This appendix will contain:
- **Use Case Diagrams:**
  - Actor identification and relationships
  - Primary use case scenarios
  - System boundary definitions
  - Use case flow diagrams
- **Sequence Diagrams:**
  - Interaction flows between actors and system components
  - Message sequences for each use case
  - Timing and ordering of operations
  - System response patterns

**Primary Actors:**
- End User (Patient/Individual)
- Healthcare Professional
- System Administrator

**Key Use Cases with Sequence Diagrams:**
- User Registration and Login
- Photo Upload and Management
- Progress Tracking and Visualization
- Data Export and Reporting
- Account Management

### Appendix C: User Interface Mockups

**Note:** *UI mockups and wireframes to be maintained in [Appendix-C-UI-Mockups](./Appendix-C-UI-Mockups)*

This appendix will include:
- Desktop web interface mockups
- Mobile responsive designs
- User flow diagrams
- Navigation structures
- Form designs and validation states

**Key Interface Elements:**
- Dashboard/Home page
- Gallery and timeline views
- User profile management
- Settings and preferences

### Appendix D: Database Schema

**Note:** *Database design documentation to be maintained in [Appendix-D-Database-Schema](./Appendix-D-Database-Schema)*

This appendix will contain:
- Entity Relationship Diagrams (ERD)
- Table definitions and relationships
- Data types and constraints
- Indexing strategy
- Migration scripts

**Core Entities:**
- Users
- Body Areas
- Tags/Categories

### Appendix E: Architecture Diagrams

**Note:** *Architecture diagrams to be maintained in [Appendix-E-Architecture-Diagrams](./Appendix-E-Architecture-Diagrams)*

### API Documentation (Swagger/OpenAPI)

**Live API Documentation:** Swagger UI is available in the running application at `/swagger`.
**Production API Docs:** [TBD - Production Swagger URL]*

The complete API specification is maintained using Swagger/OpenAPI 3.0 and includes:
- Interactive API explorer with "Try it out" functionality
- Complete endpoint specifications with request/response examples
- Authentication mechanisms and security schemes
- Error codes and response formats
- Data models and validation rules

**Key API Categories:**
- Authentication endpoints (`/auth`)
- User management (`/users`)
- Photo management (`/photos`)
- Tracking and analytics (`/tracking`)
- Export and reporting (`/reports`)

## 4.4 Related Documents and Resources

### Project Documentation
- **Project Repository:** https://github.com/Bauli29/DermaTrack
- **Project Planning:** https://dermatrack.youtrack.cloud

### Technical References
- **Next.js Documentation:** https://nextjs.org/docs
- **React Documentation:** https://react.dev/
- **Spring Boot Documentation:** https://docs.spring.io/spring-boot/
- **PostgreSQL Documentation:** https://www.postgresql.org/docs/

### Standards and Guidelines
- **IEEE 830-1998:** IEEE Recommended Practice for Software Requirements Specifications
- **WCAG 2.1:** Web Content Accessibility Guidelines
- **OWASP:** Open Web Application Security Project Guidelines
- **GDPR:** General Data Protection Regulation

### Development Tools and Resources
- **Version Control:** Git with GitHub
- **IDE Recommendations:** IntelliJ IDEA, VS Code
- **CI/CD:** GitHub Actions

**Note:** This supporting information document serves as the foundation for project documentation management. All referenced appendices should be created as separate wiki pages and maintained throughout the project lifecycle.

**Document Maintenance:** This SRS and its supporting information should be updated regularly as the project evolves. Version control through Git ensures proper change tracking and collaboration.

---

**Last Updated:** June 27, 2026  
**Version:** 1.0  
**Project:** DermaTrack
