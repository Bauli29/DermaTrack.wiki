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
**Frontend Package Hierarchy:**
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

**Backend Package Hierarchy:**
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
The DermaTrack system follows a 3-tier architecture with a clear separation between frontend (Next.js), backend (Spring Boot), and the data layer. The architecture is modular and uses proven patterns for scalability and maintainability.

<img width="470" height="500" alt="Backend Package Hierarchy" src="Images\BackendPackageHierachy.svg" />


### 5.2 Architecturally Significant Design Packages
**Frontend Architecture**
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