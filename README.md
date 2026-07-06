<div align="center">
<img width="1200" height="475" alt="NutriScanAI Banner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# NutriScan AI - Calorie Scanner & Fitness Tracker

An AI-powered meal scanner and fitness tracker with personalized nutrition coaching.

## Features

- 📸 **AI Meal Scanner** - Take photos or upload images of meals for automatic calorie estimation
- 🏋️ **Fitness Tracker** - Log workouts and track calories burned
- 💧 **Hydration Tracking** - Monitor water intake throughout the day
- ⚖️ **Weight Progression** - Track weight trends with charts
- 🤖 **AI Coach** - Get personalized nutrition advice based on your profile

## Run Locally

**Prerequisites:** Node.js, Android Studio (for APK deployment)

1. Install dependencies:
   ```
   npm install
   ```
2. Set the `GEMINI_API_KEY` in `.env.local`:
   ```
   GEMINI_API_KEY="your_gemini_api_key_here"
   ```
3. Run the app:
   ```
   npm run dev
   ```

## Build for Android APK

### Setup Capacitor

```bash
# Install Capacitor dependencies
npm install @capacitor/core @capacitor/cli @capacitor/android

# Initialize Capacitor (first time only)
npm run android:setup

# Add Android platform
npx cap add android
```

### Development Workflow

```bash
# Build and copy to Android
npm run android:copy

# Open in Android Studio
npm run android:open

# Sync after config changes
npm run android:sync
```

### Android Studio Build

1. After running `npm run android:open`, Android Studio will launch
2. Connect your Android device or use the emulator
3. Click **Run** ▶️ in Android Studio to build and deploy the APK
4. The app will install and launch on your device

### Required Permissions

The app will automatically request these permissions:
- Camera (for meal scanning)
- Internet (for AI API calls)
- Network state (for connection status)

## Environment Variables

| Variable | Description |
|----------|-------------|
| `GEMINI_API_KEY` | API key for Google Gemini AI (required) |
| `APP_URL` | Your server URL for production deployments |

## Tech Stack

- React 19 + TypeScript
- Vite + TailwindCSS
- Firebase Authentication & Firestore
- Google Gemini 2.5 Flash API
- Capacitor for mobile deployment