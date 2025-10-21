# FR-008: Viewing Statistics

## 1. Introduction

### 1.1 Purpose
The purpose of this Use-Case Realization Specification is to document the implementation details, flows, and requirements for the statistics viewing functionality in the DermaTrack application.

### 1.2 Scope
This Use-Case Realization Specification covers the FR-008 Viewing Statistics use case from the DermaTrack Use Case Model. It affects data analysis services, visualization libraries, export functionality, statistical calculation algorithms, and user insights generation.

### 1.3 Definitions, Acronyms, and Abbreviations
- **Correlation**: Statistical relationship between factors and symptoms
- **Trigger**: Factor that correlates with worsening symptoms
- **Reliever**: Factor that correlates with improving symptoms
- **Time Period**: User-selected date range for analysis
- **Export**: Functionality to download data/visualizations

### 1.4 References
- [3. Specific Requirements](3-Specific-Requirements)
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)
- DermaTrack Database Schema
- DermaTrack UI Mockups (Appendix C)

### 1.5 Overview
The system shall display statistical summaries with time period selection, showing factors, symptoms, and their correlations. This document is organized into three main sections: Introduction (current section), Flow (section 2) describing the statistics viewing and analysis flows, and Derived Requirements (section 3) covering functional, non-functional, statistical analysis, visualization, export, performance, and UI/UX requirements.

## 2. Flow

### 2.1 Basic Flow
1. User navigates to Viewing Statistics page
2. System displays time period selector (default: last 30 days)
3. System calculates and displays:
   - Factor statistics
   - Symptom statistics
   - Correlation analysis
4. System generates charts and graphs
5. User views comprehensive statistics

### 2.2 Alternative Flows

#### Change Time Period
1. User selects different time period from dropdown
2. System recalculates all statistics for selected period
3. System updates all charts and visualizations
4. User views updated statistics

#### Export Data
1. User clicks "Export" button
2. User selects export format (CSV, PDF, PNG)
3. System generates export file
4. System downloads file to user's device
5. Data is exported

#### Filter Data
1. User applies filters (specific factors, symptoms, etc.)
2. System recalculates statistics based on filters
3. System updates visualizations
4. User views filtered statistics

#### No Data for Period
System displays message encouraging more tracking

#### Insufficient Data
System warns that correlations may not be meaningful (minimum 7 data points recommended)

### 2.3 Sequence Diagram

<img width="2806" height="1290" alt="FR008SequenceDiagramm" src="https://github.com/user-attachments/assets/2406f0fc-c689-4e90-a63e-6df3224775aa" />

### 2.4 Preconditions
- User is logged in
- User has tracking data for at least 7 days in system
- Viewing Statistics page is accessible
- Browser supports modern JavaScript for visualizations

### 2.5 Postconditions
- User gains insights into their condition patterns
- Statistics are accurately calculated and displayed
- User can export data if desired
- User understanding of triggers/relievers is enhanced

## 3. Derived Requirements

### 3.1 Functional Requirements
- **Time Period Options**: Last 7 days, 30 days, 3 months, 6 months, 1 year, custom range
- **Factor Statistics**: Frequency, most common factors
- **Symptom Statistics**:  average levels, improvement/worsening patterns
- **Correlation Analysis**: Factor-symptom correlations
- **Visualizations**: Line graphs (trends), bar charts (frequency),pie charts (distribution)

### 3.2 Non-Functional Requirements
- Page must load within 3 seconds
- Statistical calculations must complete within 2 seconds
- Charts must render within 1 second
- Support for large datasets (5+ years of data)

### 3.3 Statistical Analysis Requirements
- Correlation coefficients calculation (Pearson or Spearman)
- Minimum sample size warning (< 7 data points)
- tbc by the Team

### 3.4 Visualization Requirements
- Charts must be interactive and responsive
- Zoom and pan functionality for detailed analysis
- Hover tooltips with detailed information
- Color-coded indicators (green=good, red=bad)
- Accessible color schemes (colorblind-friendly)
- Legend and axis labels clearly visible

### 3.5 Performance Requirements
- Initial page load: < 3 seconds
- Time period change: < 2 seconds
- Chart rendering: < 1 second
- Efficient caching of calculated statistics

### 3.6 UI/UX Requirements
- Intuitive time period selector
- Clear section headers for different statistics
- Interactive legends (click to show/hide data series)
- Responsive layout for all screen sizes
- Loading indicators for async operations
- Error messages for insufficient data
- Accessible design 

## Mockup

<img width="720" height="512" alt="FR008MockUp" src="https://github.com/user-attachments/assets/1328ab22-acf8-4905-b767-3e4c5c2b4287" />

## Story Points
12

## Related Use Cases
- [FR-005: Dashboard](FR-005-Dashboard)
- [FR-006: Timeline Visualization](FR-006-Timeline-Visualization)
- [FR-007: Daily Tracking](FR-007-Daily-Tracking)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
