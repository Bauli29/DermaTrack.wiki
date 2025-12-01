## 1\. Introduction

### 1.1 Purpose 
This Software Architecture Document (SAD) describes the high-level architecture, key design decisions, and rationale for DermaTrack. It communicates the system structure and interfaces to stakeholders (developers, architects, QA, DevOps, and product owners), guides implementation and integration, and records architecturally significant decisions to support maintenance and evolution.

### 1.2 Scope
This document covers the architecture of the DermaTrack web application including:
- Functional boundaries and primary use cases (daily tracking, timeline, statistics, user management).
- Architectural views: Use-Case, Logical, Process, Deployment, and Implementation.
- Major components, module organization, interfaces, and data flow.
- Key design decisions, quality attribute goals, constraints, and risks.
Excluded: low-level source code listings, detailed API reference (refer to OpenAPI/Swagger), and test case implementations.

### 1.3 Definitions, Acronyms and Abreviations
| Term / Acronym | Abbreviation | Definition |
|---|---:|---|
| Software Architecture Document | SAD | Document describing the high-level design, components, and architecture decisions for DermaTrack. |
| Application Programming Interface | API | Interface exposed by the backend for communication with the frontend (typically RESTful endpoints). |
| Representational State Transfer | REST | Architectural style for networked applications; used for backend HTTP APIs. |
| Server-Side Rendering | SSR | Next.js rendering mode where pages are rendered on the server per request. |
| Static Site Generation | SSG | Next.js rendering mode where pages are pre-rendered at build time. |
| Continuous Integration / Continuous Deployment | CI/CD | Automated build/test/deploy pipeline practices. |
| Universally Unique Identifier | UUID | 128-bit identifier used as primary keys for entities. |
| Java Persistence API | JPA | Java specification for ORM used with Spring Data repositories. |
| HyperText Transfer Protocol Secure | HTTPS | Secure HTTP used for encrypted communication. |
| Domain-Driven Design | DDD | Software design approach used to organize backend packages by domain. |
| Zod | — | TypeScript-first schema validation library used for frontend validation. |
| PostgreSQL | — | Production relational database chosen for the project. |
| H2 | — | In-memory relational database used for local development/testing. |
| OpenAPI / Swagger | — | API specification and interactive documentation (SpringDoc / swagger-ui). |
| Spring Boot | — | Java framework used for building the backend services. |
| Next.js | — | React framework used for the frontend (App Router, SSR/SSG). |

### 1.4 References
| Title | Date | Publishing organization |
|---|---:|---|
| [DermaTrack — GitHub Repository](https://github.com/Bauli29/DermaTrack) | 2025-12-01 | DermaTrack |
| [DermaTrack Discussions](https://github.com/Bauli29/DermaTrack/discussions) | 2025-12-01 | DermaTrack |

### 1.5 Overview
This Software Architecture Document (SAD) provides a concise, navigable map of the DermaTrack architecture, design decisions, and implementation guidance. Use the links below to jump to each major view or topic. Short descriptions indicate the purpose of each section.

1. [1. Introduction](#1-introduction) — Document purpose, scope, definitions, and references.  
   - [1.1 Purpose](#11-purpose)  
   - [1.2 Scope](#12-scope)  
   - [1.3 Definitions, Acronyms and Abreviations](#13-definitions-acronyms-and-abreviations)  
   - [1.4 References](#14-references)  
   - [1.5 Overview](#15-overview)
2. [2. Architectural Representation](#2-architectural-representation) — Notation, diagrams, and artifacts used to describe the architecture.
3. [3. Architectural Goals and Constraints](#3-architectural-goals-and-constraints) — Quality attribute goals and project constraints that drive design choices.
4. [4. Use-Case View](#4-use-case-view) — Actors and functional scenarios captured as use cases.
5. [5. Logical View](#5-logical-view) — Component and package structure, key design packages, and use-case realizations.
   - [5.1 Overview](#51-overview)  
   - [5.2 Architecturally Significant Design Packages](#52-architecturally-significant-design-packages)  
   - [5.3 Use-Case Realizations](#53-use-case-realizations)  
     - [UCRS for Daily Tracking](./UCRS-Daily-Tracking)  
     - [UCRS for Timeline](./UCRS-Timeline)  
     - [UCRS for Statistics](./UCRS-Stastics)
6. [6. Process View](#6-process-view) — Runtime processes, interactions, and sequencing for key scenarios.
7. [7. Deployment View](#7-deployment-view) — Deployment topology, runtime components, and communication channels.
8. [8. Implementation View](#8-implementation-view) — Package layout, module dependencies, build and deployment strategies.
   - [8.1 Overview](#81-overview)  
   - [8.2 Layers](#82-layers)  
     - [8.2.1 Frontend Layer Structure](#821-frontend-layer-structure)  
     - [8.2.2 Backend Layer Structure](#822-backend-layer-structure)  
   - [8.3 Code Organization and Module Dependencies](#83-code-organization-and-module-dependencies)  
   - [8.4 Key Implementation Decisions](#84-key-implementation-decisions)  
   - [8.5 Build and Packaging Strategy](#85-build-and-packaging-strategy)
9. [9. Size and Performance](#9-size-and-performance) — Dimensioning, performance goals, and bottleneck mitigations.
10. [10. Quality](#10-quality) — Security, reliability, maintainability, testability, usability, and privacy considerations.


## 2\. Architectural Representation
The architecture is described using a multi-view approach combining diagrams and narrative. The representations used are:
- Use-case diagrams and descriptions to show actor interactions and required functionality.
- Logical/component diagrams (PlantUML) showing frontend and backend package/module structure.
- Sequence diagrams for runtime behaviour of key scenarios (PlantUML / sequence images).
- Deployment diagrams (Mermaid) to show runtime topology (frontend, backend, database).
- Implementation views describing package layouts, build and deployment processes.
Notation and artifacts: UML-style diagrams (PlantUML), Mermaid flowcharts, OpenAPI for API contracts, and textual decision records for rationale.

## 3\. Architectural Goals and Constraints
**Goals:**
- Security & Privacy: Protect user and health-related data; enforce authentication, authorization, and encrypted transport.
- Availability & Reliability: Provide resilient service with graceful error handling and reasonable uptime for user-facing features.
- Scalability: Support horizontal scaling of frontend and backend to handle growing user and data volumes.
- Maintainability: Keep a modular, well-documented codebase (atomic design on frontend, DDD-style backend) to ease changes and onboarding.
- Performance: Ensure snappy UI responses and acceptable backend latency for typical interactions.
- Observability: Provide logging, metrics, and health checks to support monitoring and troubleshooting.
- Portability: Allow deployment to common cloud platforms (Vercel, Render, container registries).

**Constraints:**
- Technology constraints: Frontend must be Next.js (React + TypeScript); backend must be Spring Boot (Java); primary database is PostgreSQL (H2 for local dev).
- Deployment targets: Frontend on Vercel (or equivalent), backend in Docker on Render (or equivalent managed service).
- Data protection: Must comply with applicable data protection regulations for health-related user data; sensitive data storage and processing are constrained by encryption and access controls.
- Time & resource constraints: Prioritize core features (tracking, timeline, statistics) for initial releases.
- Third-party services: Reliance on hosted services (Neon for Postgres, Vercel, Render) may impose availability and cost constraints.
- Browser / platform: Web-first design; mobile support via responsive UI rather than native apps.

## 4\. Use-Case View
<img width="700" height="500" alt="Use-Case Diagram" src="Images\UseCaseDiagram.png" />

## 5\. Logical View
### 5.1 Overview
The DermaTrack system follows a **3-tier architecture** with a clear separation between frontend (Next.js), backend (Spring Boot), and the data layer. The architecture is modular and uses proven patterns for scalability and maintainability.

### Frontend Package Hierarchy:
```txt
src/
├── app/ # Next.js App Router (Pages & Layouts)
├── components/ # Atomic Design Components
│ ├── atoms/ # Basic UI Elements
│ ├── molecules/ # Composite Components
│ ├── organisms/ # Complex Components
│ └── templates/ # Page Templates
├── hooks/ # Custom React Hooks
├── lib/ # Utilities & Services
├── types/ # TypeScript Definitions
├── validation/ # Form Validation
├── context/ # React Context Providers
└── constants/ # Application Constants
```
<img width="900" height="600" alt="Frontend Package Hierarchy" src="Images\FrontendPackageHierachy.svg" />

### Backend Package Hierarchy:
```txt
de.dermatrack.backend/
├── config/ # Application Configuration
├── auth/ # Authentication Module
│ ├── api/ # Controllers, Models, Repositories
│ └── mock/ # Test Data
├── diary/ # Diary Entry Module
│ ├── api/ # Controllers, Models, Repositories
│ ├── service/ # Business Logic
│ └── mock/ # Test Data
└── exception/ # Global Exception Handling
```
<img width="900" height="600" alt="Backend Package Hierarchy" src="Images\BackendPackageHierachy.svg" />


### 5.2 Architecturally Significant Design Packages
### Frontend Architecture

```plantuml
@startuml
!theme plain
skinparam packageStyle rectangle
skinparam linetype ortho
skinparam nodesep 60
skinparam ranksep 80
skinparam classAttributeIconSize 0

skinparam class {
  BackgroundColor<<Page>> LightBlue
  BackgroundColor<<Template>> LightGreen
  BackgroundColor<<Organism>> LightYellow
  BackgroundColor<<Molecule>> Wheat
  BackgroundColor<<Atom>> LightCoral
  BackgroundColor<<Hook>> Lavender
  BackgroundColor<<Lib>> LightGray
  BackgroundColor<<Context>> Pink
  BackgroundColor<<Type>> LightCyan
  
  BorderColor Black
  ArrowColor Black
  FontStyle bold
}

' App Router Pages
package "app" {
  class LoginPage <<Page>>
  class RegisterPage <<Page>>
  class TrackingDailyPage <<Page>>
  class ProfilePage <<Page>>
  class DashboardPage <<Page>>
  class TimelinePage <<Page>>
  class StatisticsPage <<Page>>
  class SwaggerPage <<Page>>
  class RootLayout <<Page>>
}

' Templates
package "templates" {
  class LoginTemplate <<Template>> {
    +onSubmit(): void
  }
  
  class RegistrationTemplate <<Template>> {
    +onSubmit(): void
  }
  
  class DailyTrackingTemplate <<Template>> {
    +onSave(): void
  }
  
  class ProfileTemplate <<Template>> {
    +onSave(): void
  }
  
  class DashboardTemplate <<Template>> {
    +onNavigateToEntry(): void
  }
  
  class TimelineTemplate <<Template>> {
    +onDateSelect(date: Date): void
  }
  
  class StatisticsTemplate <<Template>> {
    +onExport(): void
  }
  
  class SwaggerTemplate <<Template>>
}

' Organisms
package "organisms" {
  class ProfileForm <<Organism>> {
    +userData: UserProfile
    +onSubmit(): void
  }
  
  class DashboardOverview <<Organism>> {
    +stats: DashboardStats
    +onNewEntry(): void
  }
  
  class Calendar <<Organism>> {
    +currentMonth: Date
    +entries: DiaryEntry[]
    +onDateClick(): void
  }
  
  class StatisticsCharts <<Organism>> {
    +data: StatisticsData
  }
}

' Molecules
package "molecules" {
  class TextArea <<Molecule>> {
    +value: string
    +onChange(): void
  }
  
  class StatCard <<Molecule>> {
    +title: string
    +value: string | number
    +trend: string
  }
  
  class CalendarDay <<Molecule>> {
    +date: Date
    +hasData: boolean
    +severity: number
    +onClick(): void
  }
  
  class ChartCard <<Molecule>> {
    +title: string
    +data: any[]
    +type: string
  }
  
  class TimeRangeSelector <<Molecule>> {
    +selectedRange: string
    +onChange(): void
  }
}

' Atoms
package "atoms" {
  class Button <<Atom>> {
    +variant: string
    +size: string
    +onClick(): void
  }
  
  class Input <<Atom>> {
    +type: string
    +value: string
    +onChange(): void
  }
  
  class Slider <<Atom>> {
    +min: number
    +max: number
    +value: number
    +onChange(): void
  }
  
  class Icon <<Atom>> {
    +name: string
    +size: number
  }
  
  class Badge <<Atom>> {
    +variant: string
  }
}

' Hooks
package "hooks" {
  class useTheme <<Hook>> {
    +theme: ThemeType
    +toggleTheme(): void
  }
  
  class useProfile <<Hook>> {
    +profile: UserProfile
    +updateProfile(): Promise<void>
    +deleteAccount(): Promise<void>
  }
  
  class useDashboard <<Hook>> {
    +stats: DashboardStats
    +fetchStats(): Promise<void>
  }
  
  class useTimeline <<Hook>> {
    +entries: DiaryEntry[]
    +currentMonth: Date
    +fetchEntries(): Promise<void>
  }
  
  class useStatistics <<Hook>> {
    +data: StatisticsData
    +timeRange: string
    +fetchStatistics(): Promise<void>
    +exportData(): Promise<void>
  }
}

' Lib
package "lib" {
  class BackendClient <<Lib>> {
    +BACKEND_API_URL: string
    +backendFetch<T>(): Promise<T>
  }
  
  class ClientLayout <<Lib>>
  class StyledComponentsRegistry <<Lib>>
  class ThemeUtils <<Lib>>
  class ValidationHelper <<Lib>> {
    +validateEmail(): boolean
    +validatePassword(): boolean
  }
  
  class DateHelper <<Lib>> {
    +formatDate(): string
    +isToday(): boolean
    +isFuture(): boolean
  }
}

' Context
package "context" {
  class ThemeContext <<Context>> {
    +theme: ThemeType
    +toggleTheme(): void
  }
}

' Page to Template
LoginPage -down-> LoginTemplate
RegisterPage -down-> RegistrationTemplate
TrackingDailyPage -down-> DailyTrackingTemplate
ProfilePage -down-> ProfileTemplate
DashboardPage -down-> DashboardTemplate
TimelinePage -down-> TimelineTemplate
StatisticsPage -down-> StatisticsTemplate
SwaggerPage -down-> SwaggerTemplate

' Template to Organism
ProfileTemplate -down-> ProfileForm
DashboardTemplate -down-> DashboardOverview
TimelineTemplate -down-> Calendar
StatisticsTemplate -down-> StatisticsCharts

' Template to Hook
ProfileTemplate -right-> useProfile
DashboardTemplate -right-> useDashboard
TimelineTemplate -right-> useTimeline
StatisticsTemplate -right-> useStatistics
ClientLayout -right-> useTheme

' Organism to Molecule
ProfileForm -down-> Input
ProfileForm -down-> Button
DashboardOverview -down-> StatCard
DashboardOverview -down-> Button
Calendar -down-> CalendarDay
StatisticsCharts -down-> ChartCard
StatisticsCharts -down-> TimeRangeSelector

' Template to Molecule (Direct)
DailyTrackingTemplate -down-> TextArea
DailyTrackingTemplate -down-> Slider
DailyTrackingTemplate -down-> Button
LoginTemplate -down-> Input
LoginTemplate -down-> Button
RegistrationTemplate -down-> Input
RegistrationTemplate -down-> Button

' Molecule to Atom
StatCard -down-> Icon
StatCard -down-> Badge
CalendarDay -down-> Badge

' Hook to Lib
useProfile -down-> BackendClient
useDashboard -down-> BackendClient
useTimeline -down-> BackendClient
useStatistics -down-> BackendClient
useTimeline -down-> DateHelper
useTheme -down-> ThemeContext

' Lib Dependencies
BackendClient -down-> ValidationHelper

' Types (ganz unten)
package "types" {
  class DiaryTypes <<Type>>
  class UserTypes <<Type>>
  class StatisticsTypes <<Type>>
  class DashboardTypes <<Type>>
  class ThemeTypes <<Type>>
}
@enduml
```
```plantuml
@startuml
!theme plain
skinparam packageStyle rectangle
skinparam linetype ortho
skinparam nodesep 50
skinparam ranksep 60
skinparam classAttributeIconSize 0

skinparam class {
  BackgroundColor<<Config>> LightSalmon
  BackgroundColor<<Controller>> LightGreen
  BackgroundColor<<Service>> LightYellow
  BackgroundColor<<Repository>> Wheat
  BackgroundColor<<Entity>> LightBlue
  BackgroundColor<<Exception>> Pink
  
  BorderColor Black
  ArrowColor Black
}

' Config (vereinfacht)
package "config" {
  class SecurityConfig <<Config>>
  class DatabaseConfig <<Config>>
  class ApiConfig <<Config>>
}

' Entities
package "entities" {
  class AppUser <<Entity>> {
    -id: UUID
    -email: String
    -passwordHash: String
  }
  
  class DiaryEntry <<Entity>> {
    -id: UUID
    -overallRating: Integer
    -notes: String
    -createdAt: OffsetDateTime
    -user: AppUser
  }
  
  class StatisticsData <<Entity>> {
    -correlations: List<Correlation>
  }
  
  class DashboardStats <<Entity>> {
    -totalEntries: long
    -symptomTrend: String
  }
}

' Repositories
package "repositories" {
  interface IAppUserRepository <<Repository>> {
    +findByEmail(): Optional<AppUser>
    +save(): AppUser
    +deleteById(): void
  }
  
  interface IDiaryEntryRepository <<Repository>> {
    +findByUserId(): List<DiaryEntry>
    +findByUserIdAndCreatedAtBetween(): List<DiaryEntry>
    +save(): DiaryEntry
  }
}

' Services
package "services" {
  class UserService <<Service>> {
    +getProfile(): AppUser
    +updateProfile(): AppUser
    +deleteAccount(): void
  }
  
  class DiaryService <<Service>> {
    +findAll(): List<DiaryEntry>
    +create(): DiaryEntry
    +update(): DiaryEntry
  }
  
  class DashboardService <<Service>> {
    +calculateDashboardStats(): DashboardStats
  }
  
  class TimelineService <<Service>> {
    +getEntriesForMonth(): List<DiaryEntry>
  }
  
  class StatisticsService <<Service>> {
    +calculateStatistics(): StatisticsData
    +exportToFormat(): byte[]
  }
}

' Controllers
package "controllers" {
  class UserController <<Controller>> {
    +getUserProfile()
    +updateUserProfile()
    +deleteAccount()
  }
  
  class DiaryController <<Controller>> {
    +getAllDiaryEntries()
    +createDiaryEntry()
  }
  
  class DashboardController <<Controller>> {
    +getDashboardStats()
  }
  
  class TimelineController <<Controller>> {
    +getTimelineEntries()
  }
  
  class StatisticsController <<Controller>> {
    +getStatistics()
    +exportStatistics()
  }
}

' Exception
package "exception" {
  class GlobalExceptionHandler <<Exception>> {
    +handleResourceNotFound()
    +handleValidationException()
  }
}

' Controller to Service
UserController -down-> UserService
DiaryController -down-> DiaryService
DashboardController -down-> DashboardService
TimelineController -down-> TimelineService
StatisticsController -down-> StatisticsService

' Service to Repository
UserService -down-> IAppUserRepository
DiaryService -down-> IDiaryEntryRepository
DashboardService -down-> IDiaryEntryRepository
TimelineService -down-> IDiaryEntryRepository
StatisticsService -down-> IDiaryEntryRepository

' Repository to Entity
IAppUserRepository -down-> AppUser
IDiaryEntryRepository -down-> DiaryEntry

' Entity Relationships
DiaryEntry -right-> AppUser

' Exception Handling
UserController -down-> GlobalExceptionHandler
DiaryController -down-> GlobalExceptionHandler
DashboardController -down-> GlobalExceptionHandler
TimelineController -down-> GlobalExceptionHandler
StatisticsController -down-> GlobalExceptionHandler
@enduml
```

### 5.3 Use-Case Realizations
- UCRS for [Daily Tracking](./UCRS-Daily-Tracking)
- UCRS for [Timeline](./UCRS-Timeline)
- UCRS for [Statistics](./UCRS-Stastics)

## 6\. Process View
The DermaTrack system consists of three main process groups:

* **Frontend processes (Next.js/React):** Handle user interactions, page routing, rendering, and state management in the browser using React and Next.js.
* **Backend processes (Spring Boot):** Manage HTTP request handling, business logic, validation, and communication with the database. The backend exposes RESTful APIs and uses service and repository layers for processing and data access.
* **Database processes (PostgreSQL/H2):** Handle data storage, queries, and transactions for persistent entities such as users and diary entries.

Communication between frontend and backend occurs via HTTP REST API calls with JSON payloads. The backend communicates with the database using Spring Data JPA (which internally uses JDBC/Hibernate for transactions). Concurrency is managed by the backend’s thread pool, allowing multiple users to interact with the system simultaneously. Exception handling and validation are managed centrally in the backend. (If you have background tasks like email sending or scheduled jobs, mention them only if they exist in your codebase; otherwise, omit.)

The following sequence diagrams illustrate the runtime interactions for key use cases (see FR-00x). Each diagram shows the flow of control and data between the user, frontend, backend, and database.

FR001:

<img width="550" height="700" alt="FR001" src="Images\FR001SequenceDiagramm.png" />

FR002:

<img width="550" height="700" alt="FR002" src="Images\FR002SequenceDiagramm.png" />

FR003:

<img width="550" height="700" alt="FR003" src="Images\FR003SequenceDiagramm.png" />

FR004:

<img width="550" height="700" alt="FR004" src="Images\FR004SequenceDiagramm.png" />

FR005:

<img width="550" height="700" alt="FR005" src="Images\FR005SequenceDiagramm.png" />

FR006:

<img width="550" height="700" alt="FR006" src="Images\FR006SequenceDiagramm.png" />

FR007:

<img width="550" height="700" alt="FR007" src="Images\FR007SequenceDiagramm.png" />

FR008:

<img width="550" height="500" alt="FR008" src="Images\FR008SequenceDiagramm.png" />

## 7\. Deployment View
The DermaTrack system is deployed as follows:

* **Frontend:** The Next.js frontend is deployed on Vercel. Users access the application via their web browsers, which load the frontend from Vercel’s global CDN.
* **Backend:** The Spring Boot backend is deployed on Render, using a Docker container. The frontend communicates with the backend via HTTPS REST API calls.
* **Database:** The backend connects to a managed PostgreSQL database hosted on Neon. All database operations are performed by the backend; the frontend never communicates directly with the database.
* **Communication:** All communication between the frontend, backend, and database is secured and occurs over the public internet.

```mermaid
flowchart LR
    User["User Browser"]
    Vercel["Vercel<br/>(Next.js Frontend)"]
    Render["Render<br/>(Spring Boot Backend in Docker)"]
    Neon["Neon<br/>(PostgreSQL Database)"]

    User -- "HTTPS" --> Vercel
    Vercel -- "HTTPS API" --> Render
    Render -- "Encrypted Connection" --> Neon
```

## 8\. Implementation View
### 8.1 Overview

DermaTrack follows a **three-tier layered architecture** with separation between presentation, business logic, and data access:

- **Frontend**: Next.js 16 with React 19 (TypeScript)
- **Backend**: Spring Boot 3.5.6 with Java 21

#### Layer Communication

```mermaid
flowchart TB
    subgraph Frontend["Frontend Layer"]
        A[Next.js React<br/>TypeScript]
    end

    subgraph Backend["Backend Layer"]
        B[REST Controller<br/>Spring Web]
        BB[REST Controller<br/>Spring Web]
        BBB[REST Controller<br/>Spring Web]
        C[Business Service<br/>Spring Service]
        CC[Business Service<br/>Spring Service]
        CCC[Business Service<br/>Spring Service]
        B -->|Inject| C
        BB -->|Inject| CC
        BBB -->|Inject| CCC
    end

    subgraph Data["Data Layer"]
        D[JPA Repositories<br/>Spring Data]
        E[(PostgreSQL<br/>Database)]
        D -->|SQL| E
    end

    Frontend -->|REST API /api/*| Backend
    C -->|Inject| Data
    CC -->|Inject| Data
    CCC -->|Inject| Data
```

---

### 8.2 Layers

#### 8.2.1 Frontend Layer Structure

**Location**: `/frontend/src/`

##### Presentation Layer (UI Components)

**Components** follow **Atomic Design** pattern:

- **Atoms** (`components/atoms/`): Button, Icon, Text, Headline, Slider
- **Molecules** (`components/molecules/`): Input, TextArea
- **Organisms** (`components/organisms/`): Complex feature components
- **Templates** (`components/templates/`): Page layouts (login, registration, daily-tracking, swagger, test-template)
- **Pages** (`app/`): Route handlers (login, register, tracking/daily, swagger, test)

##### Business Layer (Logic & State)

- **Context** (`context/`): Theme management (ThemeContext)
- **Hooks** (`hooks/`): Custom React hooks (useTheme)
- **Validation** (`validation/`): Zod schemas for form validation
- **Services** (`services/`): API integration (health checks, backend communication)

##### Data Access Layer (API Communication)

- **Backend Client** (`lib/backend-client.ts`): HTTP client with authentication
- **API Routes** (`app/api/`): Server-side API proxy (diary routes, swagger docs)
- **Types** (`types/`): TypeScript interfaces for API models

---

#### 8.2.2 Backend Layer Structure

**Location**: `/backend/src/main/java/de/dermatrack/backend/`

##### Controller Layer (API Endpoints)

**Location**: `*/api/controller/`

- **REST Controllers** with `/api` prefix (via ApiConfig)
- **Responsibilities**: Request/response handling, HTTP status codes, parameter validation

##### Service Layer (Business Logic)

**Location**: `*/service/`

- **Services** annotated with `@Service`
- `Service`:
  - Business rules enforcement
  - Transaction management
  - Data validation
  - Exception handling for business logic violations
- **Dependencies**: Injects repositories via constructor
- **Exception Handling**: `GlobalExceptionHandler` (@RestControllerAdvice)
  - Validation errors
  - ResourceNotFoundException
  - AccessDeniedException

##### Repository Layer (Data Access)

**Location**: `*/api/repository/`

- **JPA Repositories** extending `JpaRepository`
- CRUD operations and data manipulation
- **Models** (`*/api/model/`): JPA entities (DiaryEntry, AppUser, ...)
- **Database Profiles**:
  - `local-h2`: H2 in-memory (fast development)
  - `local-neon`: PostgreSQL cloud (dev environment)
  - `prod`: PostgreSQL (production)

---

### 8.3 Code Organization and Module Dependencies

#### 8.3.1 Backend Package Organization (Domain-Driven Design)

```txt
de.dermatrack.backend/
├── config/           # Cross-cutting configuration
│   ├── SecurityConfig, CorsConfig, ApiConfig
│   ├── DatabaseConfig, JacksonConfig
├── domain/            # Domain
│   ├── api/controller/    → Controller
│   ├── api/model/         → Schema (JPA entity)
│   ├── api/repository/    → Data manipulation
│   ├── service/           → Service
│   └── mock/              → Mock data generation
├── domain/            # Domain
│   ├── api/controller/    → Controller
│   ├── api/model/         → Schema (JPA entity)
│   ├── api/repository/    → Data manipulation
│   ├── service/           → Service
│   └── mock/              → Mock data generation
└── exception/        # Global exception handling
    ├── GlobalExceptionHandler
    ├── ResourceNotFoundException
    └── ErrorResponse
```

**Dependency Flow**: Controller → Service → Repository → Entity

#### 8.3.2 Frontend Module Organization (Feature-based + Atomic Design)

```txt
frontend/src/
├── app/              # Next.js App Router (pages)
│   ├── layout.tsx, page.tsx
│   ├── api/          → Server-side API routes
│   ├── login/, register/, swagger/, tracking/
├── components/       # UI component hierarchy
│   ├── atoms/        → Base components (no dependencies)
│   ├── molecules/    → Depends on atoms
│   ├── organisms/    → Depends on molecules/atoms
│   └── templates/    → Depends on organisms/molecules/atoms
├── context/          # Global state management
├── hooks/            # Reusable React hooks → Depends on context
├── lib/              # Utility libraries
│   ├── backend-client.ts  → API communication
│   ├── themes.ts          → Theme definitions
├── services/         # API services → Depends on lib/backend-client
├── types/            # TypeScript type definitions (no dependencies)
└── validation/       # Zod schemas → Depends on types
```

**Dependency Flow**: Pages → Templates → Organisms → Molecules → Atoms

#### 8.3.3 Module Dependencies

##### Backend Dependencies

- **Controllers** depend on: Services, Models, Spring Web annotations
- **Services** depend on: Repositories, Models, Spring annotations
- **Repositories** depend on: Models, Spring Data JPA
- **Config** classes depend on: Spring Security, Spring Web
- **Exception handlers** depend on: Spring Web, custom exceptions

##### Frontend Dependencies

- **Pages** depend on: Templates, Services, Context
- **Templates** depend on: Organisms, Molecules, Atoms
- **Components** depend on: Styled-components, Theme context
- **Services** depend on: Backend client, Types
- **Validation** depends on: Zod, Types
- **Backend client** depends on: Node fetch API, environment variables

---

### 8.4 Key Implementation Decisions

- **UUID Primary Keys**: For distributed system compatibility
- **Profile-Based Config**: Easy environment switching (H2 ↔ PostgreSQL)
- **Atomic Design**: Consistent, reusable component hierarchy
- **Validation**: Bean Validation (backend), Zod (frontend)
- **API Prefix**: Global `/api` for all REST endpoints
- **Styled Components**: CSS-in-JS with theme support

---

### 8.5 Build and Packaging Strategy

#### 8.5.1 Backend Build (Maven)

**Build Tool**: Apache Maven 3
**Build File**: `pom.xml`

```bash
# Clean and build
mvn clean package

# Build with specific profile
mvn clean package -P local     # H2 database
mvn clean package -P prod      # PostgreSQL

# Run tests
mvn test

# Run application
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

**Output Artifacts**:

- JAR file: `target/backend-0.0.1-SNAPSHOT.jar`
- Compiled classes: `target/classes/`
- Test classes: `target/test-classes/`

**Packaging Strategy**:

- Spring Boot Maven Plugin creates executable JAR
- All dependencies bundled (fat JAR)
- Profile-specific configurations included

**Key Dependencies**:

- Spring Boot starters (web, data-jpa, security, validation)
- PostgreSQL driver, H2 database
- Lombok, SpringDoc OpenAPI, DataFaker

#### 8.5.2 Frontend Build (pnpm + Next.js)

**Package Manager**: pnpm 10.23.0
**Build Files**: `package.json`, `next.config.ts`

```bash
# Install dependencies
pnpm install

# Development server (with Turbopack)
pnpm dev

# Production build
pnpm build

# Start production server
pnpm start

# Linting and formatting
pnpm lint
pnpm format
```

**Output Artifacts**:

- Optimized bundle: `.next/` directory
- Static assets: `.next/static/`
- Server components: `.next/server/`

**Packaging Strategy**:

- Next.js optimizes and bundles React components
- Server-side rendering (SSR) + Static Site Generation (SSG)
- Code splitting for optimal loading
- Turbopack for faster builds

**Key Dependencies**:

- next, react, react-dom
- styled-components, zod
- swagger-ui, TypeScript, ESLint

#### 8.5.3 Deployment Architecture

**Backend**:

- Deployed as standalone Spring Boot application
- Runs on port 8080 (default)
- Docker support via `Dockerfile`

**Frontend**:

- Deployed as Next.js application
- Runs on port 3000 (default)
- Can be deployed to Vercel, Docker, or standalone Node.js server

**Environment Variables**:

- Backend: Database credentials, auth credentials
- Frontend: `BACKEND_API_URL`, `AUTH_USERNAME`, `AUTH_PASSWORD`

## 9\. Size and Performance

### 9.1 Dimensioning Characteristics

* **User Base**: Designed for small to medium user groups (hundreds to low thousands of concurrent users).
* **Data Volume**: Each user may create daily diary entries, each with up to 5 images (max 5MB each). The system must efficiently handle millions of entries and associated images over time.
* **Storage**: Images are compressed and stored securely; metadata and text data are stored in a relational database (PostgreSQL).

### 9.2 Performance Constraints

* **Frontend**
  * Form rendering: \< 1 second
  * Calendar/timeline rendering: \< 2 seconds
  * Chart/statistics rendering: \< 1 second
* **Backend**
  * API response time: 95% of requests handled within 2 seconds (see ASR Performance scenario)
  * Image upload: \< 5 seconds per image (including compression and validation)
* **Scalability**
  * Database indexing on user and date fields for fast queries
  * Image storage can be offloaded to cloud storage for horizontal scaling
  * Caching strategies for frequently accessed data (e.g., timeline, statistics)

### 9.3 Bottlenecks & Mitigation

* **Image Processing**: Compression and validation are performed asynchronously to avoid blocking main request threads.
* **Database Load**: Read-heavy operations (timeline, statistics) are optimized with indexes and can be cached.
* **Network**: Large image uploads are chunked and validated client-side before transmission.

## 10\. Quality

### 10.1 Security

* **Authentication**: All endpoints require user authentication (JWT or session-based).
* **Authorization**: Users can only access their own data.
* **Data Protection**: Images are encrypted at rest; EXIF metadata is stripped for privacy.
* **Input Validation**: Strict validation on all user inputs (form fields, file types, sizes).

### 10.2 Reliability & Availability

* **Error Handling**: Centralized exception handling in the backend; user-friendly error messages in the frontend (see ASR Availability scenario).
* **Health Checks**: Health check endpoints and monitoring for backend and database.
* **Data Integrity**: Transactions ensure atomicity for diary entry creation (entry and images).
* **User Notification**: If the DB is unreachable, a warning is displayed in the header (see ASR).

### 10.3 Maintainability & Modifiability

* **Modular Architecture**: Layered architecture with clear boundaries (see ASR 3-tier architecture decision).
* **Code Quality**: Linting, formatting, and automated tests (unit/integration).
* **Documentation**: API and code documentation, onboarding guides.
* **Extensibility**: RESTful, versioned APIs; component-based frontend; service/repository pattern in backend.
* **Configuration**: Externalized configuration for easy environment changes.

### 10.4 Testability

* **Automated Testing**: CI/CD pipeline with automated frontend and backend tests (see ASR Testability scenario).
* **Mock Services**: Use of test containers and mock services for isolated testing.
* **Dependency Injection**: For testable components and clear separation of concerns.

### 10.5 Usability

* **User Experience**: Intuitive navigation, responsive design, clear error messages, and feedback systems (see ASR Usability scenario).
* **Accessibility**: WCAG-compliant color schemes and keyboard navigation.

### 10.6 Privacy & Safety

* **GDPR Compliance**: User data can be exported or deleted on request.
* **Access Logging**: All access to sensitive data is logged and monitored.
