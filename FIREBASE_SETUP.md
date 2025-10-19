# Firebase Setup Instructions

## Current Issue
The app requires Firebase configuration to run. The `firebase_options.dart` file has been created with placeholder values.

## Steps to Configure Firebase

### Option 1: Using FlutterFire CLI (Recommended)

1. **Login to Firebase:**
   ```bash
   firebase login
   ```

2. **Add FlutterFire CLI to PATH** (if not already done):
   - Find your Dart pub cache directory (usually `%LOCALAPPDATA%\Pub\Cache\bin`)
   - Add it to your system PATH

3. **Configure FlutterFire:**
   ```bash
   flutterfire configure --project=geolocation-attendance-af5ca
   ```
   
   This will:
   - Connect to your Firebase project
   - Generate the correct `firebase_options.dart` file
   - Configure all platforms (Android, iOS, Web, Windows, macOS)

### Option 2: Manual Configuration

1. **Go to Firebase Console:**
   - Visit: https://console.firebase.google.com/
   - Select project: `geolocation-attendance-af5ca`

2. **Get Configuration for Each Platform:**

   **For Web:**
   - Go to Project Settings > General
   - Scroll to "Your apps" section
   - Click on the Web app (or add one if it doesn't exist)
   - Copy the Firebase configuration

   **For Android:**
   - Download `google-services.json`
   - Place it in `android/app/` directory

   **For iOS:**
   - Download `GoogleService-Info.plist`
   - Place it in `ios/Runner/` directory

3. **Update `lib/firebase_options.dart`:**
   - Replace placeholder values with actual values from Firebase Console
   - Update `apiKey`, `appId`, `messagingSenderId` for each platform

## After Configuration

Run the app:
```bash
flutter run -d chrome    # For web
flutter run -d windows   # For Windows desktop
```

## Current Project ID
- Project ID: `geolocation-attendance-af5ca`
- Auth Domain: `geolocation-attendance-af5ca.firebaseapp.com`
- Storage Bucket: `geolocation-attendance-af5ca.appspot.com`
