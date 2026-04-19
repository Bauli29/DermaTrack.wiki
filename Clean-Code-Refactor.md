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

We refactored several frontend areas to eliminate duplication, fix accessibility issues, and remove magic numbers. The work covered shared validation logic, shared styled components, atom component behavior, and layout constants.

### 2.2 What Was Changed

#### Validation logic was extracted into a shared module

`validateEmail`, `validatePassword`, and `validateConfirmPassword` were copy-pasted into both `LoginTemplate` and `RegistrationTemplate`. They are now exported from a single shared module at `validation/auth/index.ts` and imported by both templates.

#### Shared styled components were extracted

`PageWrapper`, `Label`, and `SignInPrompt` were duplicated across the login, registration, and test-template style files. They are now defined once in `components/templates/shared/styles.ts` and re-exported with aliases. The `Card` wrapper was removed from both templates — the form renders flat inside the page wrapper instead.

#### Button accessibility was fixed

All three variants (`primary`, `secondary`, `danger`) used `theme.colors.text` as the foreground color against colored backgrounds, failing the WCAG AA contrast ratio. Text color was changed to `#ffffff`. Disabled buttons previously used `pointer-events: none`, blocking tooltips and cursor styling; replaced with `cursor: not-allowed` and `opacity: 0.6`. A `&:focus-visible` outline was added — previously keyboard focus had no visible indicator. The `:hover` selector was narrowed to `&:hover:not(:disabled)` to prevent the brightness filter from applying to disabled buttons.

The folder was also renamed from `button` to `Button` to match the PascalCase convention of the other atom folders. All five import sites were updated.

#### Slider keyboard navigation and labeling were added

The `Slider` component had ARIA value attributes but was missing `aria-label` and had no keyboard support. `aria-label` was added with a `'Slider'` fallback. A `handleKeyDown` handler was wired to the thumb supporting arrow keys, `Home`, and `End`. All six instances in the daily tracking template received descriptive `aria-label` props.

#### Input labels were semantically associated with their fields

The `Input` molecule rendered its label as a `<p>` element, so clicking it did not focus the input and screen readers could not announce it. The label now renders as a `<label>` with `htmlFor` pointing to the input's `useId()`-generated id. `htmlFor` was also added to `ITextProps` to satisfy TypeScript.

#### File input was made accessible

The raw `<input type='file'>` was replaced with a `FileInputLabel` wrapper that visually hides the native input via the CSS clip pattern, keeping it reachable by keyboard and screen readers. A `&:focus-within` outline activates when the hidden input is focused. The image preview list key was also changed from array index to a composite of `file.name`, `file.size`, and index to prevent incorrect DOM reuse on removal.

#### Layout height constants were moved to CSS variables

The value `64` for header and navbar height appeared as a magic number in three files with no visible link between them. Two CSS custom properties (`--header-height` and `--navbar-height`) are now declared once in a `:root` block in `global-style.ts`. The header and navbar style files reference these variables with a pixel fallback value.

#### App metadata and viewport were declared

The Next.js root layout had no `<title>`, no `<meta name="description">`, and no viewport meta tag. The `metadata` and `viewport` exports were added to `layout.tsx`. The viewport export sets `width=device-width`, `initialScale=1`, and `userScalable=false`, which is appropriate for this mobile-only application.

### 2.3 Why We Did It

- Duplicated validation logic and styled components were error-prone: a bug fix or style change in one copy did not automatically apply to the other.
- The button accessibility issues (contrast, focus, disabled behavior) caused real usability problems for keyboard users and users with visual impairments.
- The `<p>` label and missing keyboard support on the slider were semantic errors that broke standard HTML behavior expected by assistive technologies.
- The magic number `64` was a maintenance trap: there was no indication that three files needed to change together.
- Missing metadata and viewport tags are standard requirements for any web application.

### 2.4 Clean Code Principles Applied

- **Don't Repeat Yourself**: validation functions and shared styled components were defined once instead of being duplicated across templates.
- **Single Responsibility Principle**: the shared validation module and shared styles module each have one clear purpose.
- **Keep It Simple**: the `Card` nesting layer in login and registration was removed because it added structure without purpose.
- **Root Cause Analysis**: accessibility issues were fixed in the component itself rather than worked around at usage sites. The CSS variable approach fixes the magic number problem at its source.
- **Meaningful Names**: the `button` folder was renamed to `Button` to match the established PascalCase convention in the atoms layer.

### 2.5 Result

The frontend refactoring eliminated all duplicated validation and styling code across the template layer, made the `Button`, `Slider`, and `Input` components fully keyboard-accessible and screen-reader compatible, and replaced scattered magic numbers with a single source of truth. No functional behavior or visual output was changed outside of the targeted fixes.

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
