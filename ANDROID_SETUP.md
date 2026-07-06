# Android APK Deployment Guide

## Prerequisites

- Node.js 18+ installed
- Android Studio installed with Android SDK
- Android SDK Platform 34 (Android 14) or 33 (Android 13) recommended
- Android device or emulator (API 21+ minimum)

## Quick Setup

```bash
# 1. Install all dependencies including Capacitor
npm install

# 2. Build the web app
npm run build

# 3. Initialize Capacitor for Android
npx cap add android

# 4. Sync the web build to native project
npx cap sync android

# 5. Open in Android Studio
npx cap open android
```

## Android Studio Build

1. **Build > Make Project** or **Run > Run 'app'** to generate APK
2. For release build: **Build > Generate Signed Bundle/APK**

## App Configuration

### App ID & Name
The app uses:
- App ID: `com.nutriscanai.app`
- App Name: `NutriScan AI`
- Theme Color: `#4f46e5` (indigo)

### Permissions Required
Automatically handled by Capacitor:
- `CAMERA` - For meal photo scanning
- `INTERNET` - For AI API calls

### AndroidManifest.xml Features
After setup, the Android manifest will include:
- Full screen mode
- Portrait orientation lock
- Network state detection

## Troubleshooting

### "No device found"
```bash
# Start emulator
npx cap open android
# Then in Android Studio: Tools > AVD Manager > Launch
```

### "Capacitor not found"
```bash
npm install @capacitor/cli @capacitor/core @capacitor/android
npx cap doctor
```

### Camera not working on web
- Ensure the app is served over HTTPS or localhost
- Camera API requires secure context on Android

### Large APK size
- Build uses code splitting (vendor-react, vendor-ui chunks)
- Images are compressed client-side before upload
- Production builds are minified automatically

## Manual Gradle Build

```bash
# From android/ directory
cd android
./gradlew assembleDebug   # Debug APK
./gradlew assembleRelease # Release APK (requires signing)
```

## Web Assets Location

After `npm run build`, web assets are copied to:
```
android/app/src/main/assets/public/
```

This is where Capacitor serves your PWA from when building the APK.