# Appendix E: Architecture & Class Diagrams

This appendix documents the proposed class and component diagrams for the DermaTrack system based on the SRS in this wiki. The goal is to guide implementation by clarifying responsibilities, collaborators, and interfaces for both Backend (Spring Boot) and Frontend (Next.js).

> Note on style: We intentionally apply SOLID principles — especially SRP (Single Responsibility), DIP (Dependency Inversion), and OCP (Open/Closed) — to keep the design extensible and testable.

---

## Backend Class Diagram (Spring Boot)

```mermaid
classDiagram
  direction LR

  %% Base and Enums
  class Auditable {
    +createdAt: Instant
    +updatedAt: Instant
    +deletedAt: Instant
  }
  <<Base>> Auditable

  class Role
  <<enum>> Role

  class SeverityScale
  <<enum>> SeverityScale

  %% Core Entities
  class User {
    +id: UUID
    +email: String
    +passwordHash: String
    +status: String
    +role: Role
    +emailVerifiedAt: Instant
    +lastLoginAt: Instant
    +failedLoginCount: int
    +locale: String
  }
  <<Entity>> User
  User --|> Auditable

  class Profile {
    +id: UUID
    +firstName: String
    +lastName: String
    +timezone: String
    +preferences: Map~String,String~
    +birthDate: LocalDate
    +avatarUrl: String
  }
  <<Entity>> Profile
  Profile --|> Auditable

  class DailyEntry {
    +id: UUID
    +date: LocalDate
    +notes: String
    +timezoneOffset: int
    +isDraft: boolean
  }
  <<Entity>> DailyEntry
  DailyEntry --|> Auditable

  class Factor {
    +id: UUID
    +name: String
    +description: String
    +isCustom: boolean
  }
  <<Entity>> Factor
  Factor --|> Auditable

  class Symptom {
    +id: UUID
    +name: String
    +description: String
    +isCustom: boolean
  }
  <<Entity>> Symptom
  Symptom --|> Auditable

  class Photo {
    +id: UUID
    +url: String
    +storageKey: String
    +mimeType: String
    +fileSize: long
    +checksum: String
    +width: int
    +height: int
    +orientation: int
    +uploadedAt: Instant
    +exifStripped: boolean
  }
  <<Entity>> Photo
  Photo --|> Auditable

  class BodyArea {
    +id: UUID
    +code: String
    +name: String
    +slug: String
  }
  <<Entity>> BodyArea
  BodyArea --|> Auditable

  %% Link Entities for m:n with attributes
  class DailyEntrySymptom {
    +id: UUID
    +severity: int
    +scale: SeverityScale
    +note: String
  }
  <<Entity>> DailyEntrySymptom
  DailyEntrySymptom --|> Auditable

  class DailyEntryFactor {
    +id: UUID
    +value: int
    +unit: String
    +note: String
  }
  <<Entity>> DailyEntryFactor
  DailyEntryFactor --|> Auditable

  %% Token Entities (verification, password reset, refresh)
  class VerificationToken {
    +id: UUID
    +token: String
    +expiresAt: Instant
    +usedAt: Instant
  }
  <<Entity>> VerificationToken

  class PasswordResetToken {
    +id: UUID
    +token: String
    +expiresAt: Instant
    +usedAt: Instant
  }
  <<Entity>> PasswordResetToken

  class RefreshToken {
    +id: UUID
    +token: String
    +expiresAt: Instant
    +ipAddress: String
    +userAgent: String
    +revoked: boolean
  }
  <<Entity>> RefreshToken

  %% Relationships
  User "1" -- "1" Profile : has
  User "1" -- "*" DailyEntry : owns
  DailyEntry "1" -- "*" Photo : photos
  Photo "*" -- "1" BodyArea : locatedAt
  %% Associations modeled via link entities
  DailyEntry "1" -- "*" DailyEntrySymptom : symptomValues
  Symptom "1" -- "*" DailyEntrySymptom : forSymptom
  DailyEntry "1" -- "*" DailyEntryFactor : factorValues
  Factor "1" -- "*" DailyEntryFactor : forFactor
  %% BodyArea hierarchy
  BodyArea "1" -- "*" BodyArea : children
  %% Tokens belong to User
  User "1" -- "*" VerificationToken : verifies
  User "1" -- "*" PasswordResetToken : resets
  User "1" -- "*" RefreshToken : refreshes

  %% Constraints / Notes
  note for DailyEntry "Unique per (User, date)"

  %% Repositories (DIP)
  class UserRepository
  <<Repository>> UserRepository
  class ProfileRepository
  <<Repository>> ProfileRepository
  class DailyEntryRepository
  <<Repository>> DailyEntryRepository
  class FactorRepository
  <<Repository>> FactorRepository
  class SymptomRepository
  <<Repository>> SymptomRepository
  class PhotoRepository
  <<Repository>> PhotoRepository
  class BodyAreaRepository
  <<Repository>> BodyAreaRepository

  UserRepository ..> User
  ProfileRepository ..> Profile
  DailyEntryRepository ..> DailyEntry
  FactorRepository ..> Factor
  SymptomRepository ..> Symptom
  PhotoRepository ..> Photo
  BodyAreaRepository ..> BodyArea
  %% Repositories for link/token entities
  class DailyEntrySymptomRepository
  <<Repository>> DailyEntrySymptomRepository
  class DailyEntryFactorRepository
  <<Repository>> DailyEntryFactorRepository
  class VerificationTokenRepository
  <<Repository>> VerificationTokenRepository
  class PasswordResetTokenRepository
  <<Repository>> PasswordResetTokenRepository
  class RefreshTokenRepository
  <<Repository>> RefreshTokenRepository

  DailyEntrySymptomRepository ..> DailyEntrySymptom
  DailyEntryFactorRepository ..> DailyEntryFactor
  VerificationTokenRepository ..> VerificationToken
  PasswordResetTokenRepository ..> PasswordResetToken
  RefreshTokenRepository ..> RefreshToken

  %% Services (Interfaces + Implementierungen)
  class AuthService
  <<interface>> AuthService
  class AuthServiceImpl
  <<Service>> AuthServiceImpl

  class ProfileService
  <<interface>> ProfileService
  class ProfileServiceImpl
  <<Service>> ProfileServiceImpl

  class TrackingService
  <<interface>> TrackingService
  class TrackingServiceImpl
  <<Service>> TrackingServiceImpl

  class DailyEntryQueryService
  <<interface>> DailyEntryQueryService
  class DailyEntryQueryServiceImpl
  <<Service>> DailyEntryQueryServiceImpl
  DailyEntryQueryService <|.. DailyEntryQueryServiceImpl

  class StatsService
  <<interface>> StatsService
  class StatsServiceImpl
  <<Service>> StatsServiceImpl

  AuthService <|.. AuthServiceImpl
  ProfileService <|.. ProfileServiceImpl
  TrackingService <|.. TrackingServiceImpl
  StatsService <|.. StatsServiceImpl

  AuthServiceImpl ..> UserRepository
  AuthServiceImpl ..> EmailSender
  AuthServiceImpl ..> TokenService
  AuthServiceImpl ..> PasswordHasher
  AuthServiceImpl ..> VerificationTokenRepository
  AuthServiceImpl ..> PasswordResetTokenRepository
  AuthServiceImpl ..> RefreshTokenRepository

  TrackingServiceImpl ..> DailyEntryRepository
  TrackingServiceImpl ..> FactorRepository
  TrackingServiceImpl ..> SymptomRepository
  TrackingServiceImpl ..> PhotoRepository
  TrackingServiceImpl ..> BodyAreaRepository
  TrackingServiceImpl ..> PhotoStorage
  TrackingServiceImpl ..> DailyEntrySymptomRepository
  TrackingServiceImpl ..> DailyEntryFactorRepository
  TrackingServiceImpl ..> ImageProcessor

  DailyEntryQueryServiceImpl ..> DailyEntryRepository
  DailyEntryQueryServiceImpl ..> DailyEntrySymptomRepository
  DailyEntryQueryServiceImpl ..> DailyEntryFactorRepository

  StatsServiceImpl ..> DailyEntryRepository
  StatsServiceImpl ..> StatsCalculator

  %% Strategy / Utilities
  class StatsCalculator
  <<interface>> StatsCalculator
  class AvgSeverityCalculator
  <<Concrete>> AvgSeverityCalculator
  class FactorCorrelationCalculator
  <<Concrete>> FactorCorrelationCalculator
  StatsCalculator <|.. AvgSeverityCalculator
  StatsCalculator <|.. FactorCorrelationCalculator

  class EmailSender
  <<interface>> EmailSender
  class SmtpEmailSender
  <<Concrete>> SmtpEmailSender
  EmailSender <|.. SmtpEmailSender

  class TokenService
  <<interface>> TokenService
  class JwtTokenService
  <<Concrete>> JwtTokenService
  TokenService <|.. JwtTokenService

  class PasswordHasher
  <<interface>> PasswordHasher
  class BCryptPasswordHasher
  <<Concrete>> BCryptPasswordHasher
  PasswordHasher <|.. BCryptPasswordHasher

  class PhotoStorage
  <<interface>> PhotoStorage
  class S3PhotoStorage
  <<Concrete>> S3PhotoStorage
  PhotoStorage <|.. S3PhotoStorage

  %% Image processing pipeline
  class ImageProcessor
  <<interface>> ImageProcessor
  class DefaultImageProcessor
  <<Concrete>> DefaultImageProcessor
  ImageProcessor <|.. DefaultImageProcessor

  %% Security
  class SecurityConfig
  <<Config>> SecurityConfig
  class JwtAuthFilter
  <<Filter>> JwtAuthFilter
  SecurityConfig ..> JwtAuthFilter
  JwtAuthFilter ..> TokenService

  %% Controllers + DTOs
  class AuthController
  <<Controller>> AuthController
  class ProfileController
  <<Controller>> ProfileController
  class TrackingController
  <<Controller>> TrackingController
  class StatsController
  <<Controller>> StatsController

  AuthController ..> AuthService : uses
  ProfileController ..> ProfileService : uses
  ProfileServiceImpl ..> ProfileRepository
  TrackingController ..> TrackingService : uses
  StatsController ..> StatsService : uses
  StatsController ..> DailyEntryQueryService : reads

  class RegistrationRequest {
    +email: String
    +password: String
  }
  <<DTO>> RegistrationRequest

  class LoginRequest {
    +email: String
    +password: String
  }
  <<DTO>> LoginRequest

  class ProfileUpdateRequest {
    +firstName: String
    +lastName: String
    +timezone: String
    +avatarUrl: String
  }
  <<DTO>> ProfileUpdateRequest
  ProfileController ..> ProfileUpdateRequest : consumes

  class AuthResponse {
    +accessToken: String
    +refreshToken: String
    +userId: UUID
  }
  <<DTO>> AuthResponse
  AuthController ..> AuthResponse : returns

  class PhotoPayload {
    +url: String
    +bodyAreaId: UUID
  }
  <<DTO>> PhotoPayload

  class DailyEntryRequest {
    +date: LocalDate
    +symptoms: Map~String,int~
    +factors: Map~String,int~
    +photos: List~PhotoPayload~
  }
  <<DTO>> DailyEntryRequest

  class PagedResult~T~ {
    +items: List~T~
    +total: long
    +page: int
    +size: int
  }
  <<DTO>> PagedResult~T~

  class DateRange {
    +from: LocalDate
    +to: LocalDate
  }
  <<DTO>> DateRange
  TrackingController ..> DateRange : query

  class StatsResponse {
    +metrics: Map~String,double~
  }
  <<DTO>> StatsResponse
```

### Embedded PNG (Backend)
![Backend Architecture Diagram](Images/Backend-Architecture-Diagramm.png)

### How to read the backend diagram
- Stereotypes: `<<Entity>>` (persistent domain object), `<<Repository>>` (Spring Data), `<<Service>>` (business logic), `<<Controller>>` (HTTP layer), `<<interface>>` (abstraction), `<<Concrete>>` (implementation), `<<Config>>` and `<<Filter>>` (security/infra), `<<DTO>>` (API payload).
- Inheritance arrows `<|--` show implementation/extension; dashed arrows `..>` indicate usage/dependency; solid associations `--` indicate domain relationships.

### Domain model and relationships
- User & Profile: `User` owns exactly one `Profile`. Audit timestamps come from `Auditable` applied to most entities.
- DailyEntry: one per day per user (note on the class). It references its `Photo` collection and is linked to `Symptom` and `Factor` through explicit link entities with attributes.
- Link entities: `DailyEntrySymptom{severity, scale, note}` and `DailyEntryFactor{value, unit, note}` capture questionnaire values (FR‑007). They enable history, validation, and analytics without denormalizing the catalog tables.
- BodyArea hierarchy: self‑association `BodyArea 1..* children` supports anatomical trees used by the timeline and photo annotation.
- Photo privacy: storage metadata (`storageKey`, `checksum`, `exifStripped`, `mimeType`, sizes) enables secure storage, integrity checks, and thumbnail pipelines.

### Services and layer boundaries (SRP, DIP)
- Controllers only handle HTTP, validation, and DTO mapping; they depend on service interfaces.
- `AuthService`, `ProfileService`, `TrackingService`, `StatsService` are interfaces; implementations depend on repositories and utility abstractions (e.g., `TokenService`, `PhotoStorage`, `ImageProcessor`). This keeps tests fast and modules replaceable (DIP).
- `DailyEntryQueryService` separates read‑heavy, filterable queries (timeline, stats) from write logic to maintain SRP and enable optimized projections.

### Security and authentication tokens
- Three token entities reflect flows from FR‑001/FR‑002:
  - `VerificationToken` for email confirmation
  - `PasswordResetToken` for account recovery
  - `RefreshToken` for session renewal and revocation
- `SecurityConfig` wires `JwtAuthFilter` which depends on `TokenService`. Replaceable implementations allow switching to sessions if required (OCP).

### Statistics and extensibility (OCP)
- `StatsCalculator` is a strategy interface. New metrics (e.g., weekly moving average, correlation by factor group) are added by creating new implementations without changing `StatsService` (open for extension, closed for modification).

### Image handling pipeline
- `TrackingServiceImpl` uses `ImageProcessor` and `PhotoStorage` to process uploads server‑side (strip EXIF, resize/thumbnail) and to store objects securely (e.g., S3). Implementations are swappable.

### API DTOs and contracts
- Request/response objects (`RegistrationRequest`, `LoginRequest`, `ProfileUpdateRequest`, `DailyEntryRequest`, `DateRange`, `PagedResult<T>`, `StatsResponse`, `AuthResponse`) make the HTTP boundary explicit and decouple the domain schema from external clients.

### Constraints and invariants
- Unique daily entry per `(user, date)`; cascade deletes from `DailyEntry` to link entities; token expiration and revocation; unique emails (case‑insensitive). These constraints are essential for correctness and performance indices for timeline/stats.

### SOLID applied
- SRP: Entities model data; repositories persist; services orchestrate; controllers expose endpoints.
- DIP: Controllers depend on service interfaces; services depend on repository/util interfaces.
- OCP: New stats via `StatsCalculator` strategies; new storage or auth mechanisms via interface implementations.
- ISP: Narrow interfaces like `EmailSender`, `PhotoStorage`, `TokenService` keep responsibilities focused.

---

## Frontend Component/Class Diagram (Next.js)

```mermaid
classDiagram
  direction TB
  %% Note: Private pages should be wrapped with ProtectedLayout

  %% App/Routing
  class AppLayout { +children: ReactNode }
  <<Layout>> AppLayout

  class ProtectedLayout
  <<Layout>> ProtectedLayout

  class StyledComponentsRegistry
  <<SSR>> StyledComponentsRegistry

  class AuthMiddleware { +match() }
  <<SSR>> AuthMiddleware

  class TestPage
  <<Page>> TestPage

  class RegisterPage
  <<Page>> RegisterPage

  class LoginPage
  <<Page>> LoginPage

  class DashboardPage
  <<Page>> DashboardPage

  class TimelinePage
  <<Page>> TimelinePage

  class TrackPage
  <<Page>> TrackPage

  class StatsPage
  <<Page>> StatsPage

  class ProfilePage
  <<Page>> ProfilePage


  %% Context/Providers
  class ThemeContextProvider
  <<Context>> ThemeContextProvider

  class AuthContextProvider
  <<Context>> AuthContextProvider

  class NotificationContextProvider
  <<Context>> NotificationContextProvider


  %% Hooks
  class useTheme
  <<Hook>> useTheme

  class useAuth
  <<Hook>> useAuth

  class useNotify
  <<Hook>> useNotify


  %% Atoms/Molecules/Organisms/Templates
  class Button
  <<Atom>> Button

  class Icon
  <<Atom>> Icon

  class RegistrationForm
  <<Molecule>> RegistrationForm

  class LoginForm
  <<Molecule>> LoginForm

  class ProfileForm
  <<Molecule>> ProfileForm

  class PhotoUploader
  <<Molecule>> PhotoUploader

  class BodyMap
  <<Organism>> BodyMap

  class Timeline
  <<Organism>> Timeline

  class StatsCharts
  <<Organism>> StatsCharts

  class DashboardWidgets
  <<Organism>> DashboardWidgets

  class TestTemplate
  <<Template>> TestTemplate


  %% API/Services/Adapters
  class ApiClient {
    +get()
    +post()
    +put()
    +del()
  }
  <<Service>> ApiClient

  class AuthApi {
    +register()
    +login()
    +logout()
    +refresh()
  }
  <<Service>> AuthApi

  class ProfileApi {
    +getProfile()
    +updateProfile()
  }
  <<Service>> ProfileApi

  class TrackingApi {
    +createEntry()
    +listEntries()
    +uploadPhoto()
  }
  <<Service>> TrackingApi

  class StatsApi {
    +getSummary()
    +getCorrelations()
  }
  <<Service>> StatsApi

  class PresignedUrlApi { +createUploadUrl() }
  <<Service>> PresignedUrlApi

  class UploadService { +upload() +cancel() +onProgress() }
  <<Service>> UploadService

  class ValidationService { +validate() }
  <<Service>> ValidationService

  class RefreshService { +refresh() }
  <<Service>> RefreshService

  class TokenStorage { +getToken() +setToken() +clear() }
  <<Service>> TokenStorage

  class HttpInterceptor { +attachAuth() +handle401() }
  <<Service>> HttpInterceptor

  class ImageCompressor
  <<Service>> ImageCompressor

  class FileValidator
  <<Service>> FileValidator

  %% Domain Types (client-side)
  class DailyEntry
  <<Type>> DailyEntry
  class Factor
  <<Type>> Factor
  class Symptom
  <<Type>> Symptom
  class BodyArea
  <<Type>> BodyArea
  class Photo
  <<Type>> Photo
  class PagedResult~T~
  <<Type>> PagedResult~T~
  class DateRange
  <<Type>> DateRange


  %% Relationships
  AppLayout o-- ThemeContextProvider
  AppLayout o-- AuthContextProvider
  AppLayout o-- StyledComponentsRegistry
  AppLayout o-- NotificationContextProvider
  ThemeContextProvider ..> useTheme : exposes
  AuthContextProvider ..> useAuth : exposes
  NotificationContextProvider ..> useNotify : exposes

  %% Protected layout wraps private pages
  ProtectedLayout o-- AuthContextProvider
  ProtectedLayout ..> DashboardPage
  ProtectedLayout ..> TimelinePage
  ProtectedLayout ..> TrackPage
  ProtectedLayout ..> StatsPage
  ProtectedLayout ..> ProfilePage
  ProtectedLayout ..> AuthMiddleware : (optional)

  RegisterPage ..> RegistrationForm
  LoginPage ..> LoginForm
  TrackPage ..> PhotoUploader
  TrackPage ..> BodyMap
  TimelinePage ..> Timeline
  StatsPage ..> StatsCharts
  DashboardPage ..> DashboardWidgets
  TestPage ..> TestTemplate
  ProfilePage ..> ProfileForm

  RegistrationForm ..> AuthApi
  RegistrationForm ..> ValidationService
  LoginForm ..> AuthApi
  LoginForm ..> ValidationService
  ProfileForm ..> ProfileApi
  ProfileForm ..> ValidationService
  PhotoUploader ..> TrackingApi
  PhotoUploader ..> ImageCompressor
  PhotoUploader ..> FileValidator
  PhotoUploader ..> PresignedUrlApi
  PhotoUploader ..> UploadService
  Timeline ..> TrackingApi
  StatsCharts ..> StatsApi
  DashboardWidgets ..> TrackingApi
  DashboardWidgets ..> StatsApi

  ApiClient <|-- AuthApi
  ApiClient <|-- ProfileApi
  ApiClient <|-- TrackingApi
  ApiClient <|-- StatsApi
  ApiClient <|-- PresignedUrlApi

  ApiClient ..> TokenStorage
  ApiClient ..> HttpInterceptor
  HttpInterceptor ..> RefreshService
  AuthApi ..> TokenStorage : updates
  AuthApi ..> RefreshService : exposes

  BodyMap ..> BodyArea

  Button <.. RegistrationForm
  Button <.. LoginForm
  Icon <.. Timeline
  Icon <.. DashboardWidgets
```

### Embedded PNG (Frontend)
![Frontend Architecture Diagram](Images/Frontend-Architecture-Diagramm.png)

### How to read the frontend diagram
- Stereotypes: `<<Layout>>`, `<<Page>>`, `<<Context>>`, `<<Hook>>`, `<<Atom/Molecule/Organism/Template>>`, and `<<Service>>` denote the UI and service layers in a component‑oriented way.
- Solid arrows `..>` denote usage/dependency; composition `o--` shows containment (e.g., `AppLayout` composes providers). Inheritance `<|--` shows adapters built on `ApiClient`.

### Architectural walkthrough
- App and Protected Layouts
  - `AppLayout` composes cross‑cutting providers: theming, auth, notifications, SSR registry.
  - `ProtectedLayout` wraps private routes and reads authentication state from `AuthContextProvider`; optionally complemented by `AuthMiddleware` for server‑side/edge protection.
- Contexts and Hooks
  - `ThemeContextProvider` with `useTheme` exposes design tokens; `AuthContextProvider` with `useAuth` exposes auth state and actions; `NotificationContextProvider` with `useNotify` provides toast/alert utilities. These isolate global state from pages.
- Pages and UI composition
  - Pages (e.g., `RegisterPage`, `TrackPage`, `StatsPage`, `ProfilePage`) compose molecules/organisms such as `RegistrationForm`, `PhotoUploader`, `Timeline`, `StatsCharts`, `DashboardWidgets`, `ProfileForm`. Atoms like `Button`/`Icon` are reused across molecules.
- API adapters and transport layer (DIP/ISP)
  - A single `ApiClient` abstracts HTTP (`get/post/put/del`) and owns `TokenStorage` and `HttpInterceptor` so components don’t know about headers or retries.
  - Feature‑focused adapters (`AuthApi`, `ProfileApi`, `TrackingApi`, `StatsApi`, `PresignedUrlApi`) extend `ApiClient` and expose only the operations each feature needs (ISP). Pages/molecules depend on these adapters, not on `fetch`.
- Auth, tokens, and refresh
  - `AuthApi` updates `TokenStorage` on login/logout and exposes `refresh()` through `RefreshService`.
  - `HttpInterceptor` attaches credentials and handles `401` by delegating to `RefreshService` for token refresh and retry, then surfaces errors via notifications.
- Media upload flow (FR‑007)
  - `PhotoUploader` validates files via `FileValidator`, optionally compresses via `ImageCompressor`, obtains a presigned URL from `PresignedUrlApi`, and streams the file using `UploadService` with progress and cancelation support.
- Validation and domain types
  - `ValidationService` centralizes schema validation for `RegistrationForm`, `LoginForm`, and `ProfileForm` to keep components lean. Client‑side `Type` models (`DailyEntry`, `Factor`, `Symptom`, `BodyArea`, `Photo`) align with backend DTOs, plus `PagedResult<T>` and `DateRange` for list and filter patterns.

### SOLID applied (frontend)
- SRP: UI components focus on rendering and local interaction; adapters focus on remote calls; contexts manage cross‑cutting state.
- DIP: Pages/components depend on feature adapters (`AuthApi`, `TrackingApi`, etc.) rather than the transport.
- ISP: Separate, small service interfaces avoid monolithic clients.
- OCP: New features are added by introducing new adapters/services or organisms without modifying core layers; theming and notifications are pluggable.

### Traceability to SRS
- FR‑001/002: `RegistrationForm`/`LoginForm` with `AuthApi`, `ValidationService`, `RefreshService`.
- FR‑003: `ProfilePage` + `ProfileForm` using `ProfileApi`.
- FR‑005: `DashboardPage` + `DashboardWidgets` consuming `TrackingApi` and `StatsApi`.
- FR‑006: `TimelinePage` + `Timeline` fed by `TrackingApi`.
- FR‑007: `TrackPage` + `PhotoUploader` + upload pipeline services; `BodyMap` for region selection.
- FR‑008: `StatsPage` + `StatsCharts` using `StatsApi` with `DateRange` and `PagedResult<T>`.

### Usage
- Mermaid blocks in this page render on GitHub and most Mermaid‑enabled previews. In VS Code, install a Mermaid preview extension to view them. The embedded PNGs mirror the current Mermaid source for quick scanning.
- Regenerating the PNGs: copy each Mermaid block into mermaid.live or use Mermaid CLI and export to
  - `docs/wiki/Images/Backend-Architecture-Diagramm.png`
  - `docs/wiki/Images/Frontend-Architecture-Diagramm.png`

## Back to
- **[Supporting Information](./4-Supporting-Information)**