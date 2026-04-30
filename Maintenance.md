## Development Environment Startup

```bash
# Navigate to the project
cd C:\Users\kmorr\AndroidStudioProjects\Bones-and-All

# Restore dependencies 
flutter pub get

# Run Backend (local development only)
cd C:\Users\kmorr\bones-and-all-backend
npm run dev

# Run the app on a connected device
cd C:\Users\kmorr\AndroidStudioProjects\Bones-and-All
flutter run
```
---

## Switching Between Local and Production Backend

`lib/config.dart` controls which backend the app connects to:

```dart
class AppConfig {
  static const bool useLocalBackend = false; // change this
}
```

| Value | Connects to | Use when |
|-------|-------------|---------|
| `false` | Railway production backend | Testing with real data, building release APK |
| `true` | `http://10.0.2.2:3000` (emulator) or `http://localhost:3000` (device) | Local development and debugging |

**Always set `useLocalBackend = false` before building a release APK.**

---

## Making Code Changes

### Small changes (bug fixes, text updates)

1. Make your changes in Android Studio
2. Press ▶ to run and test on device
3. If everything looks good, commit and push:

```bash
git add .
git commit -m "describe what you changed"
git push origin master
```

4. Build a new release APK if needed:

```bash
flutter build apk --release
```

### Larger changes 

1. Create a new branch:
```bash
git checkout -b feature/your-feature-name
```
2. Make and test your changes
3. Merge back to master when complete:
```bash
git checkout master
git merge feature/your-feature-name
git push origin master
```

---

## Building and Distributing the App

### Debug build (development testing)
```bash
flutter run
```
Installs a debug APK directly to the connected device. Requires Android Studio to be running. Has a DEBUG banner in the corner.

### Release APK (standalone install)
```bash
# Make sure useLocalBackend = false in lib/config.dart first
flutter build apk --release
```
Output: `build\app\outputs\flutter-apk\app-release.apk`

Distribute by:
- Emailing the APK to a device
- Uploading to Google Drive and downloading on the device
- Attaching to a GitHub release

### App Bundle (Play Store)
```bash
flutter build appbundle
```
Output: `build\app\outputs\bundle\release\app-release.aab`

---


## Firebase Maintenance

### FCM token refresh
Firebase automatically rotates FCM device tokens. The app listens for token refresh events in `FcmService.initialize()` and sends the new token to the backend automatically. No manual action required.

### If Firebase credentials expire or are regenerated
1. Go to [Firebase Console](https://console.firebase.google.com) → Project Settings → Service Accounts
2. Click **Generate new private key**
3. Download the new `serviceAccountKey.json`
4. Update the `FIREBASE_*` environment variables in Railway with the new values
5. Redeploy the backend: `railway up`
6. Download a fresh `google-services.json` for the frontend
7. Replace `android/app/google-services.json` — **do not commit this file**

### google-services.json
This file must be present in `android/app/` for Firebase to work. It is excluded from version control via `.gitignore`. If setting up the project on a new machine, download it from Firebase Console → Project Settings → Your Apps → Android app.

---

## Adding a New Screen

1. Create a new file in `lib/screens/`
2. Template:

```dart
import 'package:flutter/material.dart';
import '../theme.dart';

class YourScreen extends StatefulWidget {
  const YourScreen({super.key});
  @override
  State<YourScreen> createState() => _YourScreenState();
}

class _YourScreenState extends State<YourScreen> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: AppColors.background,
      appBar: AppBar(
        backgroundColor: AppColors.background,
        title: const Text('Your Screen'),
        elevation: 0,
      ),
      body: const Center(child: Text('Content here')),
    );
  }
}
```

3. Navigate to it from wherever it should be triggered:

```dart
Navigator.push(
  context,
  MaterialPageRoute(builder: (_) => const YourScreen()),
);
```

---

## Adding a New API Call

1. Identify which resource file it belongs to in `lib/api/`
2. Add a new static method:

```dart
static Future<Map<String, dynamic>> yourMethod(String id) async {
  final res = await ApiClient.get('/api/resource/$id');
  return jsonDecode(res.body);
}
```

3. Call it from your screen:

```dart
final data = await YourApi.yourMethod(id);
```

All authentication is handled automatically by `ApiClient` — no need to manage headers or tokens manually.

---

## Troubleshooting 

### App keeps loading / server error
1. Check Railway → backend service → Logs tab
2. Verify `useLocalBackend = false` in `lib/config.dart`
3. Visit `https://your-railway-url.up.railway.app/health` in a browser — should return `{ "db": "connected" }`

### Build fails after Flutter upgrade
```bash
flutter clean
flutter pub get
flutter run
```
If still failing check `android/app/build.gradle.kts` — set `compileSdk` and `targetSdk` to `35` explicitly.

### Icon not updating
Uninstall the app from the device completely then reinstall with `flutter run`.

### Biometric not working
Check `MainActivity.kt` extends `FlutterFragmentActivity` not `FlutterActivity`:
```kotlin
class MainActivity: FlutterFragmentActivity()
```

### JWT expired — user gets logged out unexpectedly
This is expected behavior after 7 days. If it happens too frequently check the backend JWT_SECRET hasn't changed — rotating the secret invalidates all existing tokens.

### Notifications arriving at wrong time
Known timezone issue — see [Future Developments](Future-Developments) for the planned fix.

---

## Quick Reference

| Task | Command |
|------|---------|
| Install dependencies | `flutter pub get` |
| Run app (debug) | `flutter run` |
| Build release APK | `flutter build apk --release` |
| Build app bundle | `flutter build appbundle` |
| Clean build cache | `flutter clean` |
| Check outdated packages | `flutter pub outdated` |
| Upgrade packages | `flutter pub upgrade` |
| Generate app icons | `dart run flutter_launcher_icons` |
| Check Flutter setup | `flutter doctor` |
| Deploy backend | `railway up` |
