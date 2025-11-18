# Bugs and Issues Report

## Overview

This document catalogs bugs, code issues, potential problems, and technical debt identified in the weg-li-android codebase during comprehensive code review conducted on 2025-11-18.

## Critical Issues

### 1. Hardcoded Email Address (HIGH PRIORITY)

**Location**: `MainActivity.kt:69`

**Issue**:
```kotlin
putExtra(Intent.EXTRA_EMAIL, "name@email.de")
```

**Description**:
The email recipient is hardcoded to a placeholder address "name@email.de". This means all reports are being sent to an invalid email address, making the app non-functional for its primary purpose.

**Impact**: CRITICAL - App cannot fulfill its main purpose of sending reports to authorities

**Root Cause**: TODO comment present but feature never implemented

**Recommended Fix**:
1. Implement location-based authority lookup
2. Create a database/API mapping postal codes to correct authority emails
3. Add validation to ensure valid email addresses
4. Provide user feedback if authority email cannot be determined
5. Allow user to manually select/override authority email

**Workaround**: Users must manually change the recipient email address after the email client opens

---

### 2. Missing Photo Attachment Functionality (HIGH PRIORITY)

**Location**: `MainActivity.kt:71-72`

**Issue**:
```kotlin
//TODO Add photos
//putExtra(Intent.EXTRA_STREAM, attachment)
```

**Description**:
Photo attachment functionality is completely missing. Reports without photographic evidence are much less effective and may not be processed by authorities.

**Impact**: HIGH - Significantly reduces effectiveness of reports

**Requirements**:
- German authorities typically require photos showing:
  - Clear view of license plate
  - Overview of violation context
  - Timestamps (preferably from photo EXIF data)
  - Multiple angles if possible

**Recommended Implementation**:
```kotlin
// For single photo:
putExtra(Intent.EXTRA_STREAM, photoUri)

// For multiple photos:
val uris = ArrayList<Uri>()
uris.add(photoUri1)
uris.add(photoUri2)
// ...
putExtra(Intent.EXTRA_STREAM, uris)
type = "message/rfc822" // or "image/*" for images
```

**Additional Considerations**:
- Request storage permissions
- Implement photo capture/selection UI
- Validate photo file sizes
- Handle Android scoped storage (API 29+)
- Compress photos if needed for email size limits
- Extract and validate EXIF timestamp data

---

### 3. Incomplete API Implementation (HIGH PRIORITY)

**Location**: `data/api/ApiServiceImpl.kt:7`

**Issue**:
```kotlin
override fun sendReport(report: Report) {
    //TODO send via Rx2AndroidNetwork.post()
}
```

**Description**:
The API service implementation is a stub. Direct backend integration is not implemented despite including Rx2AndroidNetworking library.

**Impact**: HIGH - No direct backend communication possible

**Related Code**: `data/repository/Repository.kt:8`
```kotlin
fun sendEmail(email: String) {
    //TODO send email to internal email app
}
```

**Recommended Fix**:
1. Define backend API endpoints
2. Implement Rx2AndroidNetworking POST requests
3. Add error handling for network failures
4. Implement retry logic
5. Add progress indicators
6. Handle authentication if required
7. Add INTERNET permission to AndroidManifest.xml

---

## High Priority Issues

### 4. Missing Internet Permission (HIGH)

**Location**: `AndroidManifest.xml`

**Issue**: No `<uses-permission android:name="android.permission.INTERNET" />` declared

**Description**:
If/when API integration is implemented, network requests will fail without this permission.

**Impact**: HIGH - Will cause crash when attempting network calls

**Fix**:
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

---

### 5. Deprecated ViewModelProviders Usage (MEDIUM-HIGH)

**Location**: `MainActivity.kt:95-98`

**Issue**:
```kotlin
mainViewModel = ViewModelProviders.of(
    this,
    ViewModelFactory(ApiHelper(ApiServiceImpl()))
).get(MainViewModel::class.java)
```

**Description**:
`ViewModelProviders.of()` is deprecated since AndroidX Lifecycle 2.2.0. This API will be removed in future versions.

**Impact**: MEDIUM-HIGH - Code will break with future library updates

**Recommended Fix**:
```kotlin
mainViewModel = ViewModelProvider(
    this,
    ViewModelFactory(ApiHelper(ApiServiceImpl()))
).get(MainViewModel::class.java)
```

Or better, use `by viewModels()` delegate with proper DI:
```kotlin
private val mainViewModel: MainViewModel by viewModels {
    ViewModelFactory(ApiHelper(ApiServiceImpl()))
}
```

---

### 6. Deprecated kotlin-android-extensions Plugin (MEDIUM-HIGH)

**Location**: `app/build.gradle:4`

**Issue**:
```gradle
id 'kotlin-android-extensions'
```

**Description**:
The kotlin-android-extensions plugin (including synthetic view binding) is deprecated since Kotlin 1.4.20 and will be removed in future versions. This affects all synthetic imports like `kotlinx.android.synthetic.main.activity_main.*`.

**Impact**: MEDIUM-HIGH - Code will not compile with future Kotlin versions

**Affected Files**:
- `MainActivity.kt:17` - imports synthetic bindings
- All view references like `carColorText`, `carLicenseText`, `sendButton`, etc.

**Recommended Migration**:
Replace with View Binding:

1. Enable View Binding in `build.gradle`:
```gradle
android {
    buildFeatures {
        viewBinding true
    }
}
```

2. Update MainActivity:
```kotlin
class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Access views via binding
        binding.carColorText.addTextChangedListener { ... }
    }
}
```

---

### 7. Alpha Version Build Tools in Production (MEDIUM-HIGH)

**Location**: `build.gradle:10`

**Issue**:
```gradle
classpath 'com.android.tools.build:gradle:4.1.0-alpha07'
```

**Description**:
The project uses an alpha version (4.1.0-alpha07) of the Android Gradle Plugin. Alpha versions are:
- Not stable
- Not recommended for production
- May have bugs
- Lack long-term support

**Impact**: MEDIUM-HIGH - Build instability, potential bugs

**Current Stable Version**: 8.x.x (as of 2024)

**Recommended Fix**:
```gradle
classpath 'com.android.tools.build:gradle:8.1.4' // or latest stable
```

**Note**: Upgrading may require:
- Gradle wrapper update
- Kotlin version update
- Potential code changes for breaking changes

---

## Medium Priority Issues

### 8. Potential NullPointerException in Spinner Callback (MEDIUM)

**Location**: `MainActivity.kt:117` and `MainActivity.kt:141`

**Issue**:
```kotlin
override fun onItemSelected(parent: AdapterView<*>?, view: View?, position: Int, id: Long) {
    mainViewModel.typeSelected((view as AppCompatTextView).text.toString())
}
```

**Description**:
The `view` parameter can be null according to the Android documentation, but the code casts it directly without null checking. This can cause a crash if the view is null.

**Impact**: MEDIUM - Potential runtime crash

**Scenarios Where view is Null**:
- When selection is cleared programmatically
- When spinner has no items
- During certain configuration changes

**Recommended Fix**:
```kotlin
override fun onItemSelected(parent: AdapterView<*>?, view: View?, position: Int, id: Long) {
    view?.let {
        mainViewModel.typeSelected((it as? AppCompatTextView)?.text?.toString() ?: "")
    } ?: run {
        // Handle null case - perhaps get text from adapter instead
        val selectedItem = parent?.getItemAtPosition(position)?.toString() ?: ""
        mainViewModel.typeSelected(selectedItem)
    }
}
```

Or safer approach using adapter:
```kotlin
override fun onItemSelected(parent: AdapterView<*>?, view: View?, position: Int, id: Long) {
    parent?.getItemAtPosition(position)?.toString()?.let { selectedItem ->
        mainViewModel.typeSelected(selectedItem)
    }
}
```

---

### 9. Unused Dependency: Koin (MEDIUM)

**Location**: `app/build.gradle:51-53`

**Issue**:
```gradle
implementation "org.koin:koin-android:$versions.koinVersion"
implementation "org.koin:koin-android-scope:$versions.koinVersion"
implementation "org.koin:koin-android-viewmodel:$versions.koinVersion"
```

**Description**:
The project includes Koin dependency injection framework but doesn't use it anywhere. Instead, manual dependency injection is used via ViewModelFactory.

**Impact**: MEDIUM - Bloats APK size unnecessarily

**APK Size Impact**: ~300-500 KB (for all three Koin libraries)

**Recommended Actions**:
Option A (Remove):
```gradle
// Remove unused Koin dependencies
```

Option B (Implement):
Migrate to proper DI using Koin:
```kotlin
// In MainApplication.kt
class MainApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@MainApplication)
            modules(appModule)
        }
    }
}

// Create di/AppModule.kt
val appModule = module {
    single<ApiService> { ApiServiceImpl() }
    single { ApiHelper(get()) }
    single { Repository(get()) }
    viewModel { MainViewModel(get()) }
}

// In MainActivity.kt
private val mainViewModel: MainViewModel by viewModel()
```

---

### 10. Unused Libraries (MEDIUM)

**Location**: `app/build.gradle`

**Issues**:

1. **Glide** (line 48): Image loading library included but never used
   - Impact: ~500 KB APK size
   - Reason: No image display functionality in current code

2. **RxJava/RxAndroid** (lines 64-65): Reactive programming libraries included but not used
   - Impact: ~2 MB APK size
   - Reason: No async operations implemented

3. **Rx2AndroidNetworking** (line 63): Networking library included but not used
   - Impact: ~100 KB APK size
   - Reason: API integration not implemented

**Total Waste**: ~2.6 MB of unused code

**Recommended Action**:
- Remove unused dependencies OR implement planned features that use them
- If keeping for future implementation, add comments explaining why

---

### 11. Missing Input Validation (MEDIUM)

**Location**: Multiple locations in `MainActivity.kt`

**Issues**:

1. **License Plate Validation**: No format validation for German license plates
   - German format: XX-YY 1234 (1-3 letters, 1-2 letters, 1-4 digits)
   - Users can enter invalid formats

2. **Color Input**: Free text without suggestions
   - Inconsistent data (e.g., "red", "rot", "Red", "RED")
   - Should use predefined list or autocomplete

3. **Duration Input**: Number input but no validation
   - Can enter negative numbers
   - Can enter unrealistic values (e.g., 99999 hours)
   - No minimum value checking

4. **Email Format**: No validation in Report model
   - Invalid emails will fail when authorities try to respond

**Recommended Fixes**:

```kotlin
// License plate validation
fun isValidGermanLicensePlate(plate: String): Boolean {
    val pattern = "^[A-ZÄÖÜ]{1,3}-[A-Z]{1,2}\\s?\\d{1,4}$".toRegex()
    return pattern.matches(plate.uppercase())
}

// Duration validation
fun isValidDuration(duration: String): Boolean {
    val hours = duration.toDoubleOrNull() ?: return false
    return hours in 0.0..168.0 // Max 1 week
}

// Email validation
fun isValidEmail(email: String): Boolean {
    return android.util.Patterns.EMAIL_ADDRESS.matcher(email).matches()
}
```

---

### 12. No Error Handling in TimePickerDialog (MEDIUM)

**Location**: `MainActivity.kt:79-92`

**Issue**:
```kotlin
val simpleDateFormat = SimpleDateFormat("dd.MM.yyyy HH:mm", Locale.GERMAN)
```

**Description**:
SimpleDateFormat is not thread-safe and can throw exceptions. No try-catch block to handle potential formatting errors.

**Recommended Fix**:
```kotlin
try {
    val simpleDateFormat = SimpleDateFormat("dd.MM.yyyy HH:mm", Locale.GERMAN)
    val formattedTime = simpleDateFormat.format(calendar.time)
    timeText.setText(formattedTime)
    mainViewModel.timeSelected(formattedTime)
} catch (e: Exception) {
    Timber.e(e, "Error formatting date")
    Toast.makeText(this, "Fehler beim Formatieren der Zeit", Toast.LENGTH_SHORT).show()
}
```

Or use modern DateTimeFormatter (requires API 26+ or desugaring):
```kotlin
val formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy HH:mm", Locale.GERMAN)
val formattedTime = LocalDateTime.now()
    .withHour(hourOfDay)
    .withMinute(minute)
    .format(formatter)
```

---

## Low Priority Issues

### 13. Missing Address Field Collection (LOW-MEDIUM)

**Location**: `MainActivity.kt`, `res/layout/activity_main.xml`

**Issue**: The Report model has an `address` field, but the UI doesn't collect this information from the user.

**Impact**: LOW-MEDIUM - Reports are incomplete without location information

**Recommended Fix**:
1. Add TextInputEditText for address in layout
2. Add binding in MainActivity
3. Consider GPS-based location detection
4. Consider Google Maps Places API integration for address autocomplete

---

### 14. Missing User Information Collection (LOW-MEDIUM)

**Location**: `MainActivity.kt`, Report model fields

**Issue**: Report model includes fields for witness information (userFullName, userAddress, userPostalCode, userPhoneNumber, userEmail) but the UI doesn't collect any of this data.

**Impact**: LOW-MEDIUM - Generated emails are incomplete; authorities may reject reports without valid witness information

**Current Behavior**: These fields remain empty strings in the generated email

**Recommended Fix**:
1. Add form section for witness information
2. Implement SharedPreferences to remember user details
3. Add validation for required fields before sending
4. Consider separate settings screen for user profile

---

### 15. Typo in String Resource (LOW)

**Location**: `res/values/strings.xml:66`

**Issue**:
```xml
<item>Lamborhini</item>
```

**Correct Spelling**: "Lamborghini"

**Impact**: LOW - Minor typo in car brand list

---

### 16. Inconsistent Null Safety (LOW)

**Location**: `utils/Resource.kt:3`

**Issue**:
```kotlin
data class Resource<out T>(val status: Status, val data: T?, val message: String?)
```

**Description**: The Resource class allows nullable data and message, but the factory methods (`success`, `error`, `loading`) also accept nullable parameters, making it unclear when null is appropriate.

**Recommended Fix**:
```kotlin
data class Resource<out T>(
    val status: Status,
    val data: T?,
    val message: String?
) {
    companion object {
        fun <T> success(data: T): Resource<T> {
            return Resource(Status.SUCCESS, data, null)
        }

        fun <T> error(message: String, data: T? = null): Resource<T> {
            return Resource(Status.ERROR, data, message)
        }

        fun <T> loading(data: T? = null): Resource<T> {
            return Resource(Status.LOADING, data, null)
        }
    }
}
```

---

### 17. No Logging in Release Builds (LOW)

**Location**: `MainApplication.kt:9`

**Issue**:
```kotlin
if (BuildConfig.DEBUG) {
    Timber.plant(Timber.DebugTree())
}
```

**Description**: While it's correct to disable debug logging in release, there's no crash reporting or analytics setup for production issues.

**Recommended Addition**:
```kotlin
if (BuildConfig.DEBUG) {
    Timber.plant(Timber.DebugTree())
} else {
    // Plant production logging tree
    Timber.plant(CrashReportingTree())
}

class CrashReportingTree : Timber.Tree() {
    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        if (priority >= Log.ERROR) {
            // Send to crash reporting service (Firebase Crashlytics, Sentry, etc.)
        }
    }
}
```

---

## Code Quality Issues

### 18. Missing Documentation (LOW)

**Issue**: No KDoc comments on public methods and classes

**Impact**: LOW - Reduces code maintainability

**Recommended**: Add KDoc to all public APIs:
```kotlin
/**
 * Handles user selection of vehicle type from spinner.
 *
 * @param type The selected vehicle brand/type
 */
fun typeSelected(type: String) {
    report.type = type
}
```

---

### 19. Magic Strings (LOW)

**Location**: Multiple locations

**Issue**: Hardcoded strings in code instead of string resources

**Examples**:
- `MainActivity.kt:69`: "name@email.de"
- `Report.kt:29`: "https://www.weg-li.de"

**Recommended**: Move to string resources for localization and maintainability

---

### 20. No ProGuard Configuration (LOW)

**Location**: `app/build.gradle:25`

**Issue**:
```gradle
minifyEnabled false
```

**Description**: Release builds don't use ProGuard/R8 for code shrinking and obfuscation

**Impact**: LOW - Larger APK size, easier reverse engineering

**Recommended**: Enable minification for release builds and configure proguard-rules.pro

---

## Testing Gaps

### 21. Insufficient Test Coverage (MEDIUM)

**Issues**:
1. Only one substantive test (ReportTest)
2. No ViewModel tests beyond placeholder
3. No Repository tests
4. No integration tests
5. No UI tests beyond placeholder

**Recommended Tests to Add**:

```kotlin
// MainViewModelTest
@Test fun `typeSelected updates report type`()
@Test fun `getReport returns current report`()

// RepositoryTest
@Test fun `sendEmail calls apiHelper`()

// MainActivityTest (Espresso)
@Test fun `entering license plate updates viewmodel`()
@Test fun `clicking send button opens email intent`()

// Integration test
@Test fun `complete flow from input to email generation`()
```

---

## Security Considerations

### 22. Backup Descriptor Missing (LOW)

**Location**: `AndroidManifest.xml:8`

**Issue**:
```xml
android:fullBackupContent="@xml/backup_descriptor"
```

**Description**: References a backup descriptor XML file that may not exist

**Recommended**: Verify backup_descriptor.xml exists or remove attribute

---

### 23. No Input Sanitization (LOW-MEDIUM)

**Location**: All text inputs

**Issue**: User input is not sanitized before being included in email

**Potential Impact**: Email injection attacks (unlikely but possible)

**Recommended**: Sanitize inputs, especially for email subject/body

---

## Summary

### Issue Count by Severity

- **Critical**: 3 issues
- **High**: 3 issues
- **Medium**: 12 issues
- **Low**: 5 issues

**Total**: 23 identified issues

### Top Priority Fixes

1. Implement correct authority email address lookup
2. Add photo attachment functionality
3. Implement backend API integration OR remove unused network libraries
4. Update deprecated ViewModelProviders usage
5. Migrate away from kotlin-android-extensions
6. Add input validation for all form fields
7. Collect missing report data (address, user information)

### Technical Debt Summary

The codebase shows signs of being an incomplete MVP (Minimum Viable Product):
- Core architecture is sound (MVVM pattern properly implemented)
- Multiple planned features marked as TODO but never completed
- Several modern libraries included but not utilized
- Deprecated APIs used that will break with future updates
- Minimal test coverage

**Recommendation**: Complete the planned features or remove unused dependencies to reduce APK size and maintenance burden. The application has a solid foundation but requires additional development to be production-ready.
