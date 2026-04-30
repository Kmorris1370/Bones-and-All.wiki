### Auth Routes `/api/auth`
No JWT required.

| Method | Route | Body | Response |
|--------|-------|------|----------|
| POST | `/register` | `{ email, password }` | `{ token, user }` |
| POST | `/login` | `{ email, password }` | `{ token, user }` |

### Blocks Routes `/api/blocks`
| Method | Route | Body | Response |
|--------|-------|------|----------|
| POST | `/` | `{ name, block_type, display_order? }` | Block object |
| GET | `/` | — | Array of blocks ordered by display_order |
| PATCH | `/:id` | `{ name?, display_order? }` | Updated block |
| DELETE | `/:id` | — | 204 No Content |

### Questions Routes `/api/questions`
| Method | Route | Body | Response |
|--------|-------|------|----------|
| POST | `/` | `{ block_id, question_text, question_type }` | Question object |
| GET | `/:blockId` | — | Array of questions |
| PATCH | `/:id` | `{ question_text?, question_type? }` | Updated question |
| DELETE | `/:id` | — | 204 No Content |

### Logs Routes `/api/logs`
| Method | Route | Body | Response |
|--------|-------|------|----------|
| POST | `/` | `{ block_id, journal_entry? }` | Log object (upserts by date) |
| GET | `/:blockId` | — | Array of logs with embedded responses |
| GET | `/:blockId/:date` | — | Single log by date |
| PATCH | `/:id` | `{ journal_entry }` | Updated log |
| DELETE | `/:id` | — | 204 No Content |

### Questionnaire Routes `/api/questionnaire`
| Method | Route | Body | Response |
|--------|-------|------|----------|
| POST | `/` | `{ log_id, responses: [{ question_id, response_value }] }` | Saved responses |
| GET | `/:logId` | — | Array of responses with question text and type |

### Notifications Routes `/api/notifications`
| Method | Route | Body | Response |
|--------|-------|------|----------|
| PATCH | `/preferences` | `{ notifications_enabled, notification_time?, fcm_token?, timezone_offset? }` | Updated preferences |
| GET | `/preferences` | — | Current preferences |
| GET | `/history` | — | Last 50 notifications |

### Profile Routes `/api/profile`
| Method | Route | Body | Response |
|--------|-------|------|----------|
| GET | `/` | — | User profile object |
| PATCH | `/` | `{ display_name?, profile_picture_url? }` | Updated profile |
| DELETE | `/` | — | 204 — deletes account and all data via CASCADE |

### Health Check
| Method | Route | Response |
|--------|-------|----------|
| GET | `/health` | `{ db: "connected", time: "<timestamp>" }` |
