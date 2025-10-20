# FR-008: Viewing Statistics

## Overview
The system shall display statistical summaries with time period selection, showing factors, symptoms, and their correlations.

## Process
Users access the statistics page to analyze their tracking data. They select a time period (e.g., last 30 days) and view comprehensive statistics about factors, symptoms, and correlations. Data is presented through charts, graphs, and summaries. Users can export data for external analysis.

## Mockup

<img width="720" height="512" alt="FR008MockUp" src="https://github.com/user-attachments/assets/1328ab22-acf8-4905-b767-3e4c5c2b4287" />

## Flow of Events

### Basic Flow
1. User navigates to Viewing Statistics page
2. System displays time period selector (default: last 30 days)
3. System calculates and displays:
   - Factor statistics
   - Symptom statistics
   - Correlation analysis
4. System generates charts and graphs
5. User views comprehensive statistics

### Alternative Flow - Change Time Period
1. User selects different time period from dropdown
2. System recalculates all statistics for selected period
3. System updates all charts and visualizations
4. User views updated statistics

### Alternative Flow - Export Data
1. User clicks "Export" button
2. User selects export format (CSV, PDF, PNG)
3. System generates export file
4. System downloads file to user's device
5. Data is exported

### Alternative Flow - Filter Data
1. User applies filters (specific factors, symptoms, etc.)
2. System recalculates statistics based on filters
3. System updates visualizations
4. User views filtered statistics

### Alternative Flows
- **No Data for Period**: System displays message encouraging more tracking
- **Insufficient Data**: System warns that correlations may not be meaningful

### Sequence Diagram

<img width="2806" height="1290" alt="FR008SequenceDiagramm" src="https://github.com/user-attachments/assets/2406f0fc-c689-4e90-a63e-6df3224775aa" />

## Special Requirements
- **Time Period Options**: Last 7 days, 30 days, 3 months, 6 months, 1 year, custom range
- **Factor Statistics**: Frequency, patterns, most common factors, consistency analysis
- **Symptom Statistics**: Severity trends, frequency, average levels, improvement/worsening patterns
- **Correlation Analysis**: Factor-symptom correlations, trigger identification, reliever identification, correlation strength indicators
- **Visualizations**: Line graphs (trends), bar charts (frequency), heatmaps (correlations), pie charts (distribution)
- **Export Formats**: CSV (raw data), PDF (reports), PNG/JPEG (charts)
- Page must load within 3 seconds
- Charts must be interactive and responsive

## Preconditions
- User is logged in
- User has tracking data for at least 7 days in system
- Viewing Statistics page is accessible

## Postconditions
- User gains insights into their condition patterns
- Statistics are accurately calculated and displayed
- User can export data if desired

## Story Points
[12, to be estimated by development team]

## Related Use Cases
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
