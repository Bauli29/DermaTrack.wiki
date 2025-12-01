## 1\. Introduction

### 1.1 Purpose 
### 1.2 Scope
### 1.3 Definitions, Acronyms and Abreviations
### 1.4 References
### 1.5 Overview

## 2\. Architectural Representation

## 3\. Architectural Goals and Constraints

## 4\. Use-Case View
<img width="470" height="500" alt="Use-Case Diagram" src="Images\UseCaseDiagram.png" />

## 5\. Logical View
### 5.1 Overview
The DermaTrack system follows a **3-tier architecture** with a clear separation between frontend (Next.js), backend (Spring Boot), and the data layer. The architecture is modular and uses proven patterns for scalability and maintainability.

### Frontend Package Hierarchy:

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

<img width="470" height="500" alt="Frontend Package Hierarchy" src="Images\FrontendPackageHierachy.svg" />

### Backend Package Hierarchy:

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

<img width="470" height="500" alt="Backend Package Hierarchy" src="Images\BackendPackageHierachy.svg" />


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
UCRS for [Daily Tracking](./UCRS-Daily-Tracking)
UCRS for [Timeline](./UCRS-Timeline)
UCRS for [Statistics](./UCRS-Stastics)

## 6\. Process View
The DermaTrack system consists of three main process groups:

* **Frontend processes (Next.js/React):** Handle user interactions, page routing, rendering, and state management in the browser using React and Next.js.
* **Backend processes (Spring Boot):** Manage HTTP request handling, business logic, validation, and communication with the database. The backend exposes RESTful APIs and uses service and repository layers for processing and data access.
* **Database processes (PostgreSQL/H2):** Handle data storage, queries, and transactions for persistent entities such as users and diary entries.

Communication between frontend and backend occurs via HTTP REST API calls with JSON payloads. The backend communicates with the database using Spring Data JPA (which internally uses JDBC/Hibernate for transactions). Concurrency is managed by the backend’s thread pool, allowing multiple users to interact with the system simultaneously. Exception handling and validation are managed centrally in the backend. (If you have background tasks like email sending or scheduled jobs, mention them only if they exist in your codebase; otherwise, omit.)

The following sequence diagrams illustrate the runtime interactions for key use cases (see FR-00x). Each diagram shows the flow of control and data between the user, frontend, backend, and database.

FR001:

<img width="470" height="500" alt="FR001" src="Images\FR001SequenceDiagramm.png" />

FR002:

<img width="470" height="500" alt="FR002" src="Images\FR002SequenceDiagramm.png" />

FR003:

<img width="470" height="500" alt="FR003" src="Images\FR003SequenceDiagramm.png" />

FR004:

<img width="470" height="500" alt="FR004" src="Images\FR004SequenceDiagramm.png" />

FR005:

<img width="470" height="500" alt="FR005" src="Images\FR005SequenceDiagramm.png" />

FR006:

<img width="470" height="500" alt="FR006" src="Images\FR006SequenceDiagramm.png" />

FR007:

<img width="470" height="500" alt="FR007" src="Images\FR007SequenceDiagramm.png" />

FR008:

<img width="470" height="500" alt="FR008" src="Images\FR008SequenceDiagramm.png" />

## 7\. Deployment View

## 8\. Implementation View
## 8.1 Overview

DermaTrack follows a **three-tier layered architecture** with separation between presentation, business logic, and data access:

- **Frontend**: Next.js 16 with React 19 (TypeScript)
- **Backend**: Spring Boot 3.5.6 with Java 21

### Layer Communication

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

## 8.2 Layers

### 8.2.1 Frontend Layer Structure

**Location**: `/frontend/src/`

#### Presentation Layer (UI Components)

**Components** follow **Atomic Design** pattern:

- **Atoms** (`components/atoms/`): Button, Icon, Text, Headline, Slider
- **Molecules** (`components/molecules/`): Input, TextArea
- **Organisms** (`components/organisms/`): Complex feature components
- **Templates** (`components/templates/`): Page layouts (login, registration, daily-tracking, swagger, test-template)
- **Pages** (`app/`): Route handlers (login, register, tracking/daily, swagger, test)

#### Business Layer (Logic & State)

- **Context** (`context/`): Theme management (ThemeContext)
- **Hooks** (`hooks/`): Custom React hooks (useTheme)
- **Validation** (`validation/`): Zod schemas for form validation
- **Services** (`services/`): API integration (health checks, backend communication)

#### Data Access Layer (API Communication)

- **Backend Client** (`lib/backend-client.ts`): HTTP client with authentication
- **API Routes** (`app/api/`): Server-side API proxy (diary routes, swagger docs)
- **Types** (`types/`): TypeScript interfaces for API models

---

### 8.2.2 Backend Layer Structure

**Location**: `/backend/src/main/java/de/dermatrack/backend/`

#### Controller Layer (API Endpoints)

**Location**: `*/api/controller/`

- **REST Controllers** with `/api` prefix (via ApiConfig)
- **Responsibilities**: Request/response handling, HTTP status codes, parameter validation

#### Service Layer (Business Logic)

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

#### Repository Layer (Data Access)

**Location**: `*/api/repository/`

- **JPA Repositories** extending `JpaRepository`
- CRUD operations and data manipulation
- **Models** (`*/api/model/`): JPA entities (DiaryEntry, AppUser, ...)
- **Database Profiles**:
  - `local-h2`: H2 in-memory (fast development)
  - `local-neon`: PostgreSQL cloud (dev environment)
  - `prod`: PostgreSQL (production)

---

## 8.3 Code Organization and Module Dependencies

### 8.3.1 Backend Package Organization (Domain-Driven Design)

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

### 8.3.2 Frontend Module Organization (Feature-based + Atomic Design)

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

### 8.3.3 Module Dependencies

#### Backend Dependencies

- **Controllers** depend on: Services, Models, Spring Web annotations
- **Services** depend on: Repositories, Models, Spring annotations
- **Repositories** depend on: Models, Spring Data JPA
- **Config** classes depend on: Spring Security, Spring Web
- **Exception handlers** depend on: Spring Web, custom exceptions

#### Frontend Dependencies

- **Pages** depend on: Templates, Services, Context
- **Templates** depend on: Organisms, Molecules, Atoms
- **Components** depend on: Styled-components, Theme context
- **Services** depend on: Backend client, Types
- **Validation** depends on: Zod, Types
- **Backend client** depends on: Node fetch API, environment variables

---

## 8.4 Key Implementation Decisions

- **UUID Primary Keys**: For distributed system compatibility
- **Profile-Based Config**: Easy environment switching (H2 ↔ PostgreSQL)
- **Atomic Design**: Consistent, reusable component hierarchy
- **Validation**: Bean Validation (backend), Zod (frontend)
- **API Prefix**: Global `/api` for all REST endpoints
- **Styled Components**: CSS-in-JS with theme support

---

## 8.5 Build and Packaging Strategy

### 8.5.1 Backend Build (Maven)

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

### 8.5.2 Frontend Build (pnpm + Next.js)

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

### 8.5.3 Deployment Architecture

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
