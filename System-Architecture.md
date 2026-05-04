## Tech Stack
<img width="700" height="400" alt="Screenshot 2026-05-01 192025" src="https://github.com/user-attachments/assets/66911296-155e-4271-b38f-2aed1c8afad1" />

---

## The Big Picture

Bones and All is a full-stack application made up of four major components that each have a specific responsibility:

<img width="631" height="650" alt="Bones-and-All-SystemArchitecture drawio" src="https://github.com/user-attachments/assets/834879c7-e7e1-401e-aa06-4cb9ca0f931a" />



---


| Component | Technology | Hosted on | Responsibility |
|-----------|-----------|-----------|---------------|
| Frontend | Flutter (Dart) | User's Android device | UI, user interaction, local auth |
| Backend | Node.js / Express | Railway | API, business logic, auth, scheduling |
| Database | PostgreSQL 18 | Railway | Persistent data storage |
| Notifications | Firebase Cloud Messaging | Google Cloud | Push notification delivery |

---

## How the Components Communicate

### Flutter → Backend
The Flutter app communicates with the backend exclusively through HTTP requests over HTTPS. Every request goes through `ApiClient` which:
1. Reads the JWT from encrypted device storage
2. Attaches it to the `Authorization: Bearer <token>` header
3. Sends the request to the Railway backend URL
4. Returns the response to the calling API class

```dart
// Flutter sends:
GET https://bones-and-all-backend.up.railway.app/api/blocks
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

### Backend → Database
The backend connects to PostgreSQL through a connection pool using the `DATABASE_URL` environment variable. Every database query filters by `req.userId` — set by the JWT middleware — ensuring users can only access their own data.

```javascript
// Backend queries:
SELECT * FROM blocks WHERE user_id = $1
// [req.userId from JWT]
```

### Backend → Firebase → Device
The daily reminder cron job queries the database every minute, finds matching users, and calls the Firebase Admin SDK. Firebase handles delivery to the device using the stored FCM token.

```javascript
// Backend calls Firebase:
admin.messaging().send({ token: user.fcm_token, notification: { title, body } })
// Firebase delivers to the Android device
```

### Firebase → Flutter
When a notification arrives, Flutter's `FirebaseMessaging` listener handles it — displaying it if the app is open, or letting Android show it as a system notification if the app is closed.

---

## Complete User Journeys

### Journey 1 — First Time User

```
1. User opens app
   └── AuthGate checks for stored JWT
   └── No JWT found → LandingScreen

2. User taps "Create Account"
   └── RegisterScreen shown

3. User enters email and password → taps Create Account
   └── AuthApi.register(email, password) called
   └── POST /api/auth/register sent to backend
   └── Backend hashes password with bcrypt
   └── Backend inserts user into users table
   └── Backend returns JWT token
   └── Flutter stores JWT in flutter_secure_storage
   └── Flutter gets FCM token from Firebase
   └── Flutter sends FCM token to backend
   └── Backend stores FCM token in users.fcm_token

4. Flutter navigates to OnboardingScreen
   └── User selects Pain block
   └── BlocksApi.createBlock('Pain', 'pain') called
   └── POST /api/blocks sent to backend
   └── Backend creates block in blocks table
   └── Backend auto-creates 3 questions (Selected Body Area, Pain Characteristics, Pain Scale)
   └── Backend returns block object

5. User sets notification time
   └── NotificationsApi.updatePreferences(enabled: true, time: '09:00') called
   └── PATCH /api/notifications/preferences sent to backend
   └── Backend updates users.notifications_enabled and users.notification_time

6. Flutter navigates to MainScreen
   └── BlocksApi.getBlocks() called
   └── GET /api/blocks returns [Pain block]
   └── MainScreen displays Pain block
```

---

### Journey 2 — Daily Questionnaire Submission

```
1. User opens app
   └── AuthGate reads JWT from secure storage
   └── Verifies JWT via GET /api/profile
   └── Backend returns 200 → user is logged in
   └── MainScreen shown

2. User taps Pain block → Fill Today's Questionnaire
   └── QuestionsApi.getQuestions(blockId) called
   └── GET /api/questions/:blockId returns 3 questions with UUIDs

3. User fills in body area, characteristics, pain scale, journal
   └── All values stored in local Flutter state (_selectedBodyArea, _selectedChars, _painScale)

4. User taps Submit
   └── LogsApi.createOrUpdateLog(blockId, journalEntry) called
   └── POST /api/logs sent to backend
   └── Backend upserts log (creates if new day, updates if same day)
   └── Backend returns log object with log.id

   └── QuestionnaireApi.saveResponses(logId, responseList) called
   └── POST /api/questionnaire sent with array of responses
   └── Backend inserts each response into questionnaire_responses
   └── Uses ON CONFLICT DO UPDATE — resubmitting updates existing answers

5. SummaryScreen shown
   └── User reviews body area, characteristics, pain rating

6. User taps Confirm
   └── Navigate to MainScreen
```

**Database state after submission:**
```
logs table:
  id: abc-123, user_id: user-uuid, block_id: block-uuid,
  log_date: 2026-04-30, journal_entry: "Feeling okay today"

questionnaire_responses table:
  log_id: abc-123, question_id: q1-uuid, response_value: "Lower Back"
  log_id: abc-123, question_id: q2-uuid, response_value: "Aching, Throbbing"
  log_id: abc-123, question_id: q3-uuid, response_value: "7.5"
```

---

### Journey 3 — Viewing Records and Graphs

```
1. User taps Pain block → View Records
   └── LogsApi.getLogs(blockId) called
   └── GET /api/logs/:blockId sent to backend
   └── Backend runs JOIN query — returns logs with embedded responses
   └── RecordsScreen displays list of entries by date

2. User taps an entry
   └── QuestionnaireApi.getResponses(logId) called
   └── GET /api/questionnaire/:logId returns responses with question text
   └── LogDetailScreen shows:
       - Questionnaire Responses (Selected Body Area, Pain Characteristics, Pain Scale)
       - Journal Entry (plain text)

3. User taps View Graphs
   └── LogsApi.getLogs(blockId) called again
   └── GraphsScreen reads pain scale values from embedded responses
       WHERE question_text == 'Pain Scale'
   └── fl_chart renders:
       - Line chart: pain scale over time
       - Bar chart: entries per week
```

---

### Journey 4 — Push Notification Delivery

```
Every minute on Railway:

1. dailyReminder.js cron job fires
   └── Gets current UTC time
   └── Queries users table:
       WHERE notifications_enabled = true
       AND fcm_token IS NOT NULL
       AND local_time (UTC + timezone_offset) matches notification_time
       AND no successful notification sent today

2. For each matching user:
   └── fcm.sendNotification(user.fcm_token, title, body) called
   └── Firebase Admin SDK sends message to FCM servers
   └── FCM routes message to the device using the token
   └── Android displays notification (system tray or in-app)
   └── Result (success/failed) inserted into notifications table

3. User taps notification
   └── App opens
   └── FirebaseMessaging.onMessageOpenedApp fires
   └── App navigates to relevant block
```

---

### Journey 5 — Biometric Authentication

```
1. User enables biometric in Settings
   └── BiometricService.authenticate() called
   └── Android system fingerprint prompt shown
   └── On success: BiometricService.setBiometricEnabled(true)
   └── BiometricService.saveLastAuthTime() records current timestamp

2. User closes app, 15+ minutes pass

3. User reopens app
   └── AuthGate.initState() runs
   └── AuthProvider.checkAuth() verifies JWT — still valid
   └── BiometricService.isBiometricEnabled() → true
   └── BiometricService.needsAuthentication() → true (>15 min passed)
   └── Navigate to BiometricScreen

4. BiometricScreen shown
   └── BiometricService.authenticate() called automatically
   └── Fingerprint or PIN prompt shown
   └── On success: BiometricService.saveLastAuthTime() resets timer
   └── Navigate to MainScreen

5. On failure:
   └── "Try Again" button shown
   └── "Log in with email instead" option navigates to LoginScreen
```

---

### Journey 6 — Account Deletion

```
1. User taps Delete Account in Profile
   └── Confirmation dialog shown

2. User confirms deletion
   └── ProfileApi.deleteAccount() called
   └── DELETE /api/profile sent to backend
   └── Backend runs: DELETE FROM users WHERE id = $1

3. CASCADE deletes automatically remove:
   └── All blocks for this user
   └── All questions in those blocks
   └── All logs for this user
   └── All questionnaire_responses in those logs
   └── All notifications for this user

4. Backend returns 204 No Content
   └── AuthProvider.logout() called
   └── JWT cleared from flutter_secure_storage
   └── Navigate to LandingScreen — all routes cleared
```

---

## Data Flow Summary


<img width="254" height="921" alt="dhffas" src="https://github.com/user-attachments/assets/e412a7f9-0294-465e-9154-6c620323a638" />

---

## How Security Works Across the Stack

| Layer | Security measure | What it protects |
|-------|-----------------|-----------------|
| Device | flutter_secure_storage | JWT cannot be read from device file system |
| Device | Biometric / PIN | Physical access to the app |
| Transport | HTTPS / TLS | Data encrypted in transit — cannot be intercepted |
| Backend | JWT verification on every route | Unauthenticated requests rejected |
| Backend | `user_id` filter on all queries | Users cannot access each other's data |
| Backend | bcrypt password hashing | Passwords unreadable even if database is breached |
| Backend | Environment variables | Credentials never in source code |
| Database | CASCADE deletes | No orphaned data when accounts are deleted |
| Database | SSL connection | Database connection encrypted |

---

## How the Database Ties Everything Together

The database is the single source of truth for all application state. Every other component reads from or writes to it:

```
users ← root of everything
  ├── blocks (what the user tracks)
  │     ├── questions (what gets asked)
  │     └── logs (daily entries)
  │           └── questionnaire_responses (actual answers)
  └── notifications (push notification history)
```

- **Flutter** reads and writes via the backend API
- **Backend** owns all database access — Flutter never touches the database directly
- **FCM cron job** reads `users.fcm_token` and `users.notification_time` to decide who to notify
- **JWT** encodes `user_id` — the backend uses it to filter every query to the correct user's data

This architecture means the database is never exposed to the internet — only the backend can query it, and the backend only exposes exactly what the authenticated user is allowed to see.

---

## Environment Boundaries

| What lives where | Location |
|-----------------|---------|
| Flutter source code | `lib/` — compiled into APK |
| JWT token (at runtime) | `flutter_secure_storage` on device |
| FCM device token (at runtime) | `users.fcm_token` in database |
| Biometric preference | `SharedPreferences` on device |
| Backend source code | Railway — not on device |
| Database | Railway PostgreSQL — not accessible from device |
| Firebase credentials | Railway environment variables — not in source code |
| JWT secret | Railway environment variables — not in source code |
