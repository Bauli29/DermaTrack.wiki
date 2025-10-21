# FR-005: Dashboard

## 1. Introduction

### 1.1 Purpose
The purpose of this Use-Case Realization Specification is to document the implementation details, flows, and requirements for the main dashboard functionality in the DermaTrack application.

### 1.2 Scope
This Use-Case Realization Specification covers the FR-005 Dashboard use case from the DermaTrack Use Case Model. It affects the main user interface, data aggregation services, navigation flow, and the overall user experience when accessing the application.

### 1.3 Definitions, Acronyms, and Abbreviations
- **Key Statistics**: 2-3 most important metrics displayed on dashboard
- **Quick Access**: One-click navigation to frequently used features

### 1.4 References
- [3. Specific Requirements](3-Specific-Requirements)
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)
- DermaTrack UI Mockups (Appendix C)

### 1.5 Overview
The system shall provide a dashboard with data collection overview, quick entry access, and key statistics summary. This document is organized into three main sections: Introduction (current section), Flow (section 2) describing the dashboard access and navigation flows, and Derived Requirements (section 3) covering functional, non-functional, performance, and UI/UX requirements.

## 2. Flow

### 2.1 Basic Flow
1. User logs in or navigates to dashboard
2. System calculates days/weeks of data collection
3. System retrieves recent statistics
4. System displays dashboard with:
   - Data collection duration
   - "New Entry" button
   - 2-3 key statistics
   - Quick insights
5. User views overview

### 2.2 Alternative Flows

#### New Entry
1. User clicks "New Entry" button on dashboard
2. System navigates to Daily Tracking page (FR-007)
3. User can create new tracking entry

#### No Data Yet
Dashboard displays welcome message and encourages first entry

#### Incomplete Data
Dashboard highlights days without entries

### 2.3 Sequence Diagram

<img width="2744" height="1062" alt="FR005SequenceDiagramm" src="https://github.com/user-attachments/assets/00f086f4-c23a-4dab-a225-5b2e34b1f990" />

### 2.4 Preconditions
- User is logged in
- User has access to dashboard

### 2.5 Postconditions
- User has overview of their tracking data
- User can directly add a new entry
- User can quickly navigate to other features through the header
- Dashboard statistics are up-to-date

## 3. Derived Requirements

### 3.1 Functional Requirements
- Dashboard must display total days/weeks of data collection
- "New Entry" button must navigate to Daily Tracking page (FR-007)
- Key statistics must include:
  - Symptom trends (improving, stable, worsening)
  - Most common triggers identified
- Dashboard must refresh data on each visit

### 3.2 Non-Functional Requirements
- Dashboard must load within 2 seconds
- Statistics calculations must be optimized for performance
- Dashboard must support offline caching for basic view

### 3.3 Performance Requirements
- Initial page load: < 2 seconds
- Statistics calculation: < 500ms
- Support for up to 5 years of tracking data
- Caching strategy for frequently accessed statistics

### 3.4 UI/UX Requirements
- Dashboard must be responsive for mobile and desktop
- Data visualization must be clear and user-friendly
- Color-coded indicators for trends (green=improving, yellow=stable, red=worsening)
- Prominent "New Entry" call-to-action button
- Intuitive navigation to all major features
- Accessible design
- Loading indicators for async data

## Mockup

<img width="720" height="512" alt="FR005MockUp" src="https://github.com/user-attachments/assets/0197275b-13e1-4336-ba59-4a893d365edb" />

## Story Points
8

## Related Use Cases
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
