# Development Guide

## Getting Started

This guide will help you set up the weg-li-android development environment and contribute to the project.

## Prerequisites

### Required Software

1. **JDK (Java Development Kit)**
   - Version: JDK 8 or higher
   - Recommended: JDK 11
   - Download: https://adoptium.net/

2. **Android Studio**
   - Version: Android Studio Arctic Fox (2020.3.1) or later
   - Recommended: Latest stable version
   - Download: https://developer.android.com/studio

3. **Android SDK**
   - Minimum SDK: API 19 (Android 4.4 KitKat)
   - Target SDK: API 29 (Android 10)
   - Build Tools: 29.0.3
   - Install via Android Studio SDK Manager

4. **Git**
   - Any recent version
   - Download: https://git-scm.com/

### Optional but Recommended

- **Android Device or Emulator**
  - Physical device running Android 4.4+ (recommended for testing)
  - Android Emulator with API 29

- **Command Line Tools**
  - `adb` (Android Debug Bridge) - included with Android SDK
  - `gradle` - project uses wrapper, but global installation can be helpful

## Project Setup

### Clone the Repository

```bash
git clone https://github.com/weg-li/weg-li-android.git
cd weg-li-android
```

### Open in Android Studio

1. Launch Android Studio
2. Select "Open an Existing Project"
3. Navigate to the cloned repository directory
4. Click "OK"
5. Wait for Gradle sync to complete

### Gradle Sync

The project will automatically sync Gradle dependencies. If sync fails:

1. Check your internet connection
2. File → Invalidate Caches / Restart
3. Delete `.gradle` folder and `.idea` folder, then re-open project

### Build Configuration

The project uses Gradle with the following structure:

```
weg-li-android/
├── build.gradle          # Root build file
├── dependencies.gradle   # Centralized version management
├── settings.gradle       # Project settings
├── gradle.properties     # Gradle configuration
├── gradlew              # Gradle wrapper (Unix)
├── gradlew.bat          # Gradle wrapper (Windows)
└── app/
    └── build.gradle     # App module build file
```

## Building the Project

### Using Android Studio

1. **Build APK**: Build → Build Bundle(s) / APK(s) → Build APK(s)
2. **Build Release**: Build → Generate Signed Bundle / APK
3. **Run on Device/Emulator**: Run → Run 'app' (or press Shift+F10)

### Using Command Line

```bash
# Debug build
./gradlew assembleDebug

# Release build (unsigned)
./gradlew assembleRelease

# Install on connected device
./gradlew installDebug

# Run all tests
./gradlew test

# Run instrumentation tests
./gradlew connectedAndroidTest
```

### Build Outputs

- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`
- Release APK: `app/build/outputs/apk/release/app-release-unsigned.apk`

## Running the App

### On Android Emulator

1. Tools → AVD Manager
2. Create Virtual Device (if none exists)
3. Select device definition (e.g., Pixel 4)
4. Select system image (API 29 recommended)
5. Click "Finish"
6. Click "Play" button to launch emulator
7. Run → Run 'app'

### On Physical Device

1. Enable Developer Options on your Android device:
   - Settings → About Phone
   - Tap "Build Number" 7 times
2. Enable USB Debugging:
   - Settings → Developer Options
   - Enable "USB Debugging"
3. Connect device via USB
4. Accept USB debugging prompt on device
5. Run → Run 'app'

Verify device connection:
```bash
adb devices
```

## Project Structure

```
app/src/
├── main/
│   ├── java/com/github/weg_li_android/
│   │   ├── MainActivity.kt              # Main activity
│   │   ├── MainApplication.kt           # Application class
│   │   ├── ui/
│   │   │   ├── main/viewmodel/
│   │   │   │   └── MainViewModel.kt    # Main ViewModel
│   │   │   └── base/
│   │   │       └── ViewModelFactory.kt # ViewModel factory
│   │   ├── data/
│   │   │   ├── model/
│   │   │   │   └── Report.kt           # Report data model
│   │   │   ├── api/
│   │   │   │   ├── ApiService.kt       # API interface
│   │   │   │   ├── ApiServiceImpl.kt   # API implementation
│   │   │   │   └── ApiHelper.kt        # API helper
│   │   │   └── repository/
│   │   │       └── Repository.kt       # Repository
│   │   └── utils/
│   │       ├── Resource.kt             # Resource wrapper
│   │       └── Status.kt               # Status enum
│   ├── res/
│   │   ├── layout/
│   │   │   └── activity_main.xml       # Main layout
│   │   ├── values/
│   │   │   ├── strings.xml             # String resources
│   │   │   ├── colors.xml              # Color definitions
│   │   │   ├── styles.xml              # Styles
│   │   │   └── dimens.xml              # Dimensions
│   │   ├── drawable/                   # Drawables
│   │   ├── mipmap/                     # App icons
│   │   └── xml/                        # XML resources
│   └── AndroidManifest.xml             # App manifest
├── test/                               # Unit tests
│   └── java/com/github/weg_li_android/
│       ├── ExampleUnitTest.kt
│       ├── ui/main/viewmodel/
│       │   └── MainViewModelTest.kt
│       └── data/model/
│           └── ReportTest.kt
└── androidTest/                        # Instrumentation tests
    └── java/com/github/weg_li_android/
        └── ExampleInstrumentedTest.kt
```

## Development Workflow

### Coding Standards

#### Kotlin Style Guide

Follow the official Kotlin coding conventions:
https://kotlinlang.org/docs/coding-conventions.html

Key points:
- Use 4 spaces for indentation
- Use camelCase for function and variable names
- Use PascalCase for class names
- Use UPPER_SNAKE_CASE for constants
- Use meaningful names
- Prefer expression syntax when possible
- Use trailing commas in multi-line collections

#### Code Formatting

Android Studio settings are configured in `.idea/codeStyles/`.

Format code before committing:
- Code → Reformat Code (Ctrl+Alt+L / Cmd+Alt+L)
- Code → Optimize Imports (Ctrl+Alt+O / Cmd+Alt+O)

### Version Control

#### Branching Strategy

- `master` - main development branch
- `feature/xyz` - feature branches
- `bugfix/xyz` - bug fix branches
- `release/x.y.z` - release branches

#### Commit Messages

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Build process, dependencies, etc.

Examples:
```
feat(report): add photo attachment functionality

Implemented multi-photo selection and attachment to email intent.
Users can now attach up to 5 photos per report.

Closes #123

---

fix(validation): add null check for spinner selection

Prevents NPE when spinner view is null during onItemSelected callback.
Now safely handles null views by getting selection from adapter instead.

Fixes #456
```

### Testing

#### Writing Unit Tests

Location: `app/src/test/java/`

Example:
```kotlin
class MainViewModelTest {

    private lateinit var viewModel: MainViewModel
    private lateinit var repository: Repository

    @Before
    fun setup() {
        repository = mock()
        viewModel = MainViewModel(repository)
    }

    @Test
    fun `typeSelected updates report type`() {
        // Given
        val expectedType = "BMW"

        // When
        viewModel.typeSelected(expectedType)

        // Then
        assertEquals(expectedType, viewModel.getReport().type)
    }
}
```

Run tests:
```bash
./gradlew test
```

#### Writing Instrumentation Tests

Location: `app/src/androidTest/java/`

Example:
```kotlin
@RunWith(AndroidJUnit4::class)
class MainActivityTest {

    @get:Rule
    val activityRule = ActivityScenarioRule(MainActivity::class.java)

    @Test
    fun testLicensePlateInput() {
        onView(withId(R.id.carLicenseText))
            .perform(typeText("B-CD-1234"))
            .check(matches(withText("B-CD-1234")))
    }
}
```

Run instrumentation tests:
```bash
./gradlew connectedAndroidTest
```

### Debugging

#### Logcat

View logs in Android Studio: View → Tool Windows → Logcat

Filter by tag:
```kotlin
Timber.tag("MainActivity").d("Debug message")
```

#### Timber Usage

The project uses Timber for logging:

```kotlin
// Debug logging
Timber.d("Debug message: %s", value)

// Error logging
Timber.e(throwable, "Error occurred")

// Warning
Timber.w("Warning message")

// Info
Timber.i("Info message")
```

Timber is only active in debug builds (configured in MainApplication).

#### Breakpoints

1. Click left gutter in editor to set breakpoint
2. Run → Debug 'app' (or press Shift+F9)
3. Use debugger controls to step through code

### Code Review Checklist

Before submitting a pull request:

- [ ] Code compiles without errors
- [ ] All tests pass
- [ ] New features have tests
- [ ] Code is formatted (Ctrl+Alt+L)
- [ ] Imports are optimized (Ctrl+Alt+O)
- [ ] No TODO comments (or documented as future work)
- [ ] No debug logging left in code (use Timber properly)
- [ ] Strings are in string resources (not hardcoded)
- [ ] Commit messages follow conventions
- [ ] Branch is up to date with master
- [ ] No merge conflicts

## Common Development Tasks

### Adding a New Dependency

1. Add version to `dependencies.gradle`:
```gradle
ext.versions = [
    // ...
    newLibraryVersion: '1.0.0',
]
```

2. Add dependency to `app/build.gradle`:
```gradle
dependencies {
    implementation "com.example:library:$versions.newLibraryVersion"
}
```

3. Sync Gradle
4. Document why the dependency is needed

### Adding a New Screen

1. Create new Activity or Fragment
2. Create corresponding layout XML
3. Create ViewModel if needed
4. Update navigation/intent handling
5. Add to AndroidManifest.xml if Activity
6. Write tests

### Adding a New API Endpoint

1. Define method in `ApiService` interface
2. Implement in `ApiServiceImpl`
3. Add repository method in `Repository`
4. Update ViewModel to use new method
5. Handle loading/success/error states
6. Write unit tests

### Modifying the Report Model

1. Update `Report` data class
2. Update `getEmail()` method if needed
3. Update UI to collect new fields
4. Update ViewModel methods
5. Update tests (especially `ReportTest`)

## Troubleshooting

### Gradle Sync Failed

**Error**: "Gradle sync failed: Could not resolve dependencies"

**Solutions**:
1. Check internet connection
2. File → Invalidate Caches / Restart
3. Delete `~/.gradle/caches/` and re-sync
4. Check if JCenter is accessible (try VPN if blocked)

### App Crashes on Launch

**Steps**:
1. Check Logcat for stack trace
2. Identify exception type and location
3. Check if all required permissions are in manifest
4. Verify Application class initialization
5. Check if Timber is properly initialized

### Build is Slow

**Optimizations**:
1. Enable offline mode: Preferences → Gradle → Offline work
2. Increase heap size in `gradle.properties`:
   ```
   org.gradle.jvmargs=-Xmx2048m
   ```
3. Enable Gradle daemon:
   ```
   org.gradle.daemon=true
   ```
4. Use `--parallel` flag:
   ```bash
   ./gradlew assembleDebug --parallel
   ```

### Emulator is Slow

**Solutions**:
1. Enable Intel HAXM (or AMD equivalent)
2. Allocate more RAM to AVD
3. Use x86/x86_64 system image (not ARM)
4. Reduce screen resolution
5. Use physical device instead

## Resources

### Official Documentation

- [Android Developers](https://developer.android.com/)
- [Kotlin Language](https://kotlinlang.org/)
- [Android Architecture Components](https://developer.android.com/topic/libraries/architecture)

### Libraries Documentation

- [Koin](https://insert-koin.io/)
- [RxJava](https://github.com/ReactiveX/RxJava)
- [Glide](https://github.com/bumptech/glide)
- [Timber](https://github.com/JakeWharton/timber)

### Code Style

- [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- [Android Kotlin Style Guide](https://developer.android.com/kotlin/style-guide)

### Learning Resources

- [Android Basics in Kotlin](https://developer.android.com/courses/android-basics-kotlin/course)
- [MVVM Architecture](https://developer.android.com/jetpack/guide)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)

## Contributing

### Getting Help

- Check existing documentation
- Search existing issues on GitHub
- Ask in project discussions
- Contact maintainers

### Reporting Bugs

Use the GitHub issue tracker. Include:
- Android version
- Device model
- Steps to reproduce
- Expected vs actual behavior
- Stack trace from Logcat
- Screenshots if applicable

### Suggesting Features

Open a GitHub issue with:
- Clear description of feature
- Use case / motivation
- Proposed implementation approach
- Any UI mockups

### Pull Request Process

1. Fork the repository
2. Create feature branch from `master`
3. Make your changes
4. Write tests
5. Update documentation
6. Commit with conventional commit messages
7. Push to your fork
8. Create pull request
9. Respond to code review feedback
10. Wait for merge approval

## Release Process

### Version Numbering

Follow Semantic Versioning (SemVer):
- MAJOR.MINOR.PATCH
- Example: 1.2.3

### Creating a Release

1. Update version in `dependencies.gradle`:
   ```gradle
   versionCode: 2,
   versionName: '1.1.0',
   ```

2. Update CHANGELOG.md

3. Create release branch:
   ```bash
   git checkout -b release/1.1.0
   ```

4. Build release APK:
   ```bash
   ./gradlew assembleRelease
   ```

5. Test thoroughly

6. Create signed APK for distribution

7. Tag release:
   ```bash
   git tag -a v1.1.0 -m "Release version 1.1.0"
   git push origin v1.1.0
   ```

8. Create GitHub release with release notes

## License

See LICENSE file in project root.

## Contact

- GitHub: https://github.com/weg-li/weg-li-android
- Website: https://www.weg-li.de

---

Happy coding! 🚀
