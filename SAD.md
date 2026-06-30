# Software Architecture Document (SAD) - DermaTrack

**Version:** 2.0
**Last updated:** 2026-06-30
**Baseline:** local `main` at `149b0a9` (`origin/main` even), wiki synced at `8c67ad3`
**Status:** Current implementation architecture, not a target-state proposal

## 1. Introduction

### 1.1 Purpose

This Software Architecture Document describes the current DermaTrack architecture as implemented in the codebase. It replaces older SAD content that mixed implemented functionality with planned features such as profile management, password reset, body-area catalogs, presigned uploads, S3 storage, migration tooling, and strategy-based statistics extensions.

The document is intended for developers, reviewers, and project stakeholders who need a reliable map of the implemented system before changing architecture, APIs, data structures, deployment, or quality controls.

### 1.2 Scope

DermaTrack is a web application for users who want to record eczema-related daily symptoms, possible trigger factors, notes, and photos, then review the information through dashboard, timeline, and statistics views.

Current implemented scope:

- Registration, login, refresh-token based session renewal, and logout.
- Protected product routes for dashboard, daily tracking, timeline, and statistics.
- Daily diary entry creation and update, with one entry per user and date.
- Authenticated image upload, retrieval, and deletion through backend filesystem storage.
- Timeline calendar and monthly diary review based on date-range diary queries.
- Statistics charts for psyche and weighted symptoms, symptoms, and category correlations.
- Client-side statistics export to CSV plus Highcharts PNG/PDF chart export.
- OpenAPI/Swagger support for backend and frontend documentation pages.
- Frontend and backend CI for build, lint/typecheck, tests, coverage, SonarCloud, and CK metrics.

Known not implemented in the current codebase:

- Backend current-user/profile API and editable profile management.
- Password reset, email verification, or email delivery workflows.
- Backend data export API or account deletion/GDPR erasure workflow.
- Backend `/api/statistics/factor-impacts` endpoint.
- Database migration tooling such as Flyway or Liquibase.
- Durable object storage for images, presigned upload URLs, thumbnails, or EXIF stripping.
- Body-area catalog, anatomical hierarchy, photo annotation model, or dedicated photo metadata entity.

### 1.3 Definitions and Acronyms

| Term | Meaning |
| --- | --- |
| API | Application Programming Interface |
| ASR | Architecture Significant Requirement |
| CI | Continuous Integration |
| DTO | Data Transfer Object |
| ERD | Entity Relationship Diagram |
| FR | Functional Requirement |
| JWT | JSON Web Token |
| SAD | Software Architecture Document |
| SRS | Software Requirements Specification |
| UCRS | Use-Case Realization Specification |

### 1.4 References

- [SRS](./SRS)
- [ASR - Architecture Significant Requirements](./ASR-Architecture-Significant-Requirements)
- [UCRS - Daily Tracking](./UCRS-Daily-Tracking)
- [UCRS - Timeline](./UCRS-Timeline)
- [UCRS - Statistics](./UCRS-Statistics)
- [Appendix D - Database Schema](./Appendix-D-Database-Schema)
- [Appendix E - Architecture Diagrams](./Appendix-E-Architecture-Diagrams)
- [Test Plan](./Test-Plan)
- Source code in `frontend/`, `backend/`, root `package.json`, and `.github/workflows/`

When this SAD conflicts with older wiki pages or historical diagrams, the verified codebase and this SAD take precedence.

## 2. Architectural Representation

The architecture is documented with multiple views:

- Use-case view: user-facing flows and their implemented status.
- Logical view: frontend, backend, API, and data ownership modules.
- Process view: runtime request and state flows.
- Deployment view: local, CI, and hosted runtime topology.
- Implementation view: frameworks, packages, scripts, CI, and important code decisions.
- Data view: implemented entities, tables, relationships, and storage boundaries.

The system is a two-application web architecture:

- A Next.js frontend that serves pages, route handlers, auth/session proxy endpoints, UI state, validation, and client-side exports.
- A Spring Boot backend that exposes REST APIs under `/api`, owns business logic and persistence, and stores uploaded image files on the server filesystem.

## 3. Architectural Goals and Constraints

### 3.1 Goals

- Keep user diary data scoped to the authenticated user.
- Provide fast, understandable tracking workflows on mobile and desktop.
- Keep the backend API explicit and testable with DTOs, controllers, services, repositories, and OpenAPI annotations.
- Support incremental product growth without assuming planned features are already present.
- Keep local development practical with H2 and shared root scripts.
- Keep production deployment simple with Vercel for the frontend, Render/Docker for the backend, and managed PostgreSQL.

### 3.2 Constraints

- Frontend stack: Next.js 16.2.4, React 19.2.0, TypeScript 5.9.3, styled-components 6.1.19, Zod 4.1.13, Highcharts 12.6.0.
- Backend stack: Spring Boot 4.0.5, Java 25, Maven wrapper, Spring Security, Spring Data JPA, Springdoc OpenAPI, JJWT, H2, PostgreSQL.
- The backend uses Hibernate `ddl-auto: update` by default; there are no versioned migrations in the current implementation.
- Local backend development uses the `local-h2` profile from root scripts.
- Uploaded images are stored under `${DERMATRACK_UPLOAD_DIR:uploads/images}` in per-user directories. This is not durable across stateless container redeployments unless the deploy target provides persistent storage.
- Access tokens expire after 15 minutes and refresh tokens after 7 days according to `application.yml`.
- CORS is configured for `http://localhost:3000` and `https://derma-track.vercel.app`.

## 4. Use-Case View

### 4.1 Implemented Use Cases

| ID | Use case | Current implementation status | Main implementation points |
| --- | --- | --- | --- |
| FR-001 | User Registration | Implemented | Frontend `/register`, Next route handler `/api/auth/register`, backend `POST /api/auth/register`, `AppUser` persistence, duplicate username/email handling |
| FR-002 | User Authentication | Partially implemented | Login, refresh, logout implemented. Password reset and email verification are not implemented. |
| FR-003 | Profile Management | Not implemented | No backend profile/current-user endpoint and no profile page workflow in current code. |
| FR-004 | Logout | Implemented | Frontend clears HttpOnly auth cookies through `/api/auth/logout`; backend revokes refresh token. |
| FR-005 | Dashboard | Implemented | Protected root route `/`; dashboard uses diary-derived state and navigation to core flows. |
| FR-006 | Timeline Visualization | Implemented | `/timeline`; month range loaded through `GET /api/diary?fromDate=...&toDate=...`; entries shown in calendar/highlight views. |
| FR-007 | Daily Tracking | Implemented | `/tracking/daily`; load by date, create/update diary entry, upload images, one entry per user/date. |
| FR-008 | Viewing Statistics | Implemented with gaps | `/statistics`; charts from `/api/statistics/psyche-symptoms`, `/symptoms`, `/correlation`; no backend factor-impacts endpoint. |

### 4.2 Use-Case Diagram

The existing diagram is retained as a high-level reference, but the table above is authoritative for implementation status.

<img width="6318" height="6496" alt="UseCaseSAD" src="Images/UseCaseSAD.png" />

## 5. Logical View

### 5.1 High-Level Component Model

```mermaid
flowchart LR
    User[Browser User]
    FE[Next.js Frontend]
    API[Spring Boot Backend API]
    DB[(PostgreSQL or H2)]
    FS[(Image Filesystem)]

    User --> FE
    FE -->|Next route handlers and session-aware fetch| API
    API -->|JPA repositories| DB
    API -->|ImageStorageService| FS
```

### 5.2 Frontend Logical Structure

The frontend is organized around Next.js App Router pages, shared components, feature services, validation, contexts, and route handlers.

Main route surface:

| Route | Status | Purpose |
| --- | --- | --- |
| `/` | Protected | Dashboard landing view |
| `/tracking/daily` | Protected | Create or edit a daily diary entry |
| `/timeline` | Protected | Month-based timeline and entry review |
| `/statistics` | Protected | Statistics charts and exports |
| `/login` | Public/auth route | Login form and session creation |
| `/register` | Public/auth route | Registration form |
| `/swagger` | Public | API documentation UI |
| `/test` | Public | Local/test route |
| `/terms`, `/privacy` | Public content routes | Static/legal pages |

Important frontend modules:

- `frontend/src/app`: pages and Next route handlers.
- `frontend/src/context/auth`: auth state and auth actions.
- `frontend/src/lib/session-aware-fetch.ts`: retries one failed request after a refresh call.
- `frontend/src/proxy.ts`: route protection based on HttpOnly auth cookies.
- `frontend/src/services/diary`: diary create/update/range/by-date calls.
- `frontend/src/services/statistics`: statistics calls and date/category query construction.
- `frontend/src/services/uploads`: multipart image upload and deletion calls.
- `frontend/src/components/templates`: dashboard, daily tracking, timeline, statistics, auth, docs, and shared page templates.

### 5.3 Backend Logical Structure

The backend is a modular Spring Boot application under package `de.dermatrack.backend`.

| Package | Responsibility |
| --- | --- |
| `auth` | Registration, login, JWT creation/validation, refresh-token persistence, logout |
| `diary` | Diary entry DTOs, mapping, service logic, repository access, date-range and by-date operations |
| `statistics` | Chart models, statistics services, weighted symptom and correlation calculation |
| `upload` | Multipart validation, per-user filesystem storage, image retrieval, image deletion |
| `config` | API prefix, CORS, security, database, mock/prod bootstrap, Jackson setup |
| `exception` | Central error handling and domain exception types |

All `@RestController` classes receive the `/api` prefix through `ApiConfig`. For example, `@RequestMapping("/diary")` becomes `/api/diary`.

### 5.4 API Boundary

Current backend REST surface:

| Area | Endpoints |
| --- | --- |
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout` |
| Diary | `GET /api/diary`, `GET /api/diary?fromDate=YYYY-MM-DD&toDate=YYYY-MM-DD`, `GET /api/diary/{id}`, `GET /api/diary/by-date?date=YYYY-MM-DD`, `POST /api/diary`, `PUT /api/diary/{id}`, `DELETE /api/diary/{id}` |
| Uploads | `POST /api/uploads/images`, `GET /api/uploads/images/{fileName}`, `DELETE /api/uploads/images/{fileName}` |
| Statistics | `GET /api/statistics/psyche-symptoms`, `GET /api/statistics/symptoms`, `GET /api/statistics/correlation` |
| Operations | `GET /actuator/health`, OpenAPI/Swagger endpoints from Springdoc |

Frontend route handlers proxy several backend endpoints so the browser can use HttpOnly cookies instead of directly managing tokens.

### 5.5 Data Ownership

- `AppUser` owns diary entries and refresh tokens.
- Diary entries are always queried with the authenticated user's UUID.
- Image files are stored in per-user directories and are retrieved/deleted only after resolving the authenticated principal to an `AppUser`.
- Uploaded image URLs are persisted as strings inside the diary entry photo URL element collection.

## 6. Process View

### 6.1 Authentication and Session Refresh

```mermaid
sequenceDiagram
    participant Browser
    participant NextAuthRoutes as Next.js Auth Route Handlers
    participant BackendAuth as Backend AuthController
    participant DB as Database

    Browser->>NextAuthRoutes: POST /api/auth/login
    NextAuthRoutes->>BackendAuth: POST /api/auth/login
    BackendAuth->>DB: Validate user and store refresh token
    BackendAuth-->>NextAuthRoutes: accessToken, refreshToken
    NextAuthRoutes-->>Browser: HttpOnly auth cookies

    Browser->>NextAuthRoutes: Protected API request
    NextAuthRoutes->>BackendAuth: Forward with bearer token
    BackendAuth-->>NextAuthRoutes: 401 when access token expired
    NextAuthRoutes->>BackendAuth: POST /api/auth/refresh
    BackendAuth->>DB: Validate refresh token
    BackendAuth-->>NextAuthRoutes: new accessToken, refreshToken
    NextAuthRoutes-->>Browser: Retry original request and refresh cookies
```

### 6.2 Daily Tracking Save

```mermaid
sequenceDiagram
    participant User
    participant DailyPage as DailyTrackingTemplate
    participant UploadService as Frontend upload service
    participant DiaryServiceFE as Frontend diary service
    participant UploadAPI as ImageUploadController
    participant DiaryAPI as DiaryController
    participant DB as Database
    participant FS as Filesystem

    User->>DailyPage: Open /tracking/daily?date=YYYY-MM-DD
    DailyPage->>DiaryServiceFE: GET /api/diary/by-date?date=...
    DiaryServiceFE->>DiaryAPI: Load existing entry if present
    DiaryAPI->>DB: findByUser_IdAndEntryDate
    DB-->>DailyPage: Existing entry or 404

    User->>DailyPage: Pick images and save form
    DailyPage->>UploadService: Upload selected files
    UploadService->>UploadAPI: POST /api/uploads/images
    UploadAPI->>FS: Store validated JPEG/PNG
    UploadAPI-->>DailyPage: Image URL

    DailyPage->>DiaryServiceFE: POST /api/diary or PUT /api/diary/{id}
    DiaryServiceFE->>DiaryAPI: Submit diary payload
    DiaryAPI->>DB: Save user-scoped diary entry
    DB-->>DiaryAPI: Saved entry
    DiaryAPI-->>DailyPage: Success
```

### 6.3 Timeline Load

```mermaid
sequenceDiagram
    participant TimelinePage
    participant DiaryServiceFE as Frontend diary service
    participant DiaryAPI as DiaryController
    participant DB as Database

    TimelinePage->>DiaryServiceFE: getDiaryEntries({fromDate,toDate})
    DiaryServiceFE->>DiaryAPI: GET /api/diary?fromDate=...&toDate=...
    DiaryAPI->>DB: findAllByUser_IdAndEntryDateBetweenOrderByEntryDateAsc
    DB-->>DiaryAPI: Entries for visible month
    DiaryAPI-->>TimelinePage: DiaryEntryResponse[]
```

### 6.4 Statistics Load

```mermaid
sequenceDiagram
    participant StatisticsPage
    participant StatisticsServiceFE as Frontend statistics service
    participant StatisticsAPI as StatisticsController
    participant StatisticsServiceBE as Backend StatisticsService
    participant DB as Database

    StatisticsPage->>StatisticsServiceFE: Load selected startDate/endDate/mainCategory
    StatisticsServiceFE->>StatisticsAPI: GET /api/statistics/psyche-symptoms
    StatisticsServiceFE->>StatisticsAPI: GET /api/statistics/symptoms
    StatisticsServiceFE->>StatisticsAPI: GET /api/statistics/correlation
    StatisticsAPI->>StatisticsServiceBE: Calculate chart models
    StatisticsServiceBE->>DB: Read user diary entries for date range
    DB-->>StatisticsServiceBE: Entries
    StatisticsServiceBE-->>StatisticsAPI: HighchartsModel
    StatisticsAPI-->>StatisticsPage: Chart data or 422 for insufficient correlation data
```

## 7. Deployment View

### 7.1 Deployment Topology

```mermaid
flowchart TB
    Browser[Browser]
    Vercel[Vercel Next.js Frontend]
    Render[Render Backend Container]
    Postgres[(Managed PostgreSQL)]
    Uploads[(Backend upload directory)]

    Browser --> Vercel
    Vercel --> Render
    Render --> Postgres
    Render --> Uploads
```

### 7.2 Environments

| Environment | Frontend | Backend | Database | Notes |
| --- | --- | --- | --- | --- |
| Local full stack | `pnpm dev` | Spring Boot `local-h2` through `scripts/mvnw.js` | H2 | Fast local development, schema recreated by profile |
| Local frontend only | `pnpm dev:frontend` | External or separately started backend | Depends on backend | Uses Next.js Turbopack dev server |
| Local backend only | Not required | `pnpm dev:backend` | H2 | Runs backend with `local-h2` |
| Production target | Vercel | Render Docker image | Managed PostgreSQL/Neon-style database | Primary deployment integrations are external to GitHub Actions |
| CI | GitHub Actions | GitHub Actions | Test/runtime profiles | Build, lint, tests, coverage, SonarCloud, CK metrics |

### 7.3 Deployment Caveats

- `backend/Dockerfile` creates `/app/uploads/images`, but image persistence still depends on the runtime platform. Stateless redeploys can lose filesystem uploads if no persistent volume is attached.
- `.github/workflows/deploy.yml` validates build/test/deploy flow when triggered by `[push]` or manual dispatch, but the deploy commands themselves are placeholders. The comments state that primary deployment is handled by Render and Vercel integrations.
- Production secrets must provide strong JWT secrets and database credentials. The default JWT secrets in `application.yml` are development defaults only.

## 8. Implementation View

### 8.1 Technology Stack

| Layer | Current technologies |
| --- | --- |
| Frontend | Next.js 16.2.4, React 19.2.0, TypeScript 5.9.3, styled-components 6.1.19, Zod 4.1.13 |
| Charts | Highcharts 12.6.0 with `@highcharts/react` 4.2.1 and offline export modules |
| Frontend tests | Jest 30.3.0, Playwright 1.59.1 |
| Backend | Spring Boot 4.0.5, Java 25, Maven wrapper |
| Backend dependencies | Spring Web, Security, Data JPA, Validation, Actuator, Springdoc OpenAPI 3.0.2, JJWT 0.12.6, Apache Commons Math |
| Databases | PostgreSQL runtime, H2 for local/test profiles |
| CI | GitHub Actions, SonarCloud, dependency review, CK metrics |

### 8.2 Root Scripts

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Run frontend dev server and backend `local-h2` together |
| `pnpm dev:frontend` | Run only the frontend |
| `pnpm dev:backend` | Run only the backend with `local-h2` |
| `pnpm build` | Build frontend and backend package without backend tests |
| `pnpm test` | Run frontend unit/e2e tests and backend tests |
| `pnpm lint` | Run frontend lint check |
| `pnpm format` | Run frontend format check |

### 8.3 Backend Implementation Decisions

- Controllers expose explicit DTO contracts and OpenAPI annotations.
- `ApiConfig` prefixes all REST controllers with `/api`.
- Authentication is stateless at the API layer with JWT bearer tokens and persisted refresh tokens.
- Passwords are hashed with BCrypt.
- `SecurityConfig` permits health, Swagger/OpenAPI, H2 console in local contexts, and auth login/register/refresh endpoints, then requires authentication for other backend APIs.
- `DiaryEntryMapper` manually maps nested diary DTOs to/from the JPA entity. MapStruct is not used.
- Diary uniqueness is enforced at service/repository level and at the database constraint `uk_diary_entry_user_entry_date`.
- Statistics return `HighchartsModel` structures already shaped for frontend chart rendering.
- Image storage validates JPEG/PNG bytes and max size, stores the original bytes on the filesystem, and returns `/api/uploads/images/{fileName}` URLs.

### 8.4 Frontend Implementation Decisions

- Next.js App Router pages provide the product routes and public pages.
- Next route handlers proxy backend auth, diary, upload, statistics, and docs requests.
- Auth tokens are stored in HttpOnly cookies: `dermatrack_access_token`, `dermatrack_refresh_token`, and `dermatrack_auth`.
- `proxy.ts` guards protected routes by checking auth cookies and redirects unauthenticated users to `/login?next=...`.
- `session-aware-fetch.ts` refreshes tokens once after a 401 and retries the original request.
- Zod validates auth, diary, and statistics shapes on the frontend.
- Daily tracking first uploads selected images, then persists returned image URLs with the diary entry. If diary persistence fails after uploads, the frontend attempts to delete the newly uploaded files.
- Statistics export is client-side: CSV is generated from loaded chart data; PNG/PDF export uses Highcharts offline exporting.

### 8.5 CI and Quality Gates

- Frontend workflow: dependency review on PRs, build, lint, format check, TypeScript check, Jest coverage, Playwright, SonarCloud.
- Backend workflow: dependency review on PRs, build, tests, coverage warning, SonarCloud.
- Metrics workflow: builds and runs CK metrics for backend code and uploads CSV artifacts.
- Deploy workflow: gated by `[push]` commit token or manual dispatch, runs build/test/lint/e2e steps, then placeholder deploy steps.
- Husky/pre-commit configuration exists for staged frontend/backend checks.

## 9. Data View

### 9.1 Implemented ERD

```mermaid
erDiagram
    APP_USER ||--o{ REFRESH_TOKEN : owns
    APP_USER ||--o{ DIARY_ENTRY : owns
    DIARY_ENTRY ||--o{ DIARY_ENTRY_CUSTOM_CONTACT : contains
    DIARY_ENTRY ||--o{ DIARY_ENTRY_CUSTOM_NUTRITION : contains
    DIARY_ENTRY ||--o{ DIARY_ENTRY_CUSTOM_CARE : contains
    DIARY_ENTRY ||--o{ DIARY_ENTRY_SPREAD_PHOTO : contains

    APP_USER {
        uuid id PK
        varchar email UK
        varchar username UK
        varchar password
        timestamptz created_at
        timestamptz updated_at
    }

    REFRESH_TOKEN {
        uuid id PK
        uuid user_id FK
        text token UK
        timestamptz expires_at
        timestamptz created_at
        boolean revoked
    }

    DIARY_ENTRY {
        uuid id PK
        uuid user_id FK
        timestamptz created_at
        date entry_date
        int stress_level
        int sleep
        int mental_strain
        boolean contact_shower
        boolean contact_clothing
        boolean contact_animal
        boolean nutrition_nuts
        boolean nutrition_fruits
        boolean nutrition_shellfish
        boolean nutrition_dairy
        boolean nutrition_gluten
        boolean care_skin_care
        boolean care_hair_products
        boolean care_soapShampoo
        boolean care_cosmetics
        boolean health_other_allergies
        boolean health_infections
        int symptom_itchiness
        boolean symptom_scratch
        int symptom_inflammation
        int symptom_dryness
        boolean symptom_weeping_skin
        boolean symptom_skin_cracks
        text notes
    }

    DIARY_ENTRY_CUSTOM_CONTACT {
        uuid diary_entry_id FK
        varchar factor
    }

    DIARY_ENTRY_CUSTOM_NUTRITION {
        uuid diary_entry_id FK
        varchar factor
    }

    DIARY_ENTRY_CUSTOM_CARE {
        uuid diary_entry_id FK
        varchar product
    }

    DIARY_ENTRY_SPREAD_PHOTO {
        uuid diary_entry_id FK
        text photo_url
    }
```

### 9.2 Important Constraints and Indexes

- `app_user.email` and `app_user.username` are unique and indexed.
- `diary_entry` has indexes on `created_at`, `user_id`, `entry_date`, and `(user_id, entry_date)`.
- `diary_entry` has a unique constraint on `(user_id, entry_date)`.
- Diary and upload operations resolve the authenticated principal and operate only on that user's data.
- `refresh_token.token` is unique and can be revoked.

### 9.3 Data Storage Boundaries

- Relational data lives in PostgreSQL/H2 through JPA entities.
- Image bytes are not stored in the database. They live on the backend filesystem.
- Diary entries store image URLs in `diary_entry_spread_photo`.
- There is currently no dedicated image metadata table, checksum, thumbnail, EXIF-stripped marker, or body-region annotation table.

### 9.4 Schema Management

The current implementation uses Hibernate schema generation/update. There is no committed Flyway/Liquibase migration history. Any production schema change should be treated as architecture-impacting until migrations are introduced.

## 10. Size and Performance

### 10.1 Current Sizing Assumptions

- The application is sized for a small-to-medium MVP user base, not for high-volume analytics workloads.
- Backend Hikari pool defaults to maximum 5 connections and minimum 1 idle connection.
- Embedded Tomcat is configured with max 50 threads and min spare 10.
- Multipart uploads allow 5 MB per file and 25 MB per request.
- Statistics default to a 7-day window when dates are omitted by the backend contract; the frontend offers 7-day and 14-day presets plus custom ranges.
- Timeline loads one visible month at a time.

### 10.2 Performance Risks

- Statistics are computed on demand from diary entries and are not cached.
- There are no load-test results in the current repository.
- Filesystem image storage may become a bottleneck or durability issue in production.
- Hibernate `ddl-auto: update` avoids manual schema setup locally but is not a controlled production migration strategy.
- Date-range indexes help timeline/statistics queries, but query performance has not been validated under large user histories.

## 11. Quality Attributes

### 11.1 Security and Privacy

Current security measures:

- BCrypt password hashing.
- JWT access and refresh tokens with backend refresh-token persistence.
- HttpOnly, sameSite `lax` auth cookies in the frontend.
- Backend route authentication through Spring Security.
- User-scoped diary and image operations.
- CORS allowlist for local frontend and deployed frontend URL.
- Basic security headers configured in Spring Security.
- Image upload type validation by file signature for JPEG/PNG and max-size checks.

Current gaps and risks:

- No email verification, password reset, profile/current-user API, or account deletion workflow.
- No application-level encryption-at-rest guarantee for database rows or uploaded images.
- No EXIF stripping or image transcoding in the current backend.
- No durable object storage for uploads.
- No backend export/delete workflow for GDPR-style data portability or erasure.
- `/test` is a public route in the frontend route guard and should be reviewed before production hardening.

### 11.2 Reliability

- Central exception handling maps common backend errors to structured responses.
- Actuator health/info endpoints are exposed.
- Frontend session-aware fetch retries once after access-token expiry.
- Daily tracking attempts cleanup of just-uploaded images if diary persistence fails.
- Upload durability depends on the runtime filesystem and is the main reliability gap.

### 11.3 Maintainability

- Backend modules are separated by feature package.
- DTOs and mappers keep API contracts separate from JPA entities.
- Frontend feature services isolate API calls from UI templates.
- Tests cover frontend components/services/e2e flows and backend services/controllers.
- `.ai/` local context is maintained separately from the shared repository and should remain excluded from shared commits.

### 11.4 Usability

- Core workflows are reachable from protected app routes.
- Daily tracking supports date selection, grouped factors, symptom ratings, notes, and image previews.
- Timeline supports month navigation, heatmap-style calendar rendering, entry summaries, and image lightbox review.
- Statistics supports date presets, date range selection, category selection, loading/error states, CSV export, and chart export.

## 12. Known Architecture Risks and Follow-Up Work

| Risk / gap | Impact | Recommended follow-up |
| --- | --- | --- |
| Main/dev branch drift | Documentation or DBML updates can diverge from implemented code. | Reconcile `origin/dev` DBML update with `main` before treating schema docs as canonical. |
| No migrations | Production schema evolution is uncontrolled. | Introduce Flyway or Liquibase before significant data-model changes. |
| Filesystem uploads | Images can be lost on stateless redeploys. | Move to durable storage or attach a persistent volume and document backups. |
| No profile/current-user backend API | Frontend session identity is derived from tokens and cannot expose full profile data. | Add `/api/users/me` or equivalent before implementing profile management. |
| Stale frontend factor-impacts proxy | A route handler exists but points to symptoms data; no backend endpoint exists. | Remove, rename, or implement backend factor-impact statistics. |
| No password reset/email verification | Auth requirements in older docs are overstated. | Decide whether these are in scope, then add backend tokens, email sender, UI, and tests. |
| No backend data export/deletion | Privacy requirements are incomplete. | Add export/delete workflows if SRS/ASR keeps GDPR-style requirements. |
| Public `/test` route | Could expose unintended test surface in production. | Gate or remove before production hardening. |
| Historical diagrams | Some existing images and appendices represented planned architecture. | Keep Appendix E text current and regenerate diagrams only after architecture stabilizes. |
