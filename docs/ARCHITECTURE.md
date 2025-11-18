# weg-li-android Architecture Documentation

## Overview

weg-li-android is an Android application designed to help German citizens report parking violations and traffic offenses to local authorities. The app allows users to document violations with photos and submit formal reports via email.

## Project Purpose

The weg-li project ("Macht die Bahn frei!" - "Make the way clear!") empowers citizens to actively participate in traffic law enforcement by providing a streamlined way to report parking violations that:
- Block bike lanes
- Obstruct pedestrian walkways
- Violate parking regulations
- Create safety hazards for other road users

## Technology Stack

### Core Technologies
- **Language**: Kotlin 1.3.71
- **Minimum SDK**: API 19 (Android 4.4 KitKat)
- **Target SDK**: API 29 (Android 10)
- **Build Tool**: Gradle 4.1.0-alpha07
- **Build Tools Version**: 29.0.3

### Key Libraries & Frameworks

#### Android Jetpack Components
- **AndroidX AppCompat** (1.1.0): Backward compatibility
- **ConstraintLayout** (1.1.3): Flexible UI layouts
- **CardView** (1.0.0): Material design cards
- **RecyclerView** (1.1.0): Efficient list display
- **Material Components** (1.1.0): Material Design components
- **Lifecycle Extensions** (1.1.1): ViewModel and LiveData

#### Dependency Injection
- **Koin** (2.1.5): Lightweight DI framework for Kotlin
  - koin-android
  - koin-android-scope
  - koin-android-viewmodel

#### Image Loading
- **Glide** (4.11.0): Image loading and caching

#### Reactive Programming
- **RxJava2** (2.2.18): Reactive extensions for JVM
- **RxAndroid** (2.1.1): Android-specific bindings for RxJava
- **Rx2AndroidNetworking** (1.0.2): Networking layer (planned, not implemented)

#### Logging
- **Timber** (4.7.1): Logging utility

#### Testing
- **JUnit** (4.13): Unit testing framework
- **Mockito-Kotlin** (2.2.0): Mocking framework
- **Kotlin Test**: Kotlin testing utilities
- **Espresso** (3.2.0): UI testing framework
- **AndroidX Test** (1.1.1): Android testing utilities

## Application Architecture

### Architectural Pattern: MVVM (Model-View-ViewModel)

The application follows the MVVM (Model-View-ViewModel) architectural pattern, which provides:
- Clear separation of concerns
- Testability
- Maintainability
- Reactive data flow

```
┌─────────────────────────────────────────────────────────┐
│                         View Layer                       │
│                      (MainActivity)                      │
│  - User interface and user interaction handling         │
│  - Observes ViewModel for data changes                  │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                    ViewModel Layer                       │
│                    (MainViewModel)                       │
│  - Business logic and presentation logic                │
│  - Exposes data to the View                             │
│  - Communicates with Repository                         │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   Repository Layer                       │
│                     (Repository)                         │
│  - Single source of truth for data                      │
│  - Coordinates between API and local data sources       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                      Data Layer                          │
│                  (ApiHelper/ApiService)                  │
│  - Network calls and API interactions                   │
│  - Data models and DTOs                                 │
└─────────────────────────────────────────────────────────┘
```

### Package Structure

```
com.github.weg_li_android/
├── MainActivity.kt                      # Main activity (View)
├── MainApplication.kt                   # Application class
│
├── ui/
│   ├── main/
│   │   └── viewmodel/
│   │       └── MainViewModel.kt        # ViewModel for main screen
│   └── base/
│       └── ViewModelFactory.kt         # Factory for ViewModel creation
│
├── data/
│   ├── model/
│   │   └── Report.kt                   # Data model for violation reports
│   ├── api/
│   │   ├── ApiService.kt               # API service interface
│   │   ├── ApiServiceImpl.kt           # API service implementation
│   │   └── ApiHelper.kt                # API helper wrapper
│   └── repository/
│       └── Repository.kt               # Repository pattern implementation
│
└── utils/
    ├── Resource.kt                     # Wrapper for async operations
    └── Status.kt                       # Status enum for Resource
```

## Component Details

### View Layer (MainActivity)

**Location**: `MainActivity.kt:21`

The MainActivity serves as the single activity in the app and handles:

1. **User Input Collection**:
   - Vehicle type selection (Spinner with 100+ car brands)
   - Vehicle color input (TextInputEditText)
   - License plate input (TextInputEditText)
   - Violation type selection (Spinner with 40+ violation types)
   - Time/date selection (TimePickerDialog)
   - Duration input (EditText)
   - Boolean flags (SwitchCompat):
     - Whether vehicle was empty
     - Whether violation caused obstruction

2. **ViewModel Integration**:
   - Uses ViewModelProviders for ViewModel instantiation
   - Passes user input to ViewModel through dedicated methods
   - Retrieves formatted report data from ViewModel

3. **Email Intent Creation**:
   - Constructs ACTION_SEND intent
   - Populates email with formatted report text
   - Placeholder for photo attachments (not yet implemented)

**Key Methods**:
- `setupViewModel()`: Initializes ViewModel with factory
- `setupCarTypeSpinner()`: Configures vehicle type dropdown
- `setupViolationSpinner()`: Configures violation type dropdown
- `openTimePickerDialog()`: Shows time picker for violation time
- `startEmailIntent()`: Launches email client with report

### ViewModel Layer (MainViewModel)

**Location**: `ui/main/viewmodel/MainViewModel.kt:8`

The MainViewModel manages the Report data model and coordinates with the Repository:

**Responsibilities**:
- Holds Report instance as application state
- Provides methods for updating each Report field
- Generates formatted email content via `Report.getEmail()`
- Sends reports through Repository

**Methods**:
- `typeSelected(type: String)`: Updates vehicle type
- `colorSelected(color: String)`: Updates vehicle color
- `licenseSelected(license: String)`: Updates license plate
- `violationSelected(violation: String)`: Updates violation type
- `timeSelected(time: String)`: Updates violation time
- `durationSelected(duration: String)`: Updates duration
- `obstructionSelected(obstruction: Boolean)`: Updates obstruction flag
- `carWasEmptySelected(carWasEmpty: Boolean)`: Updates empty vehicle flag
- `sendReport()`: Triggers report submission (logs only, not fully implemented)
- `getReport()`: Returns current Report instance

### Repository Layer

**Location**: `data/repository/Repository.kt:5`

The Repository acts as a mediator between the ViewModel and data sources:

**Current State**: Skeleton implementation with TODO markers
**Intended Purpose**:
- Coordinate API calls through ApiHelper
- Handle email sending functionality
- Manage data caching if needed

**Note**: The `sendEmail()` method is currently a stub with a TODO comment.

### Data Layer

#### ApiService Interface

**Location**: `data/api/ApiService.kt:5`

Defines the contract for API operations:
- `sendReport(report: Report)`: Interface method for sending reports

#### ApiServiceImpl

**Location**: `data/api/ApiServiceImpl.kt:5`

Implementation of ApiService (currently incomplete):
- Contains TODO for Rx2AndroidNetworking integration
- Intended to make POST requests to backend API

#### ApiHelper

**Location**: `data/api/ApiHelper.kt:5`

Wrapper class that delegates to ApiService:
- Provides abstraction layer for ViewModel
- Facilitates testing through dependency injection

### Data Models

#### Report Model

**Location**: `data/model/Report.kt:3`

Kotlin data class representing a parking violation report:

**Fields**:
- `id: Int`: Report identifier
- `address: String`: Location of violation
- `type: String`: Vehicle brand/type
- `color: String`: Vehicle color
- `license: String`: License plate number
- `violation: String`: Type of violation
- `time: String`: Time of violation
- `duration: String`: How long vehicle was parked
- `carWasEmpty: Boolean`: Whether vehicle was unattended
- `obstructionOthers: Boolean`: Whether violation caused obstruction
- `hints: String`: Additional notes
- `userFullName: String`: Reporter's full name
- `userAddress: String`: Reporter's address
- `userPostalCode: String`: Reporter's postal code
- `userPhoneNumber: String`: Reporter's phone number
- `userEmail: String`: Reporter's email

**Key Method**:
- `getEmail(): String`: Generates formal German-language email text for authorities

The email format follows German legal requirements for traffic violation reports and includes:
- Formal greeting
- Complete vehicle description
- Violation details
- Witness information
- Legal attestation
- Reference to weg-li.de platform

#### Resource & Status

**Location**: `utils/Resource.kt:3`, `utils/Status.kt`

Generic wrapper for async operations with three states:
- `SUCCESS`: Operation completed successfully
- `ERROR`: Operation failed with error message
- `LOADING`: Operation in progress

**Note**: Currently defined but not actively used in the codebase.

### Dependency Injection

**Location**: `ui/base/ViewModelFactory.kt:9`

Uses Android's ViewModelProvider.Factory pattern:
- Creates MainViewModel with required dependencies
- Injects Repository with ApiHelper
- Enables constructor-based dependency injection for testing

**Note**: The codebase includes Koin dependencies but doesn't use them. The current implementation uses manual factory pattern.

## UI/UX Design

### Layout Structure

**Location**: `res/layout/activity_main.xml`

The main activity uses:
- **ScrollView**: Root container for scrollable content
- **ConstraintLayout**: Flexible positioning of elements
- **CardView**: Material design card containing the form

### Form Elements

1. **Header Section**:
   - Error icon (placeholder)
   - "Beschreibung" (Description) title

2. **Vehicle Information**:
   - Car type label + Spinner (100+ brands)
   - Color TextInputLayout
   - License plate TextInputLayout

3. **Violation Information**:
   - Violation header
   - Violation type Spinner (40+ violations)
   - Time/date TextInputLayout (with TimePickerDialog)
   - Duration input with "Stunden" (hours) label
   - Obstruction switch
   - "Car was empty" switch

4. **Action Button**:
   - Send button ("Anzeige aufgeben")
   - Triggers email intent

### Localization

The app is fully localized in German:
- All UI strings in `res/values/strings.xml`
- Formal German email templates
- German date/time formatting (dd.MM.yyyy HH:mm)
- German-specific violation types based on StVO (Straßenverkehrsordnung)

### Violation Types

The app includes 40+ specific violation types from German traffic law (StVO), including:
- Parking on bike lanes (various Zeichen/signs)
- Parking on sidewalks
- Parking in no-parking zones
- Parking near crosswalks
- Parking in fire lanes
- Parking in disabled spaces
- Parking blocking electric charging stations
- And many more specific scenarios

## Data Flow

### User Report Submission Flow

```
1. User fills form in MainActivity
   ↓
2. Each input triggers ViewModel update method
   ↓
3. ViewModel updates Report model fields
   ↓
4. User clicks "Send" button
   ↓
5. MainActivity calls getReport() on ViewModel
   ↓
6. Report.getEmail() generates formatted email text
   ↓
7. ACTION_SEND Intent launched with email content
   ↓
8. User's email client opens with pre-filled content
   ↓
9. User manually attaches photos and sends email
```

**Note**: The automatic photo attachment functionality (step 9) is marked as TODO and not implemented.

## Testing

### Unit Tests

**Location**: `app/src/test/`

The project includes basic unit tests:

1. **ReportTest** (`data/model/ReportTest.kt:6`):
   - Tests email generation with full Report object
   - Validates formatting of German email template
   - Ensures all fields are properly interpolated
   - Uses assertEquals to verify exact email output

2. **MainViewModelTest**: Placeholder for ViewModel tests

3. **ExampleUnitTest**: Default Android Studio template test

### Instrumentation Tests

**Location**: `app/src/androidTest/`

- **ExampleInstrumentedTest**: Basic instrumentation test template

### Test Coverage

Current test coverage is minimal:
- Only one substantive test (Report email generation)
- ViewModel, Repository, and UI layers lack comprehensive tests
- No integration tests for end-to-end flow

## Build Configuration

### Gradle Files

#### Root build.gradle
- Configures Kotlin version from dependencies.gradle
- Sets up Google and JCenter repositories
- Uses AGP (Android Gradle Plugin) 4.1.0-alpha07

#### app/build.gradle
- Enables kotlin-android and kotlin-android-extensions plugins
- Configures compile/target SDK versions
- Sets minimum SDK to 19 (supports 99%+ of Android devices)
- Enables vector drawable support library
- Java 8 source/target compatibility
- No ProGuard/R8 obfuscation in release build (minifyEnabled false)

#### dependencies.gradle
- Centralizes version management
- Defines all library versions in ext.versions map
- Single source of truth for dependency versions

### Application ID

`com.github.weg_li_android`

### Version Information

- Version Code: 1
- Version Name: 1.0

## Security & Privacy Considerations

### Data Handling

1. **Local Storage**:
   - Report data held in memory only
   - No local database or file storage
   - Data cleared when app closes

2. **Network Transmission**:
   - Currently uses device email client (no direct API calls)
   - User controls what gets sent
   - Photos must be manually attached by user

3. **Permissions**:
   - Minimal permissions in manifest
   - No INTERNET permission (not needed for ACTION_SEND intent)
   - No CAMERA permission (user uses device camera app separately)
   - No STORAGE permission (user selects photos via intent)

4. **Personal Information**:
   - App collects witness information (name, address, email, phone)
   - This data is required by German law for valid witness statements
   - User controls when information is sent via email

### Backup Configuration

**Location**: `AndroidManifest.xml:8`

- `android:allowBackup="true"`: Enables Android backup
- `android:fullBackupContent="@xml/backup_descriptor"`: Custom backup rules

## Performance Considerations

### Memory

- Single Activity design minimizes memory overhead
- No image caching currently (Glide library included but unused)
- Report object held in ViewModel survives configuration changes

### UI Responsiveness

- ScrollView enables form to work on all screen sizes
- ConstraintLayout provides efficient layout performance
- Spinners use Android's standard adapter for efficiency

### Network

- No network calls in current implementation
- RxJava/RxAndroid included but not utilized
- Email sending delegated to system email client

## Extensibility

### Planned Features (TODO markers in code)

1. **Photo Attachments** (`MainActivity.kt:71-72`):
   - Add EXTRA_STREAM to email intent
   - Implement photo selection/capture flow

2. **API Integration** (`ApiServiceImpl.kt:7`):
   - Implement Rx2AndroidNetworking calls
   - POST reports directly to weg-li.de backend

3. **Email Sending** (`Repository.kt:8`):
   - Internal email composition
   - Direct integration with weg-li.de API

4. **Dynamic Email Address** (`MainActivity.kt:69`):
   - Replace hardcoded "name@email.de"
   - Determine correct authority email based on location
   - Potentially integrate with jurisdiction lookup API

### Potential Enhancements

1. **Location Services**:
   - Auto-populate address field using GPS
   - Embed coordinates in report
   - Map view of violation location

2. **Camera Integration**:
   - In-app photo capture
   - Photo annotation (highlight violation)
   - Automatic EXIF data extraction (time, location)

3. **Offline Support**:
   - Save draft reports
   - Queue reports for later submission
   - Local database with Room

4. **Report History**:
   - View previously submitted reports
   - Track report status
   - Statistics dashboard

5. **User Profile**:
   - Save witness information
   - Remember frequently used locations
   - Preferences and settings

6. **Backend Integration**:
   - Direct upload to weg-li.de
   - Real-time status updates
   - Push notifications for report progress

7. **Enhanced UI**:
   - Address autocomplete
   - Vehicle type search/filter
   - Violation type categorization
   - Dark mode support

## Conclusion

weg-li-android is a well-structured Android application following modern architectural patterns (MVVM) with clear separation of concerns. The codebase demonstrates good organization and uses appropriate libraries from the Android ecosystem.

However, the application is in an incomplete state with several critical features marked as TODO:
- Photo attachment functionality
- Backend API integration
- Complete repository implementation
- Dynamic email address determination

The app currently serves as a form-filling assistant that generates properly formatted German legal text for parking violation reports, but requires manual completion of the submission process through the user's email client.

With completion of the planned features, this application has the potential to significantly streamline the citizen reporting process and contribute to safer, more compliant traffic environments in German cities.
