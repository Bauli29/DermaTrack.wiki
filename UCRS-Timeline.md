## **2. Use Case: User views timeline (Timeline Visualization)**

### Step-by-Step Realization

**Frontend:**

* User navigates to the Timeline Visualization page (`/timeline`).
* The `TimelinePage` component fetches diary entries for the current month via the `TimelineService` (e.g., `lib/backend-client.ts`).
* The calendar UI displays visual indicators for days with entries and color-codes flare-ups.

**Backend:**

* `TimelineService` calls the backend API (`GET /api/diary/entries?month=...`).
* `DiaryController` receives the request and calls `DiaryService`.
* `DiaryService` queries `DiaryEntryRepository` for entries in the requested date range.

**Database:**

* The repository fetches diary entries and their metadata from the `diary_entry` table.

**Response:**

* Backend returns the list of entries.
* Frontend renders the calendar with indicators and allows the user to click dates for details.

```mermaid
sequenceDiagram
    participant User
    participant TimelinePage
    participant TimelineService
    participant DiaryController
    participant DiaryService
    participant DiaryEntryRepository
    participant Database

    User->>TimelinePage: Open timeline view
    TimelinePage->>TimelineService: Fetch entries for month
    TimelineService->>DiaryController: GET /api/diary/entries?month=...
    DiaryController->>DiaryService: getEntriesForMonth(month)
    DiaryService->>DiaryEntryRepository: findByMonth(month)
    DiaryEntryRepository->>Database: Query diary_entry table
    Database-->>DiaryEntryRepository: Return entries
    DiaryEntryRepository-->>DiaryService: Entries list
    DiaryService-->>DiaryController: Return entries
    DiaryController-->>TimelineService: API response (entries)
    TimelineService-->>TimelinePage: Render calendar with indicators
```
