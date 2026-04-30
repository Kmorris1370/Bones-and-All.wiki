### Connection

The database connection is managed through a connection pool using the `pg` library configured in `src/db/index.js`. SSL is always enabled to support Railway's PostgreSQL requirements.

```javascript
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: { rejectUnauthorized: false }
});
```

### Schema

<img width="1096" height="499" alt="Screenshot 2026-04-30 093600" src="https://github.com/user-attachments/assets/bff911ff-9511-43c0-9c8b-2622bcd25f18" />


### Tables

#### `users`
The root table — every other table references users directly or indirectly.
```sql
users(
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  display_name VARCHAR(255),
  profile_picture_url TEXT,
  fcm_token TEXT,
  notifications_enabled BOOLEAN DEFAULT false,
  notification_time TIME,
  timezone_offset INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
)
```

#### `blocks`
Customizable tracking sections created by each user.
```sql
blocks(
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  block_type VARCHAR(50) NOT NULL,
  display_order INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
)
```
**Note:** When a block with `block_type = 'pain'` is created, the backend automatically inserts three default questions: Selected Body Area, Pain Characteristics, and Pain Scale.

#### `questions`
Individual questions within a block. The `question_type` field tells the Flutter app how to render the input.
```sql
questions(
  id UUID PRIMARY KEY,
  block_id UUID REFERENCES blocks(id) ON DELETE CASCADE,
  question_text TEXT NOT NULL,
  question_type VARCHAR(50) NOT NULL,  -- 'text', 'scale', 'tags'
  display_order INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
)
```
**Tags questions:** Options are encoded in `question_text` as `"Question|option1,option2,option3"`.

#### `logs`
One daily entry per block per user.
```sql
logs(
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  block_id UUID REFERENCES blocks(id) ON DELETE CASCADE,
  log_date DATE NOT NULL,
  entry_number INT DEFAULT 1,
  journal_entry TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, block_id, log_date, entry_number)
)
```

#### `questionnaire_responses`
Actual answers to individual questions within a log.
```sql
questionnaire_responses(
  id UUID PRIMARY KEY,
  log_id UUID REFERENCES logs(id) ON DELETE CASCADE,
  question_id UUID REFERENCES questions(id) ON DELETE CASCADE,
  response_value TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(log_id, question_id)
)
```
The `UNIQUE(log_id, question_id)` constraint ensures one answer per question per log. Resubmissions use `ON CONFLICT DO UPDATE`.

#### `notifications`
Push notification delivery history.
```sql
notifications(
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  sent_at TIMESTAMP DEFAULT NOW(),
  status VARCHAR(50)  -- 'success' or 'failed'
)
```

### ER Diagram

<img width="691" height="994" alt="Bones-and-All-Database drawio (1)" src="https://github.com/user-attachments/assets/55b4e22f-4aae-47b2-ae5f-c3d05315928a" />

