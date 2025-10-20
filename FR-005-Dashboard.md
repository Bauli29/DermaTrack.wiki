# FR-005: Dashboard

## Overview
The system shall provide a dashboard with data collection overview, quick entry access, and key statistics summary.

## Process
When users log in or navigate to the dashboard, the system displays an overview of their tracking journey including collection duration, quick access to create new entries, and a summary of 2-3 key statistics that provide insights into their condition patterns.

## Mockup

<img width="720" height="512" alt="FR005MockUp" src="https://github.com/user-attachments/assets/0197275b-13e1-4336-ba59-4a893d365edb" />

## Flow of Events

### Basic Flow
1. User logs in or navigates to dashboard
2. System calculates days/weeks of data collection
3. System retrieves recent statistics
4. System displays dashboard with:
   - Data collection duration
   - "New Entry" button
   - 2-3 key statistics
   - Quick insights
5. User views overview

### Alternative Flow - New Entry
1. User clicks "New Entry" button on dashboard
2. System navigates to Daily Tracking page (FR-007)
3. User can create new tracking entry

### Alternative Flows
- **No Data Yet**: Dashboard displays welcome message and encourages first entry
- **Incomplete Data**: Dashboard highlights days without entries

### Sequence Diagram

<img width="2744" height="1062" alt="FR005SequenceDiagramm" src="https://github.com/user-attachments/assets/00f086f4-c23a-4dab-a225-5b2e34b1f990" />

## Special Requirements
- Dashboard must load within 2 seconds
- Statistics must be calculated in real-time
- Key statistics should include:
  - Symptom trends (improving, stable, worsening)
  - Most common triggers identified
  - Data tracking adherence rate
- Dashboard must be responsive for mobile and desktop
- Data visualization must be clear and user-friendly

## Preconditions
- User is logged in
- User has access to dashboard

## Postconditions
- User has overview of their tracking data
- User can directly add a new entry
- User can quickly navigate to other features through the header
- Dashboard statistics are up-to-date

## Story Points
[8, to be estimated by development team]

## Related Use Cases
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
