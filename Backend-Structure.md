## Project Structure 

```
src/
├── app.js                      # Express server, CORS, route registration, health check
├── db/
│   ├── index.js                # PostgreSQL connection pool (SSL in production)
│   ├── migrate.js              # Migration runner
│   └── migrations/
│       └── 001_initial_schema.sql  # All 6 table definitions
├── middleware/
│   ├── auth.js                 # JWT verification — sets req.userId
│   └── validate.js             # Schema-based request body validation
├── routes/
│   ├── auth.js                 # POST /register, /login
│   ├── blocks.js               # CRUD + auto Pain question creation
│   ├── questions.js            # CRUD questions within blocks
│   ├── logs.js                 # CRUD logs with embedded responses
│   ├── questionnaire.js        # Batch upsert and fetch responses
│   ├── notifications.js        # FCM preferences and history
│   └── profile.js              # Get, update, delete user profile
├── services/
│   └── fcm.js                  # Firebase Admin SDK — sendNotification()
├── utils/
│   └── logger.js               # Structured timestamped logging
└── jobs/
    └── dailyReminder.js        # Cron job — every minute, sends FCM to matching users
```

## Project Build

```
bones-and-all-backend/
├── src/
│   ├── app.js                   
│   ├── db/
│   ├── middleware/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── jobs/
│      
├── .env                          # Local secrets — never committed
├── .env.example                  # Template for environment variables
├── .gitignore                    # Excludes .env, serviceAccountKey, node_modules
├── LICENSE                       # MIT License
├── package.json                  # Dependencies and npm scripts
├── package-lock.json             # Auto-generated exact dependency versions
└── README.md                     # Project overview and API documentation

```