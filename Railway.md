#### Railway is a cloud hosting platform that lets you deploy applications and databases without managing servers. Think of it like renting a computer on the internet that runs your code 24/7 — you push your code, Railway handles everything else including provisioning, scaling, networking, and SSL certificates.

For Bones and All, Railway hosts two services:
- **bones-and-all-backend** — the Node.js/Express REST API server
- **PostgreSQL** — the relational database storing all user data

---

## How Railway is Used in This Project

### Backend Service
The Node.js backend is deployed directly to Railway. When code changes are made locally and `railway up` is run, Railway:
1. Uploads the project files
2. Detects Node.js automatically
3. Runs `npm ci` to install dependencies
4. Starts the server with `npm run start`
5. Assigns a public HTTPS URL

The backend is accessible at:
```
https://bones-and-all-backend-production.up.railway.app
```

The Flutter app connects to this URL for all API requests.

### PostgreSQL Database
Railway manages a fully hosted PostgreSQL 18 database. It handles:
- Database provisioning and configuration
- Automatic backups
- SSL/TLS encryption for all connections
- Connection pooling

The database connection string is automatically injected into the backend via the `DATABASE_URL` environment variable.

### How They Connect
Railway runs both services on the same internal network. The backend connects to PostgreSQL using the internal `DATABASE_URL` — this is faster and free of egress fees compared to connecting via the public URL.

---

## Railway Dashboard

**URL:** [railway.app](https://railway.app)

### Project overview
The project dashboard shows both services — the backend and PostgreSQL — as separate cards. Each card shows deployment status, recent activity, and resource usage.

### Backend service tabs

| Tab | What it shows |
|-----|--------------|
| Deployments | History of every deployment — click any to see build logs |
| Logs | Real-time server output — errors, cron job ticks, API requests |
| Variables | Environment variables — JWT_SECRET, FIREBASE_*, PORT |
| Metrics | CPU and memory usage over time |
| Settings | Service name, start command, domain configuration |

### PostgreSQL service tabs

| Tab | What it shows |
|-----|--------------|
| Database | Built-in SQL query interface — run queries directly in the browser |
| Variables | Connection strings — DATABASE_URL, DATABASE_PUBLIC_URL, PGHOST, etc. |
| Backups | Scheduled database backups |
| Metrics | Database performance metrics |

---


## Long Term Maintenance

### Checking if everything is healthy
Visit the health check endpoint in a browser:
```
https://bones-and-all-backend-production.up.railway.app/health
```
Expected response:
```json
{ "db": "connected", "time": "2026-..." }
```

If this fails, check Railway → backend service → Logs tab for the error.

### Deploying backend changes
After making code changes locally:
```bash
cd C:\Users\kmorr\bones-and-all-backend
git add .
git commit -m "describe your change"
git push origin master
railway up
# Select: bones-and-all-backend
```

Railway rebuilds and redeploys in about 1-2 minutes. Check the Logs tab to confirm `Server running on port 3000` appears.

### Viewing live logs
Railway → backend service → Logs tab shows real-time output including:
- Server startup confirmation
- Every API request with status code and response time
- Cron job ticks every minute
- FCM notification delivery results
- Any errors with full stack traces

### Running SQL on the database
Railway → PostgreSQL service → Database tab → type SQL in the query box:

```sql
-- Check all users
SELECT id, email, created_at FROM users;

-- Check recent questionnaire responses
SELECT q.question_text, qr.response_value, l.log_date
FROM questionnaire_responses qr
JOIN questions q ON q.id = qr.question_id
JOIN logs l ON l.id = qr.log_id
ORDER BY l.log_date DESC
LIMIT 10;

-- Check notification history
SELECT * FROM notifications ORDER BY sent_at DESC LIMIT 10;
```

### Managing environment variables
Railway → backend service → Variables tab

Add, edit, or delete environment variables here. Changes trigger an automatic redeploy. Never store secrets in code — always use environment variables for:
- `JWT_SECRET`
- `DATABASE_URL`
- `FIREBASE_*` credentials
- `PORT`

### Database backups
Railway automatically backs up the PostgreSQL database on the Hobby plan. Access backups under Railway → PostgreSQL → Backups tab. You can restore to a previous backup if data is accidentally deleted.

### Connecting to the database externally
To connect via pgAdmin or another database tool use the public connection details from Railway → PostgreSQL → Variables tab:

- **Host:** value of `RAILWAY_TCP_PROXY_DOMAIN`
- **Port:** value of `RAILWAY_TCP_PROXY_PORT`
- **Database:** `railway`
- **Username:** value of `PGUSER`
- **Password:** value of `PGPASSWORD`
- **SSL mode:** Require

**Note:** The internal `postgres.railway.internal` host only works from within Railway's network — it cannot be used from your local machine.

---

## Troubleshooting

| Problem | What to check |
|---------|--------------|
| App can't connect to backend | Railway → backend → Logs — look for startup errors |
| Backend SSL database error | Check `DATABASE_URL` is set in backend Variables tab |
| Deployment failed | Railway → backend → Deployments → click failed deploy → view build logs |
| Database query errors | Railway → PostgreSQL → Database tab — run the query directly to test |
| Notifications not sending | Check `FIREBASE_*` variables are all set correctly in backend Variables |
| Health check fails | Backend may have crashed — check Logs tab for the error |
| Railway PostgreSQL UI SSH error | Use the Database tab query box instead — the SSH tool is unreliable |

---

## What Else Railway Can Be Used For

Railway is a general-purpose deployment platform. Here are other things it can host:

### Other backend frameworks
Railway supports any language or framework with automatic detection:
- **Python** — FastAPI, Django, Flask
- **Go** — Gin, Echo
- **Ruby** — Rails, Sinatra
- **Java** — Spring Boot
- **PHP** — Laravel

### Other databases
In addition to PostgreSQL, Railway offers:
- **MySQL** — alternative relational database
- **Redis** — in-memory cache and session storage, useful for rate limiting or caching API responses
- **MongoDB** — document database for unstructured data

### Static sites and frontend hosting
Railway can host static websites and single-page applications built with React, Vue, or plain HTML/CSS/JS.

### Scheduled jobs
The cron job pattern used in `dailyReminder.js` works on Railway because the backend runs continuously. Any Node.js, Python, or Go project with scheduled tasks can be deployed the same way.

### Multiple environments
Railway supports multiple environments within one project — for example a `production` environment and a `staging` environment. This lets you test changes on a staging server before deploying to production.

### Full-stack applications
A complete web application can be hosted entirely on Railway:
- Frontend (React/Vue) as one service
- Backend (Node.js/Express) as another service
- PostgreSQL as the database
- Redis for caching
---