# Appendix E: Architecture & Class Diagrams

This appendix shows the high-level structure of DermaTrack's backend and frontend components. These diagrams help developers understand:
- How components relate to each other
- Which classes handle which responsibilities
- How data flows through the system

The design follows SOLID principles to ensure the code stays maintainable and testable. — especially SRP (Single Responsibility), DIP (Dependency Inversion), and OCP (Open/Closed)
---

## Backend Class Diagram (Spring Boot)

![Backend Architecture Diagram](Images/Backend-Architecture-Diagramm.png)

### Notation Guide
- `<<Entity>>`: Database-mapped domain objects
- `<<Repository>>`: Data access layer (Spring Data JPA)
- `<<Service>>`: Business logic layer
- `<<Controller>>`: REST API endpoints
- `<<DTO>>`: Data Transfer Objects for API
- `<<Config>>`: Configuration classes
- `<<Filter>>`: Security/infrastructure filters
- Solid arrows (→): "uses" or "depends on"
- Dashed arrows (..>): "implements" or "extends"
- Diamond arrows (◇): "contains" or "owns"

### Core Entities
- **User & Profile**: Each user has one profile with personal settings. Audit timestamps come from `Auditable` applied to most entities.
- **DailyEntry**: One tracking entry per day per user, enforced by unique constraint on (user_id, entry_date). References photo collections.
- **Association Entities**: `DailyEntrySymptom{severity, scale, note}` and `DailyEntryFactor{value, unit, note}` capture questionnaire values (FR‑007). They enable history, validation, and analytics without denormalizing the catalog tables.
- **BodyArea Hierarchy**: Self‑association `BodyArea 1..* children` supports anatomical trees used by the timeline and photo annotation.
- **Photo Privacy**: Storage metadata (`storageKey`, `checksum`, `exifStripped`, `mimeType`, sizes) enables secure storage, integrity checks, and thumbnail pipelines.

### Service Layer (Business Logic)
- **AuthService**: Handles login, registration, tokens
- **TrackingService**: Manages daily entries and photos
- **StatsService**: Calculates trends and correlations
- **ProfileService**: User profile management
- **DailyEntryQueryService**: Separates read‑heavy, filterable queries (timeline, stats) from write logic

### Why this structure?
- Controllers only handle HTTP requests
- Services contain business rules
- Repositories manage database access
- Easy to test and replace components (follows Dependency Inversion Principle)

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

### Constraints and Invariants
- **Unique daily entry** per `(user, date)` prevents duplicate tracking entries
- **Cascade deletes** from `DailyEntry` to association entities maintain referential integrity
- **Token expiration and revocation** ensure security
- **Unique emails** (case‑insensitive) prevent account conflicts
- These constraints prevent duplicate entries and ensure data integrity

### SOLID applied
- SRP: Entities model data; repositories persist; services orchestrate; controllers expose endpoints.
- DIP: Controllers depend on service interfaces; services depend on repository/util interfaces.
- OCP: New stats via `StatsCalculator` strategies; new storage or auth mechanisms via interface implementations.
- ISP: Narrow interfaces like `EmailSender`, `PhotoStorage`, `TokenService` keep responsibilities focused.

---

## Frontend Component/Class Diagram (Next.js)

![Frontend Architecture Diagram](Images/Frontend-Architecture-Diagramm.png)

### Component Hierarchy (Atomic Design)
- **Atoms**: Basic elements (Button, Icon, Input)
- **Molecules**: Simple combinations (SearchBox = Input + Button)  
- **Organisms**: Complex sections (Header, Timeline, StatsChart)
- **Templates**: Page layouts without content
- **Pages**: Complete views with real data

### Frontend Notation
- `<<Layout>>`, `<<Page>>`, `<<Context>>`, `<<Hook>>`, `<<Service>>`: Component types
- Solid arrows (..>): usage/dependency
- Composition (o--): containment (e.g., `AppLayout` composes providers)
- Inheritance (<|--): adapters built on `ApiClient`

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
- [FR‑001](FR-001-User-Registration)/[FR‑002](FR-002-User-Authentication): `RegistrationForm`/`LoginForm` with `AuthApi`, `ValidationService`, `RefreshService`.
- [FR‑003](FR-003-Profile-Management): `ProfilePage` + `ProfileForm` using `ProfileApi`.
- [FR‑005](FR-005-Dashboard): `DashboardPage` + `DashboardWidgets` consuming `TrackingApi` and `StatsApi`.
- [FR‑006](FR-006-Timeline-Visualization): `TimelinePage` + `Timeline` fed by `TrackingApi`.
- [FR‑007](FR-007-Daily-Tracking): `TrackPage` + `PhotoUploader` + upload pipeline services; `BodyMap` for region selection.
- [FR‑008](FR-008-Viewing-Statistics): `StatsPage` + `StatsCharts` using `StatsApi` with `DateRange` and `PagedResult<T>`.

### How to use these diagrams
- **For developers**: Understand component relationships before coding
- **For reviewers**: Verify the design matches requirements
- **For documentation**: Reference when writing API docs or user guides

## Back to
- **[Supporting Information](./4-Supporting-Information)**