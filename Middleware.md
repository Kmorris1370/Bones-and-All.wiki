> Middleware is code that runs **between** an incoming HTTP request and the route handler that processes it. Think of it as a series of checkpoints a request must pass through before it reaches its destination.

---

<img width="327" height="552" alt="Bones-Middleware drawio" src="https://github.com/user-attachments/assets/99463b4f-aba1-4b2c-8b47-dc13d6dad1f9" />


---

Each middleware function can:
- **Pass the request along** by calling `next()` — "everything is fine, keep going"
- **Stop the request** by sending a response — "something is wrong, stop here"
- **Modify the request** by attaching data — "I verified the token, here is the userId"

In Express, middleware is just a function with three parameters:

```javascript
function myMiddleware(req, res, next) {
  // req — the incoming request
  // res — the outgoing response
  // next — call this to pass to the next middleware or route handler
}
```

---

## Global Middleware

These run on every single request before any route handler. They are registered in `src/app.js`:

```javascript
app.use(cors());           // allow Flutter app to make requests
app.use(express.json());   // parse JSON request bodies
```

### CORS (`cors`)
Cross-Origin Resource Sharing. By default browsers and HTTP clients block requests from a different origin (domain). The Flutter app runs on a different domain than the backend, so CORS headers must be set to allow the requests through.

The `cors()` middleware adds the appropriate `Access-Control-Allow-Origin` headers to every response automatically.

### JSON Body Parser (`express.json`)
HTTP requests arrive as raw text. `express.json()` reads the request body and converts it from a JSON string into a JavaScript object, making it available as `req.body`:

```javascript
// Without express.json()
req.body === undefined

// With express.json()
req.body === { email: 'test@test.com', password: '123456' }
```

---

## Custom Middleware

### auth.js
**File:** `src/middleware/auth.js`  
**Purpose:** Verify that the request includes a valid JWT token and identify which user is making the request.

#### How it works

```javascript
function auth(req, res, next) {
  // 1. Extract token from Authorization header
  const token = req.headers.authorization?.split(' ')[1]; // "Bearer <token>"

  // 2. If no token — stop and return 401
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }

  // 3. Verify the token against JWT_SECRET
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.userId = decoded.userId; // attach userId to the request object
    next(); // token is valid — continue to route handler
  } catch (err) {
    return res.status(401).json({ error: 'Invalid or expired token' });
  }
}
```

#### What it does to the request
After successful verification, `req.userId` is set to the authenticated user's UUID. Every protected route handler can then use `req.userId` to query only that user's data:

```javascript
// In any protected route handler
const { rows } = await pool.query(
  'SELECT * FROM blocks WHERE user_id = $1',
  [req.userId] // guaranteed to be set by auth middleware
);
```

This is how user data isolation works — every database query filters by `req.userId` so users can never access each other's data.

#### How it is applied
Auth middleware is applied per-route, not globally. This means unauthenticated routes like `/api/auth/register` and `/api/auth/login` are not protected:

```javascript
// auth.js route — no middleware — anyone can call this
router.post('/register', async (req, res) => { ... });

// blocks.js route — protected — must have valid JWT
router.get('/', auth, async (req, res) => { ... });
router.post('/', auth, async (req, res) => { ... });
router.patch('/:id', auth, async (req, res) => { ... });
router.delete('/:id', auth, async (req, res) => { ... });
```

The `auth` parameter between the route path and handler function is the middleware being applied.

#### Error responses

| Situation | Status | Response |
|-----------|--------|----------|
| No Authorization header | 401 | `{ "error": "No token provided" }` |
| Token is malformed | 401 | `{ "error": "Invalid or expired token" }` |
| Token signature doesn't match JWT_SECRET | 401 | `{ "error": "Invalid or expired token" }` |
| Token has expired (after 7 days) | 401 | `{ "error": "Invalid or expired token" }` |

---

### validate.js
**File:** `src/middleware/validate.js`  
**Purpose:** Check that the request body contains the required fields before the route handler runs. Reject bad input early with a clear error message rather than letting it cause a cryptic database error.

#### How it works

```javascript
function validate(schema) {
  return function(req, res, next) {
    for (const field of schema.required) {
      if (!req.body[field]) {
        return res.status(400).json({
          error: `${field} is required`
        });
      }
    }
    next(); // all required fields present — continue
  };
}
```

`validate` is a **middleware factory** — it takes a schema and returns a middleware function. This pattern allows the same validation logic to be reused with different rules on different routes.

#### How it is applied

```javascript
// Validate that email and password are present before the handler runs
router.post('/register',
  validate({ required: ['email', 'password'] }),
  async (req, res) => {
    // req.body.email and req.body.password are guaranteed to exist here
  }
);

// Validate that name and block_type are present for block creation
router.post('/',
  auth,
  validate({ required: ['name', 'block_type'] }),
  async (req, res) => { ... }
);
```

Multiple middleware can be chained on a single route — auth runs first, then validate, then the handler.

#### What it prevents

Without validation middleware, missing fields cause database errors like:
```
null value in column "email" violates not-null constraint
```

With validation middleware, the response is clear and immediate:
```json
{ "error": "email is required" }
```

#### Error responses

| Situation | Status | Response |
|-----------|--------|----------|
| Required field missing or empty | 400 | `{ "error": "<field> is required" }` |

---

## Middleware Execution Order

For a protected route like `POST /api/blocks`:

```
1. cors()              — add CORS headers to response
2. express.json()      — parse JSON body into req.body
3. auth                — verify JWT, set req.userId
4. validate(schema)    — check required fields exist
5. route handler       — create the block in the database
6. res.json(result)    — send response back to Flutter app
```

If any middleware fails (returns a response) the chain stops and subsequent middleware and the route handler never run. This is what makes middleware an efficient guard system — bad requests are rejected early before touching the database.

---

## Adding New Middleware

To create a new middleware function:

```javascript
// src/middleware/yourMiddleware.js
const logger = require('../utils/logger');

function yourMiddleware(req, res, next) {
  // do something with req or res
  logger.debug('middleware', 'Running your middleware');

  if (someCondition) {
    return res.status(400).json({ error: 'Something is wrong' });
  }

  next(); // pass to the next middleware or route handler
}

module.exports = yourMiddleware;
```

To apply it to a route:
```javascript
const yourMiddleware = require('../middleware/yourMiddleware');

router.post('/route', auth, yourMiddleware, async (req, res) => {
  // handler runs after all middleware passes
});
```

To apply it globally to all routes:
```javascript
// In src/app.js
app.use(yourMiddleware);
```
