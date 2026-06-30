## 2. Use Case: User Views Timeline (Timeline Visualization)

### Current Status

Implemented in the current codebase.

- Frontend route: `/timeline`
- Main frontend template: `frontend/src/components/templates/timeline`
- Frontend service: `frontend/src/services/diary`
- Backend controller: `DiaryController` under `/api/diary`
- Repository query: `findAllByUser_IdAndEntryDateBetweenOrderByEntryDateAsc`

### Step-by-Step Realization

**Frontend**

1. The user opens `/timeline`.
2. `TimelineTemplate` determines the visible month and converts it to a `fromDate` / `toDate` range.
3. The frontend calls `GET /api/diary?fromDate=YYYY-MM-DD&toDate=YYYY-MM-DD`.
4. The timeline builds the calendar days, heatmap data, monthly highlights, and selected-day detail panel from the returned entries.
5. The user can navigate months, select a day, inspect notes/images, open an image lightbox, or jump to `/tracking/daily?date=YYYY-MM-DD` to create/edit an entry.

**Backend**

1. `DiaryController` receives the authenticated date-range request.
2. `DiaryService` resolves the current `AppUser` from the principal.
3. `IDiaryEntryRepository` queries entries for the user and date range ordered by `entry_date`.
4. `DiaryEntryMapper` returns `DiaryEntryResponse` DTOs to the frontend.

**Database**

- Timeline reads from `diary_entry` and its element collections.
- Indexes on `user_id`, `entry_date`, and `(user_id, entry_date)` support this access pattern.

### Sequence

```mermaid
sequenceDiagram
    participant User
    participant TimelinePage as TimelineTemplate
    participant DiaryFE as Frontend diary service
    participant DiaryAPI as DiaryController
    participant DiaryService
    participant Repo as IDiaryEntryRepository
    participant DB as Database

    User->>TimelinePage: Open timeline view
    TimelinePage->>DiaryFE: getDiaryEntries({fromDate,toDate})
    DiaryFE->>DiaryAPI: GET /api/diary?fromDate=...&toDate=...
    DiaryAPI->>DiaryService: getAllDiaryEntries(principal, fromDate, toDate)
    DiaryService->>Repo: findAllByUser_IdAndEntryDateBetweenOrderByEntryDateAsc
    Repo->>DB: Query diary entries for current user/month
    DB-->>Repo: Entries
    Repo-->>DiaryService: Entries
    DiaryService-->>DiaryAPI: DiaryEntryResponse[]
    DiaryAPI-->>TimelinePage: Calendar data source
```

### Important Constraints

- The current API does not expose `GET /api/diary/entries?month=...`; timeline uses `GET /api/diary?fromDate=...&toDate=...`.
- Future dates can be visible in the calendar, but the UI prevents creating entries for them.
- Timeline image previews use already stored image URLs from diary entries.
