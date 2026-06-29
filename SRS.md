# Software Requirements Specification (SRS)
## DermaTrack - Skin Health Tracking Application

---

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

DermaTrack is a comprehensive skin health monitoring application consisting of:

- **Frontend Web Application:** Built with Next.js and React, providing an intuitive user interface for skin tracking
- **Backend API:** Spring Boot-based REST API handling business logic, data processing, and user management
- **Database System:** PostgreSQL database storing user data, skin images, and tracking history

**Key Features:**
- User registration and authentication
- Skin condition tracking and history
- Progress visualization and reports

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
- PostgreSQL Documentation: https://www.postgresql.org/docs/

## 1.5 Overview

This SRS is organized into four main sections:

1. **Introduction:** Provides overview, purpose, and scope
2. **Overall Description:** General system factors and background
3. **Specific Requirements:** Detailed functional and non-functional requirements
4. **Supporting Information:** Appendices and additional documentation

The requirements are structured to enable systematic design and testing of the DermaTrack system.

---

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

## 3.1 Functionality

<img width="470" height="500" alt="Use Case Diagram" src="Images/UseCaseDiagram.png" />

### 3.1.1 User Registration and Authentication

**FR-001: User Registration**
- Brief: The system shall allow users to create accounts using email and password with validation and confirmation
- [Detailed Requirements](FR-001-User-Registration)

**FR-002: User Authentication**
- Brief: The system shall authenticate users via email/password with session management and password reset functionality
- [Detailed Requirements](FR-002-User-Authentication)

**FR-003: Profile Management**
- Brief: The system shall allow users to manage their personal information, passwords, and account deletion
- [Detailed Requirements](FR-003-Profile-Management)

**FR-004: Logout**
- Brief: The system shall allow users to securely log out from their account with session invalidation
- [Detailed Requirements](FR-004-Logout)

### 3.1.2 Tracking and Monitoring

**FR-005: Dashboard**
- Brief: The system shall provide a dashboard with data collection overview, quick entry access, and key statistics summary
- [Detailed Requirements](FR-005-Dashboard)

**FR-006: Timeline Visualization**
- Brief: The system shall display a calendar view with visual indicators for data entries and flare-ups with interactive date selection
- [Detailed Requirements](FR-006-Timeline-Visualization)

**FR-007: Daily Tracking of Factors & Symptoms with a Questionnaire**
- Brief: The system shall provide a daily questionnaire for tracking factors and symptoms with image upload and save/discard functionality
- [Detailed Requirements](FR-007-Daily-Tracking)

**FR-008: Viewing Statistics**
- Brief: The system shall display statistical summaries with time period selection, showing factors, symptoms, and their correlations
- [Detailed Requirements](FR-008-Viewing-Statistics)

## 3.2 Usability

### 3.2.1 User Interface Requirements

**UR-001: Responsive Design**
- The system shall provide responsive web design supporting desktop and mobile devices
- The interface shall be usable on screen sizes from 320px to 4K resolution
- The system shall maintain consistent layout across different browsers
- Mobile-first design approach with touch-optimized controls

**UR-002: Accessibility**
- The system shall support keyboard navigation
- The system shall provide alternative text for images
- The system shall comply with WCAG 2.1 AA accessibility guidelines
- Color contrast ratios shall meet minimum accessibility standards

**UR-003: User Experience**
- New users shall be able to complete registration within 5 minutes
- 95% of users shall find the photo upload feature within 5 clicks after opening the app
- The interface shall provide clear error messages and guidance for user actions
- Loading indicators shall be displayed for operations taking longer than 1 second

**UR-004: Navigation**
- The system shall implement intuitive navigation patterns following modern web conventions
- Primary actions shall be easily discoverable and consistently positioned
- Users shall be able to navigate back to the dashboard from any page

### 3.2.2 Feedback and Notifications

**UR-005: User Feedback**
- Success/error notifications shall be displayed for all user actions
- Draft saving functionality shall be provided for incomplete entries
- Progress indicators shall be shown for multi-step processes

### 3.2.3 Learning and Training Requirements

**UR-006: Onboarding**
- The system shall provide guided tour for new users
- Contextual help tooltips shall be available for complex features
- First-time users shall receive progressive disclosure of advanced features

## 3.3 Reliability

### 3.3.1 Availability Requirements

**RR-001: System Uptime**
- The system shall maintain 99.5% uptime during business hours (8 AM - 8 PM local time)
- Planned maintenance windows shall not exceed 4 hours per month
- System status shall be monitored via health check endpoints
- Frontend (Vercel) and Backend (Render) services shall have independent uptime monitoring

**RR-002: Database Availability**
- When database connection fails, users shall be notified immediately via header notification
- The system shall implement automatic retry mechanisms for transient database failures
- Health check endpoints shall monitor database connectivity status

### 3.3.2 Backup and Recovery

**RR-003: Data Backup**
- The system shall perform automated daily backups of user data
- The system shall maintain backup retention for 30 days minimum
- Backup verification shall be performed weekly
- Recovery procedures shall be documented and tested quarterly

**RR-004: Data Integrity**
- All database operations shall use ACID-compliant transactions
- Data consistency shall be maintained through PostgreSQL's transaction management
- Rollback mechanisms shall be in place for failed operations

### 3.3.3 Error Handling

**RR-005: Graceful Degradation**
- The system shall handle upload failures gracefully with retry mechanisms
- The system shall display meaningful, user-friendly error messages
- Exception monitoring and logging shall capture all application errors
- Failed operations shall not corrupt existing data

**RR-006: Fault Detection and Recovery**
- The system shall implement exception handling at all architectural layers
- Critical errors shall trigger automated alerts to system administrators
- The system shall attempt automatic recovery where possible (e.g., connection retry, session restoration)

## 3.4 Performance

### 3.4.1 Response Time Requirements

**PR-001: Page Load Times**
- Initial page load shall complete within 3 seconds on broadband connection
- Image uploads shall provide progress indicators for files larger than 2MB
- Photo gallery loading shall complete within 5 seconds for 50 images
- Next.js static pages shall load within 1 second
- API response time for simple queries shall not exceed 500ms

**PR-002: Database Query Performance**
- 95% of Timeline requests shall be handled within 2 seconds under normal operation
- Database queries shall be optimized with appropriate indexes
- Connection pooling shall be used to manage database connections efficiently
- Pagination shall be implemented for large datasets to maintain performance

**PR-003: Throughput Requirements**
- The system shall support 1000 concurrent users
- The system shall handle 100 simultaneous photo uploads
- Timeline view shall handle simultaneous access by multiple users without degradation
- Rate limiting shall be implemented to prevent system overload

### 3.4.2 Resource Management

**PR-004: Caching Strategies**
- Browser caching shall be enabled for static assets
- Database query results shall be cached where appropriate
- Lazy loading shall be implemented for Next.js components
- Image optimization and compression shall be applied automatically

**PR-005: Storage Requirements**
- Image files shall be compressed before storage
- Storage capacity planning shall accommodate projected user growth
- Asynchronous processing shall be used for heavy operations
- Database schema shall be optimized for query performance

**PR-006: Load Management**
- Rate limiting shall prevent excessive API calls per user/IP
- Large datasets shall be paginated to reduce memory usage
- Background tasks shall not impact real-time user interactions

## 3.5 Supportability

### 3.5.1 Maintenance Requirements

**SR-001: Code Standards**
- Backend code shall follow Spring Boot best practices and Clean Code principles
- Frontend code shall follow React/Next.js coding standards
- ESLint and Prettier shall enforce consistent code formatting
- All code shall include comprehensive documentation
- Unit test coverage shall be minimum 80%
- Regular code reviews shall be conducted for all changes

**SR-002: Testing Infrastructure**
- All API endpoints shall have automated tests
- Test Containers shall be used for isolated database testing
- Mock services shall be provided for external dependencies
- CI/CD pipeline shall run automated tests on every commit
- Test results shall be logged and easily understandable

**SR-003: Logging and Monitoring**
- The system shall implement comprehensive application logging at all layers
- Exception monitoring shall capture and report all errors
- Performance metrics shall be collected and monitored
- Health check endpoints shall be available for system status monitoring
- Log levels shall be configurable per environment

### 3.5.2 Modifiability and Extensibility

**SR-004: Architecture Patterns**
- Layered architecture shall maintain clear boundaries between layers
- Repository Pattern shall be used for data access abstraction
- DTO Pattern shall decouple API contracts from database entities
- Observer Pattern shall be used for event-driven notifications
- Dependency injection shall be used for testable, loosely coupled components

**SR-005: Code Organization**
- Frontend shall follow Atomic Design pattern (atoms → molecules → organisms → templates)
- Backend shall use domain-driven package structure
- Interface-based programming shall enable component substitution
- Configuration shall be externalized from code

### 3.5.3 Configuration Management

**SR-006: Environment Configuration**
- The system shall support multiple deployment environments (dev, staging, production)
- Environment-specific configurations shall be managed separately
- Sensitive configuration data shall be stored securely (environment variables, secrets management)
- H2 in-memory database shall be used for local development
- PostgreSQL shall be used for staging and production environments

**SR-007: Deployment and DevOps**
- Docker containers shall be used for backend deployment
- CI/CD pipelines shall automate build, test, and deployment processes
- Database migrations shall be managed through version-controlled scripts
- Rollback procedures shall be documented and tested

## 3.6 Design Constraints

### 3.6.1 Technology Constraints

**DC-001: Frontend Technology Stack**
- Frontend shall be implemented using Next.js 15 (or 16) with React 19
- TypeScript shall be used for type safety
- Styling shall use CSS modules or styled-components
- Form validation shall use Zod schema validation library
- State management shall use React Context API and custom hooks
- Component structure shall follow Atomic Design principles

**DC-002: Backend Technology Stack**
- Backend shall be implemented using Spring Boot 3.5 with Java 21
- Database access shall use Spring Data JPA with Hibernate ORM
- API design shall follow REST principles
- API documentation shall be generated using SpringDoc/OpenAPI (Swagger)
- Entity-DTO mapping shall use MapStruct
- Authentication shall be handled by Spring Security

**DC-003: Database Constraints**
- Production database shall be PostgreSQL 13 or higher (hosted on Neon)
- Development database shall be H2 in-memory database
- Database schema shall support future scalability requirements
- All entities shall use UUID as primary keys
- Database migrations shall be managed through Flyway or Liquibase
- ACID compliance is mandatory for all transactions

**DC-004: API and Integration Constraints**
- REST API shall be the only interface between frontend and backend
- API contracts shall be documented using OpenAPI 3.0 specification
- JSON shall be the data exchange format
- API versioning shall be supported for backward compatibility
- CORS shall be properly configured for frontend-backend communication

### 3.6.2 Architectural Constraints

**DC-005: Architecture Pattern**
- System shall follow 3-tier layered architecture (Presentation, Business Logic, Data Access)
- Monolithic modular architecture shall be used (not microservices)
- Clear separation of concerns shall be maintained between layers
- Frontend and backend shall be deployed independently

**DC-006: Security Architecture**
- All communications shall use HTTPS/TLS 1.3 minimum
- Authentication shall use JWT tokens with appropriate expiration
- Sensitive data shall be encrypted at rest and in transit
- Spring Security shall handle authentication and authorization
- Password storage shall use industry-standard hashing (BCrypt)
- CSRF protection shall be implemented where applicable

**DC-007: Deployment Constraints**
- Frontend shall be deployed on Vercel (or equivalent CDN platform)
- Backend shall be deployed on Render using Docker containers
- Database shall be hosted on managed PostgreSQL service (Neon)
- All deployments shall use CI/CD pipelines
- Environment-specific configurations shall be managed separately

## 3.7 Online User Documentation and Help System Requirements

**Beispielhaft (tbd):**

**DR-001: Help System**
- [Help system requirements to be defined by team]

**DR-002: User Documentation**
- [User guide and FAQ requirements to be defined]

## 3.8 Purchased Components

**Beispielhaft (tbd):**

**PC-001: Third-Party Libraries**
- React framework and ecosystem (MIT License)
- Spring Boot framework (Apache License 2.0)
- PostgreSQL database (PostgreSQL License)
- [Additional third-party components to be evaluated]

## 3.9 Interfaces

### 3.9.1 User Interfaces

**Beispielhaft (tbd):**

**UI-001: Web Interface Requirements**
- Primary interface shall be responsive web application
- Interface shall support touch gestures on mobile devices
- [Detailed UI mockups and wireframes to be created separately]

### 3.9.2 Hardware Interfaces

**Beispielhaft (tbd):**

**HI-001: Camera Interface**
- System shall integrate with device camera APIs for photo capture
- System shall support file upload from device storage
- [Additional hardware interface requirements to be defined]

### 3.9.3 Software Interfaces

**Beispielhaft (tbd):**

**SI-001: Database Interface**
- Application shall interface with PostgreSQL using JDBC drivers
- Connection pooling shall be implemented for database efficiency
- Database migrations shall be managed through Spring Boot

**SI-002: External Services**
- [Cloud storage interface requirements to be defined]
- [Email service interface for notifications to be defined]

### 3.9.4 Communications Interfaces

**Beispielhaft (tbd):**

**CI-001: Network Protocols**
- All client-server communication shall use HTTPS
- API endpoints shall follow RESTful design principles
- WebSocket connections for real-time features (if applicable)

## 3.10 Licensing Requirements

**Beispielhaft (tbd):**

**LR-001: Open Source Compliance**
- All used open-source components shall be properly attributed
- License compatibility shall be verified for all dependencies
- [Commercial licensing requirements to be defined if applicable]

## 3.11 Legal, Copyright and Other Notices

**Beispielhaft (tbd):**

**LN-001: Privacy Policy**
- System shall display clear privacy policy regarding data handling
- Users must consent to data processing before account creation
- GDPR compliance notices shall be implemented for EU users

**LN-002: Terms of Service**
- Clear terms of service shall be presented during registration
- [Additional legal requirements to be defined with legal counsel]

## 3.12 Applicable Standards

**Beispielhaft (tbd):**

**AS-001: Web Standards**
- HTML5, CSS3, and ECMAScript standards compliance
- W3C accessibility guidelines (WCAG 2.1 AA)
- HTTP/HTTPS protocol standards

**AS-002: Security Standards**
- OWASP security guidelines for web applications
- [Additional security standards to be defined]

**AS-003: Data Protection Standards**
- GDPR compliance for EU data protection
- [Additional regional privacy law compliance to be evaluated]

---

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

**Live API Documentation:** [Swagger UI](Verlinkung)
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

**Last Updated:** December 23, 2025  
**Version:** 1.0  
**Project:** DermaTrack
