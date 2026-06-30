## 1. Use Case: User Creates or Updates a Diary Entry (Daily Tracking)

### Current Status

Implemented in the current codebase.

- Frontend route: `/tracking/daily`
- Main frontend template: `frontend/src/components/templates/daily-tracking`
- Frontend services: `frontend/src/services/diary`, `frontend/src/services/uploads`
- Backend controller: `DiaryController` under `/api/diary`
- Backend upload controller: `ImageUploadController` under `/api/uploads`
- Persistence: `diary_entry` plus element collection tables and filesystem image storage

### Step-by-Step Realization

**Frontend**

1. The user opens `/tracking/daily`, optionally with `?date=YYYY-MM-DD` from the timeline.
2. `DailyTrackingTemplate` initializes the selected date and rejects future dates in the UI.
3. The page calls `GET /api/diary/by-date?date=YYYY-MM-DD` to load an existing entry for that user/date.
4. The user edits psyche ratings, factor groups, symptom ratings, notes, and optional images.
5. New images are uploaded first through `POST /api/uploads/images`.
6. The diary payload is then submitted through:
   - `POST /api/diary` for a new entry.
   - `PUT /api/diary/{id}` for an existing entry.
7. On successful save, the form shows success feedback and redirects back to the dashboard.

**Backend**

1. `ImageUploadController` validates authenticated ownership context, file size, and JPEG/PNG signatures.
2. `ImageStorageService` writes accepted image bytes to `${DERMATRACK_UPLOAD_DIR:uploads/images}/{userId}/{fileName}`.
3. `DiaryController` receives create/update requests.
4. `DiaryService` resolves the authenticated `AppUser`, validates date ownership and uniqueness, maps DTOs through `DiaryEntryMapper`, and persists via `IDiaryEntryRepository`.
5. The database enforces one diary entry per `(user_id, entry_date)`.

**Database and Storage**

- Structured diary data is saved in `diary_entry`.
- Custom factors and image URLs are stored in element collection tables.
- Image bytes are stored on the backend filesystem, not in the database.

### Sequence

```mermaid
sequenceDiagram
    participant User
    participant DailyPage as DailyTrackingTemplate
    participant DiaryFE as Frontend diary service
    participant UploadFE as Frontend upload service
    participant DiaryAPI as DiaryController
    participant UploadAPI as ImageUploadController
    participant DB as Database
    participant FS as Filesystem

    User->>DailyPage: Open /tracking/daily?date=YYYY-MM-DD
    DailyPage->>DiaryFE: getDiaryEntryByDate(date)
    DiaryFE->>DiaryAPI: GET /api/diary/by-date?date=...
    DiaryAPI->>DB: findByUser_IdAndEntryDate
    DB-->>DiaryAPI: Existing entry or none
    DiaryAPI-->>DailyPage: Entry data or 404 handled as empty form

    User->>DailyPage: Fill form and choose images
    DailyPage->>UploadFE: uploadImage(file)
    UploadFE->>UploadAPI: POST /api/uploads/images
    UploadAPI->>FS: Store validated JPEG/PNG
    UploadAPI-->>DailyPage: Image URL

    DailyPage->>DiaryFE: createDiaryEntry(payload)
    DiaryFE->>DiaryAPI: POST /api/diary or PUT /api/diary/{id}
    DiaryAPI->>DB: Save diary entry for current user/date
    DB-->>DiaryAPI: Saved entry
    DiaryAPI-->>DailyPage: Success
```

### Important Constraints

- Future dates are blocked in the UI.
- Backend uniqueness prevents duplicate entries for the same user and date.
- Uploads are limited to JPEG/PNG and 5 MB per file.
- The backend currently stores original image bytes; it does not strip EXIF data, create thumbnails, or upload to S3/object storage.
