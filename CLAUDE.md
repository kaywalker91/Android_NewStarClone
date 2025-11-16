# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Android application clone of a Starbucks-style app called "New_StarClone". The app is written in Java (not Kotlin) and uses Firebase for authentication and data storage.

**Package name:** `com.kaywalker.new_starclone`
**Min SDK:** 23 (Android 6.0)
**Target SDK:** 32 (Android 12L)
**Build tool:** Gradle 7.2.1

## Build Commands

```bash
# Build the project (debug variant)
./gradlew assembleDebug

# Build release variant
./gradlew assembleRelease

# Clean build artifacts
./gradlew clean

# Install debug APK to connected device/emulator
./gradlew installDebug

# Build and install in one command
./gradlew clean assembleDebug installDebug
```

## Testing Commands

```bash
# Run unit tests
./gradlew test

# Run unit tests with reports
./gradlew testDebugUnitTest

# Run instrumented tests (requires connected device/emulator)
./gradlew connectedAndroidTest

# Run specific test class
./gradlew test --tests com.kaywalker.new_starclone.ExampleUnitTest
```

## Architecture

### Activity Flow
The app follows a traditional Activity-based architecture with Fragment navigation:

1. **MainActivity** (`MainActivity.java`) - Login screen (launcher activity)
   - Firebase Authentication for user login
   - Navigates to CenterActivity on successful login
   - Can navigate to RegisterActivity for new users

2. **RegisterActivity** (`RegisterActivity.java`) - User registration screen
   - Creates new Firebase Auth users
   - Stores user data in Firebase Realtime Database under "StarBucksUsers/UserAccount/{uid}"

3. **CenterActivity** (`CenterActivity.java`) - Main app container
   - Single activity with BottomNavigationView
   - Hosts four fragments that are swapped based on navigation selection
   - Fragment management using FragmentManager and FragmentTransaction

### Fragments
All fragments are located in `app/src/main/java/com/kaywalker/new_starclone/Fragment/`:

- **Frag_home** - Home screen with personalized recommendations
- **Frag_order** - Order management screen
- **Frag_menu** - Menu browsing screen
- **Frag_account** - User account settings

### Data Layer
- **Model/UserAccount.java** - User data model with fields:
  - `idToken` (Firebase UID)
  - `user_email`
  - `user_pw`

### Firebase Integration
- **Firebase Authentication** - Handles user login/registration with email/password
- **Firebase Realtime Database** - Stores user data at path: `StarBucksUsers/UserAccount/{uid}`
- **Configuration** - `app/google-services.json` contains Firebase project configuration

### Key Dependencies
- AndroidX libraries (AppCompat, ConstraintLayout, Material Design)
- Navigation Component (Fragment, UI)
- Firebase (Auth 21.0.8, Database 20.0.6)
- Glide 4.10.0 for image loading
- CircleImageView for circular profile images
- RecyclerView for lists

## Project Structure

```
app/src/main/java/com/kaywalker/new_starclone/
├── MainActivity.java              # Login screen
├── RegisterActivity.java          # Registration screen
├── CenterActivity.java            # Main container with bottom nav
├── Fragment/                      # All fragment implementations
│   ├── Frag_home.java
│   ├── Frag_order.java
│   ├── Frag_menu.java
│   └── Frag_account.java
└── Model/                         # Data models
    └── UserAccount.java

app/src/main/res/
├── layout/                        # XML layouts (one per activity/fragment)
├── menu/menu.xml                  # Bottom navigation menu definition
└── values/                        # Strings, colors, themes
```

## Development Notes

### Firebase Configuration
- The app requires `app/google-services.json` to be present for Firebase services to work
- Firebase Database path: `StarBucksUsers/UserAccount/{uid}`
- Internet permission is required and already declared in AndroidManifest.xml

### Fragment Navigation
CenterActivity manages fragments using a switch-based approach with the `setFrag(int n)` method:
- 0 = Home fragment
- 1 = Order fragment
- 2 = Menu fragment
- 3 = Account fragment

All fragments are instantiated once in `onCreate()` and reused throughout the activity lifecycle.

### Language
The app contains Korean text strings (e.g., "로그인에 실패하였습니다!" for login failures). When modifying user-facing strings, maintain consistency with the existing language.
