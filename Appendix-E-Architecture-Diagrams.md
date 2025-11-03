# Appendix E: Architecture & Class Diagrams

This appendix documents the proposed class and component diagrams for the DermaTrack system based on the SRS in this wiki. The goal is to guide implementation by clarifying responsibilities, collaborators, and interfaces for both Backend (Spring Boot) and Frontend (Next.js).

> Note on style: We intentionally apply SOLID principles — especially SRP (Single Responsibility), DIP (Dependency Inversion), and OCP (Open/Closed) — to keep the design extensible and testable.

---

## Backend Class Diagram (Spring Boot)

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