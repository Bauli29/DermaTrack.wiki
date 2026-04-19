# Refactoring Summary Based on Clean Code Principles

## Purpose of this Document
This document is structured so that multiple team members can add their own refactoring contributions over time.

Each section describes one refactoring area and can be extended independently.

---

## 1. Backend Refactoring

### 1.1 Context
We refactored parts of the backend to improve maintainability, clarity, and consistency between technical layers.

### 1.2 What Was Changed

#### Profile setup was simplified
We now use three profiles with clear responsibilities:
- `local-h2`: local development with H2 and mock data
- `local`: local development against a real database
- `prod`: production runtime

The old `dev` profile was removed because it overlapped with other profiles and did not provide enough additional value.

#### Configuration overlap was reduced
Before the refactoring, configuration was spread across multiple places and partially duplicated.

Now:
- shared defaults stay in the base configuration
- environment-specific values stay in the corresponding profile file

This makes the setup easier to understand and safer to change.

#### Production authentication was aligned with business logic
Before the change:
- authentication in production used an in-memory user
- diary write operations resolved users from the database

This could lead to inconsistent behavior:
- login succeeds
- write operations fail because the authenticated username does not exist in the database

What we changed:
- production authentication now uses persisted database users
- login and domain logic now use the same source of truth
- bootstrap logic was added so an auth user can be created at startup from config values if needed

#### API contracts were separated from persistence models
Previously, controller endpoints accepted JPA entities directly as request bodies.

Why this was risky:
- API contract was tightly coupled to the database model
- changes to persistence could accidentally affect the API
- clients could write fields that should not be part of the public contract

What we changed:
- introduced dedicated request and response DTOs
- added mapper logic between DTOs and entities
- controllers now use DTOs at the API boundary
- services and repositories still use entities internally

### 1.3 Why We Did It
- make environment behavior easier to understand and maintain
- prevent production issues caused by mismatched auth and business logic
- keep API contracts stable and easier to evolve
- improve onboarding through clearer responsibilities and boundaries

### 1.4 Clean Code Principles Applied
- Single Responsibility Principle
- Information Hiding Principle
- Keep It Simple
- Don’t Repeat Yourself
- Integration Operation Segregation Principle
- Root Cause Analysis

### 1.5 Result
This backend refactoring improved readability, maintainability, and runtime consistency without adding unnecessary complexity.

---

## 2. Frontend Refactoring

### 2.1 Context
[Add the frontend refactoring contribution here.]

### 2.2 What Was Changed
- [Describe the exact files or areas that were refactored.]
- [Explain what was changed technically.]
- [Mention any important decisions or tradeoffs.]

### 2.3 Why We Did It
- [Explain the motivation.]
- [Describe the problem the refactoring solved.]

### 2.4 Clean Code Principles Applied
- [List the principles that apply.]
- [Explain briefly how they were applied.]

### 2.5 Result
- [Summarize the outcome of the refactoring.]

---

## 3. Other Refactoring Contributions

### 3.1 Context
This section is reserved for additional team contributions.

### 3.2 What Was Changed
- [Add another dev’s refactoring summary here.]
- [Add further contributions as needed.]

### 3.3 Result
- [Summarize the effect of the additional refactoring.]

---

## 4. Overall Outcome
The refactoring work improved code clarity, reduced unnecessary coupling, and made the project easier to maintain and extend.

The document structure is intentionally modular so that additional refactoring contributions can be added without rewriting the existing summary.