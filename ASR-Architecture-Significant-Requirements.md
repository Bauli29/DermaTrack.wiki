# Architecture Significant Requirements (ASR) - DermaTrack

## 1\. Quality Attribute Scenarios (6-Part Form)

| Quality-Attribute | Source | Stimulus | Artifact | Environment | Response | Measure |
| --- | --- | --- | --- | --- | --- | --- |
| **Performance** | Users | i.e. 1000 users want to see the Timeline | The Backend service and DB | normal operation | Backend calls the DB for Data | 95% of the requests should be handled within 2 s |
| **Usability** | User | User wants to upload a photo and categorize it | the Frontend | Runtime of the program | the Frontend has an intuitive design (i.e. Button, Drag and Drop, Image Selection, Text for Categorization) for the user to save and categorize the photo | 95% of users find the upload of the photo within five clicks of opening of the app, new features are easily implemented in a short time |
| **Modifiability** | Codebase (Devs) | A new feature | Code of frontend and Backend (DB) | Design/Implementation Phase of a new feature | the feature is implemented | new features are easily implemented in a short time |
| **Testability** | Test Script | Code change | Codebase | Update of existing code or Implementation of new code | the Test scripts in the Frontend and Backend run and output is logged | All endpoints in the Frontend and Backend can be automatically tested. |
| **Availability** | Header (User) | DB is unreachable | The program | normal operation | An error/warning should be displayed for the user on the header | the error should be displayed as soon as the connection fails |

## 2\. Utility Tree

| Q-attribute | Refinement | Scenario (written) | Business Value | Technical Risk |
| --- | --- | --- | --- | --- |
| **Performance** | Transaction-Rate | As many Users want to access the Timeline simultaneously, the response time should be under 2s for 95% of the Users, while the system operates normally and the Backend calls the DB successfully. | H | H |
| **Usability** | Intuitive Navigation | While uploading a photo, the User only needs 5 clicks after opening the app to find the image upload. | H | L |
| **Modifiability** | Code Expansion | For implementation of a new feature the Developers require a short time and no drastic restructuring. | H | H |
| **Testability** | Automated Testing Coverage | After the code changes the Testscripts for all the endpoints run automatically and create an understandable response. | M (longterm) | H |
| **Availability** | Failure of DB | After the DB crashes or loses connection to the Backend somehow, the User should be notified at the top of his app. | H | H |

## 3\. Strategies (Utility Tree → Tactics Tree → Strategies)

### 1\. Availability

* **Fault Detection:**
  * Health Check Endpoints (for database and service status)
  * Exception Monitoring and Logging
* **Recovery Preparation:**
  * Rollback
  * Exception Handling
  * Retry
  * Ignore Faulty Behavior
* **Recovery Reintroduction:**
  * Restart
* **Fault Prevention:**
  * Increase Competence Set
  * Exception Prevention

### 2\. Performance

* **Resource Management:**
  * Connection Pooling (Database connections)
  * Lazy Loading (Next.js components, Spring Boot beans)
  * Image Optimization and Compression
* **Caching Strategies:**
  * Browser Caching (static assets)
  * Database Query Optimization
* **Load Management:**
  * Rate Limiting (requests per user/IP)
  * Pagination for large datasets
  * Asynchronous Processing for heavy operations

### 3\. Testability

* **Test Infrastructure:**
  * Test Containers for isolated database testing
  * Mock Services for external dependencies
  * Automated CI/CD Pipeline with test stages
* **Code Structure:**
  * Dependency Injection for testable components
  * Clear separation of concerns
  * Test-driven development practices

### 4\. Modifiability

* **Architecture Patterns:**
  * Layered Architecture with clear boundaries
  * Interface-based programming
  * Configuration externalization
* **Code Quality:**
  * Consistent coding standards (ESLint, Prettier)
  * Clean Code principles
  * Regular code reviews
* **Coupling Reduction:**
  * Event-driven communication
  * Abstract service interfaces
  * Modular component structure

### 5\. Usability

* **User Experience:**
  * Progressive Web App features
  * Responsive design for mobile devices
  * Intuitive navigation patterns
* **User Support:**
  * Draft saving functionality
  * Undo/Redo capabilities
  * Clear error messages and guidance
* **Feedback Systems:**
  * Loading indicators
  * Success/error notifications

## 4\. Architectural Decisions

### 4.1 Monolithic 3-Tier Architecture (Layered Architecture with **Components**)

<img width="400" height="300" alt="Software Architecture" src="Images/SoftwareArchitecture.png" />

**Problem:** Need to organize code structure for maintainability and team collaboration

**Rationale:**

* Small development team (5 people)
* Manageable functionality scope
* Simplified deployment and operations
* Clear separation of concerns (Presentation, Business Logic, Data Access)

**Alternative Considered:** Microservices Architecture

* **Why rejected:** Too complex for project size, introduces distributed system challenges, requires advanced DevOps skills

**Consequences:**

* Simple development and debugging
* Easier testing and deployment
* Better performance (no network overhead)
* Potential scaling bottlenecks
* Technology stack coupling

### 4.2 RESTful API with OpenAPI Documentation

**Problem:** Need standardized communication between frontend and backend

**Rationale:**

* Team familiarity with REST principles
* Industry standard with excellent tooling
* Supports caching strategies
* Easy to document and test

**Alternative Considered:** GraphQL

* **Why rejected:** Learning overhead, complexity overkill for simple CRUD operations

**Consequences:**

* Mature ecosystem and tooling
* Cacheable responses
* Simple to understand and implement

### 4.3 PostgreSQL with JPA/Hibernate

**Problem:** Need reliable data persistence for health-related information

**Rationale:**

* ACID compliance crucial for health data integrity
* Strong consistency guarantees
* JSON support for flexible metadata storage
* Team SQL expertise
* Excellent Spring Boot integration

**Alternative Considered:** MongoDB

* **Why rejected:** Eventual consistency model unsuitable for health data, less familiar to team

**Consequences:**

* Data integrity and consistency
* Mature ecosystem and tooling
* SQL skills reusability
* Schema migration complexity
* Less flexible than document databases

**Implementation Strategy:** Use Spring Data JPA with Flyway for schema versioning

## 5\. Design Patterns

### 5.1 Repository Pattern

**Problem:** Data access should be separated from business logic

**Solution:** Interface-based Repository classes

**Implementation:**

* UserRepository, DiaryEntryRepository, ImageRepository
* Spring Data JPA Interfaces

**Why for DermaTrack:** Makes unit testing easier, database exchangeable

**Benefits:**

* Testability through dependency injection
* Separation of concerns
* Database abstraction

### 5.2 DTO Pattern

**Problem:** Entity objects should not be sent directly to frontend

**Solution:** Separate DTO classes for API communication

**Implementation:**

* UserDTO, DiaryEntryDTO, CreateDiaryEntryRequest
* MapStruct for Entity↔DTO mapping

**Why for DermaTrack:** API contract independent of DB schema

**Benefits:**

* API versioning flexibility
* Data security (hide internal fields)
* Performance optimization (selective field transmission)

### 5.3 Observer Pattern

**Problem:** Users should be notified about important events

**Solution:** Event-based notifications

**Implementation:**

* Spring Application Events
* NotificationService as Observer

**Why for DermaTrack:** Decoupled notifications for DB errors

**Benefits:**

* Loose coupling between components
* Extensible notification system
* Centralized event handling

---

**Back to:** [Supporting Information](./4-Supporting-Information)