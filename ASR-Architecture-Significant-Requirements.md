# Architecture Significant Requirements (ASR) - DermaTrack

**Last updated:** 2026-06-30
**Baseline:** current architecture on `main`, aligned with [SAD](./SAD)

This document captures the architecture-significant requirements and the current implementation tactics that support them. It distinguishes implemented architecture from future work. The [SAD](./SAD) remains the primary source for implemented component, API, deployment, and data views.

## 1. Quality Attribute Scenarios

| Quality attribute | Source | Stimulus | Artifact | Environment | Response | Measure |
| --- | --- | --- | --- | --- | --- | --- |
| Performance | User | User opens timeline or statistics for a normal date range | Frontend, backend API, database | Normal operation | Date-range data is loaded and rendered without blocking the UI | Common timeline/statistics requests should complete in roughly 2 seconds under expected MVP load |
| Usability | User | User creates or updates a daily tracking entry with images | Frontend daily tracking flow and upload API | Runtime | UI guides date selection, factor input, symptom ratings, notes, and image upload with clear feedback | A user can reach daily tracking from navigation/timeline and save an entry without hidden steps |
| Security and privacy | User / team | Authenticated user accesses diary, statistics, or image data | Frontend route guard, backend security, persistence | Normal operation | Access is scoped to the authenticated user and unauthenticated requests are rejected | Protected frontend routes redirect unauthenticated users; backend APIs require authentication except documented public endpoints |
| Reliability | User | Access token expires during an API request | Frontend session layer and backend auth | Normal operation | Frontend attempts one refresh and retries the original request | Expired access-token sessions recover when a valid refresh token exists |
| Modifiability | Developer | Team adds or changes a feature area | Frontend feature services/templates and backend feature packages | Implementation | Change can be localized to the affected feature package/module where possible | New work should not require broad cross-feature rewrites |
| Testability | Developer / CI | Code change is submitted | CI workflows, test suites, coverage tooling | Pull request or branch push | Automated tests and static checks run in CI | Frontend and backend CI execute build/test/quality stages for changed areas |
| Availability | Operator / user | Backend or database becomes unavailable | Frontend, backend health endpoint, error handling | Runtime | Health checks and user-facing error states expose failure instead of silent data loss | `/actuator/health` is available; frontend flows show error/retry states |

## 2. Utility Tree

| Quality attribute | Refinement | Scenario | Business value | Technical risk |
| --- | --- | --- | --- | --- |
| Security and privacy | User data isolation | Users can only read/write their own diary entries and images | H | H |
| Reliability | Token refresh | A valid refresh token recovers an expired access-token session | H | M |
| Data integrity | One entry per date | A user cannot create duplicate diary entries for the same date | H | M |
| Performance | Date-range reads | Timeline/statistics read only the selected date range | M | M |
| Usability | Daily tracking ergonomics | User can record symptoms, factors, notes, and images from one screen | H | M |
| Modifiability | Feature modularity | Backend and frontend code are grouped by feature responsibility | M | M |
| Testability | CI feedback | Build, test, coverage, and lint/type checks run automatically | H | M |
| Operability | Health checks | Deployed backend exposes health information for platform checks | M | L |

## 3. Implemented Architecture Tactics

### 3.1 Security and Privacy

- Spring Security protects backend APIs by default.
- `ApiConfig` prefixes REST controllers with `/api`.
- JWT access tokens and persisted refresh tokens support stateless API authentication.
- Frontend auth route handlers store access and refresh tokens in HttpOnly cookies.
- Frontend `proxy.ts` guards protected product routes.
- Diary and image operations resolve the authenticated `AppUser` and scope repository/storage access by user.
- BCrypt hashes user passwords.
- CORS is allowlisted for local development and the deployed frontend URL.

### 3.2 Reliability

- Frontend `session-aware-fetch` refreshes once after a 401 and retries the original request.
- Backend uses central exception handling and structured error responses.
- Actuator health/info endpoints are exposed.
- Daily tracking attempts cleanup of newly uploaded images when the following diary save fails.
- Docker image includes a backend health check.

### 3.3 Data Integrity

- `diary_entry` enforces a unique `(user_id, entry_date)` constraint.
- Backend service logic checks same-user same-date conflicts during create/update.
- JPA validation constrains rating ranges.
- Refresh tokens can be revoked on logout.

### 3.4 Performance

- Timeline uses date-range diary queries instead of loading all entries.
- Statistics endpoints accept `startDate` and `endDate`.
- Database indexes exist on diary user/date fields used by timeline and statistics.
- Frontend chart components are dynamically loaded where appropriate.
- Hikari connection pooling is configured in backend properties.

### 3.5 Testability

- Frontend CI runs build, lint, format check, type check, Jest coverage, Playwright, and SonarCloud.
- Backend CI runs build, tests, coverage warning, and SonarCloud.
- Metrics CI runs CK metrics for backend code.
- Backend tests use Spring Boot/JUnit tooling and H2 for test/local profiles.
- Frontend tests cover services, validation utilities, auth behavior, component utilities, and Playwright flows.

### 3.6 Modifiability

- Backend packages are organized by feature: `auth`, `diary`, `upload`, `statistics`, `config`, `exception`.
- Frontend code separates pages/templates, shared components, contexts, validation, services, and route handlers.
- DTOs keep API contracts separate from JPA entities.
- Manual mappers are used where mapping is required; MapStruct is not part of the current implementation.

## 4. Architectural Decisions

### 4.1 Modular Monolith with 3-Tier Structure

**Decision:** DermaTrack is implemented as a web frontend plus a Spring Boot backend modularized by feature packages.

**Rationale:**

- Small team and manageable scope.
- Simple deployment and debugging.
- Clear presentation, API/business, and persistence responsibilities.
- Avoids distributed-system overhead that would come with microservices.

**Consequences:**

- Easier local development and CI setup.
- Feature boundaries depend on package/module discipline.
- Scaling is application-level before it is service-level.

### 4.2 REST API with OpenAPI Documentation

**Decision:** Backend functionality is exposed as REST endpoints under `/api`, with Springdoc OpenAPI annotations.

**Rationale:**

- Simple frontend/backend integration.
- Familiar tooling and easy manual inspection through Swagger UI.
- Fits the current CRUD/statistics workflow set.

**Consequences:**

- API contracts must stay synchronized with frontend route handlers and services.
- Versioning strategy is still future work if public API compatibility becomes a concern.

### 4.3 PostgreSQL and JPA/Hibernate

**Decision:** Runtime persistence uses PostgreSQL through Spring Data JPA/Hibernate; H2 is used for local/test profiles.

**Rationale:**

- Relational constraints are valuable for user, token, and diary data.
- PostgreSQL fits the deployed architecture and Spring Boot ecosystem.
- H2 keeps local/test setup lightweight.

**Current gap:**

- Versioned migrations are not implemented. The current backend relies on Hibernate schema generation/update, which is not a production-grade migration strategy.

### 4.4 Filesystem Image Storage

**Decision:** Uploaded images are currently stored on the backend filesystem in per-user directories.

**Rationale:**

- Simple implementation for the current MVP.
- Keeps uploaded bytes outside the database.
- Allows authenticated retrieval and deletion through backend endpoints.

**Current gap:**

- Filesystem storage is not durable on stateless deploy targets unless persistent storage is explicitly configured.
- There is no S3/object storage, presigned URL flow, thumbnail generation, or EXIF stripping in the current implementation.

## 5. Design Patterns and Current Implementation

| Pattern / tactic | Current implementation |
| --- | --- |
| Repository pattern | Spring Data repositories such as `IAppUserRepository`, `IRefreshTokenRepository`, and `IDiaryEntryRepository` |
| DTO pattern | Auth, diary, upload, and statistics DTO/model classes at API boundaries |
| Dependency injection | Spring-managed services/controllers/repositories and React/Next contexts/hooks |
| Feature module organization | Backend packages and frontend services/templates are grouped by feature |
| Manual mapping | `DiaryEntryMapper` maps diary DTOs and entities; MapStruct is not used |
| Centralized error handling | `GlobalExceptionHandler` and frontend service error normalization |
| Route guarding | Next.js `proxy.ts` guards protected product routes |

## 6. Explicit Non-Implemented Items

These items appeared in older architecture notes or target requirements but are not implemented in the current codebase:

- Backend profile/current-user API.
- Password reset and email verification token flows.
- Flyway or Liquibase migrations.
- MapStruct mapping.
- Observer/event-driven notification service.
- `ImageRepository`, dedicated image metadata entity, body-area catalog, or photo annotation model.
- S3/object storage, presigned uploads, thumbnails, or EXIF stripping.
- Backend statistics factor-impacts endpoint.
- Backend export/account deletion workflow.

## 7. Architecture Risks and Follow-Up

| Risk | Impact | Follow-up |
| --- | --- | --- |
| Missing migrations | Production schema changes are hard to control safely | Introduce Flyway or Liquibase before major data-model changes |
| Filesystem uploads | Uploaded images can be lost on stateless redeploys | Move uploads to durable object storage or configure persistent volume storage |
| Missing profile/current-user API | Frontend cannot show authoritative user profile data | Add a backend `/api/users/me` or equivalent before profile management |
| Password reset/email verification absent | Older auth requirements are not fulfilled | Decide scope and implement token/email workflows if required |
| Frontend factor-impacts proxy is stale | Route name suggests a backend capability that does not exist | Remove, rename, or implement backend factor-impact statistics |
| Public `/test` route | Potential production-hardening issue | Gate or remove before production hardening |

## Related Docs

- [Software Architecture Document](./SAD)
- [Appendix D - Database Schema](./Appendix-D-Database-Schema)
- [Appendix E - Architecture Diagrams](./Appendix-E-Architecture-Diagrams)
- [Test Plan](./Test-Plan)
