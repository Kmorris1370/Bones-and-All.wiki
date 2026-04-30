#### All HTTP communication in the app goes through a single layered system:

```
Screen or Provider
      ↓
API Class (e.g. BlocksApi, LogsApi)
      ↓
ApiClient (shared HTTP client)
      ↓
Backend REST API (Railway)
```

No screen talks directly to the network. Every screen calls an API class method, which calls `ApiClient`, which handles all the low-level HTTP details. This means authentication, timeouts, and headers are handled in one place and never duplicated.

---

## ApiClient

**File:** `lib/api/api_client.dart`

The foundation of all network communication. Every API class uses `ApiClient` — screens never use it directly.

### What it does
- Reads the stored JWT from `flutter_secure_storage`
- Injects it into every request as `Authorization: Bearer <token>`
- Enforces a 10-second timeout on all requests
- Returns a 408 response if the request times out

### Methods

```dart
// GET request
static Future<http.Response> get(String path)

// POST request
static Future<http.Response> post(String path, Map<String, dynamic> body, {bool auth = true})

// PATCH request
static Future<http.Response> patch(String path, Map<String, dynamic> body)

// DELETE request
static Future<http.Response> delete(String path)
```

### Auth parameter
The `post` method has an optional `auth` parameter. Set `auth: false` for unauthenticated requests like login and register — these are the only two routes that don't require a JWT.

```dart
// No JWT — used for login and register only
ApiClient.post('/api/auth/login', body, auth: false)

// With JWT — used for everything else
ApiClient.post('/api/blocks', body) // auth: true is the default
```

### Base URL
The backend URL is set in `lib/config.dart`:

```dart
class AppConfig {
  static const bool useLocalBackend = false;

  static String get baseUrl => useLocalBackend
      ? 'http://10.0.2.2:3000'   // Android emulator localhost
      : 'https://your-railway-url.up.railway.app'; // production
}
```

Always set `useLocalBackend = false` before building a release APK.

---

## API Classes

### AuthApi
**File:** `lib/api/auth_api.dart`  
**Backend routes:** `POST /api/auth/register`, `POST /api/auth/login`

Handles registration and login. These are the only calls made without a JWT token.

```dart
// Register a new user
final data = await AuthApi.register(email, password);
// Returns: { token, user }

// Log in an existing user
final data = await AuthApi.login(email, password);
// Returns: { token, user }
```

After a successful call the JWT is extracted from `data['token']` and stored in `flutter_secure_storage` by `AuthProvider`.

---

### BlocksApi
**File:** `lib/api/blocks_api.dart`  
**Backend routes:** `/api/blocks`

Manages the user's trackable sections (Pain, custom blocks).

```dart
// Create a new block
// Note: creating a 'pain' block automatically creates 3 default questions on the backend
final block = await BlocksApi.createBlock('Pain', 'pain');
// Returns: block object including { id, name, block_type, display_order }

// Get all blocks for the logged in user
final blocks = await BlocksApi.getBlocks();
// Returns: List of block objects ordered by display_order
// Handles errors gracefully — returns [] if backend is unreachable

// Update a block (rename or reorder)
await BlocksApi.updateBlock(blockId, {'name': 'New Name'});
await BlocksApi.updateBlock(blockId, {'display_order': 2});

// Delete a block and all its associated data
await BlocksApi.deleteBlock(blockId);
```

**Important:** `getBlocks()` returns an empty list rather than throwing on error. This prevents the Main Screen from crashing if the backend is temporarily unreachable.

---

### QuestionsApi
**File:** `lib/api/questions_api.dart`  
**Backend routes:** `/api/questions`

Manages questions within blocks.

```dart
// Add a question to a block
final question = await QuestionsApi.createQuestion(
  blockId,
  'How do you feel?',  // question text
  'tags',              // question type: 'text', 'scale', or 'tags'
);

// Get all questions for a block
final questions = await QuestionsApi.getQuestions(blockId);
// Returns: List of question objects ordered by display_order

// Delete a question
await QuestionsApi.deleteQuestion(questionId);
```

**Tags question encoding:** When a tags question is created with custom options, the options are encoded in the question text as `"Question text|option1,option2,option3"`. The `QuestionnaireScreen` splits this on `|` to separate the label from the options.

---

### LogsApi
**File:** `lib/api/logs_api.dart`  
**Backend routes:** `/api/logs`

Manages daily log entries. One log is created per block per day.

```dart
// Create or update today's log for a block
// Uses ON CONFLICT DO UPDATE — safe to call multiple times on the same day
final log = await LogsApi.createOrUpdateLog(
  blockId: blockId,
  journalEntry: 'Feeling okay today', // optional
);
// Returns: log object including { id, log_date, journal_entry }

// Get all logs for a block (includes embedded questionnaire responses)
final logs = await LogsApi.getLogs(blockId);
// Returns: List of log objects ordered by date

// Get a specific log by date
final log = await LogsApi.getLogByDate(blockId, '2026-04-28');

// Update the journal entry on an existing log
await LogsApi.updateJournal(logId, 'Updated journal text');

// Delete a log and all its responses
await LogsApi.deleteLog(logId);
```

---

### QuestionnaireApi
**File:** `lib/api/questionnaire_api.dart`  
**Backend routes:** `/api/questionnaire`

Saves and retrieves answers to questionnaire questions.

```dart
// Save responses for a log — accepts an array for efficiency
await QuestionnaireApi.saveResponses(logId, [
  {'question_id': 'uuid-here', 'response_value': 'Lower Back'},
  {'question_id': 'uuid-here', 'response_value': 'Aching, Throbbing'},
  {'question_id': 'uuid-here', 'response_value': '7.5'},
]);
// Uses ON CONFLICT DO UPDATE — resubmitting updates existing answers

// Get all responses for a log including question text and type
final responses = await QuestionnaireApi.getResponses(logId);
// Returns: List of { question_text, question_type, response_value }
```

**Pain block responses:** The Pain block's three questions (Selected Body Area, Pain Characteristics, Pain Scale) are fetched by `QuestionsApi.getQuestions(blockId)` in `_submit()` and matched by `question_text` to map the correct UUID to each response before saving.

---

### NotificationsApi
**File:** `lib/api/notifications_api.dart`  
**Backend routes:** `/api/notifications`

Manages push notification preferences and FCM token registration.

```dart
// Update notification preferences
// Called in three situations:
// 1. User enables notifications in Settings
// 2. User enables notifications from a block detail screen
// 3. After login/register to send the FCM token to the backend
await NotificationsApi.updatePreferences(
  enabled: true,
  time: '09:00',           // optional — HH:MM format
  fcmToken: 'device-token', // optional — FCM device token
  timezoneOffset: -5,      // optional — hours offset from UTC
);

// Get current notification preferences
final prefs = await NotificationsApi.getPreferences();
// Returns: { notifications_enabled, notification_time, fcm_token }
```

**FCM token flow:** When a user logs in or registers, `AuthProvider` calls `FirebaseMessaging.instance.getToken()` and immediately sends the token to the backend via `updatePreferences`. This ensures the backend always has a valid token for the device.

---

### ProfileApi
**File:** `lib/api/profile_api.dart`  
**Backend routes:** `/api/profile`

Manages user profile data.

```dart
// Get the current user's profile
final profile = await ProfileApi.getProfile();
// Returns: { id, email, display_name, profile_picture_url, ... }

// Update display name or profile picture URL
await ProfileApi.updateProfile(displayName: 'Kaitlyn');
await ProfileApi.updateProfile(profilePictureUrl: 'https://...');

// Delete the account and all associated data (irreversible)
await ProfileApi.deleteAccount();
```

**Account deletion:** `deleteAccount()` triggers a CASCADE delete on the backend — all blocks, questions, logs, responses, and notifications for the user are permanently removed.

---

## How a Full Request Works

Here is the complete journey of a request from screen to database and back, using "load blocks" as an example:

```
1. MainScreen calls BlocksApi.getBlocks()

2. BlocksApi calls ApiClient.get('/api/blocks')

3. ApiClient:
   - Reads JWT from flutter_secure_storage
   - Builds the request with Authorization: Bearer <token> header
   - Sends GET https://railway-url/api/blocks
   - Starts 10-second timeout

4. Backend receives request:
   - auth.js middleware extracts and verifies JWT
   - Sets req.userId from token payload
   - Routes to blocks.js handler

5. blocks.js:
   - Queries PostgreSQL: SELECT * FROM blocks WHERE user_id = $1
   - Returns JSON array of block objects

6. ApiClient receives HTTP response
   - Returns http.Response to BlocksApi

7. BlocksApi:
   - jsonDecode(res.body) converts JSON string to List<dynamic>
   - Returns list to MainScreen

8. MainScreen:
   - Maps list to List<Block> using Block.fromJson()
   - Calls setState() to update UI
   - Flutter rebuilds the widget tree with new data
```

---

## Error Handling

### Network errors and timeouts
`ApiClient` returns a `408` response on timeout rather than throwing. API classes that use `try/catch` handle this gracefully:

```dart
static Future<List<dynamic>> getBlocks() async {
  try {
    final res = await ApiClient.get('/api/blocks');
    final decoded = jsonDecode(res.body);
    if (decoded is List) return decoded;
    return [];
  } catch (_) {
    return []; // never crash — return empty list
  }
}
```

### 401 Unauthorized
If the backend returns `401` the JWT has expired. `AuthProvider.checkAuth()` detects this and clears the token, routing the user to the login screen.

### Showing errors to users
Screens show errors via `SnackBar`:

```dart
if (mounted) {
  ScaffoldMessenger.of(context).showSnackBar(
    const SnackBar(
      content: Text('Could not connect to server. Please check your connection.'),
      backgroundColor: Colors.red,
    ),
  );
}
```

---

## Adding a New API Call

1. Identify which resource file it belongs to in `lib/api/`
2. Add a new `static Future` method:

```dart
static Future<Map<String, dynamic>> yourNewMethod(String id) async {
  final res = await ApiClient.get('/api/resource/$id');
  if (res.statusCode != 200) throw Exception('Failed');
  return jsonDecode(res.body);
}
```

3. Call it from your screen or provider:

```dart
final data = await YourApi.yourNewMethod(id);
```

All JWT injection and timeout handling is automatic — you never need to manage headers or tokens manually in API class methods.

---

## Response Status Codes

| Code | Meaning | Common cause |
|------|---------|-------------|
| 200 | Success | Normal GET/PATCH/DELETE |
| 201 | Created | Successful POST |
| 400 | Bad request | Missing required field |
| 401 | Unauthorized | JWT missing, invalid, or expired |
| 403 | Forbidden | Valid JWT but wrong user |
| 404 | Not found | Resource doesn't exist |
| 408 | Timeout | ApiClient timeout after 10 seconds |
| 409 | Conflict | Duplicate email on register |
| 500 | Server error | Backend exception |
