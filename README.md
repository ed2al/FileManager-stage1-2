# File Manager (Compose + Clean Architecture) — Stages 1 & 2

Open this folder in Android Studio (Ladybug or newer) and sync. Min SDK 29, target/compile 35.
Rename the package from `com.example.filemanager` before shipping.
Add launcher icons via *New → Image Asset*.

## Structure

```
app/src/main/java/com/example/filemanager/
├── FileManagerApp.kt              Application + AppContainer (manual DI)
├── MainActivity.kt                TEMPORARY Stage-2 smoke screen (replaced in Stage 3)
├── core/permissions/
│   └── StoragePermissionManager   access level, per-OS permission sets, Settings intents + fallbacks
├── domain/                        pure Kotlin, no android.* imports
│   ├── model/                     FileItem, FileType, FileCategory, StorageVolumeInfo, FileProperties,
│   │                              BatchResult, SortOption (+ comparator), FileResult / FileError
│   └── repository/FileRepository  the single contract the UI depends on
├── data/
│   ├── repository/FileRepositoryImpl   routes to data sources, maps exceptions -> FileResult
│   └── storage/
│       ├── StorageVolumeProvider       internal + SD card, free/total space
│       ├── MediaStoreDataSource        category counts + listings
│       ├── LocalFileDataSource         folder listing, search, properties, create/rename/copy/move/delete
│       └── MimeUtils
└── presentation/permissions/
    └── StoragePermissionState     Compose helper: launcher + resume-refresh + permanently-denied detection
```

## Access levels (`StorageAccess`)

| Level | Meaning | How it's obtained |
|---|---|---|
| `NONE` | nothing readable | — |
| `PARTIAL_MEDIA` | Android 14 "selected photos" or some media perms | runtime dialog |
| `MEDIA` | all images/video/audio via MediaStore | `READ_MEDIA_*` (API 33+), `READ_EXTERNAL_STORAGE` (≤32) |
| `ALL_FILES` | full `java.io.File` access | `MANAGE_EXTERNAL_STORAGE` Settings screen (API 30+); legacy READ/WRITE dialog (API 29) |

Documents / Downloads / APKs & Archives (`FileCategory.requiresAllFilesAccess`) are only complete with `ALL_FILES`
on Android 11+. That's a scoped-storage rule, not a bug.

## Verification status

- Domain, data and permission-manager code compile against the real API 34 `android.jar` (Kotlin 2.0.21).
- Sorting, file typing and every `LocalFileDataSource` operation were run against a real temp directory.
- NOT verified: the Gradle build as a whole, `MainActivity` / `StoragePermissionState` (Compose), and the
  MediaStore queries and permission flows on a physical device. Use the smoke screen for that.
