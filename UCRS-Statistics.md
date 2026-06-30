## 3. Use Case: User Views Statistics (Viewing Statistics)

### Current Status

Implemented in the current codebase with one known gap.

- Frontend route: `/statistics`
- Main frontend template: `frontend/src/components/templates/statistics`
- Frontend service: `frontend/src/services/statistics`
- Backend controller: `StatisticsController` under `/api/statistics`
- Implemented backend endpoints:
  - `GET /api/statistics/psyche-symptoms`
  - `GET /api/statistics/symptoms`
  - `GET /api/statistics/correlation`
- Known gap: there is no backend `/api/statistics/factor-impacts` endpoint.

### Step-by-Step Realization

**Frontend**

1. The user opens `/statistics`.
2. `StatisticsTemplate` initializes a date range, defaulting to the recent 7-day preset.
3. The user can switch between 7-day, 14-day, or custom date ranges.
4. The user can choose the correlation main category:
   - `care-products`
   - `nutrition`
   - `contact-factors`
   - `health-factors`
5. The frontend loads all chart data with `startDate`, `endDate`, and `mainCategory` query parameters.
6. Charts are rendered through Highcharts.
7. Loaded statistics can be exported client-side as CSV, and individual charts can be exported as PNG/PDF through Highcharts offline exporting.

**Backend**

1. `StatisticsController` receives authenticated chart requests.
2. `StatisticsService` resolves the user and date range.
3. Diary entries are loaded from `IDiaryEntryRepository`.
4. `WeightedSymptomCalculator` computes the weighted symptom score used by psyche/symptom trends.
5. `CorrelationCalculator` computes correlations for the selected main category.
6. Mapper classes return `HighchartsModel` responses shaped for frontend rendering.
7. Correlation can return HTTP `422` when there is not enough data.

**Database**

- Statistics read from `diary_entry` and element collection tables.
- Date filtering uses the diary entry `entry_date` range.

### Sequence

```mermaid
sequenceDiagram
    participant User
    participant StatisticsPage as StatisticsTemplate
    participant StatsFE as Frontend statistics service
    participant StatsAPI as StatisticsController
    participant StatsService as StatisticsService
    participant Repo as IDiaryEntryRepository
    participant DB as Database

    User->>StatisticsPage: Open statistics view
    StatisticsPage->>StatsFE: Fetch charts for startDate/endDate/mainCategory
    StatsFE->>StatsAPI: GET /api/statistics/psyche-symptoms
    StatsFE->>StatsAPI: GET /api/statistics/symptoms
    StatsFE->>StatsAPI: GET /api/statistics/correlation
    StatsAPI->>StatsService: Build chart model
    StatsService->>Repo: Load diary entries for current user/date range
    Repo->>DB: Query diary_entry and collections
    DB-->>Repo: Entries
    Repo-->>StatsService: Entries
    StatsService-->>StatsAPI: HighchartsModel
    StatsAPI-->>StatisticsPage: Chart data
```

### Important Constraints

- The current API does not use `GET /api/statistics?period=...`.
- Supported date query parameters are `startDate` and `endDate`.
- Correlation additionally supports `mainCategory`; default is `care-products`.
- The backend returns chart data only. CSV, PNG, and PDF exports are frontend/client-side operations.
