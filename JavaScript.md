## JavaScript Basics

### Variables
```javascript
const pool = require('../db');    // constant — cannot be reassigned
let currentTime = '09:00';        // can be reassigned
```

Use `const` by default. Only use `let` when the value needs to change. Never use `var` — it has confusing scoping rules that `const` and `let` fix.

### Destructuring
Pulling values out of objects and arrays cleanly:

```javascript
// Object destructuring — used everywhere in route handlers
const { email, password } = req.body;
// Same as:
const email = req.body.email;
const password = req.body.password;

// Array destructuring — used with database results
const { rows } = await pool.query('SELECT * FROM users');
// rows is the array of result rows
```

### Template literals
Building strings with variables — used in SQL queries and log messages:

```javascript
const currentTime = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
// Produces: "09:05"

logger.info('server', `Server running on port ${process.env.PORT}`);
```

### Optional chaining (`?.`)
Safely access nested properties that might not exist:

```javascript
// Without optional chaining — crashes if headers.authorization is undefined
const token = req.headers.authorization.split(' ')[1];

// With optional chaining — returns undefined instead of crashing
const token = req.headers.authorization?.split(' ')[1];
```

Used in `auth.js` to safely extract the JWT from the Authorization header.

### Nullish coalescing (`??`)
Provide a fallback when a value is null or undefined:

```javascript
const port = process.env.PORT ?? 3000; // use env var or default to 3000
const order = display_order ?? 0;      // use provided order or default to 0
```

---

## Node.js Fundamentals

### CommonJS Modules
Node.js uses `require` and `module.exports` to share code between files:

```javascript
// Export from a file
module.exports = pool;               // export a single value
module.exports = { sendNotification }; // export an object

// Import in another file
const pool = require('../db');
const { sendNotification } = require('../services/fcm');
const express = require('express'); // from node_modules
```

Every file in the backend uses this pattern. The path `'../db'` means go up one folder and find `db/index.js`.

### process.env
Environment variables are accessed via `process.env`. These are set in the `.env` file locally and in Railway's Variables tab in production:

```javascript
const port = process.env.PORT;
const secret = process.env.JWT_SECRET;
const dbUrl = process.env.DATABASE_URL;
```

`dotenv` loads the `.env` file at startup so `process.env` has access to those values:

```javascript
require('dotenv').config(); // called once at the top of app.js
```

---

## Async / Await

Every database query and Firebase call is asynchronous — it takes time to complete and the server should not freeze while waiting.

```javascript
// Async function — can use await inside
router.get('/', auth, async (req, res) => {
  const { rows } = await pool.query(  // wait for database response
    'SELECT * FROM blocks WHERE user_id = $1',
    [req.userId]
  );
  res.json(rows); // send result back to Flutter
});
```

**Key rules:**
- Any function that uses `await` must be marked `async`
- `await` can only be used inside an `async` function
- Always wrap `await` calls in `try/catch` to handle errors

### Try/catch pattern
Every route handler uses this pattern:

```javascript
router.post('/', auth, async (req, res) => {
  try {
    const result = await pool.query('INSERT INTO blocks ...', [values]);
    res.status(201).json(result.rows[0]); // success
  } catch (err) {
    logger.error('blocks', 'Failed to create block', err);
    res.status(500).json({ error: 'Server error' }); // failure
  }
});
```

If the database throws an error the `catch` block handles it gracefully — the server keeps running and returns a useful error response instead of crashing.

---

## Express.js

### What Express is
Express is a minimal web framework for Node.js. It handles routing (which code runs for which URL), middleware, and HTTP responses.

### App setup (`src/app.js`)
```javascript
const express = require('express');
const app = express();

app.use(cors());          // global middleware
app.use(express.json());  // parse request bodies

// Register route files
app.use('/api/auth', require('./routes/auth'));
app.use('/api/blocks', require('./routes/blocks'));

app.listen(process.env.PORT, () => {
  logger.info('server', `Server running on port ${process.env.PORT}`);
});
```

### Router
Each route file creates its own Express router — a mini-app that handles routes for one resource:

```javascript
const express = require('express');
const router = express.Router();

router.get('/', auth, async (req, res) => { ... });    // GET /api/blocks
router.post('/', auth, async (req, res) => { ... });   // POST /api/blocks
router.patch('/:id', auth, async (req, res) => { ... }); // PATCH /api/blocks/:id
router.delete('/:id', auth, async (req, res) => { ... }); // DELETE /api/blocks/:id

module.exports = router;
```

### Route parameters
`:id` in a route path is a dynamic segment — the actual value is available in `req.params`:

```javascript
router.patch('/:id', auth, async (req, res) => {
  const blockId = req.params.id; // the actual UUID from the URL
});
```

### Request and response objects
```javascript
req.body      // parsed JSON from request body (POST/PATCH)
req.params    // URL parameters (:id)
req.userId    // set by auth middleware after JWT verification

res.json()    // send JSON response with 200 status
res.status(201).json() // send JSON with specific status code
res.status(400).json({ error: 'message' }) // send error response
```

---

## PostgreSQL with pg

### Connection pool (`src/db/index.js`)
A connection pool maintains multiple open database connections and reuses them across requests — much more efficient than opening a new connection for every API call:

```javascript
const { Pool } = require('pg');

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: { rejectUnauthorized: false } // required for Railway
});

module.exports = pool;
```

### Running queries
```javascript
// Parameterized query — always use $1, $2 placeholders for user data
// NEVER concatenate user input directly into SQL strings (SQL injection risk)
const result = await pool.query(
  'SELECT * FROM blocks WHERE user_id = $1 ORDER BY display_order ASC',
  [req.userId] // values array — maps to $1, $2, etc.
);

const rows = result.rows;     // array of result objects
const row = result.rows[0];   // first result
```

### Parameterized queries and SQL injection
Always use `$1, $2` placeholders — never string concatenation:

```javascript
// WRONG — vulnerable to SQL injection
pool.query(`SELECT * FROM users WHERE email = '${email}'`);

// CORRECT — parameterized and safe
pool.query('SELECT * FROM users WHERE email = $1', [email]);
```

### Common SQL patterns used in this backend

```javascript
// Insert and return the new row
const result = await pool.query(
  `INSERT INTO blocks (id, user_id, name, block_type)
   VALUES (gen_random_uuid(), $1, $2, $3)
   RETURNING *`,
  [req.userId, name, block_type]
);

// Update and return the updated row
const result = await pool.query(
  `UPDATE users SET display_name = $1 WHERE id = $2 RETURNING *`,
  [displayName, req.userId]
);

// Upsert — insert or update if duplicate exists
await pool.query(
  `INSERT INTO questionnaire_responses (log_id, question_id, response_value)
   VALUES ($1, $2, $3)
   ON CONFLICT (log_id, question_id) DO UPDATE
   SET response_value = EXCLUDED.response_value`,
  [logId, questionId, responseValue]
);

// Delete
await pool.query(
  'DELETE FROM blocks WHERE id = $1 AND user_id = $2',
  [blockId, req.userId]
);
```

---

## JWT (JSON Web Tokens)

```javascript
const jwt = require('jsonwebtoken');

// Sign a token — done after login/register
const token = jwt.sign(
  { userId: user.id },         // payload — data encoded in the token
  process.env.JWT_SECRET,      // secret key used to sign
  { expiresIn: '7d' }          // token expires after 7 days
);

// Verify a token — done in auth middleware on every protected request
const decoded = jwt.verify(token, process.env.JWT_SECRET);
const userId = decoded.userId; // extract the userId from the token
```

If the token is expired or the signature doesn't match `JWT_SECRET`, `jwt.verify` throws an error which is caught and returned as a 401 response.

---

## bcrypt

Used for password hashing — passwords are never stored in plain text:

```javascript
const bcrypt = require('bcrypt');

// Hash on registration — saltRounds controls how slow the hashing is
// Higher = more secure but slower — 10 is the standard
const passwordHash = await bcrypt.hash(password, 10);

// Store passwordHash in database — never store the plain password

// Compare on login
const match = await bcrypt.compare(submittedPassword, storedHash);
// match === true if the password is correct
// match === false if wrong password
```

bcrypt is one-way — you cannot reverse a hash to get the original password. The only way to check a password is to hash it again and compare.

---

## node-cron

Runs functions on a schedule. Used for the daily notification job:

```javascript
const cron = require('node-cron');

// '* * * * *' means every minute
// Format: second(optional) minute hour day month weekday
cron.schedule('* * * * *', async () => {
  // this function runs every minute
  await checkAndSendNotifications();
});
```

Common cron expressions:
```
'* * * * *'      every minute
'0 9 * * *'      every day at 9:00 AM
'0 */6 * * *'    every 6 hours
'0 0 * * 0'      every Sunday at midnight
```

---

## Firebase Admin SDK

Used server-side to send push notifications. Unlike the client Firebase SDK in Flutter, the Admin SDK has full privileges and uses a service account:

```javascript
const admin = require('firebase-admin');

// Initialize with service account credentials from environment variables
admin.initializeApp({
  credential: admin.credential.cert(serviceAccount)
});

// Send a notification to a specific device
const message = {
  notification: { title: 'Bones and All', body: 'Time to log!' },
  token: user.fcm_token // device token stored in users table
};

const response = await admin.messaging().send(message);
```

The FCM token is a unique identifier for a specific app installation on a specific device. It is generated by Firebase on the Flutter side and sent to the backend after login.

---

## Structured Logging

The backend uses a custom logger in `src/utils/logger.js` instead of bare `console.log`:

```javascript
const logger = require('../utils/logger');

logger.info('server', 'Server running on port 3000');
logger.debug('blocks', `Fetching blocks for user ${req.userId}`);
logger.error('blocks', 'Failed to fetch blocks', err);
logger.warn('dailyReminder', 'No users to notify at this time');
```

Output format:
```
[2026-04-28T23:00:01.284Z] [INFO] [server] Server running on port 3000
[2026-04-28T23:00:01.290Z] [ERROR] [blocks] Failed to fetch blocks — connection refused
```

Always use the logger instead of `console.log` — it adds timestamps and context tags that make Railway's log viewer much easier to read.

---

## Common Patterns in This Codebase

### Ownership check
Before modifying any resource, verify it belongs to the requesting user:

```javascript
const { rows } = await pool.query(
  'SELECT * FROM blocks WHERE id = $1 AND user_id = $2',
  [blockId, req.userId]
);

if (rows.length === 0) {
  return res.status(403).json({ error: 'Not authorized' });
}
// proceed with update/delete
```

### Return early on error
Return immediately when something goes wrong — never nest success logic inside else blocks:

```javascript
// Good — return early
if (!email || !password) {
  return res.status(400).json({ error: 'Email and password required' });
}
// success logic here — no nesting

// Avoid — nested
if (email && password) {
  // success logic deeply nested
}
```

### Async route handler pattern
Every route handler follows this exact structure:

```javascript
router.METHOD('/path', auth, async (req, res) => {
  try {
    // 1. Extract values from request
    const { name } = req.body;
    const { id } = req.params;

    // 2. Query database
    const result = await pool.query('SQL here', [values]);

    // 3. Send response
    res.status(200).json(result.rows[0]);
  } catch (err) {
    logger.error('tag', 'Error description', err);
    res.status(500).json({ error: 'Server error' });
  }
});
```
