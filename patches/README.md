# Bug Fix Patches

This directory contains patch files for fixing bugs and issues identified in the weg-li-android codebase.

## Overview

These patches address critical and high-priority issues documented in `docs/BUGS_AND_ISSUES.md`. Each patch file includes:
- Description of the problem
- Explanation of the fix
- Impact analysis
- Testing recommendations

## Available Patches

### 01-fix-deprecated-viewmodelproviders.patch
**Priority**: High
**Issue**: Deprecated ViewModelProviders API usage
**Fix**: Migrate to ViewModelProvider or viewModels() delegate

**Before**:
```kotlin
mainViewModel = ViewModelProviders.of(this, factory).get(MainViewModel::class.java)
```

**After**:
```kotlin
private val mainViewModel: MainViewModel by viewModels { ViewModelFactory(...) }
```

**Related**: BUGS_AND_ISSUES.md #5

---

### 02-fix-null-safety-spinner.patch
**Priority**: Medium
**Issue**: Potential NullPointerException in Spinner callbacks
**Fix**: Add null checks and use adapter instead of view parameter

**Before**:
```kotlin
override fun onItemSelected(..., view: View?, ...) {
    mainViewModel.typeSelected((view as AppCompatTextView).text.toString())
}
```

**After**:
```kotlin
override fun onItemSelected(..., view: View?, ...) {
    val selectedType = parent?.getItemAtPosition(position)?.toString() ?: ""
    if (selectedType.isNotEmpty()) {
        mainViewModel.typeSelected(selectedType)
    }
}
```

**Related**: BUGS_AND_ISSUES.md #8

---

### 03-add-input-validation.patch
**Priority**: Medium
**Issue**: No input validation for form fields
**Fix**: Add validation for license plate format, duration, and required fields

**Features**:
- German license plate format validation (e.g., B-CD-1234)
- Duration validation (0-168 hours)
- Required field checking before send
- User-friendly error messages in German

**Related**: BUGS_AND_ISSUES.md #11

---

### 04-add-internet-permission.patch
**Priority**: High
**Issue**: Missing INTERNET permission for API calls
**Fix**: Add permission to AndroidManifest.xml

**Before**:
```xml
<manifest ...>
    <application ...>
```

**After**:
```xml
<manifest ...>
    <uses-permission android:name="android.permission.INTERNET" />
    <application ...>
```

**Related**: BUGS_AND_ISSUES.md #4

---

## How to Apply Patches

### Using Git Apply

```bash
# Navigate to project root
cd /path/to/weg-li-android

# Apply a single patch
git apply patches/01-fix-deprecated-viewmodelproviders.patch

# Apply with checking (dry run)
git apply --check patches/01-fix-deprecated-viewmodelproviders.patch

# Apply all patches
for patch in patches/*.patch; do
    git apply "$patch"
done
```

### Using Patch Command

```bash
# Apply patch
patch -p1 < patches/01-fix-deprecated-viewmodelproviders.patch

# Dry run
patch -p1 --dry-run < patches/01-fix-deprecated-viewmodelproviders.patch
```

### Manual Application

If patches don't apply cleanly (due to code changes), apply manually:

1. Open the patch file
2. Identify the files to modify
3. Locate the code sections marked with `-` (remove) and `+` (add)
4. Make the changes manually in your editor
5. Test the changes

## Testing After Applying Patches

### Build Test
```bash
./gradlew clean build
```

### Unit Tests
```bash
./gradlew test
```

### Lint Check
```bash
./gradlew lint
```

### Run on Device
```bash
./gradlew installDebug
```

## Patch Application Order

**Recommended order**:

1. **04-add-internet-permission.patch** (simple, no dependencies)
2. **02-fix-null-safety-spinner.patch** (improves stability)
3. **01-fix-deprecated-viewmodelproviders.patch** (API migration)
4. **03-add-input-validation.patch** (adds new functionality)

## Not Included in Patches

The following critical issues require more extensive changes and are documented but not provided as patches:

### ❌ Hardcoded Email Address (CRITICAL)
**File**: `MainActivity.kt:69`
**Issue**: Email recipient is "name@email.de"
**Why no patch**: Requires database/API for authority lookup
**Recommendation**: Implement location-based authority email service

### ❌ Missing Photo Attachments (CRITICAL)
**File**: `MainActivity.kt:71-72`
**Issue**: Photo attachment code commented out
**Why no patch**: Requires full feature implementation:
- Photo selection UI
- Storage permissions
- Intent handling
- Multiple photo support

**Recommendation**: Implement complete photo feature

### ❌ API Implementation (CRITICAL)
**File**: `ApiServiceImpl.kt:7`
**Issue**: API service is stub
**Why no patch**: Requires backend integration:
- API endpoint definitions
- Network error handling
- Authentication
- Request/response models

**Recommendation**: Implement full API layer or remove unused libraries

### ❌ kotlin-android-extensions Migration (HIGH)
**Issue**: Deprecated plugin
**Why no patch**: Large-scale refactoring affecting multiple files
**Recommendation**: Migrate to View Binding:

```gradle
// build.gradle
android {
    buildFeatures {
        viewBinding true
    }
}
```

Then update all Activities/Fragments to use binding instead of synthetics.

## Patch Compatibility

These patches were created for commit: **ff36f71**

If you're working with a different version:
- Patches may not apply cleanly
- Line numbers may differ
- Manual adjustments may be needed

## Creating New Patches

To create a patch file:

```bash
# Make your changes
git add <files>

# Create patch
git diff --cached > patches/05-your-fix-name.patch

# Or from commits
git format-patch -1 HEAD
```

## Known Issues After Patches

Even after applying all patches, the following issues remain:

1. **Hardcoded email address** - Manual fix required
2. **Missing photo functionality** - Feature implementation required
3. **Incomplete API** - Backend integration required
4. **Missing form fields** - UI additions required (address, user info)
5. **Unused dependencies** - Manual removal required (Koin, Glide, RxJava)
6. **Alpha build tools** - Gradle version update required

See `docs/BUGS_AND_ISSUES.md` for complete issue list.

## Support

For questions or issues with patches:
- Check `docs/BUGS_AND_ISSUES.md` for context
- Review `docs/DEVELOPMENT.md` for setup help
- Open an issue on GitHub

## License

These patches are part of the weg-li-android project and follow the same license.

---

**Last Updated**: 2025-11-18
**Patch Count**: 4
**Bugs Addressed**: 4 of 23 documented issues
