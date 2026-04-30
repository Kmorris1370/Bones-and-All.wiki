## Environment Configuration

`lib/config.dart` controls the backend URL:

```dart
class AppConfig {
  static const bool useLocalBackend = false; // true for local development

  static String get baseUrl => useLocalBackend
      ? 'http://10.0.2.2:3000'        // Android emulator localhost
      : 'https://your-railway-url.up.railway.app'; // production
}
```

Set `useLocalBackend = true` when running the backend locally. Set to `false` before building a release APK.

---

## Firebase Setup

1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Add an Android app with package name `com.example.bones_and_all`
3. Download `google-services.json` and place it in `android/app/`
4. **Never commit `google-services.json` to version control**
5. Enable Firebase Cloud Messaging in the Firebase Console

The `google-services.json` file is listed in `.gitignore`. Each developer needs their own copy from the Firebase Console.

---

## Building & Releasing

### Debug build (development)
```bash
flutter run
```

### Release APK (standalone install)
```bash
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk
```

### App Bundle (Play Store)
```bash
flutter build appbundle
# Output: build/app/outputs/bundle/release/app-release.aab
```

Before building a release, ensure:
- `useLocalBackend = false` in `lib/config.dart`
- `minSdk = 21` in `android/app/build.gradle.kts`
- `google-services.json` is present in `android/app/`

---