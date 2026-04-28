# DermaTrack Test Plan

**Version:** 1.0  
**Date:** 2026-04-28  
**Author:** Team DermaTrack  
**Project status:** approximately 65% complete  
**Target project:** DermaTrack

---

## Revision History

| Date       | Version | Description                                                                                                                                                                               | Author    |
| ---------- | ------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| 2026-04-28 |     1.0 | Initial completed test plan based on the RUP Test Plan template, current DermaTrack documentation, current backend/frontend coverage results, and current project testing infrastructure. | proettgen |

---

## Table of Contents

1. [Introduction](#1-introduction)  
   1.1 [Purpose](#11-purpose)  
   1.2 [Background](#12-background)  
   1.3 [Scope](#13-scope)  
   1.4 [Project Identification](#14-project-identification)
2. [Requirements for Test](#2-requirements-for-test)
3. [Test Strategy](#3-test-strategy)  
   3.1 [Testing Types](#31-testing-types)  
   3.2 [Tools](#32-tools)
4. [Resources](#4-resources)  
   4.1 [Roles](#41-roles)  
   4.2 [System](#42-system)
5. [Project Milestones](#5-project-milestones)
6. [Deliverables](#6-deliverables)  
   6.1 [Test Model](#61-test-model)  
   6.2 [Test Logs](#62-test-logs)  
   6.3 [Defect Reports](#63-defect-reports)
7. [Appendix A: Project Tasks](#7-appendix-a-project-tasks)
8. [Appendix B: Manual Regression Checklist](#8-appendix-b-manual-regression-checklist)

---

# 1. Introduction

## 1.1 Purpose

This Test Plan document for **DermaTrack** defines the current testing approach for the complete project. It identifies the project components that must be tested, the requirements and use cases that drive test coverage, the test strategies used for backend and frontend quality assurance, the required resources, and the expected deliverables of the test effort.

The document is intended to support the following objectives:

- identify the DermaTrack components, documentation, and functional areas that are in scope for testing;
- list the main functional and non-functional requirements that must be verified;
- describe the testing strategy for backend, frontend, security, validation, and future end-to-end testing;
- document the current automated test and coverage status;
- define roles, system resources, milestones, and defect-reporting responsibilities;
- provide a manual regression checklist for areas that are not yet fully automated.

## 1.2 Background

DermaTrack is a web application for dermatological self-tracking. Its core product goal is to allow users to register, authenticate, manage profile-related information, record daily skin tracking entries, view a dashboard, inspect a timeline of entries, and analyze statistics over time.

The system is implemented as a modern web application with a **Next.js frontend** and a **Spring Boot backend**. The backend exposes API functionality for authentication and diary-related behavior. The frontend contains user-facing pages, validation logic, API proxy routes, application state handling, and UI components for the main user flows.

The project is currently approximately **65% complete**. The strongest implemented and tested functional area is the diary/daily-tracking domain. Authentication-related backend and frontend utilities are also covered by automated tests. Dashboard, timeline, statistics, and full end-to-end authenticated user journeys remain less mature and require continued test expansion as the product approaches completion.

Current testing already includes backend unit/integration coverage and frontend Jest coverage. Future test strategy should extend this foundation with **Playwright-based end-to-end tests** for critical frontend UI flows once the relevant screens and authentication flows are stable enough to test as complete user journeys.

## 1.3 Scope

This test plan covers testing for the complete DermaTrack project, including backend, frontend, API integration behavior, validation, security, documentation-driven requirements, current coverage reporting, and manual regression activities.

### In Scope

The following testing levels and areas are in scope:

- backend unit tests;
- backend integration tests;
- backend controller and service tests;
- backend repository tests;
- backend security and access-control tests;
- frontend Jest unit tests;
- frontend validation tests;
- frontend API utility and proxy-related tests;
- frontend component utility tests;
- middleware tests;
- coverage reporting for backend and frontend;
- manual regression testing for critical user-facing flows;
- future Playwright end-to-end tests for critical frontend UI flows.

### Main Features and Functions to Be Tested

The main target-of-test areas are:

- user registration;
- user authentication;
- profile management;
- logout;
- dashboard;
- timeline visualization;
- daily tracking and diary entry management;
- viewing statistics;
- API validation and error handling;
- backend persistence behavior;
- security and access-control behavior;
- frontend state utilities and route protection;
- frontend/backend contract behavior for diary and authentication paths.

### Out of Scope for the Current Test Cycle

The following areas are explicitly out of scope for the current test cycle:

- full performance profiling;
- load testing;
- stress testing;
- volume testing;
- failover and recovery testing;
- production-scale installation testing;
- full cross-device certification;
- full browser compatibility certification beyond the browsers used during local and CI-based validation.

These areas are not prioritized at the current project stage because DermaTrack is still an MVP-level application and the main testing risk is functional correctness, validation, security behavior, and regression prevention.

### Assumptions

The test plan is based on the following:

- the listed GitHub Wiki documents are available and reviewed;
- YouTrack is the authoritative defect and task tracking system;
- GitHub Wiki is the authoritative location for formal project documentation;
- GitHub Actions is the authoritative CI environment;
- backend tests run against an H2 test database;
- backend mock/test data may be generated with Datafaker;
- frontend automated unit tests run with Jest;
- future E2E tests should use Playwright.

### Risks and Contingencies

| Risk                                                                           | Impact                                                                                      | Contingency                                                                                                             |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Critical frontend UI flows are not yet covered by E2E tests.                   | Regressions may only be caught manually or late in development.                             | Introduce Playwright tests for registration, login, daily tracking, dashboard navigation, and protected-route behavior. |
| Dashboard, timeline, and statistics are less mature than diary/daily tracking. | Test coverage may not reflect future product risk once these areas become feature-complete. | Revisit this plan when these features stabilize and add automated tests per feature.                                    |
| Coverage can appear high while some end-to-end user journeys remain untested.  | False confidence in product readiness.                                                      | Treat coverage as a quality signal, not as the only acceptance criterion.                                               |
| Authentication and ownership behavior are security-sensitive.                  | Incorrect access control could expose private tracking data.                                | Require negative access tests for any security or ownership change.                                                     |
| Manual regression testing can be inconsistent.                                 | Results may depend on the tester and environment.                                           | Use the checklist in Appendix B and record defects in YouTrack.                                                         |

## 1.4 Project Identification

The table below identifies the documentation and resources used for developing this test plan.

| Document / Resource                            | Created or Available | Received or Reviewed | Author or Resource               | Notes                                                                                               |
| ---------------------------------------------- | -------------------- | -------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------- |
| `SRS.md`                                       | Yes                  | Yes                  | GitHub Wiki                      | Software requirements specification; primary source for functional and non-functional requirements. |
| `SAD.md`                                       | Yes                  | Yes                  | GitHub Wiki                      | Software architecture documentation; primary source for architectural and deployment assumptions.   |
| `ASR-Architecture-Significant-Requirements.md` | Yes                  | Yes                  | GitHub Wiki                      | Architecture-significant requirements; relevant for non-functional and security-oriented tests.     |
| `FR-001-User-Registration.md`                  | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for registration testing.                                             |
| `FR-002-User-Authentication.md`                | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for authentication testing.                                           |
| `FR-003-Profile-Management.md`                 | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for profile testing.                                                  |
| `FR-004-Logout.md`                             | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for logout testing.                                                   |
| `FR-005-Dashboard.md`                          | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for dashboard testing.                                                |
| `FR-006-Timeline-Visualization.md`             | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for timeline testing.                                                 |
| `FR-007-Daily-Tracking.md`                     | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for daily tracking and diary testing.                                 |
| `FR-008-Viewing-Statistics.md`                 | Yes                  | Yes                  | GitHub Wiki                      | Functional requirement source for statistics testing.                                               |
| `UCRS-Daily-Tracking.md`                       | Yes                  | Yes                  | GitHub Wiki                      | Use-case realization source for daily tracking.                                                     |
| `UCRS-Statistics.md`                           | Yes                  | Yes                  | GitHub Wiki                      | Use-case realization source for statistics.                                                         |
| `UCRS-Timeline.md`                             | Yes                  | Yes                  | GitHub Wiki                      | Use-case realization source for timeline.                                                           |
| `Appendix-B-Use-Case-Diagrams.md`              | Yes                  | Yes                  | GitHub Wiki                      | Visual use-case support for test scenario design.                                                   |
| `Appendix-C-UI-Mockups.md`                     | Yes                  | Yes                  | GitHub Wiki                      | UI reference for manual and future E2E testing.                                                     |
| `Appendix-D-Database-Schema.md`                | Yes                  | Yes                  | GitHub Wiki                      | Database model reference for persistence and integrity testing.                                     |
| `Appendix-E-Architecture-Diagrams.md`          | Yes                  | Yes                  | GitHub Wiki                      | Architecture reference for integration and deployment assumptions.                                  |
| `Clean-Code-Refactor.md`                       | Yes                  | Yes                  | GitHub Wiki                      | Refactoring context; relevant for regression testing and maintainability.                           |
| Backend coverage report                        | Yes                  | Yes                  | Local/GitHub Actions test output | Current backend coverage: 97% instruction coverage and 86% branch coverage.                         |
| Frontend coverage report                       | Yes                  | Yes                  | Local/GitHub Actions test output | Current frontend coverage: 89.04% statements, 75.30% branches, 78.70% functions, 88.06% lines.      |
| YouTrack project `DermaTrack`                  | Yes                  | Yes                  | YouTrack                         | Issue, defect, Scrum, and Kanban tracking.                                                          |

---

# 2. Requirements for Test

The following high-level requirements are identified as targets for testing. They are grouped by product area and testing priority.

## 2.1 Functional Requirements

| Requirement Area       | Requirement Source                                     | Test Requirement                                                                                                                                             | Priority |
| ---------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| User registration      | `FR-001-User-Registration.md`                          | Verify registration validation, required fields, invalid input handling, successful registration behavior, and user feedback.                                | P1       |
| User authentication    | `FR-002-User-Authentication.md`                        | Verify login validation, authentication request handling, token handling, backend error mapping, and protected-route behavior.                               | P0       |
| Profile management     | `FR-003-Profile-Management.md`                         | Verify profile data display, update validation, persistence behavior, and error handling when implemented or modified.                                       | P1       |
| Logout                 | `FR-004-Logout.md`                                     | Verify logout state clearing, navigation, token removal, and restricted-page access after logout.                                                            | P0       |
| Dashboard              | `FR-005-Dashboard.md`                                  | Verify dashboard rendering, correct data loading, error states, empty states, and navigation when the feature is complete enough for stable automated tests. | P2       |
| Timeline visualization | `FR-006-Timeline-Visualization.md`, `UCRS-Timeline.md` | Verify timeline data ordering, rendering, filtering, empty states, and integration with diary entries when implemented.                                      | P2       |
| Daily tracking         | `FR-007-Daily-Tracking.md`, `UCRS-Daily-Tracking.md`   | Verify diary entry creation, validation, update, deletion, API behavior, frontend service behavior, and manual UI flow.                                      | P0       |
| Viewing statistics     | `FR-008-Viewing-Statistics.md`, `UCRS-Statistics.md`   | Verify statistics calculations, display, empty states, and data consistency once the feature is stable.                                                      | P2       |

## 2.2 Backend Requirements

The backend test requirements are:

- verify diary CRUD behavior;
- verify diary controller request/response behavior;
- verify diary service behavior;
- verify diary model behavior;
- verify authentication service behavior;
- verify JWT utility behavior;
- verify repository persistence behavior against H2 during tests;
- verify security configuration and protected endpoint behavior;
- verify validation and negative paths;
- verify backend test data generation where Datafaker is used;
- verify that GitHub Actions executes backend quality gates.

## 2.3 Frontend Requirements

The frontend test requirements are:

- verify authentication validation utilities;
- verify authentication API utility behavior;
- verify authentication state utility behavior;
- verify middleware behavior;
- verify diary service behavior;
- verify diary API utility behavior;
- verify daily-tracking utility behavior;
- verify slider utility behavior;
- verify shared error types;
- verify frontend validation schemas;
- verify linting, formatting, type checking, and build execution in GitHub Actions;
- add Playwright E2E coverage for critical frontend UI flows.

## 2.4 Non-Functional Requirements

| Non-Functional Area | Test Requirement                                                                        | Current Approach                                                     |
| ------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Security            | Verify authentication, route protection, token handling, and negative access behavior.  | Backend security tests, frontend middleware tests, future E2E tests. |
| Reliability         | Verify main happy paths and error paths for critical flows.                             | Unit/integration tests plus manual regression.                       |
| Maintainability     | Keep tests close to services, utilities, validation schemas, and controllers.           | Jest, JUnit, Mockito, MockMvc, JaCoCo.                               |
| Compatibility       | Verify project builds and tests on supported Node, pnpm, Maven, and Docker base images. | GitHub Actions and local development checks.                         |
| Usability           | Verify user-facing validation, navigation, and feedback.                                | Manual regression and future Playwright tests.                       |

---

# 3. Test Strategy

The test strategy defines how the DermaTrack target-of-test will be tested. The requirements for test describe what must be verified; this section describes the test types, techniques, completion criteria, and special considerations used to verify those requirements.

Testing will be executed against controlled local and CI environments. Automated tests must use known test data, controlled test databases, and repeatable execution paths. Defects found during testing are tracked in YouTrack under the DermaTrack project.

## 3.1 Testing Types

### 3.1.1 Data and Database Integrity Testing

DermaTrack uses a Spring Boot backend with persistence logic tested through automated backend tests. The test database is H2 for automated tests. Data generation and representative backend mock data may use Datafaker. The purpose of this test type is to verify that diary, authentication, and user-related persistence behavior works without data corruption.

|                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Ensure database access methods and persistence processes function correctly and without data corruption. For the current DermaTrack scope, this primarily covers diary entries, user/auth-related persistence, repository behavior, validation boundaries, and mapping between API DTOs, service objects, and persisted models.                                                                                                                                                                                                                                                                                                                                                         |
| Technique:              | Execute automated backend repository, service, controller, and integration tests using controlled H2 test data. Seed valid and invalid test inputs, including diary entries with valid payloads, invalid payloads, missing records, and security-relevant access cases. Inspect returned entities, HTTP responses, validation errors, and repository state to verify that data is created, retrieved, updated, deleted, and rejected correctly.                                                                                                                                                                                                                                         |
| Completion Criteria:    | All repository, service, mapper, and controller persistence tests pass locally and in GitHub Actions. Every implemented persistent entity used by critical flows has at least one create/read/update or read/delete verification where applicable. Invalid or incomplete persistence inputs are rejected without writing inconsistent data. Test data setup is isolated between tests, so test order does not affect results. No known high-priority data integrity defects remain open in YouTrack. Backend persistence-related code meets or exceeds the agreed target of 80% line/instruction coverage for critical changed areas and 75% branch coverage for validation-heavy code. |
| Special Considerations: | H2 is sufficient for the current automated test scope because no PostgreSQL-specific behavior has been identified as critical to the verified test cases. If production database behavior later depends on PostgreSQL-specific SQL, migrations, constraints, or transaction behavior, Testcontainers or an equivalent production-like database test setup should be added.                                                                                                                                                                                                                                                                                                              |

### 3.1.2 Function Testing

Function testing verifies that DermaTrack features behave according to the documented requirements and functional specifications. The most important current functional areas are diary tracking, validation, authentication-related flows, frontend API proxy behavior, and the frontend utility logic covered by Jest.

|                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Test Objective:         | Ensure proper DermaTrack functionality, including navigation, data entry, validation, request processing, response handling, and retrieval for implemented project features.                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Technique:              | Execute backend unit, service, repository, controller, and integration tests with JUnit, Mockito, AssertJ, Spring Boot Test, Spring Security Test, MockMvc, H2, JaCoCo, and Datafaker where appropriate. Execute frontend Jest tests for services, validation helpers, auth context utilities, middleware, API helper utilities, error handling, token utilities, diary services, daily-tracking utilities, and reusable UI utility logic. Use valid and invalid inputs to verify that expected results occur for valid data, appropriate errors occur for invalid data, and business rules are applied correctly. |
| Completion Criteria:    | All automated backend and frontend function tests pass in GitHub Actions. Each implemented P0/P1 functional requirement has at least one happy-path test and at least one negative or validation-path test where the requirement can fail. Diary CRUD, auth utility behavior, frontend API helpers, validation helpers, and middleware behavior are covered by automated tests. New or changed critical functionality includes corresponding tests in the same change. No open YouTrack defect with severity/blocking impact remains for implemented P0 functionality.                                             |
| Special Considerations: | DermaTrack is approximately 65% complete, so function testing focuses on implemented and testable functionality. Dashboard, timeline, statistics, and complete end-to-end authenticated flows should receive deeper automated functional testing as their implementation matures. Desired future coverage targets are at least 80% line coverage for critical backend business logic, at least 75% branch coverage for critical validation and security logic, and at least 80% line coverage for critical frontend service, validation, and API-proxy modules.                                                    |

### 3.1.3 Business Cycle Testing

Business cycle testing verifies that DermaTrack flows work across realistic sequences of user activity over time. For the current scope, this is centered on repeated diary-tracking activity and date-sensitive validation.

|                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective          | Ensure that DermaTrack functions and supporting processes behave correctly across realistic user workflows and date-based usage cycles.                                                                                                                                                                                                                                                                                                                                       |
| Technique:              | Simulate repeated diary usage by creating, validating, reading, updating, and deleting diary entries across multiple dates and input combinations. Include valid and invalid dates, future-date rejection where applicable, empty or incomplete data, validation boundaries, and repeated use of the daily-tracking flow. Extend existing function tests where possible and add future Playwright E2E tests for critical frontend flows when the E2E framework is introduced. |
| Completion Criteria:    | Planned business-cycle scenarios for implemented features are executed successfully. Date-sensitive validations behave correctly. Repeated diary operations do not cause inconsistent state. Defects are tracked in YouTrack and resolved according to priority.                                                                                                                                                                                                              |
| Special Considerations: | Full long-term business-cycle testing is limited until the dashboard, timeline, statistics, and fully integrated authentication flows are complete. Current business-cycle testing should therefore prioritize diary tracking and validation paths that already exist.                                                                                                                                                                                                        |

### 3.1.4 User Interface Testing

User interface testing verifies that users can interact with DermaTrack screens correctly and consistently. Current UI focus areas are daily tracking, login, registration, navigation, validation behavior, and responsive layout.

|                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Test Objective:         | Verify that DermaTrack UI navigation, form entry, validation feedback, responsive behavior, and visual state changes support the required user flows. This includes daily tracking, login, registration, and navigation between implemented pages.                                                                                                                                                                                                                 |
| Technique:              | Execute manual UI regression checks for implemented pages and automated Jest utility tests where UI logic has been extracted into testable functions. Verify validation messages, button enabled/disabled states, navigation between login and registration, daily-tracking save/error behavior, image validation behavior, and mobile layouts. Introduce Playwright as the planned E2E framework for critical frontend UI flows once the E2E test setup is added. |
| Completion Criteria:    | Implemented UI flows can be completed successfully in supported browsers. Validation states and error states are visible and correct. Responsive behavior for login/register and daily tracking is verified. Future Playwright E2E tests pass for critical frontend flows once implemented.                                                                                                                                                                        |
| Special Considerations: | Not every visual detail is currently covered by automated tests. Until Playwright E2E tests are implemented, critical UI flows require manual regression testing. Placeholder or incomplete pages should not receive strict UI automation beyond smoke checks until their behavior is finalized.                                                                                                                                                                   |

### 3.1.5 Performance Profiling

Performance profiling measures response times, transaction rates, and other time-sensitive behavior. For DermaTrack’s current project state, this test type is not part of the active execution scope.

|                         |                                                                                                                                                                                                                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Performance profiling will not be implemented or executed for the current test cycle. The current objective is to maintain functional correctness and regression confidence for implemented features rather than formally measure response-time behavior under defined workloads. |
| Technique:              | No formal performance profiling scripts or performance benchmark suites are currently executed. Basic build and test execution in GitHub Actions provides only indirect feedback that the project can compile and test successfully.                                              |
| Completion Criteria:    | This test type is considered complete for the current plan when it is explicitly documented as out of scope. It should be revisited if DermaTrack receives production performance requirements, defined response-time targets, or realistic expected usage volumes.               |
| Special Considerations: | Future performance profiling could focus on backend API response times for diary and authentication endpoints, frontend page responsiveness, and database behavior under representative data volumes.                                                                             |

### 3.1.6 Load Testing

Load testing verifies behavior under varying workload levels. For the current DermaTrack scope, this test type is not part of active execution.

|                         |                                                                                                                                                                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Load testing will not be implemented or executed for the current test cycle. The current test priority is correctness of implemented backend and frontend behavior rather than workload simulation.                        |
| Technique:              | No automated load testing tool or load test scenario is currently configured. Existing automated tests run functional and integration scenarios, but they do not simulate multiple concurrent users or sustained workload. |
| Completion Criteria:    | This test type is considered complete for the current plan when it is documented as out of scope and no blocking load-testing requirement exists.                                                                          |
| Special Considerations: | If DermaTrack later defines expected concurrent users, traffic levels, or API throughput targets, load testing should be added with a dedicated tool and isolated test environment.                                        |

### 3.1.7 Stress Testing

Stress testing verifies behavior at or beyond system limits. For the current DermaTrack scope, this test type is not part of active execution.

|                         |                                                                                                                                                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Stress testing will not be implemented or executed for the current test cycle. The project does not currently define system limit requirements or failure-threshold requirements.                              |
| Technique:              | No stress test execution is planned. Existing automated tests verify correctness under normal controlled test conditions only.                                                                                 |
| Completion Criteria:    | This test type is considered complete for the current plan when it is documented as out of scope. It should be revisited if system limits, concurrent usage limits, or resilience requirements are introduced. |
| Special Considerations: | Future stress testing could target backend API limits, database growth, authentication/token handling under repeated requests, and frontend behavior under degraded backend responses.                         |

### 3.1.8 Volume Testing

Volume testing verifies behavior with large data volumes. For the current DermaTrack scope, this test type is not part of active execution.

|                         |                                                                                                                                                                                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Volume testing will not be implemented or executed for the current test cycle. Current testing uses controlled test data and does not validate maximum database size or high-volume historical diary data.                                                             |
| Technique:              | No dedicated high-volume dataset or volume test suite is currently configured. Backend tests may use generated or representative data, but not at production-scale volume.                                                                                             |
| Completion Criteria:    | This test type is considered complete for the current plan when it is documented as out of scope. It should be revisited if DermaTrack introduces requirements for long-term diary history, statistics over large datasets, or timeline performance over many entries. |
| Special Considerations: | Future volume testing should include large numbers of diary entries per user, statistics queries over longer periods, and timeline rendering with realistic historical data.                                                                                           |

### 3.1.9 Security and Access Control Testing

Security and access control testing verifies that users can access only the functions and data they are allowed to access. This is a critical DermaTrack area because the application handles personal skin-tracking data.

|                         |                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Verify that DermaTrack authentication, authorization, route protection, token handling, and backend security behavior prevent unauthorized access and correctly handle invalid or missing credentials.                                                                                                                                                                                                                    |
| Technique:              | Execute backend security and integration tests using Spring Security Test, MockMvc, and controlled test users or tokens where applicable. Execute frontend tests for middleware, auth context utilities, token utilities, backend error mapping, and auth-route guard behavior. Include negative paths such as missing authentication, invalid tokens, invalid payloads, forbidden access, and backend error propagation. |
| Completion Criteria:    | Security-relevant tests pass locally and in GitHub Actions. Negative access paths are covered for implemented functionality. Auth and route-guard behavior produces expected redirects, rejections, or error responses. Security defects are tracked in YouTrack and resolved according to priority.                                                                                                                      |
| Special Considerations: | Ownership and user-scoping tests should be expanded as soon as fully integrated multi-user data access is implemented. Security testing should not rely only on happy paths. Every security-sensitive change should include at least one negative access test.                                                                                                                                                            |

### 3.1.10 Failover and Recovery Testing

Failover and recovery testing verifies recovery from outages, interruptions, corrupted data, or infrastructure failures. For the current DermaTrack scope, this test type is not part of active execution.

|                         |                                                                                                                                                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Failover and recovery testing will not be implemented or executed for the current test cycle. The current project scope does not include formal recovery-time, recovery-point, backup, restore, or failover requirements.                                                             |
| Technique:              | No formal failover or recovery test procedures are currently executed. Existing automated tests verify that application logic handles expected error conditions, but they do not simulate infrastructure loss, server shutdowns, network partitions, or corrupted persistent storage. |
| Completion Criteria:    | This test type is considered complete for the current plan when it is documented as out of scope. It should be revisited if production operations define backup, restore, or availability requirements.                                                                               |
| Special Considerations: | Future recovery testing could include backend restart behavior, database backup/restore validation, graceful handling of unavailable backend services, and frontend behavior when API requests fail.                                                                                  |

### 3.1.11 Configuration Testing

Configuration testing verifies operation across required hardware and software configurations. For DermaTrack, the relevant configurations are backend Docker/GitHub Actions, local Node/pnpm frontend development, GitHub Actions test execution, and supported browser environments.

|                         |                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Verify that DermaTrack functions properly in the required development, test, CI, and production-relevant software configurations.                                                                                                                                                                                                                                                                                                  |
| Technique:              | Run backend tests in GitHub Actions and against the configured Maven/Spring Boot environment. The production backend runs in Docker using `maven:3.9.14-eclipse-temurin-25`. Run frontend checks with Node `>=20.9.0` and pnpm `>=8.0.0`. Execute frontend build, lint, format, type-check, and Jest coverage in GitHub Actions. Verify browser behavior manually for implemented UI flows and later through Playwright E2E tests. |
| Completion Criteria:    | Backend and frontend quality gates pass in GitHub Actions. The project builds successfully. Automated tests pass in the configured environments. Required local commands are documented and reproducible.                                                                                                                                                                                                                          |
| Special Considerations: | Browser matrix coverage should be expanded when Playwright is introduced. Until then, manual UI checks should focus on the browsers used by the team and expected users. Configuration testing should include both local developer workflows and CI workflows.                                                                                                                                                                     |

### 3.1.12 Installation Testing

Installation testing verifies that the application can be installed or started in the required environment. For DermaTrack, this primarily means reproducible setup, dependency installation, Docker backend environment, and successful local/CI execution.

|                         |                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Objective:         | Verify that DermaTrack can be installed, built, and started in the required development, CI, and production-relevant configurations.                                                                                                                                                                                                                                                                      |
| Technique:              | Install frontend dependencies with pnpm using Node `>=20.9.0` and pnpm `>=8.0.0`. Run frontend build, lint, format, type-check, and Jest coverage commands. Run backend Maven tests and package/build commands. Verify that GitHub Actions can execute the project quality gates. Verify that the backend Docker environment using `maven:3.9.14-eclipse-temurin-25` remains compatible with the project. |
| Completion Criteria:    | Project dependencies install successfully. Backend and frontend builds complete successfully. Automated tests pass. Coverage reports can be generated for both backend and frontend. GitHub Actions quality gates pass.                                                                                                                                                                                   |
| Special Considerations: | DermaTrack does not currently define a separate end-user installer. Installation testing therefore focuses on developer setup, CI reproducibility, Docker backend compatibility, and build/test execution rather than desktop/mobile installer behavior.                                                                                                                                                  |

## 3.2 Tools

The following tools will be employed for this project:

|                                   | Tool                                                                                                                           | Vendor/In-house                    | Version                                |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------- | -------------------------------------- |
| Test Management                   | GitHub Wiki test documentation and repository test commands                                                                    | GitHub / In-house documentation    | Current project wiki                   |
| Defect Tracking                   | YouTrack, DermaTrack project, Scrum and Kanban boards with statuses Open, In Progress, Is Blocked, Review, and Done            | JetBrains                          | Current team instance                  |
| ASQ Tool for functional testing   | Backend: JUnit 5, Mockito, AssertJ, Spring Boot Test, Spring Security Test, MockMvc. Frontend: Jest. Planned E2E: Playwright.  | Open source / In-house test suites | Managed by Maven and pnpm dependencies |
| ASQ Tool for performance testing  | Not currently used; performance, load, stress, and volume testing are out of scope for the current test cycle                  | Not applicable                     | Not applicable                         |
| Test Coverage Monitor or Profiler | Backend: JaCoCo. Frontend: Jest coverage.                                                                                      | Open source                        | Managed by Maven and pnpm dependencies |
| Project Management                | YouTrack Scrum and Kanban boards; GitHub repository and GitHub Wiki                                                            | JetBrains / GitHub                 | Current team instances                 |
| DBMS tools                        | H2 for automated backend testing; Spring Boot test database configuration; Datafaker for representative backend mock/test data | Open source                        | Managed by Maven dependencies          |

DermaTrack uses a risk-based test strategy. The most important product risks are authentication, daily tracking, diary persistence, validation, error handling, and security. These areas must receive the strongest automated and manual coverage.

The current strategy uses backend automated tests, frontend Jest tests, CI quality gates, coverage reports, manual regression testing, and future Playwright E2E tests.

## 3.1 Testing Types

### 3.1.1 Data and Database Integrity Testing

**Objective:** Verify that persisted data is stored, retrieved, updated, and deleted correctly, and that invalid data is rejected.

**Scope:**

- diary entry persistence;
- user/auth-related persistence where applicable;
- repository behavior;
- database schema alignment with the documented model;
- generated test data using Datafaker where applicable.

**Technique:**

- backend repository tests using Spring Boot test support;
- H2 database during automated tests;
- controlled test fixtures and generated data;
- verification of expected entity state after create, update, delete, and query operations.

**Completion Criteria:**

- repository tests pass in GitHub Actions;
- persistence behavior for critical diary/auth entities is covered;
- invalid data and missing data paths are verified where applicable.

### 3.1.2 Function Testing

**Objective:** Verify that DermaTrack functions behave according to documented requirements.

**Scope:**

- user registration;
- user authentication;
- logout;
- daily tracking;
- diary CRUD;
- profile management;
- dashboard;
- timeline visualization;
- statistics viewing.

**Technique:**

- backend unit tests for services and domain logic;
- backend controller and integration tests with Spring Boot and MockMvc;
- frontend Jest tests for services, validation, middleware, and utilities;
- manual regression checks for currently under-automated UI flows;
- future Playwright E2E tests for critical frontend flows.

**Completion Criteria:**

- all automated tests pass;
- P0 flows have happy-path and negative-path coverage;
- critical UI flows are either covered by Jest/Playwright or included in the manual regression checklist.

### 3.1.3 Business Cycle Testing

**Objective:** Verify that user-facing workflows work across multiple steps and components.

**Primary Business Cycles:**

1. User registers or logs in.
2. User reaches the application area protected by authentication.
3. User creates a daily tracking entry.
4. User views saved tracking information through dashboard, timeline, or statistics pages.
5. User logs out and can no longer access protected areas.

**Current Approach:**

- manual regression for full multi-step flows;
- backend and frontend unit tests for the individual parts of the flows;
- future Playwright tests for complete UI-level business cycles.

**Completion Criteria:**

- each critical business cycle has a documented manual test path;
- once Playwright is introduced, each P0 business cycle has at least one automated E2E test.

### 3.1.4 User Interface Testing

**Objective:** Verify that UI behavior, validation, navigation, and user feedback work correctly.

**Scope:**

- registration UI;
- login UI;
- logout behavior;
- daily-tracking UI;
- dashboard UI;
- timeline UI;
- statistics UI;
- form validation;
- mobile and responsive behavior for critical pages.

**Current Approach:**

- Jest tests for UI-adjacent utilities;
- manual regression testing for rendered UI behavior;
- future Playwright tests for critical frontend UI flows.

**Playwright E2E Target Areas:**

- registration page validation;
- login page validation and error display;
- authenticated navigation;
- daily tracking entry creation;
- dashboard route access;
- logout and protected-route redirect behavior;
- mobile viewport checks for login, registration, and daily tracking.

**Completion Criteria:**

- critical UI flows pass manual regression;
- future Playwright tests are added for P0 UI flows;
- accessibility and responsive behavior are considered during manual and automated UI checks.

### 3.1.5 Performance Profiling

**Status:** Out of scope for the current test cycle.

Performance profiling is not currently a primary test activity. Basic performance observations may be made during manual testing, but no formal profiling benchmark, threshold, or report is required for this version of the test plan.

### 3.1.6 Load Testing

**Status:** Out of scope for the current test cycle.

No formal load testing is planned for this version. The current focus is correctness, validation, security, and regression coverage.

### 3.1.7 Stress Testing

**Status:** Out of scope for the current test cycle.

No formal stress testing is planned for this version. Stress testing may be reconsidered if DermaTrack receives production-scale usage requirements.

### 3.1.8 Volume Testing

**Status:** Out of scope for the current test cycle.

No formal volume testing is planned for this version. Basic data-size edge cases may be tested manually or with unit tests, but production-scale dataset testing is not required in the current test cycle.

### 3.1.9 Security and Access Control Testing

**Objective:** Verify that protected resources cannot be accessed without valid authorization and that authentication-related behavior is handled safely.

**Scope:**

- backend security configuration;
- JWT behavior;
- authentication services;
- frontend authentication state utilities;
- route guard behavior;
- middleware behavior;
- logout behavior;
- negative access-control paths;
- future ownership checks for user-specific diary/profile data.

**Technique:**

- backend security integration tests;
- backend authentication service tests;
- frontend middleware tests;
- frontend authentication utility tests;
- future Playwright tests for protected UI routes.

**Completion Criteria:**

- unauthorized requests are rejected;
- authenticated flows are accepted;
- logout clears access state;
- any security or ownership change includes negative tests.

### 3.1.10 Failover and Recovery Testing

**Status:** Out of scope for the current test cycle.

No formal failover or recovery testing is planned for this version. The system should still handle normal API errors and validation errors gracefully.

### 3.1.11 Configuration Testing

**Objective:** Verify that the application runs and tests successfully in supported local, CI, and production-like configurations.

**Scope:**

- frontend runtime requirements;
- backend runtime requirements;
- Docker production backend image;
- GitHub Actions CI;
- local development commands;
- H2 test database configuration;
- frontend Next.js build and type checking.

**Technique:**

- GitHub Actions checks;
- local command execution;
- frontend build/lint/format/type-check;
- backend Maven tests and packaging.

**Completion Criteria:**

- CI passes for relevant pull requests and protected branches;
- backend tests execute successfully in GitHub Actions;
- frontend tests, linting, formatting, type checking, and build checks pass in GitHub Actions.

### 3.1.12 Installation Testing

**Objective:** Verify that project setup and execution steps are sufficiently reliable for development and CI usage.

**Scope:**

- dependency installation with pnpm;
- backend build/test execution with Maven;
- frontend build/test execution with pnpm and Node;
- Docker backend runtime compatibility.

**Current Approach:**

- installation is indirectly verified through GitHub Actions and local development commands;
- no separate installation certification is required for this version.

## 3.2 Tools

| Tool                                           | Purpose                                                        |
| ---------------------------------------------- | -------------------------------------------------------------- |
| GitHub Wiki                                    | Formal documentation location, including this test plan.       |
| YouTrack project `DermaTrack`                  | Defect tracking, Scrum board, Kanban board, and task workflow. |
| GitHub Actions                                 | CI environment for automated tests and quality gates.          |
| Maven                                          | Backend build and test execution.                              |
| Docker image `maven:3.9.14-eclipse-temurin-25` | Backend production container/runtime base.                     |
| Spring Boot                                    | Backend application framework.                                 |
| H2                                             | Backend test database.                                         |
| Datafaker                                      | Backend test/mock data generation.                             |
| JUnit 5                                        | Backend unit and integration testing.                          |
| MockMvc                                        | Backend controller/API testing.                                |
| JaCoCo                                         | Backend coverage reporting.                                    |
| Node.js `>=20.9.0`                             | Frontend runtime requirement.                                  |
| pnpm `>=8.0.0`                                 | Frontend package manager.                                      |
| Next.js                                        | Frontend framework.                                            |
| Jest                                           | Frontend automated unit test and coverage framework.           |
| TypeScript                                     | Frontend static typing.                                        |
| ESLint                                         | Frontend linting.                                              |
| Prettier                                       | Frontend formatting.                                           |
| Playwright                                     | Planned E2E framework for critical frontend UI flows.          |

---

# 4. Resources

## 4.1 Roles

The project team is cross-functional and team members may perform multiple roles. The table therefore defines responsibilities by role rather than assigning fixed people to each role.

| Role                     | Responsibilities                                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Test Manager             | Maintains the test plan, coordinates test scope, tracks coverage goals, and ensures high-risk areas are tested.           |
| Backend Tester           | Designs and runs backend unit, integration, repository, controller, security, and coverage tests.                         |
| Frontend Tester          | Designs and runs frontend Jest tests, validation tests, utility tests, UI regression checks, and future Playwright tests. |
| Developer                | Implements features, fixes defects, adds or updates tests for changed behavior, and keeps CI green.                       |
| Reviewer                 | Reviews pull requests, test coverage, defect fixes, documentation changes, and quality-gate results.                      |
| Documentation Maintainer | Keeps GitHub Wiki pages, requirement documents, and the test plan aligned with implementation status.                     |
| Defect Coordinator       | Ensures test failures and defects are recorded and progressed through the YouTrack workflow.                              |

## 4.2 System

| System Resource           | Description                                                                                  |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| Backend framework         | Spring Boot.                                                                                 |
| Backend build/runtime     | Maven using Docker image `maven:3.9.14-eclipse-temurin-25` for production container/runtime. |
| Backend test database     | H2 database for automated tests.                                                             |
| Backend test data         | Datafaker may be used for mock/test data generation.                                         |
| Backend CI                | GitHub Actions.                                                                              |
| Frontend framework        | Next.js.                                                                                     |
| Frontend runtime          | Node.js `>=20.9.0`.                                                                          |
| Frontend package manager  | pnpm `>=8.0.0`.                                                                              |
| Frontend CI               | GitHub Actions.                                                                              |
| Documentation platform    | GitHub Wiki.                                                                                 |
| Defect and task tracking  | YouTrack project `DermaTrack`.                                                               |
| E2E test framework target | Playwright.                                                                                  |

---

# 5. Project Milestones

Milestone dates are intentionally left blank so the project team can enter the official project dates.

| Milestone                                            | Planned / Actual Date | Test Focus                                                                                | Exit Criteria                                                                       |
| ---------------------------------------------------- | --------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Requirements and architecture documentation baseline |                       | SRS, SAD, ASR, FR, UCRS, and appendix documents available and reviewed.                   | Documentation is sufficient to derive functional test requirements.                 |
| Backend project and Spring Boot baseline             |                       | Backend build, basic application context, initial tests.                                  | Backend builds and tests run in CI.                                                 |
| Authentication backend implementation                |                       | Auth service, JWT behavior, security configuration, negative access paths.                | Authentication-related backend tests pass.                                          |
| Diary / daily-tracking backend implementation        |                       | Diary model, service, controller, repository, validation, error handling.                 | Diary CRUD and relevant negative paths are tested.                                  |
| Frontend Next.js baseline                            |                       | Frontend structure, build, lint, formatting, type checking.                               | Frontend CI checks pass.                                                            |
| Frontend validation and auth utility test baseline   |                       | Auth validation, state utilities, token utilities, backend error utilities, middleware.   | Frontend Jest tests pass.                                                           |
| Current coverage baseline                            |                       | Backend JaCoCo and frontend Jest coverage reports.                                        | Current coverage values are recorded in this test plan.                             |
| Manual regression baseline                           |                       | Critical flows manually checked using Appendix B.                                         | Critical manual checks are documented before release or submission.                 |
| Playwright E2E introduction                          |                       | Critical frontend UI flows including auth, daily tracking, navigation, and logout.        | P0 UI flows have Playwright tests in CI.                                            |
| Dashboard, timeline, and statistics test expansion   |                       | Feature-specific tests for dashboard, timeline, and statistics as implementation matures. | P1/P2 feature tests are added and pass.                                             |
| Release readiness test cycle                         |                       | Full automated test suite, coverage review, manual regression, defect review.             | CI passes, critical defects are resolved, and manual checklist has no open blocker. |

---

# 6. Deliverables

## 6.1 Test Model

The test model deliverables are:

| Deliverable                 | Owner Role                              | Delivered To | Delivery Location                                              |
| --------------------------- | --------------------------------------- | ------------ | -------------------------------------------------------------- |
| `Test-Plan.md`              | Test Manager / Documentation Maintainer | Project team | GitHub Wiki                                                    |
| Backend automated tests     | Backend Tester / Developer              | Project team | Backend test source tree and GitHub Actions                    |
| Frontend automated tests    | Frontend Tester / Developer             | Project team | Frontend test source tree and GitHub Actions                   |
| Manual regression checklist | Test Manager / Frontend Tester          | Project team | Appendix B of this document                                    |
| Playwright E2E test suite   | Frontend Tester / Developer             | Project team | Frontend test source tree and GitHub Actions, once implemented |

## 6.2 Test Logs

The required test-output deliverables for this plan are the backend and frontend coverage reports.

| Coverage Report                | Current Status | Current Result                                                     | Location / Command Reference                                                                                                  |
| ------------------------------ | -------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Backend JaCoCo coverage report | Available      | 97% instruction coverage, 86% branch coverage                      | Generated by backend Maven/JaCoCo test execution; HTML report typically available at `backend/target/site/jacoco/index.html`. |
| Frontend Jest coverage report  | Available      | 89.04% statements, 75.30% branches, 78.70% functions, 88.06% lines | Generated by frontend Jest coverage execution.                                                                                |

### Current Frontend Coverage Summary

| Metric      |     Current Coverage |
| ----------- | -------------------: |
| Statements  |               89.04% |
| Branches    |               75.30% |
| Functions   |               78.70% |
| Lines       |               88.06% |
| Test suites | 12 passed / 12 total |
| Tests       | 78 passed / 78 total |

### Current Backend Coverage Summary

| Metric               |    Current Coverage |
| -------------------- | ------------------: |
| Instruction coverage |                 97% |
| Branch coverage      |                 86% |
| Classes              |  14 total, 0 missed |
| Methods              |  51 total, 2 missed |
| Lines                | 202 total, 2 missed |

### Target Coverage Thresholds

The following thresholds should be used as desired targets for future work. They are not a replacement for meaningful test cases, negative-path testing, or security testing.

| Area                                     |                                                 Desired Target |
| ---------------------------------------- | -------------------------------------------------------------: |
| Backend instruction coverage             |                                                         >= 85% |
| Backend branch coverage                  |                                                         >= 75% |
| Frontend statement coverage              |                                                         >= 80% |
| Frontend branch coverage                 |                                                         >= 70% |
| Frontend function coverage               |                                                         >= 75% |
| Frontend line coverage                   |                                                         >= 80% |
| P0 changed backend business logic        | >= 85% line/instruction coverage with happy and negative paths |
| P0 changed frontend validation/API logic |             >= 80% line coverage with happy and negative paths |

### Useful Test and Coverage Commands

Project-wide commands:

```bash
pnpm run test
pnpm run build
```

Frontend commands:

```bash
pnpm -C frontend run lint:check
pnpm -C frontend run format:check
pnpm -C frontend build
pnpm -C frontend exec tsc --noEmit
pnpm -C frontend test
```

Backend commands:

```bash
node scripts/mvnw.js -q test
node scripts/mvnw.js -q clean package -DskipTests
```

Backend coverage report path:

```text
backend/target/site/jacoco/index.html
```

## 6.3 Defect Reports

Defects are recorded and tracked in the **YouTrack project `DermaTrack`**.

### Defect Workflow

The current workflow uses Scrum and Kanban boards with the following statuses:

1. **Open** — defect or task has been created and needs triage.
2. **In Progress** — work has started.
3. **Is Blocked** — work cannot continue until a dependency or external issue is resolved.
4. **Review** — fix or test change is ready for review.
5. **Done** — work has been completed and accepted.

### Required Defect Information

Each defect report should include:

- concise title;
- affected area, such as backend, frontend, CI, documentation, security, or E2E;
- steps to reproduce;
- expected result;
- actual result;
- environment, if relevant;
- severity or priority;
- related requirement or feature document, if applicable;
- screenshots, stack traces, coverage output, or logs when helpful;
- linked pull request or commit once fixed.

### Defect Severity Guidance

| Severity | Meaning                                                  | Example                                                        |
| -------- | -------------------------------------------------------- | -------------------------------------------------------------- |
| Blocker  | Prevents testing, build, or critical app usage.          | CI cannot run; app cannot start; login blocks all access.      |
| Critical | Breaks a P0 flow or security-sensitive behavior.         | Unauthorized access is allowed; diary entries cannot be saved. |
| Major    | Breaks a P1 flow or important validation/error behavior. | Registration validation accepts invalid data.                  |
| Minor    | Low-risk issue with workaround.                          | Incorrect helper text or minor layout issue.                   |
| Cosmetic | Visual or wording issue that does not affect behavior.   | Typo, spacing issue, non-blocking UI alignment problem.        |

---

# 7. Appendix A: Project Tasks

Below are the test-related tasks for the DermaTrack project.

## 7.1 Plan Test

- Identify requirements for test.
- Assess product and technical risk.
- Develop test strategy.
- Identify test resources.
- Create milestone schedule.
- Generate and maintain this test plan.

## 7.2 Design Test

- Identify test cases for each functional requirement.
- Identify backend unit and integration test coverage needs.
- Identify frontend Jest test coverage needs.
- Identify manual regression scenarios.
- Identify Playwright E2E scenarios for future implementation.
- Identify test data needs, including Datafaker-generated backend data where useful.

## 7.3 Implement Test

- Implement backend service, controller, repository, security, and model tests.
- Implement frontend validation, API utility, state utility, service, component utility, and middleware tests.
- Configure coverage reporting for backend and frontend.
- Configure GitHub Actions quality gates.
- Implement Playwright E2E tests for critical frontend UI flows when the relevant flows are stable.

## 7.4 Execute Test

- Run backend tests.
- Run frontend tests.
- Run linting, formatting, type checking, and build checks.
- Generate backend and frontend coverage reports.
- Execute manual regression checklist before release or major submission.
- Record defects in YouTrack.

## 7.5 Evaluate Test

- Review automated test results.
- Review backend and frontend coverage reports.
- Confirm that P0 flows include happy-path and negative-path coverage.
- Confirm that security-sensitive changes include negative access tests.
- Confirm that manual regression checks pass or that remaining failures are recorded in YouTrack.

## 7.6 Improve Test

- Add missing tests for untested or under-tested critical logic.
- Improve branch coverage in frontend API and backend security areas.
- Add Playwright E2E tests for critical UI flows.
- Expand dashboard, timeline, and statistics tests as those features mature.
- Review this test plan after major architecture, requirement, or feature changes.

---

# 8. Appendix B: Manual Regression Checklist

This checklist is used for manual verification of critical flows that are not yet fully covered by automated frontend or end-to-end tests.

## 8.1 General Setup

| Check                                                                              | Expected Result                      | Status |
| ---------------------------------------------------------------------------------- | ------------------------------------ | ------ |
| Backend starts successfully.                                                       | Backend API is reachable.            |        |
| Frontend starts successfully.                                                      | Next.js app is reachable.            |        |
| Test database is clean or contains known seed data.                                | Test results are reproducible.       |        |
| Browser dev tools show no unexpected critical console errors on initial page load. | No blocking frontend runtime errors. |        |

## 8.2 Registration

| Check                                                             | Expected Result                                                                 | Status |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------ |
| Open registration page.                                           | Registration UI loads.                                                          |        |
| Submit empty form.                                                | Required-field validation is shown.                                             |        |
| Enter invalid email.                                              | Email validation error is shown.                                                |        |
| Enter mismatching passwords, if password confirmation is present. | Password mismatch validation is shown.                                          |        |
| Enter valid registration data.                                    | Request is handled correctly and success or expected backend response is shown. |        |
| Navigate from registration to login.                              | Login page opens correctly.                                                     |        |

## 8.3 Login and Authentication

| Check                                        | Expected Result                                                  | Status |
| -------------------------------------------- | ---------------------------------------------------------------- | ------ |
| Open login page.                             | Login UI loads.                                                  |        |
| Submit empty form.                           | Required-field validation is shown.                              |        |
| Enter invalid credentials.                   | Error feedback is shown.                                         |        |
| Enter valid credentials.                     | User is authenticated and routed to the expected protected area. |        |
| Refresh authenticated page.                  | Authentication state is handled as expected.                     |        |
| Access protected page while unauthenticated. | User is redirected or blocked.                                   |        |

## 8.4 Logout

| Check                                | Expected Result                                   | Status |
| ------------------------------------ | ------------------------------------------------- | ------ |
| Trigger logout.                      | Authentication state and token state are cleared. |        |
| Access protected route after logout. | Access is blocked or redirected.                  |        |
| Browser refresh after logout.        | User remains logged out.                          |        |

## 8.5 Daily Tracking / Diary

| Check                                                           | Expected Result                                                    | Status |
| --------------------------------------------------------------- | ------------------------------------------------------------------ | ------ |
| Open daily tracking page.                                       | Daily tracking UI loads.                                           |        |
| Submit empty or incomplete form.                                | Validation errors are shown.                                       |        |
| Enter invalid date, including future date where disallowed.     | Date validation error is shown.                                    |        |
| Enter invalid image or unsupported file input where applicable. | Image/file validation error is shown.                              |        |
| Submit valid diary entry.                                       | Entry is saved successfully or expected success feedback is shown. |        |
| Backend returns validation error.                               | Frontend displays useful error feedback.                           |        |
| Backend returns server error.                                   | Frontend displays useful error feedback without crashing.          |        |
| Update an existing diary entry where supported.                 | Entry update is saved and visible.                                 |        |
| Delete an existing diary entry where supported.                 | Entry is deleted or removed from the visible list.                 |        |

## 8.6 Dashboard

| Check                                  | Expected Result                               | Status |
| -------------------------------------- | --------------------------------------------- | ------ |
| Open dashboard while authenticated.    | Dashboard loads.                              |        |
| Open dashboard without authentication. | Access is blocked or redirected.              |        |
| Dashboard has no data.                 | Empty state is displayed correctly.           |        |
| Dashboard has diary data.              | Relevant summary data is displayed correctly. |        |
| Dashboard data request fails.          | Error state is displayed correctly.           |        |

## 8.7 Timeline

| Check                              | Expected Result                              | Status |
| ---------------------------------- | -------------------------------------------- | ------ |
| Open timeline while authenticated. | Timeline page loads.                         |        |
| Timeline has no entries.           | Empty state is displayed correctly.          |        |
| Timeline has multiple entries.     | Entries are ordered and displayed correctly. |        |
| Timeline data request fails.       | Error state is displayed correctly.          |        |

## 8.8 Statistics

| Check                                     | Expected Result                                       | Status |
| ----------------------------------------- | ----------------------------------------------------- | ------ |
| Open statistics page while authenticated. | Statistics page loads.                                |        |
| Statistics have no data.                  | Empty state is displayed correctly.                   |        |
| Statistics have diary data.               | Statistics are calculated and displayed consistently. |        |
| Statistics data request fails.            | Error state is displayed correctly.                   |        |

## 8.9 Responsive / Mobile Checks

| Check                                | Expected Result                     | Status |
| ------------------------------------ | ----------------------------------- | ------ |
| Login page at mobile width.          | Layout remains usable and readable. |        |
| Registration page at mobile width.   | Layout remains usable and readable. |        |
| Daily tracking page at mobile width. | Form remains usable and readable.   |        |
| Navigation at mobile width.          | Navigation remains accessible.      |        |

## 8.10 CI and Quality Gates

| Check                                    | Expected Result                    | Status |
| ---------------------------------------- | ---------------------------------- | ------ |
| GitHub Actions backend test job passes.  | Backend tests pass.                |        |
| GitHub Actions frontend test job passes. | Frontend tests pass.               |        |
| Frontend lint check passes.              | No lint errors.                    |        |
| Frontend format check passes.            | No formatting violations.          |        |
| Frontend type check passes.              | TypeScript has no type errors.     |        |
| Frontend build passes.                   | Next.js production build succeeds. |        |
| Backend package/build passes.            | Backend package step succeeds.     |        |

---

# 9. Current Coverage Details

## 9.1 Frontend Tested Areas

The current frontend Jest suite includes 12 passing test suites and 78 passing tests. Covered areas include:

- `src/services/diary/__tests__/index.test.ts`
- `src/validation/auth/__tests__/form-utils.test.ts`
- `src/validation/auth/__tests__/index.test.ts`
- `src/context/auth/__tests__/state-utils.test.ts`
- `src/app/api/auth/__tests__/backend-error-utils.test.ts`
- `src/types/__tests__/errors.test.ts`
- `src/components/templates/daily-tracking/__tests__/utils.test.ts`
- `src/app/api/diary/__tests__/_utils.test.ts`
- `src/context/auth/__tests__/api.test.ts`
- `src/__tests__/middleware.test.ts`
- `src/components/atoms/Slider/__tests__/utils.test.ts`
- `src/app/api/auth/__tests__/token-utils.test.ts`

### Frontend Coverage by Area

| Area                                  | Statements | Branches | Functions |   Lines |
| ------------------------------------- | ---------: | -------: | --------: | ------: |
| All files                             |     89.04% |   75.30% |    78.70% |  88.06% |
| `app/api/auth`                        |     92.98% |   82.00% |    91.66% |  94.00% |
| `app/api/diary`                       |     74.50% |   59.37% |    50.00% |  70.73% |
| `components/atoms/Slider`             |     93.75% |   85.71% |   100.00% |  92.85% |
| `components/templates/daily-tracking` |     95.58% |   60.00% |   100.00% |  94.82% |
| `constants`                           |    100.00% |  100.00% |   100.00% | 100.00% |
| `context/auth`                        |     87.69% |   76.19% |    65.00% |  87.03% |
| `lib`                                 |     80.88% |   61.36% |    64.70% |  77.58% |
| `services/diary`                      |     79.31% |   62.06% |    66.66% |  81.48% |
| `types`                               |     92.30% |   86.07% |    92.30% |  91.22% |
| `validation/auth`                     |    100.00% |  100.00% |   100.00% | 100.00% |
| `validation/diary`                    |    100.00% |  100.00% |   100.00% | 100.00% |

## 9.2 Backend Tested Areas

The current backend JaCoCo report shows strong overall coverage.

| Package                                      | Instruction Coverage | Branch Coverage | Notes                                                           |
| -------------------------------------------- | -------------------: | --------------: | --------------------------------------------------------------- |
| Total                                        |                  97% |             86% | 21 missed instructions out of 798; 5 missed branches out of 38. |
| `de.dermatrack.backend.auth.jwt`             |                  93% |             77% | Main remaining backend coverage opportunity.                    |
| `de.dermatrack.backend.diary.api.controller` |                  93% |             n/a | Controller covered with minimal missed logic.                   |
| `de.dermatrack.backend.auth.service`         |                 100% |             92% | Strong coverage.                                                |
| `de.dermatrack.backend.diary.api.mapper`     |                 100% |             n/a | Fully covered.                                                  |
| `de.dermatrack.backend.diary.service`        |                 100% |            100% | Fully covered.                                                  |
| `de.dermatrack.backend.auth.api.controller`  |                 100% |             n/a | Fully covered.                                                  |
| `de.dermatrack.backend.auth.api.dto`         |                 100% |             n/a | Fully covered.                                                  |
| `de.dermatrack.backend.auth.model`           |                 100% |             n/a | Fully covered.                                                  |
| `de.dermatrack.backend.diary.model`          |                 100% |            100% | Fully covered.                                                  |

---

# 10. Test Priorities

| Priority | Meaning                                        | Examples                                                                                            |
| -------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| P0       | Must be tested for every relevant change.      | Authentication, logout, route protection, diary CRUD, daily tracking validation, security behavior. |
| P1       | Should be tested before release or submission. | Profile management, registration UI, frontend error handling, mobile layout, CI quality gates.      |
| P2       | Tested as features mature.                     | Dashboard, timeline, statistics, advanced UI states, future extended reports.                       |

---
