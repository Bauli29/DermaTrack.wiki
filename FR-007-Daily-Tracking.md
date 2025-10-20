# FR-007: Daily Tracking of Factors & Symptoms with a Questionnaire

## Overview
The system shall provide a daily questionnaire for tracking factors and symptoms with image upload and save/discard functionality.

## Process
Users complete a daily questionnaire to record factors (diet, stress, weather, medication, etc.) and symptom severity. They can upload images of their symptoms. After completing the form, users can save the data (navigates to calendar) or discard changes (returns to previous page).

## Mockup

<img width="720" height="512" alt="FR007MockUp" src="https://github.com/user-attachments/assets/9f2e34a4-d2d0-4108-a958-53e7dae9e70d" />

## Flow of Events

### Basic Flow - New Entry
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

### Alternative Flow - Edit Existing Entry
1. User accesses Daily Tracking page with existing data
2. System pre-fills form with existing data
3. User modifies desired fields
4. User clicks "Save"
5. System validates and updates data
6. System navigates to Timeline Visualization
7. Entry is updated

### Alternative Flow - Discard Changes
1. User is filling out questionnaire
2. User clicks "Discard Changes" button
3. System displays confirmation dialog
4. User confirms discard
5. System navigates back to previous page
6. No data is saved

### Alternative Flows
- **Validation Error**: System highlights invalid fields and prompts correction
- **Image Upload Failure**: System displays error and allows retry
- **Incomplete Form**: System warns user before saving

### Sequence Diagram

<img width="2424" height="1886" alt="FR007SequenceDiagramm" src="https://github.com/user-attachments/assets/73f60dea-8fef-46a2-a41b-9a13dae0d5aa" />


## Special Requirements
- **Trackable Factors**: Diet, stress level, weather conditions, medication, sleep quality, physical activity, environmental factors, custom factors
- **Symptom Severity Scale**: 0-10 numeric scale or categorical (None, Mild, Moderate, Severe)
- **Image Upload**: Support JPEG, PNG; max 5 images per entry; max 5MB per image
- **Timestamp**: All entries stored with precise timestamp
- Form must be accessible and user-friendly
- Auto-save draft functionality (optional enhancement)

## Preconditions
- User is logged in
- Dashboard and Calendar is accesible
- Daily Tracking page is accessible
- Date for tracking is today or in the past

## Postconditions
- Questionnaire data is saved to database
- User is navigated to appropriate page based on action (Discrad/Save)
- Data is available for viewing in Timeline and Statistics

## Story Points
[8, to be estimated by development team]

## Related Use Cases
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
