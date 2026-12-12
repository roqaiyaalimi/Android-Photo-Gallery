
# Android Photo Gallery Application

### Native Android Development | Image Processing | Asynchronous Programming

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge)
![Coroutines](https://img.shields.io/badge/Kotlin_Coroutines-7F52FF?style=for-the-badge)
![Material Design 3](https://img.shields.io/badge/Material_Design_3-6750A4?style=for-the-badge)

---

## Project Overview

A native Android photo gallery application developed using Kotlin, Jetpack Compose and Material Design 3.

The application retrieves locally stored photographs, displays them in an interactive and dynamically adjustable grid, and provides a dedicated photo viewer with pinch-to-zoom and panning functionality.

The implementation uses asynchronous image loading, bitmap downsampling and memory-efficient thumbnail caching without third-party image-loading libraries.

| Category | Details |
|---|---|
| Project Type | Individual Academic Project |
| University | Massey University |
| Course | Mobile Application Development |
| Year | 2026 |
| Programming Language | Kotlin |
| Development Environment | Android Studio |
| Minimum Android API | 26 |
| Target Android API | 37 |

---

## Key Features

- Scrollable photo gallery using LazyVerticalGrid.
- Automatic retrieval of accessible device photographs.
- Newest photographs displayed first.
- Dynamically adjustable grid with one to six columns.
- Pinch gestures to change grid density.
- Animated grid item placement.
- Dedicated full-image viewing activity.
- Pinch-to-zoom functionality from 1x to 18x.
- Image panning and translation.
- Automatic image orientation correction.
- Asynchronous thumbnail and full-image loading.
- Memory-efficient thumbnail caching.
- Bitmap downsampling.
- Automatic gallery refresh when returning to the application.
- Manual gallery refresh.
- Android-version-specific runtime permissions.
- Saved grid and image transformation state.
- Loading and unavailable-image messages.
- Material Design 3 interface.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Application logic |
| Jetpack Compose | Declarative user interface |
| Material Design 3 | UI components and styling |
| Android MediaStore | Device photo retrieval |
| Kotlin Coroutines | Asynchronous operations |
| Dispatchers.IO | Background image processing |
| BitmapFactory | Image decoding and downsampling |
| LruCache | In-memory thumbnail caching |
| Android Matrix | Image orientation correction |
| Android Intents | Activity navigation |
| Activity Result API | Runtime permission handling |
| Gradle Kotlin DSL | Build and dependency management |
| Android Studio | Application development |

---

## Application Architecture

```mermaid
flowchart TD
    A[Launch Application] --> B[Check Media Permissions]
    B -->|Granted| C[Query MediaStore]
    B -->|Not Granted| D[Request Permission]
    D -->|Granted| C
    C --> E[Retrieve Photo Metadata]
    E --> F[Gallery Grid]
    F --> G{Thumbnail Cached?}
    G -->|Yes| H[Load Cached Thumbnail]
    G -->|No| I[Decode and Downsample Image]
    I --> J[Correct Image Orientation]
    J --> K[Store Thumbnail in Cache]
    K --> L[Display Thumbnail]
    H --> L
    L --> M[Select Photograph]
    M --> N[Launch PhotoActivity]
    N --> O[Load Original Image]
    O --> P[Interactive Photo Viewer]
    P --> Q[Zoom and Pan]
```

---

## Application Structure

| Component | Responsibility |
|---|---|
| MainActivity | Media permissions, photo retrieval, caching and navigation |
| PhotoActivity | Full-image loading and photo viewing |
| Photo | Data model containing ID, orientation, width and height |
| GalleryScreen | Dynamic scrollable photo grid |
| PhotoThumbnail | Asynchronous thumbnail loading and display |
| PhotoScreen | Interactive full-image viewer |
| AndroidManifest.xml | Activity declarations and media permissions |
| UI Theme | Material Design colours and typography |

---

## Technical Implementation

### 1. MediaStore Integration

The application queries Android MediaStore to retrieve photo metadata, including:

- Image ID.
- Orientation.
- Width.
- Height.

Photographs are ordered by date added in descending order, displaying the newest images first.

Content URIs are constructed using the retrieved image identifiers.

### 2. Asynchronous Programming

Kotlin Coroutines are used to perform media retrieval and image decoding outside the main UI thread.

The implementation uses:

- Dispatchers.IO.
- withContext.
- lifecycleScope.launch.
- LaunchedEffect.

This separates potentially expensive image-loading operations from user interface rendering.

### 3. Memory Management and Thumbnail Caching

Implemented an LruCache to store decoded thumbnails.

The cache is configured using one-eighth of the application's maximum heap memory.

Bitmap memory usage is measured using byteCount.

Previously cached thumbnails can be reused instead of repeatedly decoding the same image.

### 4. Bitmap Downsampling

Implemented BitmapFactory.Options with:

- inJustDecodeBounds.
- inSampleSize.

Image dimensions are inspected before decoding.

The thumbnail loader uses a target dimension of 512 pixels and calculates an appropriate power-of-two sampling factor.

This reduces thumbnail memory consumption compared with decoding every gallery image at its original resolution.

### 5. Image Orientation Correction

Used Android Matrix and bitmap rotation to correct image orientation according to MediaStore metadata.

Orientation correction is applied to both thumbnails and original images.

### 6. Dynamic Gallery Interface

Implemented a LazyVerticalGrid with:

- Adjustable grid density.
- One to six columns.
- Stable photo identifiers.
- Animated item placement.
- Clickable thumbnails.
- Pinch-based grid resizing.

The selected number of columns is preserved using rememberSaveable.

### 7. Interactive Photo Viewer

Selecting a thumbnail opens a separate PhotoActivity using an explicit Android Intent.

The photo identifier, orientation and dimensions are transferred through Intent extras.

The selected photograph supports:

- Pinch-to-zoom.
- Zoom levels from 1x to 18x.
- Panning.
- Image translation.
- Resetting translation at the original zoom level.

Image transformations are implemented using rememberTransformableState, transformable and graphicsLayer.

### 8. Runtime Permission Management

Implemented Android-version-specific media permissions:

- READ_MEDIA_IMAGES for Android 13 and newer.
- READ_EXTERNAL_STORAGE for supported older Android versions.

Permission requests are handled using ActivityResultContracts.RequestPermission.

### 9. Lifecycle and State Management

Used Android lifecycle and Compose state-management mechanisms, including:

- onCreate.
- onResume.
- mutableStateListOf.
- mutableStateOf.
- remember.
- rememberSaveable.

The gallery refreshes when the activity resumes, provided the required permission is granted.

### 10. Error Handling

Implemented handling for image-loading failures and security exceptions.

The interface displays loading and unavailable-image messages when appropriate.

---

## Engineering Design Decisions

- Native Android image processing rather than third-party image-loading libraries.
- Lazy grid rendering for gallery scalability.
- Background processing for image retrieval and decoding.
- Downsampled thumbnails to reduce memory consumption.
- Memory caching to avoid unnecessary repeated decoding.
- Separate activities for gallery browsing and full-image viewing.
- Version-specific permission handling for Android compatibility.

---

## Technical Competencies Demonstrated

- Native Android application development
- Kotlin programming
- Declarative UI development
- Asynchronous programming
- Kotlin Coroutines
- Background thread processing
- Memory management
- Image caching
- Bitmap processing
- MediaStore integration
- Gesture recognition
- Interactive UI animations
- Android activity lifecycle
- Reactive state management
- Runtime permission management
- Activity navigation
- Exception handling
- Reusable component design

---

## Future Enhancements

- Photo search and filtering.
- Album-based organisation.
- Photo sharing.
- Additional image metadata display.
- Improved handling of very large full-resolution images.
- Feature-specific automated testing.
- Additional accessibility improvements.

---


## Application Screenshots

### Dynamic Gallery Grid

| Two-Column Layout | Six-Column Layout |
|:---:|:---:|
| <img src="gallery-two-columns.png" width="280"> | <img src="gallery-six-columns.png" width="280"> |
| Large photo thumbnails | Compact gallery view |

### Interactive Photo Viewer

| Full-Image View | Pinch-to-Zoom |
|:---:|:---:|
| <img src="gallery-photo-viewer.png" width="280"> | <img src="gallery-zoom.png" width="280"> |
| Dedicated photo viewer | Magnified image details |



---

## Repository Purpose

This repository documents an individual academic mobile application project as part of my software engineering portfolio.

Source-code publication is subject to university requirements.

---

## Author

**Roqaiya Alimi**

Computer Science Graduate | Software Engineering Student

[GitHub](https://github.com/roqaiyaalimi) |
[LinkedIn](https://www.linkedin.com/in/roqaiya-alimi-b9556a252)

---

*Engineering reliable solutions. Driving innovation. Pursuing excellence.*
