# Grama-Yatri (Grama-Yatri)

Crowdsourced rural bus tracking for Android: Kotlin, Jetpack Compose, MVVM, Hilt, Firebase Realtime Database, Firebase Authentication (phone OTP), and Firebase Cloud Messaging.

## Prerequisites

- Android Studio Koala (2024.x) or newer
- JDK 17
- Android SDK with API 35

## Open and sync

1. Open this folder in Android Studio.
2. Let Gradle sync finish (Studio downloads the wrapper on first open).
3. Add Firebase configuration (below).

## Firebase setup

1. In [Firebase Console](https://console.firebase.google.com/), create a project (or use an existing one).
2. Add one Android app with package name **`com.gramayatri.app`** (must match `applicationId` in `app/build.gradle.kts`).
3. Download `google-services.json` from Firebase and replace `app/google-services.json` in this project.
4. **Enable**:
   - **Authentication** → Sign-in method → **Phone**
   - **Realtime Database** → create database (start in **test mode** for development, then tighten rules)
   - **Cloud Messaging** (FCM; enabled by default with Firebase)

### Phone auth testing

- Add your **SHA-256** (and SHA-1 for some setups) of the debug keystore under Project settings → Your apps → SHA certificate fingerprints.
- For early testing, use **Firebase Auth phone test numbers** (Authentication → Phone → Phone numbers for testing).

### Realtime Database rules (example for development only)

Tighten before production (validate auth, restrict writes).

```json
{
  "rules": {
    "routes": {
      ".read": true,
      ".write": "auth != null"
    },
    "alerts": {
      ".read": true,
      ".write": "auth != null"
    }
  }
}
```

### FCM topics

The app subscribes to topics shaped like `rt_<routeId>` (special characters normalized). To broadcast an alert from **Firebase Console** → **Messaging** → **Send test message** → **Topic**, use e.g. `rt_route_1`.

For automatic “bus in 15 minutes” style pushes for **all** riders, you typically add **Cloud Functions** or a small backend that sends FCM when ETA crosses a threshold. This project includes **local** ETA notifications when the user enables route alerts and grants notification permission.

## Build a debug APK

In Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

Or after Gradle wrapper exists:

```bash
./gradlew assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`.

Release builds require your own signing config; `release` currently uses the debug keystore only so students can install quickly—replace for production.

## Project layout

- `data/` — Firebase repositories, DataStore preferences, models  
- `domain/` — ETA / timeline logic  
- `ui/` — Compose screens, theme, navigation host  
- `viewmodel/` — MVVM state  
- `firebase/` — `FirebaseMessagingService` for push  
- `utils/` — notifications, time formatting  
- `di/` — Hilt modules  

## First run behavior

On first launch with an empty database, the app seeds two demo routes under `routes/` so the UI is usable immediately. Replace or extend these nodes from your own admin tooling or the Firebase console.

## Localization

- Default: English (`values/strings.xml`)
- Kannada sample labels: `values-kn/strings.xml` (extend with the same keys as English for full coverage)

## License

Provided as internship coursework; adapt as needed for your institution’s policies.
