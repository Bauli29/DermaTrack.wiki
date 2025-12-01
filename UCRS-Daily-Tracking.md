## **1. Use Case: User creates a diary entry (Daily Tracking)**

### Step-by-Step Realization

**Frontend:**

* User navigates to the Daily Tracking page (`/tracking`).
* The `TrackingDailyPage` (e.g., `src/app/tracking/page.tsx`) displays a form for factors, symptoms, and image upload.
* User fills out the form and clicks "Save".
* The form data is validated on the client and sent via the `TrackingService` (e.g., `lib/backend-client.ts`) to the backend REST API (`POST /api/diary/entries`).

**Backend:**

* The request is received by `DiaryController` (`backend/diary/api/controller/DiaryController.java`).
* `DiaryController` calls `DiaryService` for business logic and validation.
* `DiaryService` uses `DiaryEntryRepository` to persist the entry in the database.
* Images are processed (compressed, validated) and stored securely.

**Database:**

* The new diary entry is saved in the `diary_entry` table, with references to uploaded images.

**Response:**

* Backend returns the created entry.
* Frontend updates the UI and navigates to the Timeline Visualization.

```mermaid
sequenceDiagram
    participant User
    participant TrackingDailyPage
    participant TrackingService
    participant DiaryController
    participant DiaryService
    participant DiaryEntryRepository
    participant Database

    User->>TrackingDailyPage: Fill out diary form
    TrackingDailyPage->>TrackingService: Validate & send POST /api/diary/entries
    TrackingService->>DiaryController: API request with form data
    DiaryController->>DiaryService: validateAndSaveEntry(data)
    DiaryService->>DiaryEntryRepository: save(entry)
    DiaryEntryRepository->>Database: Insert diary_entry, images
    Database-->>DiaryEntryRepository: Entry saved
    DiaryEntryRepository-->>DiaryService: Entry persisted
    DiaryService-->>DiaryController: Return created entry
    DiaryController-->>TrackingService: API response (entry)
    TrackingService-->>TrackingDailyPage: Update UI, navigate to timeline
```