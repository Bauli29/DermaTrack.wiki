
## **3. Use Case: User views statistics (Viewing Statistics)**

### Step-by-Step Realization

**Frontend:**

* User navigates to the Viewing Statistics page (`/statistics`).
* The `StatisticsPage` component requests aggregated data for a selected time period via the `StatisticsService`.
* The UI displays charts and statistics (factors, symptoms, correlations).

**Backend:**

* `StatisticsService` calls the backend API (`GET /api/statistics?period=...`).
* `StatisticsController` receives the request and calls `StatisticsService` (backend).
* `StatisticsService` aggregates data using `DiaryEntryRepository` and performs statistical calculations.

**Database:**

* The repository fetches relevant diary entries and factor/symptom data.

**Response:**

* Backend returns computed statistics and chart data.
* Frontend renders interactive charts and summaries.

```mermaid
sequenceDiagram
    participant User
    participant StatisticsPage
    participant StatisticsService (FE)
    participant StatisticsController
    participant StatisticsService (BE)
    participant DiaryEntryRepository
    participant Database

    User->>StatisticsPage: Open statistics view
    StatisticsPage->>StatisticsService (FE): Request stats for period
    StatisticsService (FE)->>StatisticsController: GET /api/statistics?period=...
    StatisticsController->>StatisticsService (BE): getStatistics(period)
    StatisticsService (BE)->>DiaryEntryRepository: fetchEntries(period)
    DiaryEntryRepository->>Database: Query diary_entry, factors, symptoms
    Database-->>DiaryEntryRepository: Return data
    DiaryEntryRepository-->>StatisticsService (BE): Data for period
    StatisticsService (BE)-->>StatisticsController: Aggregated statistics
    StatisticsController-->>StatisticsService (FE): API response (stats)
    StatisticsService (FE)-->>StatisticsPage: Render charts and summaries