# weg-li-android - Claude Code Context

## Project Overview

**weg-li-android** is an Android mobile application for reporting parking violations and traffic offenses in Germany. The app helps German citizens document and report vehicles that:

- Park illegally on bike lanes
- Block pedestrian walkways
- Violate parking regulations
- Create traffic safety hazards

The name "weg-li" is a play on words: "Weg" (German for "way/path") and "weg" (German for "away"), with the tagline "Macht die Bahn frei!" ("Make the way clear!").

## Quick Facts

- **Language**: Kotlin 1.3.71
- **Architecture**: MVVM (Model-View-ViewModel)
- **Min SDK**: 19 (Android 4.4 KitKat) - ~99% device coverage
- **Target SDK**: 29 (Android 10)
- **Package**: `com.github.weg_li_android`
- **Status**: MVP/Incomplete - Several TODO features
- **Primary Language**: German (UI and content)

## Current Status

### What Works ✅

1. **Form Input Collection**:
   - Vehicle type selection (100+ car brands)
   - Vehicle color input
   - License plate input
   - Violation type selection (40+ German traffic violations)
   - Date/time picker for violation timestamp
   - Duration input
   - Boolean flags (vehicle empty, caused obstruction)

2. **Email Generation**:
   - Generates properly formatted German legal text
   - Follows German requirements for witness statements
   - Includes all collected violation details
   - Professional formal language suitable for authorities

3. **Email Intent**:
   - Launches device email client
   - Pre-fills email with generated report text
   - Allows user to send via their preferred email app

### What Doesn't Work ❌

1. **Photo Attachments** (TODO at MainActivity.kt:71-72)
   - Critical missing feature
   - Photos are required by German authorities for valid reports
   - Intent code commented out

2. **API Integration** (TODO at ApiServiceImpl.kt:7)
   - Network library included but not implemented
   - No direct backend communication
   - Repository methods are stubs

3. **Authority Email Routing** (Hardcoded at MainActivity.kt:69)
   - Currently sends to placeholder "name@email.de"
   - Should determine correct authority based on location
   - Makes app non-functional without manual email address change

4. **Missing Form Fields**:
   - Address field not collected (model has it, UI doesn't)
   - User witness information not collected (name, address, phone, email)
   - Reports are incomplete without this data

## Architecture

### MVVM Pattern

```
MainActivity (View)
    ↓
MainViewModel (ViewModel)
    ↓
Repository
    ↓
ApiHelper → ApiService
```

### Key Files to Know

| File | Purpose | Status |
|------|---------|--------|
| `MainActivity.kt:21` | Main UI, form handling, email intent | ✅ Working |
| `MainViewModel.kt:8` | Business logic, Report state management | ✅ Working |
| `Report.kt:3` | Data model + email template generation | ✅ Working |
| `Repository.kt:5` | Data layer coordinator | ⚠️ Stub only |
| `ApiServiceImpl.kt:5` | Network calls | ⚠️ Stub only |
| `activity_main.xml` | UI layout | ✅ Working |
| `strings.xml` | German localization + violation types | ✅ Complete |

### Dependencies

**In Use**:
- AndroidX libraries (AppCompat, ConstraintLayout, Material)
- Lifecycle (ViewModel, LiveData)
- Timber (logging)
- Kotlin stdlib

**Included but UNUSED**:
- Koin (3 libraries, ~400KB) - DI framework not used
- Glide (~500KB) - Image loading not used
- RxJava/RxAndroid (~2MB) - Reactive programming not used
- Rx2AndroidNetworking (~100KB) - Networking not implemented

**Total Waste**: ~3MB of unused libraries

## Known Issues

See `docs/BUGS_AND_ISSUES.md` for complete list. Top issues:

1. **Hardcoded email address** - Critical blocker
2. **Missing photo attachments** - Critical functionality gap
3. **Deprecated ViewModelProviders** - Will break with library updates
4. **Deprecated kotlin-android-extensions** - Will not compile with future Kotlin
5. **Alpha version Gradle plugin** - Production using unstable build tools
6. **Null pointer risk in Spinner callbacks** - Unchecked view casts
7. **Unused dependencies** - Bloated APK size

## German Context

### Legal Background

The app supports German traffic law enforcement:

- **StVO** (Straßenverkehrsordnung) - German road traffic regulations
- **Zeichen** - Official traffic sign numbers (e.g., Zeichen 240 = bike lane)
- **Ordnungswidrigkeiten** - Administrative offenses
- **Zeuge** - Witness (reporter must provide valid witness information)

### Email Template

The generated email follows German legal requirements:
- Formal greeting ("Sehr geehrte Damen und Herren")
- Official violation report ("hiermit zeige ich... folgende Verkehrsordnungswidrigkeit an")
- Complete violation details
- Witness attestation (legal statement under penalty of false testimony)
- Request for confirmation of receipt
- Professional closing

### Violation Types

40+ violation types from StVO, including:
- Bike lane violations (Zeichen 237, 240, 241, 244, 340)
- Sidewalk parking (Gehweg)
- No-parking zones (Haltverbot - Zeichen 283, 286)
- Blocking zones (Sperrfläche - Zeichen 298)
- Fire lane blocking
- Disabled parking violations
- EV charging station blocking
- And many more specific scenarios

## Development Notes

### Code Style
- Kotlin with 4-space indentation
- ViewModelProviders pattern (deprecated, should migrate)
- Synthetic view binding (deprecated, should migrate to ViewBinding)
- Timber for logging (only in debug builds)

### Testing
- Minimal test coverage
- One working test: `ReportTest.kt` validates email generation
- Placeholder tests for ViewModel and instrumentation
- No integration tests

### Future Migration Needed

**High Priority**:
1. Migrate from `ViewModelProviders.of()` to `ViewModelProvider()` or `by viewModels()`
2. Migrate from kotlin-android-extensions to View Binding
3. Update Gradle plugin from 4.1.0-alpha07 to stable version
4. Either implement or remove unused libraries (Koin, Glide, RxJava)

### Quick Commands

```bash
# Build debug APK
./gradlew assembleDebug

# Run tests
./gradlew test

# Run on device
./gradlew installDebug

# Clean build
./gradlew clean build
```

## Working with This Project

### When Adding Features

1. **Photo Attachment** - Most critical missing feature
   - Add storage permission
   - Implement photo selection UI
   - Handle Android scoped storage (API 29+)
   - Add Intent.EXTRA_STREAM for single/multiple photos
   - Validate photo sizes and formats

2. **Address Input** - Missing but needed
   - Add TextInputLayout to activity_main.xml
   - Bind to ViewModel
   - Consider GPS location lookup
   - Consider Google Places API for autocomplete

3. **User Profile** - Missing witness information
   - Create settings/profile screen
   - Save in SharedPreferences
   - Validate required fields before sending
   - Email, phone, address, postal code, full name

4. **Authority Email Lookup** - Critical for functionality
   - Create mapping of postal codes to authority emails
   - Implement lookup service (local DB or API)
   - Add validation and error handling
   - Provide fallback/manual entry option

### When Fixing Bugs

Common patterns to watch for:
- Null safety in View callbacks (especially Spinners)
- Input validation (license plates, emails, numbers)
- String formatting (SimpleDateFormat can throw)
- Intent resolution (check if email client exists)

### When Refactoring

Priority migrations:
1. ViewBinding instead of synthetics
2. ViewModelProvider instead of ViewModelProviders
3. Implement Koin DI or remove the dependencies
4. Add ProGuard rules and enable minification
5. Update to stable Gradle plugin version

## External Resources

- **Main Website**: https://www.weg-li.de
- **GitHub Repo**: https://github.com/weg-li/weg-li-android
- **German Traffic Law**: StVO (Straßenverkehrsordnung)

## Tips for Claude

### When Asked About Features

✅ **Say**: "This feature is planned but not implemented. See TODO at [file:line]"
✅ **Check**: MainActivity.kt:69, 71-72 and ApiServiceImpl.kt:7 for main TODOs

### When Asked About Errors

✅ **Check first**: docs/BUGS_AND_ISSUES.md for known issues
✅ **Priority**: Hardcoded email, missing photos, deprecated APIs

### When Suggesting Changes

✅ **Consider**: German legal requirements for valid reports
✅ **Remember**: Target users are German-speaking citizens
✅ **Keep**: Formal tone in email templates (legal requirement)

### When Testing

✅ **Test**: Email generation with ReportTest.kt as template
✅ **Remember**: Most functionality is manual (email client)
✅ **Check**: German string formatting, date formats (dd.MM.yyyy)

## Project Health

**Architecture**: 🟢 Good - Clean MVVM implementation
**Code Quality**: 🟡 Fair - Some deprecated APIs, minimal tests
**Completeness**: 🔴 Poor - Critical features missing (photos, email routing)
**Dependencies**: 🟡 Fair - Many unused libraries bloating APK
**Documentation**: 🟢 Good - Now has comprehensive docs
**Maintenance**: 🔴 At Risk - Deprecated APIs will break with updates

**Recommendation**: Complete the TODO features or mark as abandoned. The foundation is solid but the app is not production-ready.

---

**Last Updated**: 2025-11-18
**Documentation**: See `docs/` directory for detailed guides
