# FR-007: Daily Tracking of Factors & Symptoms with a Questionnaire

## 1. Introduction

### 1.1 Purpose
The purpose of this Use-Case Realization Specification is to document the implementation details, flows, and requirements for the daily tracking questionnaire functionality in the DermaTrack application.

### 1.2 Scope
This Use-Case Realization Specification covers the FR-007 Daily Tracking use case from the DermaTrack Use Case Model. It affects the data entry interface, image upload services, form validation mechanisms, database storage, and the overall data collection workflow.

### 1.3 Definitions, Acronyms, and Abbreviations
- **Factor**: External or internal condition that may affect symptoms (diet, stress, weather, etc.)
- **Symptom Severity**: Standardized measurement of symptom intensity
- **Questionnaire**: Structured form for daily data entry
- **Auto-save**: Automatic draft saving (future enhancement)

### 1.4 References
- [3. Specific Requirements](SRS#3-specific-requirements)
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)
- DermaTrack Database Schema
- DermaTrack UI Mockups (Appendix C)

### 1.5 Overview
The system shall provide a daily questionnaire for tracking factors and symptoms with image upload and save/discard functionality. This document is organized into three main sections: Introduction (current section), Flow (section 2) describing the data entry process flows and diagrams, and Derived Requirements (section 3) covering functional, non-functional, data validation, image handling, UI/UX, and performance requirements.

## 2. Flow

### 2.1 Basic Flow - New Entry
1. User navigates to Daily Tracking page (from dashboard or calendar)
2. System displays questionnaire with current/selected date
3. User records factors (diet, stress, weather, medication, etc.)
4. User logs symptom severity on standardized scale
5. User optionally uploads symptom images
6. User clicks "Save" button
7. System validates input
8. System saves data with timestamp
9. System navigates to Timeline Visualization (FR-006)
10. Entry is saved

### 2.2 Alternative Flows

#### Edit Existing Entry
1. User accesses Daily Tracking page with existing data
2. System pre-fills form with existing data
3. User modifies desired fields
4. User clicks "Save"
5. System validates and updates data
6. System navigates to Timeline Visualization
7. Entry is updated

#### Discard Changes
1. User is filling out questionnaire
2. User clicks "Discard Changes" button
3. System displays confirmation dialog
4. User confirms discard
5. System navigates back to previous page
6. No data is saved

#### Validation Error
System highlights invalid fields and prompts correction

#### Image Upload Failure
System displays error and allows retry

#### Incomplete Form
System warns user before saving (optional fields may be empty)

### 2.3 Sequence Diagram

<img width="2424" height="1886" alt="FR007SequenceDiagramm" src="Images/FR007SequenceDiagramm.png" />

### 2.4 Preconditions
- User is logged in
- Dashboard and Calendar is accessible
- Daily Tracking page is accessible
- Date for tracking is today or in the past
- Browser supports file upload

### 2.5 Postconditions
- Questionnaire data is saved to database
- User is navigated to appropriate page based on action (Discard/Save)
- Data is available for viewing in Timeline and Statistics
- Images are stored securely

### 2.6 Activity Diagram

```mermaid
flowchart TD
n1["Start"] --> A(["User opens Daily Tracking page"])
A --> B["Sees questionnaire with current or selected date"]
B --> K{"Existing entry for this date?"}
K -- Yes --> L["Sees pre-filled form with existing data"]
L --> M["User edits one or more fields"]
M --> C["User records daily factors such as diet, stress, weather, and medication"]
K -- No --> C
C --> Fork1["Fork: Parallel User Actions"]
Fork1 --> D["User logs symptom severity using a standardized scale"] & N["User clicks Discard Changes button"]
D --> E["User optionally uploads symptom images"]
E --> F["User clicks Save button"]
F --> H["Entry is confirmed and saved"]
H --> I["User is redirected to the Timeline Visualization"]
I --> J(["End: Entry saved successfully"])
J --> Join1["Join: Return to previous page"]
N --> O["Confirmation dialog is shown"]
O --> P{"User confirms discard?"}
P -- Yes --> Join1
P -- No --> R["User continues editing"]
R --> C
Join1 --> Q["User returns to previous page"]
Q --> n2["Untitled Node"]
n1@{ shape: start}
Fork1@{ shape: fork}
Join1@{ shape: fork}
n2@{ shape: fr-circ}
style n1 fill:#000000
style Fork1 fill:#000000
style Join1 fill:#000000
style n2 stroke:#000000
```

## 3. Derived Requirements

### 3.1 Functional Requirements
- **Trackable Factors**: Diet, stress level, weather conditions, medication, sleep quality, custom factors (tbc by the Team)
- **Symptom Severity Scale**: 0-10 numeric scale or categorical (None, Mild, Moderate, Severe)
- **Image Upload**: Support JPEG, PNG; max 5 images per entry; max 5MB per image
- **Timestamp**: All entries stored with precise timestamp (date + time)
- Form must support both new entries and editing existing entries
- Discard button must show confirmation dialog

### 3.2 Non-Functional Requirements
- Form must load within 1 second
- Image upload must provide progress indicator
- Save operation must complete within 2 seconds
- Auto-save draft functionality (optional enhancement)

### 3.3 Data Validation Requirements
- Date must not be in the future
- Symptom severity must be within valid range (0-10)
- Image file size validation (max 5MB per image)
- Image format validation (JPEG, PNG only)
- Factor values must be within acceptable ranges
- Required fields must be completed before save

### 3.4 Image Handling Requirements
- Images must be compressed before upload (if > 2MB)
- Images must be stored securely with encryption
- Image metadata (EXIF) must be stripped for privacy
- Thumbnail generation for display in timeline
- Support for image deletion/replacement
- Alt text generation for accessibility

### 3.5 UI/UX Requirements
- Form must be accessible and user-friendly
- Clear indication of required vs. optional fields
- Real-time validation feedback
- Mobile-responsive design
- Clear visual grouping of related fields
- Accessible design 

### 3.6 Performance Requirements
- Form rendering: < 1 second
- Image upload: < 5 seconds per image
- Save operation: < 2 seconds
- Validation feedback: real-time (< 100ms)

## Mockup

<img width="720" height="512" alt="FR007MockUp" src="Images/FR007MockUp.png" />

## Story Points
8

## Related Use Cases
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)

## Back to
[3. Specific Requirements](SRS#3-specific-requirements)
