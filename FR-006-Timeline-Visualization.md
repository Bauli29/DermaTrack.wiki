# FR-006: Timeline Visualization

## 1. Introduction

### 1.1 Purpose
The purpose of this Use-Case Realization Specification is to document the implementation details, flows, and requirements for the timeline visualization functionality in the DermaTrack application.

### 1.2 Scope
This Use-Case Realization Specification covers the FR-006 Timeline Visualization use case from the DermaTrack Use Case Model. It affects the calendar UI component, data retrieval services, visualization rendering, and navigation to daily tracking entries.

### 1.3 Definitions, Acronyms, and Abbreviations
- **Flare-up**: Period of worsening symptoms
- **Visual Indicator**: Graphical marker (dot, badge) showing data entry exists
- **Color Coding**: Using color intensity to represent severity levels

### 1.4 References
- [3. Specific Requirements](SRS#3-specific-requirements)
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)
- DermaTrack UI Mockups (Appendix C)
- WCAG 2.1 Color Contrast Guidelines

### 1.5 Overview
The system shall display a calendar view with visual indicators for data entries and flare-ups with interactive date selection. This document is organized into three main sections: Introduction (current section), Flow (section 2) describing the calendar interaction flows and diagrams, and Derived Requirements (section 3) covering functional, non-functional, accessibility, UI/UX, and performance requirements.

## 2. Flow

### 2.1 Basic Flow - View Calendar
1. User navigates to Timeline Visualization page
2. System displays calendar for current month
3. System marks days with data entries (visual indicator)
4. System color-codes days with flare-ups based on severity
5. User views calendar overview

### 2.2 Alternative Flows

#### Click Past Date with Data
1. User clicks on a past date that has data
2. System displays existing data below calendar
3. System shows "Edit" button
4. User clicks "Edit"
5. System navigates to Daily Tracking page (FR-007) with selected date
6. User can modify existing data

#### Click Today without Data
1. User clicks on today's date (no data exists)
2. System shows "New Entry" button
3. User clicks "New Entry"
4. System navigates to Daily Tracking page (FR-007) with today's date
5. User can create new entry

#### Click Today with Data
1. User clicks on today's date (data exists)
2. System displays existing data below calendar
3. System shows "Edit" button
4. User can view or edit today's data

#### Navigate Months
User can navigate to previous/next months using navigation arrows

#### No Data in Month
Calendar displays without indicators

#### Future Dates
Clicking future dates shows message that entries can only be made for today or past

### 2.3 Sequence Diagram

<img width="2756" height="1254" alt="FR006SequenceDiagramm" src="Images/FR006SequenceDiagramm.png" />

### 2.4 Preconditions
- User is logged in
- Timeline Visualization page is accessible
- User has browser with JavaScript enabled

### 2.5 Postconditions
- User can view tracking history visually including the uploaded images
- User can navigate to specific dates to view/edit data
- User can add an entry for the current date
- Calendar state is maintained during navigation

### 2.6 Activity Diagram

```mermaid
flowchart TD
A(["User opens DermaTrack"]) --> B["Sees Monthly Timeline"]
B --> C{"Data logged this month?"}
C -- No --> D["Empty timeline with “No entries yet” message"]
D --> AE["User taps “Add Entry” button"]
AE --> AF["User adds first entry for the month"]
AF --> E["Calendar with colored indicators for each day"]
C -- Yes --> E
E --> Fork1["Fork: User actions in parallel"]
Fork1 --> F["User taps “Next” or “Previous” month"] & H["User taps on a specific date"] & P["User taps “Add Entry” from the calendar screen"]
F --> G["Calendar updates to show the selected month"]
G --> Join1["Join: Updated Calendar View"]
H --> I{"Is the date in the future?"}
I -- Yes --> J["Message appears: “You can’t add entries for future dates.”"]
J --> Join1
I -- No --> K{"Is it today’s date?"}
K -- Yes --> L["Show “Add Entry” or “Edit Entry” buttons"]
L --> Join1
K -- No --> M["Daily summary opens for that date"]
M --> N["User views or edits logged symptoms, notes, and factors"]
N --> Join1
P --> Q["Entry form opens for today’s date"]
Q --> R["User saves new entry"]
R --> Join1
Join1 --> S(["User sees updated calendar with new indicators"])
S --> n1["Untitled Node"]
n2["Small Circle"] --> A
Fork1@{ shape: fork}
Join1@{ shape: fork}
n1@{ shape: fr-circ}
n2@{ shape: sm-circ}
style Fork1 fill:#000000
style Join1 fill:#000000
style n1 stroke:#000000
style n2 fill:#000000,stroke:#000000
```

## 3. Derived Requirements

### 3.1 Functional Requirements
- Visual Indicators: Red dot or similar marker for days with entries
- Color Coding for Flare-ups
- Calendar must support navigation between months and years
- Clicking date must display relevant data summary including uploaded images
- Edit/New Entry buttons must navigate to Daily Tracking with correct date

### 3.2 Non-Functional Requirements
- Calendar must load within 2 seconds
- Calendar must render up to 1 year of data efficiently
- Smooth transitions between months

### 3.4 UI/UX Requirements
- Calendar must be responsive and touch-friendly
- Intuitive month navigation (arrows, month/year selector)
- Clear visual differentiation between past, present, and future dates
- Hover/touch feedback for interactive dates
- Loading states for data retrieval
- Smooth animations and transitions

### 3.5 Performance Requirements
- Initial calendar render: < 2 seconds
- Month navigation: < 500ms
- Data summary display: < 300ms
- Support for 5+ years of historical data
- Efficient data caching strategy

## Mockup

<img width="720" height="512" alt="FR006MockUp" src="Images/FR006MockUp.png" />

## Story Points
9

## Related Use Cases
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)

## Back to
[3. Specific Requirements](SRS#3-specific-requirements)
