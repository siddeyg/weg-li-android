# weg-li-android Documentation Index

## Welcome

This documentation provides comprehensive information about the weg-li-android project, a mobile application for reporting parking violations in Germany.

## Documentation Structure

### 📋 Quick Start

- **[claude.md](../claude.md)** - Start here! Quick project overview and context for AI assistants and new developers
- **[README](../README.md)** - Project description and basic information (if exists)

### 🏗️ Architecture & Design

- **[ARCHITECTURE.md](ARCHITECTURE.md)** - Complete technical architecture documentation
  - Technology stack
  - MVVM pattern explanation
  - Component details
  - Data flow diagrams
  - Package structure
  - Dependency injection
  - UI/UX design
  - Performance considerations

### 💻 Development

- **[DEVELOPMENT.md](DEVELOPMENT.md)** - Developer setup and workflow guide
  - Prerequisites and setup
  - Building the project
  - Running and debugging
  - Testing guidelines
  - Code style conventions
  - Contributing guidelines
  - Common development tasks
  - Troubleshooting

### 🐛 Issues & Bugs

- **[BUGS_AND_ISSUES.md](BUGS_AND_ISSUES.md)** - Comprehensive bug report and issue tracking
  - Critical issues (3)
  - High priority issues (3)
  - Medium priority issues (12)
  - Low priority issues (5)
  - Testing gaps
  - Security considerations
  - Technical debt summary

### 📰 Articles

- **[ARTIKEL_DE.md](ARTIKEL_DE.md)** - German-language article about the project (2000 words)
  - Project background and motivation
  - Technical analysis
  - Features and functionality
  - Impact and significance

### 🔧 Patches

- **[patches/](../patches/)** - Bug fix patches
  - Critical bug fixes
  - Implementation guides
  - Migration helpers

## Documentation Purpose

### For New Developers

1. Start with **claude.md** for quick context
2. Read **ARCHITECTURE.md** to understand the design
3. Follow **DEVELOPMENT.md** to set up your environment
4. Review **BUGS_AND_ISSUES.md** to see known problems

### For Contributors

1. **DEVELOPMENT.md** - Setup and contribution workflow
2. **BUGS_AND_ISSUES.md** - Find issues to work on
3. **ARCHITECTURE.md** - Understand design decisions

### For Project Maintainers

1. **BUGS_AND_ISSUES.md** - Track technical debt
2. **patches/** - Review and apply fixes
3. **ARCHITECTURE.md** - Document architectural changes

### For AI Assistants (Claude)

1. **claude.md** - Primary context file
2. **ARCHITECTURE.md** - Deep technical details
3. **BUGS_AND_ISSUES.md** - Known issues to avoid

## Quick Reference

### Project Stats

| Metric | Value |
|--------|-------|
| **Language** | Kotlin 1.3.71 |
| **Architecture** | MVVM |
| **Min SDK** | 19 (Android 4.4) |
| **Target SDK** | 29 (Android 10) |
| **Package** | com.github.weg_li_android |
| **Main Activity** | MainActivity |
| **Dependencies** | 20+ libraries |
| **Test Coverage** | Low (~10%) |
| **Status** | MVP/Incomplete |

### Key Files

| File | Line Count | Purpose |
|------|-----------|---------|
| MainActivity.kt | 146 | Main UI and form handling |
| MainViewModel.kt | 51 | Business logic |
| Report.kt | 87 | Data model + email generation |
| activity_main.xml | 250 | Main layout |
| strings.xml | 160 | German localization |

### Known Issues Summary

- **Critical**: 3 (hardcoded email, missing photos, no API)
- **High**: 3 (missing permission, deprecated APIs)
- **Medium**: 12 (validation, unused deps, NPE risks)
- **Low**: 5 (typos, documentation, code quality)

**Total**: 23 documented issues

### Technology Stack

**Core**:
- Kotlin 1.3.71
- Android SDK 29
- Gradle 4.1.0-alpha07 (⚠️ alpha version)

**UI**:
- AndroidX AppCompat
- Material Components
- ConstraintLayout
- CardView

**Architecture**:
- ViewModel & LiveData
- Repository Pattern
- MVVM

**Utilities**:
- Timber (logging)
- Koin (⚠️ included but unused)
- Glide (⚠️ included but unused)
- RxJava (⚠️ included but unused)

### Documentation Files

```
weg-li-android/
├── claude.md                      # AI assistant context (2.5 KB)
├── README.md                      # (if exists)
├── docs/
│   ├── INDEX.md                   # This file (4 KB)
│   ├── ARCHITECTURE.md            # Architecture guide (35 KB)
│   ├── DEVELOPMENT.md             # Development guide (20 KB)
│   ├── BUGS_AND_ISSUES.md         # Bug report (30 KB)
│   └── ARTIKEL_DE.md              # German article (15 KB)
└── patches/
    ├── 01-fix-hardcoded-email.patch
    ├── 02-fix-deprecated-viewmodelproviders.patch
    ├── 03-add-null-check-spinner.patch
    └── README.md                  # Patch documentation
```

## Navigation Guide

### I want to...

#### Understand the project quickly
→ Read **claude.md**

#### Set up development environment
→ Follow **DEVELOPMENT.md**

#### Understand the architecture
→ Read **ARCHITECTURE.md**

#### Find bugs to fix
→ Review **BUGS_AND_ISSUES.md**

#### Apply bug fixes
→ See **patches/** directory

#### Learn about German legal context
→ Read **ARCHITECTURE.md** (Legal Background section) or **ARTIKEL_DE.md**

#### Add a new feature
→ Read **DEVELOPMENT.md** (Common Development Tasks)

#### Run tests
→ See **DEVELOPMENT.md** (Testing section)

#### Understand data flow
→ See **ARCHITECTURE.md** (Data Flow section)

#### Learn about violations
→ See **strings.xml** or **ARCHITECTURE.md** (Violation Types)

#### Contribute code
→ Follow **DEVELOPMENT.md** (Contributing section)

## Document Maintenance

### Updating Documentation

When making significant changes to the codebase:

1. **Code changes** → Update ARCHITECTURE.md if architecture changes
2. **New bugs found** → Add to BUGS_AND_ISSUES.md
3. **Bug fixes** → Remove from BUGS_AND_ISSUES.md, note in patches/
4. **New features** → Update ARCHITECTURE.md and DEVELOPMENT.md
5. **Dependency changes** → Update ARCHITECTURE.md and claude.md
6. **Build changes** → Update DEVELOPMENT.md

### Documentation Standards

- Use Markdown formatting
- Include code examples
- Add line number references (e.g., `MainActivity.kt:69`)
- Use emojis sparingly for navigation (✅ ❌ ⚠️ 🟢 🟡 🔴)
- Keep tables formatted and aligned
- Update "Last Updated" dates

### Documentation TODO

Future documentation to add:
- [ ] API documentation (when API is implemented)
- [ ] User guide (end-user facing)
- [ ] Deployment guide
- [ ] Changelog
- [ ] Contributing guidelines (separate file)
- [ ] Code of conduct
- [ ] Security policy
- [ ] Performance benchmarks
- [ ] Accessibility guide

## External Resources

### Project Links
- **Main Website**: https://www.weg-li.de
- **GitHub**: https://github.com/weg-li/weg-li-android
- **Issues**: https://github.com/weg-li/weg-li-android/issues

### Learning Resources
- [Android Developers](https://developer.android.com/)
- [Kotlin Documentation](https://kotlinlang.org/)
- [MVVM Architecture Guide](https://developer.android.com/jetpack/guide)
- [German StVO](https://www.gesetze-im-internet.de/stvo_2013/)

### Tools
- [Android Studio](https://developer.android.com/studio)
- [Gradle](https://gradle.org/)
- [GitHub](https://github.com/)

## Contributing to Documentation

Documentation improvements are welcome! When updating docs:

1. Ensure accuracy of technical information
2. Use clear, concise language
3. Include examples where helpful
4. Maintain consistent formatting
5. Update this index when adding new docs
6. Test all code examples
7. Verify all links work

## License

Documentation is part of the weg-li-android project. See project LICENSE file.

---

**Documentation Version**: 1.0
**Last Updated**: 2025-11-18
**Maintained By**: Project contributors

## Support

For questions about this documentation:
- Open an issue on GitHub
- Check existing documentation files
- Contact project maintainers

---

**[← Back to Project Root](../)**
