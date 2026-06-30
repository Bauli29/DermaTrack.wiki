# Appendix E: Architecture and Class Diagrams

**Last updated:** 2026-06-30
**Baseline:** current frontend and backend code on `main`

This appendix documents the implemented component structure. Existing image diagrams are kept as historical visual references, but the text and Mermaid diagrams below are authoritative where older images mention planned components that do not exist in code.

## Backend Component Diagram

```mermaid
flowchart TB
    subgraph Backend[Spring Boot backend - de.dermatrack.backend]
        Config[config]
        Auth[auth]
        Diary[diary]
        Upload[upload]
        Stats[statistics]
        Exception[exception]
    end

    Auth --> DB[(Database)]
    Diary --> DB
    Stats --> Diary
    Upload --> FS[(Filesystem uploads)]
    Config --> Auth
    Exception --> Auth
    Exception --> Diary
    Exception --> Upload
    Exception --> Stats
```

### Backend Packages

| Package | Implemented responsibilities |
| --- | --- |
| `auth` | `AuthController`, `AuthService`, `JwtService`, `JwtFilter`, `AppUser`, `RefreshToken`, auth DTOs and repositories |
| `diary` | `DiaryController`, `DiaryService`, `DiaryEntry`, diary DTOs, `DiaryEntryMapper`, `IDiaryEntryRepository` |
| `upload` | `ImageUploadController`, `ImageStorageService`, image upload DTO/properties, filesystem-backed image resources |
| `statistics` | `StatisticsController`, `StatisticsService`, weighted symptom and correlation calculators, chart mappers/models |
| `config` | API prefix, Spring Security, CORS, database checks, profile bootstrapping, Jackson configuration |
| `exception` | Central error response handling and domain exceptions |

### Backend Request Flow

```mermaid
flowchart LR
    Controller[Controller]
    Service[Service]
    Mapper[Mapper or Model Mapper]
    Repository[Spring Data Repository]
    Entity[JPA Entity]
    DB[(Database)]

    Controller --> Service
    Service --> Mapper
    Service --> Repository
    Repository --> Entity
    Entity --> DB
```

### Implemented Backend Classes by Area

| Area | Key classes |
| --- | --- |
| Auth | `IAuthController`, `AuthController`, `AuthService`, `JwtService`, `JwtFilter`, `AppUser`, `RefreshToken`, `IAppUserRepository`, `IRefreshTokenRepository` |
| Diary | `IDiaryController`, `DiaryController`, `DiaryService`, `DiaryEntryMapper`, `DiaryEntry`, `IDiaryEntryRepository`, diary DTO classes |
| Uploads | `ImageUploadController`, `ImageStorageService`, `ImageUploadProperties`, `ImageUploadResponse`, `StoredImageResource` |
| Statistics | `IStatisticsController`, `StatisticsController`, `IStatisticsService`, `StatisticsService`, `WeightedSymptomCalculator`, `CorrelationCalculator`, `HighchartsModel` |
| Infrastructure | `ApiConfig`, `SecurityConfig`, `CorsConfig`, `GlobalExceptionHandler`, `DatabaseConfig` |

### Not Implemented Backend Components

The following components appeared in older diagrams or planned docs but are not present in the current implementation:

- `ProfileService`, profile entity, profile controller, or `/api/users/me`.
- `VerificationToken` and `PasswordResetToken`.
- `BodyArea`, body-area hierarchy, or photo annotation entities.
- `PhotoStorage` interface, S3 adapter, presigned URL service, thumbnail pipeline, checksum metadata, or EXIF stripping marker.
- Flyway/Liquibase migrations.
- Strategy registry named `StatsCalculator`; current calculators are concrete Spring services/interfaces for weighted symptoms and correlations.

## Frontend Component Diagram

```mermaid
flowchart TB
    AppRoutes[Next.js App Router pages]
    Templates[Feature templates]
    Components[Atoms, molecules, organisms]
    Contexts[Auth, theme, page title contexts]
    Services[Feature services]
    RouteHandlers[Next.js API route handlers]
    Backend[Spring Boot backend]

    AppRoutes --> Templates
    Templates --> Components
    Templates --> Contexts
    Templates --> Services
    Services --> RouteHandlers
    RouteHandlers --> Backend
```

### Frontend Route and Feature Map

| Route or handler | Implemented responsibility |
| --- | --- |
| `/` | Dashboard |
| `/tracking/daily` | Daily tracking form with date, factors, symptoms, notes, images |
| `/timeline` | Monthly diary timeline, highlights, image lightbox |
| `/statistics` | Highcharts statistics, date/category filters, CSV and chart export |
| `/login`, `/register` | Auth forms |
| `/swagger` | API documentation page |
| `/api/auth/*` | Auth proxy/session route handlers and HttpOnly cookie handling |
| `/api/diary/*` | Diary proxy route handlers |
| `/api/statistics/*` | Statistics proxy route handlers |
| `/api/uploads/images/*` | Upload proxy route handlers |
| `/api/docs/*` | API docs route handlers |

### Frontend Runtime Flow

```mermaid
sequenceDiagram
    participant Page as Next.js Page/Template
    participant Service as Frontend Feature Service
    participant RouteHandler as Next.js API Route Handler
    participant Backend as Spring Boot API

    Page->>Service: call typed feature operation
    Service->>RouteHandler: fetch /api/... with cookies
    RouteHandler->>Backend: forward to backend API with bearer token
    Backend-->>RouteHandler: JSON response or error
    RouteHandler-->>Service: normalized response
    Service-->>Page: parsed data or user-facing error
```

### Auth and Route Protection

- `frontend/src/proxy.ts` guards protected routes by checking auth cookies.
- Public/auth routes include `/login`, `/register`, `/swagger`, and `/test`; routes such as `/terms` and `/privacy` are not in the protected route set.
- `frontend/src/app/api/auth/*` route handlers call backend auth endpoints and set/clear HttpOnly cookies.
- `frontend/src/lib/session-aware-fetch.ts` handles one refresh-and-retry cycle after a 401.
- The frontend session endpoint derives the displayed session user from the access token. There is no backend current-user/profile endpoint in the current code.

### Media Upload Flow

```mermaid
sequenceDiagram
    participant DailyPage
    participant UploadService as Frontend upload service
    participant UploadRoute as Next.js upload route
    participant BackendUpload as ImageUploadController
    participant Storage as ImageStorageService
    participant FS as Filesystem

    DailyPage->>UploadService: uploadImage(file)
    UploadService->>UploadRoute: POST /api/uploads/images
    UploadRoute->>BackendUpload: POST /api/uploads/images
    BackendUpload->>Storage: store(userId, MultipartFile)
    Storage->>FS: Write validated image bytes
    FS-->>Storage: Stored file
    Storage-->>BackendUpload: ImageUploadResponse
    BackendUpload-->>DailyPage: url, fileName, contentType, size
```

## Historical Image Diagrams

The previous image diagrams may still be useful for orientation, but they should not be read as fully implemented class diagrams.

![Backend Architecture Diagram](Images/Backend-Architecture-Diagramm.png)

![Frontend Architecture Diagram](Images/Frontend-Architecture-Diagramm.png)

## Related Docs

- [Software Architecture Document](./SAD)
- [Appendix D - Database Schema](./Appendix-D-Database-Schema)
- [UCRS - Daily Tracking](./UCRS-Daily-Tracking)
- [UCRS - Timeline](./UCRS-Timeline)
- [UCRS - Statistics](./UCRS-Statistics)
