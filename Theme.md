## Colors
All colors are defined in `lib/theme.dart`:

```dart
class AppColors {
  static const Color primary    = Color(0xFF4A6741); // sage green
  static const Color surface    = Color(0xFFDDD8CC); // warm grey
  static const Color background = Color(0xFFF5F2EB); // off white
}
```

To change the app's color scheme edit only this file — all 17 screens reference `AppColors` rather than hardcoded hex values.

---

## App Icon 

| Folder | Density | Size | Used on |
|--------|---------|------|---------|
| `mipmap-mdpi` | 1x | 48×48 px | Low density screens |
| `mipmap-hdpi` | 1.5x | 72×72 px | Medium density screens |
| `mipmap-xhdpi` | 2x | 96×96 px | High density screens |
| `mipmap-xxhdpi` | 3x | 144×144 px | Extra high density |
| `mipmap-xxxhdpi` | 4x | 192×192 px | Extra extra high density (most modern phones) |

All icon files are named `ic_launcher.png` and live in:
```
android/app/src/main/res/mipmap-*/ic_launcher.png
```

**Most modern Android phones** (including the Samsung S22) use `mipmap-xxxhdpi` — the 192×192 px version.

---

### Adaptive Icons (Android 8+)

Android 8.0 and above use **adaptive icons** — a system where the icon has two separate layers:

- **Foreground** — icon artwork 
- **Background** — the background color or image 

The Android system applies its own shape mask (circle, rounded square, squircle etc.) depending on the device launcher. This is why the icon appears with rounded corners automatically — Android handles the shape, not image file.

Adaptive icons live in:
```
android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml
```

If this folder and file don't exist Android falls back to the plain PNG in the mipmap folders.

---

### How to Change the App Icon

#### Option 2 — flutter_launcher_icons (recommended)

This package automatically generates all icon sizes from a single source image.

**Step 1** — ensure `pubspec.yaml` has the package and configuration:
```yaml
dev_dependencies:
  flutter_launcher_icons: ^0.13.1

flutter_launcher_icons:
  android: true
  ios: false
  image_path: "assets/icon/app_icon3.png"
  adaptive_icon_foreground: "assets/icon/app_icon3.png"
  adaptive_icon_background: "#4A6741"
```

**Step 2** — place your new icon PNG in `assets/icon/` and update `image_path` to match the filename

**Step 3** — run the generator:
```bash
dart run flutter_launcher_icons
```

**Step 4** — run the app:
```bash
flutter run
```

This automatically replaces all five mipmap sizes and generates the adaptive icon XML files.

---

### File format
Always export as **PNG** with a transparent background for the foreground layer. JPEG does not support transparency and will produce a white border around the artwork.

---

### App Name (Label)

The name displayed under the icon on the home screen is set in `AndroidManifest.xml`:

```xml
<application
    android:label="Bones and All"
    ...>
```

To change the display name update `android:label` and reinstall the app.

---

### Troubleshooting

**Icon not updating after change:**
The old icon is cached by Android. Uninstall the app completely from the device and reinstall by running `flutter run` again.

**Icon looks small with a white background:**
The image has transparent or white padding around the artwork that is showing through. Open the image in Photopea, use **Image → Trim** to remove extra whitespace, and make sure the green background fills the entire canvas edge to edge.

**Icon is blurry:**
The source image is too small. Always start from at least 1024×1024 px and scale down. Never scale up from a small image.

**Icon looks clipped or cut off on some devices:**
The artwork is too close to the edge of the canvas. Add more padding around the artwork — at least 15% on each side — so it sits within the adaptive icon safe zone.

**`flutter_launcher_icons` not found:**
Run `flutter pub get` first to install the package before running the generator.

---

### Related Files

| File | Purpose |
|------|---------|
| `assets/icon/app_icon3.png` | Source icon image |
| `android/app/src/main/res/mipmap-*/ic_launcher.png` | Generated icon files for each density |
| `android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` | Adaptive icon definition |
| `android/app/src/main/AndroidManifest.xml` | Sets `android:label` (app name) |
| `pubspec.yaml` | `flutter_launcher_icons` configuration |
