## High Priority

### Timezone-Aware Push Notifications
**Current behavior:** Notification times are stored and compared in UTC. Users in non-UTC timezones receive notifications at the wrong local time — for example a user who sets 9:00 AM receives the notification at 4:00 AM if they are in US Central time (UTC-5).

**Planned fix:**
- Store the user's UTC offset in the `users` table (`timezone_offset INT`)
- Send the offset from Flutter when saving notification preferences via `PATCH /api/notifications/preferences`
- Update the cron job in `dailyReminder.js` to adjust the UTC comparison by each user's offset

**Files affected:**
- `lib/api/notifications_api.dart` — send `timezone_offset` with preferences
- `src/routes/notifications.js` — store `timezone_offset` in users table
- `src/jobs/dailyReminder.js` — adjust time comparison by offset

---

### Password Reset via Email
**Current behavior:** Users who forget their password have no recovery option other than deleting their account.

**Planned fix:**
- Add a forgot password flow to the login screen
- Backend generates a time-limited reset token and sends it via email using a transactional email service (e.g. SendGrid or Resend)
- User clicks the link, enters a new password, token is invalidated

**Files affected:**
- `lib/widgets/auth_form.dart` — forgot password dialog already has UI, needs backend connection
- `src/routes/auth.js` — add `POST /api/auth/forgot-password` and `POST /api/auth/reset-password`
- Database — add `password_reset_token` and `password_reset_expires` columns to `users`

---

### Persistent Profile Picture Storage
**Current behavior:** Profile pictures are selected from the gallery and displayed locally on the device only. The photo is lost if the app is reinstalled or used on a different device.

**Planned fix:**
- Integrate [Cloudinary](https://cloudinary.com) for cloud image hosting (free tier available)
- When a user selects a photo, upload it to Cloudinary via their upload API
- Store the returned image URL in `users.profile_picture_url` via `PATCH /api/profile`
- Load the image from the URL on any device using `NetworkImage`

**Files affected:**
- `lib/screens/profile_screen.dart` — update `_pickImage()` to upload before saving
- `src/routes/profile.js` — already supports `profile_picture_url` in PATCH

---

## Medium Priority

### Per-Block Notification Times
**Current behavior:** All blocks share one global notification time set in Settings. A user cannot receive a Pain reminder at 9:00 AM and a Mood reminder at 9:00 PM.

**Planned fix:**
- Add a `notification_time` column to the `blocks` table
- Allow users to set a custom time per block from the block detail screen
- Update the cron job to query per-block notification times instead of the global user time

**Files affected:**
- `lib/screens/block_detail_screen.dart` — add time picker to notification toggle
- `src/routes/blocks.js` — store per-block notification time
- `src/jobs/dailyReminder.js` — query blocks table for notification times
- Database — `ALTER TABLE blocks ADD COLUMN notification_time TIME`

---

### Mood, Sleep, and Food Block Templates
**Current behavior:** The only pre-built template is Pain. Food was removed from the template list. Users must create custom blocks for mood, sleep, and food tracking.

**Planned fix:**
- Add Mood, Sleep, and Food as selectable templates in the Add Section bottom sheet
- Each template auto-creates appropriate default questions:
  - **Mood** — tags question (Happy, Sad, Anxious, Calm, Hopeful) + journal
  - **Sleep** — scale question (hours slept) + tags (Deep, Restful, Restless, Dreamless)
  - **Food** — sections for Breakfast, Lunch, Dinner, Snacks as text questions
- Follow the same pattern as Pain block auto-question creation in `blocks.js`

**Files affected:**
- `lib/screens/main_screen.dart` — add templates to `_showAddBlockOptions()`
- `lib/screens/onboarding_screen.dart` — add templates to onboarding selection
- `src/routes/blocks.js` — add auto-question creation for each new template type

---

### Data Export
**Current behavior:** Users can view their data in the app but cannot export it.

**Planned fix:**
- Add an Export button to the Records screen or Profile screen
- Generate a CSV or PDF containing all logs and questionnaire responses for a selected date range
- Share via the Android share sheet so users can email it to a doctor or save it locally

**Packages to add:**
- `pdf` — for PDF generation
- `csv` — for CSV generation
- `share_plus` — for Android share sheet integration

**Files affected:**
- `lib/screens/records_screen.dart` — add export button
- New file: `lib/utils/export_utils.dart` — CSV/PDF generation logic

---

### Biometric Session Timer Customization
**Current behavior:** The biometric re-authentication timer is hardcoded at 15 minutes.

**Planned fix:**
- Add a setting in the Settings screen to choose the session timeout (5, 15, 30, 60 minutes, or never)
- Store preference in `SharedPreferences`
- `BiometricService.needsAuthentication()` reads the stored value instead of the hardcoded constant

**Files affected:**
- `lib/screens/settings_screen.dart` — add timeout duration selector
- `lib/services/biometric_service.dart` — read timeout from preferences

---

## Low Priority / Long Term

### Built-in AI Analysis
**Current behavior:** Users view raw charts and records. No pattern detection or recommendations are provided.

**Planned fix:**
- Integrate an AI model (e.g. Claude API) to analyze a user's logs over time
- Generate a weekly or monthly summary highlighting patterns — for example "Your pain peaks on Mondays" or "Pain scale correlates with poor sleep entries"
- Display insights in a new Analytics screen accessible from the block detail screen

**Considerations:**
- User consent required before sending health data to an external AI service
- Summary generation should happen server-side to protect API keys
- Results cached in database to avoid repeated API calls

---

### Reward System
**Current behavior:** No incentive to maintain a daily logging streak.

**Planned fix:**
- Track consecutive days of questionnaire completion per block
- Award badges or milestones (7-day streak, 30-day streak, etc.)
- Display streak count and badges on the Main Screen and Profile

**Database changes:**
- Add `current_streak` and `longest_streak` columns to `blocks` or a new `streaks` table
- Update streak on each log submission

---

### Play Store Release
**Current behavior:** The app is distributed as a sideloaded APK file.

**Planned steps:**
1. Create a Google Play developer account ($25 one-time fee)
2. Generate a signed App Bundle: `flutter build appbundle`
3. Set up a keystore file for signing — store it securely and never commit to version control
4. Complete Play Store listing — screenshots, description, content rating
5. Submit for review

**Files affected:**
- `android/app/build.gradle.kts` — signing configuration
- New file: `android/key.properties` — keystore credentials (never commit)

---

### Offline Support
**Current behavior:** The app requires an active internet connection to function. If the backend is unreachable, users cannot submit questionnaires or view records.

**Planned fix:**
- Cache questionnaire responses locally using SQLite (`sqflite` package) when offline
- Sync cached responses to the backend when connectivity is restored
- Cache recent records locally so users can view past entries without internet

**Complexity:** High — requires conflict resolution logic for cases where the same day's entry is submitted both locally and remotely.

---

## Architecture Improvements

### Refresh Token System
**Current behavior:** JWT tokens expire after 7 days with no way to silently refresh them. Users are logged out and must re-enter credentials.

**Planned fix:**
- Issue a short-lived access token (1 hour) and a long-lived refresh token (30 days) on login
- Flutter app automatically requests a new access token using the refresh token before expiry
- Users stay logged in for 30 days without interruption

---

### End-to-End Encryption
**Current behavior:** Data is encrypted in transit (HTTPS) and at rest in the database, but is readable by the database administrator.

**Planned fix (advanced):**
- Encrypt sensitive fields (journal entries, questionnaire responses) client-side before sending to the backend
- Only the user's device holds the decryption key
- Backend stores only encrypted blobs — cannot read the content

**Complexity:** Very high — requires key management, makes server-side search impossible, and complicates account recovery.

