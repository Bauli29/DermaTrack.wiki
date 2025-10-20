# FR-006: Timeline Visualization

## Overview
The system shall display a calendar view with visual indicators for data entries and flare-ups with interactive date selection.

## Process
Users access a calendar view showing their tracking history. Days with data entries are marked with indicators (e.g., red dots), and days with flare-ups are color-coded by severity. Users can click on any date to view or edit that day's data.

## Mockup

<img width="720" height="512" alt="FR006MockUp" src="https://github.com/user-attachments/assets/c24b30f6-161b-447a-b87b-74085ca915b7" />

## Flow of Events

### Basic Flow - View Calendar
1. User navigates to Timeline Visualization page
2. System displays calendar for current month
3. System marks days with data entries (visual indicator)
4. System color-codes days with flare-ups based on severity
5. User views calendar overview

### Alternative Flow - Click Past Date with Data
1. User clicks on a past date that has data
2. System displays existing data below calendar
3. System shows "Edit" button
4. User clicks "Edit"
5. System navigates to Daily Tracking page (FR-007) with selected date
6. User can modify existing data

### Alternative Flow - Click Today without Data
1. User clicks on today's date (no data exists)
2. System shows "New Entry" button
3. User clicks "New Entry"
4. System navigates to Daily Tracking page (FR-007) with today's date
5. User can create new entry

### Alternative Flow - Click Today with Data
1. User clicks on today's date (data exists)
2. System displays existing data below calendar
3. System shows "Edit" button
4. User can view or edit today's data

### Alternative Flows
- **Navigate Months**: User can navigate to previous/next months
- **No Data in Month**: Calendar displays without indicators
- **Future Dates**: Clicking future dates shows message that entries can only be made for today or past

### Sequence Diagram

<img width="2756" height="1254" alt="FR006SequenceDiagramm" src="https://github.com/user-attachments/assets/fdcc7bad-2c9a-48dc-b924-8a81af66d407" />

## Special Requirements
- **Visual Indicators**: Red dot or similar marker for days with entries
- **Color Coding for Flare-ups**: 
  - Light yellow/orange: Mild flare-up
  - Medium orange: Moderate flare-up
  - Dark red: Severe flare-up
- Calendar must be responsive and touch-friendly
- Calendar must load within 2 seconds
- Color scheme must be accessible (colorblind-friendly)

## Preconditions
- User is logged in
- Timeline Visualization page is accessible

## Postconditions
- User can view tracking history visually including the uploaded images
- User can navigate to specific dates to view/edit data
- User can add an entry for the current date
- Calendar state is maintained during navigation

## Story Points
[9, to be estimated by development team]

## Related Use Cases
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)
- [FR-008: Viewing Statistics](FR-008-Viewing-Statistics)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
