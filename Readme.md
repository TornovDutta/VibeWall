# VibeWall — Backend

A production-ready Spring Boot 3.5 REST API for an anonymous confession, interactive opinion poll, and Q&A platform built for students. The backend handles stateless JWT authentication, real-time Groq LPU AI moderation & text polishing, AES-256-GCM encrypted storage, Redis caching, and role-based access — all containerized with Docker.

---

## What I Built

- Clean, layered architecture following MVC and SOLID principles
- **Groq LPU AI Safety & Writing Engine**:
  - Ultra-fast safeguard moderation (`qwen/qwen3.8-27b` ~8ms) with multi-model fallback (`openai/gpt-oss-120b` → `openai/gpt-oss-20b`)
  - Zero-latency `ContentSafetyFilter` regex/leet-speak guard ensuring valid posts are never blocked even if upstream AI rate-limits occur
  - AI Polish (`/api/v3/ai/enhance`) that detects `unsafeInput` and transforms aggressive drafts into non-insulting safe alternatives
  - Vibe Check (`/api/v3/vibes/check`) emotional tone & safety pre-screener
- Real-time empathetic AI companion chatbot (`/api/v3/chat`)
- Server-side encryption at rest for confessions and feedback (`AES-256-GCM`)
- Stateless JWT authentication with refresh token rotation & Firebase Google Sign-In verification
- Redis caching for high-performance feed reads
- MongoDB Atlas with automatic document expiry (`PT12H` TTL indexes)
- Interactive Opinion Polls engine with atomic vote increments and owner-only deletion
- Anonymous Q&A Wall engine with 100% masked asker identities and owner-only deletion
- In-app notification service alerting users of received questions, replies, reactions, and feedback
- SpringDoc OpenAPI 3 / Swagger UI documentation

---

## Core Features

| Feature | Details |
|---|---|
| **Anonymous Confessions** | Users post encrypted confessions without exposing real-world identity or trackable metadata |
| **Interactive Opinion Polls** | Create community polls with 2–6 options; live vote counting, percentages, atomic duplicate prevention, and creator-only deletion |
| **Anonymous Q&A Walls** | 100% anonymous questions to the community or specific user walls (`/qa/ask`) with public/private reply channels |
| **Multi-Layer AI Safeguard** | `ContentSafetyFilter` + Groq LPU (`qwen/qwen3.8-27b` / `openai/gpt-oss-120b` fallback). Flags toxic abuse with `422 Unprocessable Entity` and `-25` pts while never blocking valid posts |
| **AI Polish & Vibe Check** | Refines grammar or safely reframes aggressive drafts (`unsafeInput: true`, zero insults allowed); Vibe Check inspects emotional tone pre-submission |
| **Reputation & Point System** | 100 base points. Likes/reactions award `+5` points. Blocked hate attempts deduct `-25` points. Negative points trigger automatic suspension (`banned = true`) |
| **Admin Unban Governance** | Only platform administrators can unban suspended users from the Admin Panel, restoring 100 reputation points |
| **JWT Auth & Silent Rotation** | Short-lived 1-hour access token + 7-day rotating refresh token with single-active-session revocation |
| **AES-256-GCM Encryption** | All confession and feedback text is encrypted at rest using authenticated AES-GCM with deterministic SHA-256 IV derivation |
| **Redis Caching** | Feed read endpoints are cached in memory for sub-millisecond throughput |
| **Auto-Deletion (TTL)** | Confessions automatically expire after 12 hours via MongoDB native TTL index (`PT12H`) |
| **System Error Logs & AI Telemetry** | Auto-captures 4xx/5xx/client runtime errors (7-day TTL) and tracks live Groq health, latency, and on-demand ping tests |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Java 17 LTS |
| **Framework** | Spring Boot 3.5 |
| **Database** | MongoDB Atlas (NoSQL, TTL indexes, atomic vote sets) |
| **Cache** | Redis |
| **Security** | Spring Security 6, JWT (jjwt), BCrypt, Firebase Auth |
| **Encryption** | AES/GCM/NoPadding (256-bit) with deterministic IV derivation |
| **AI Integration** | Groq LPU Inference (`qwen/qwen3.8-27b`, `openai/gpt-oss-120b`, `openai/gpt-oss-20b`) |
| **API Docs** | SpringDoc OpenAPI 3 (Swagger UI at `/api/v3/swagger-ui.html`) |
| **Load Testing** | Grafana k6 |
| **Containerization** | Docker + Docker Compose |
| **Build Tool** | Maven 3.8+ |

---

## 📊 Performance & Load Test Metrics (k6)

A baseline **k6** load test was run against the public API read endpoints (`/feed`, `/polls`, `/qa`) ramping gradually up to **50 concurrent virtual users (VUs)** across ramp stages: `10 VUs (30s) → 25 VUs (1m) → 50 VUs (1m) → ramp down (30s)`.

### Summary Scorecard

| Average Latency | P95 Latency | Throughput | HTTP Failure Rate |
|---|---|---|---|
| **571.74 ms** | **756.17 ms** | **25.55 req/s** | **0% (0 of 4,647)** |

### Detailed Metrics

| Metric | Measured Result |
|---|---|
| **Average latency** | `571.74 ms` |
| **Minimum latency** | `477.9 ms` |
| **Median latency (P50)** | `520.45 ms` |
| **P90 latency** | `641.18 ms` |
| **P95 latency** | `756.17 ms` *(well under 3,000 ms threshold)* |
| **Maximum latency** | `6.51 s` (`6,510 ms`) |
| **Requests completed** | `4,647` |
| **Requests/sec** | `25.55 req/s` |
| **HTTP failures** | `0` (`0%`) |
| **Maximum virtual users** | `50` |
| **Total received** | `8.5 MB` (`47 KB/s` avg incoming) |
| **Total sent** | `316 KB` (`1.7 KB/s` avg outgoing) |

### Engineering Observations & Next Benchmarks

- **What looks good**:
  - All `4,647` requests completed with `0` HTTP failures and `0` interrupted iterations.
  - P95 latency (`756.17 ms`) stayed well under the `3,000 ms` target SLA, sustaining `25.55 req/s`.
- **What needs investigation**:
  - Single maximum latency outlier of `6.51 s` (`6,510 ms`) requires root-cause attribution across individual endpoints alongside Render CPU/memory and database metrics before scaling to 200 VUs.
  - Authenticated flows, database writes, Redis cache misses, and Groq AI moderation have not yet been stress-tested under concurrent load.
- **Next Step (Per-Endpoint Latency)**:
  ```bash
  k6 run --summary-trend-stats "avg,min,med,max,p(90),p(95),p(99)" test.js
  ```

| Milestone | Status |
|---|---|
| Public API baseline (`/feed`, `/polls`, `/qa` up to 50 VUs) | Completed |
| Individual endpoint latency (`/feed`, `/polls`, `/qa` tagged P95 < 3000 ms) | Next |
| 100 concurrent VUs | Pending |
| 200 concurrent VUs | Pending |
| Authentication load | Pending |
| Confession creation write load | Pending |
| Redis cache performance | Pending |
| AI moderation latency | Pending |

---

## REST API Overview

Base URL: `/api/v3`

### Authentication (`/auth`)
- `POST /auth/register` — Register a new student account
- `POST /auth/login` — Login and receive JWT access token + refresh token
- `POST /auth/google` — Authenticate via Firebase Google ID token
- `POST /auth/refresh` — Rotate refresh token and issue new access token
- `POST /auth/logout` — Revoke active refresh session

### Live Wall, AI & Vibes (`/feed`, `/ai`, `/vibes`)
- `GET /feed/` — Get cached public feed of confessions
- `POST /ai/enhance` — AI Polish sentence refinement & safe non-insulting reframing
- `GET /vibes/daily` & `GET /vibes/random` — Daily/random wellness affirmations
- `POST /vibes/check` — Proactive emotional vibe & safety check on draft text

### Opinion Polls (`/polls`)
- `GET /polls` — List active opinion polls with live option vote counts and percentages (Public)
- `POST /polls` — Create a new opinion poll with 2–6 custom options (Authenticated)
- `GET /polls/{id}` — Get single poll details (Public)
- `POST /polls/{id}/vote` — Cast an anonymous vote for a specific option (Authenticated)
- `DELETE /polls/{id}` — Delete own poll or admin deletion (Authenticated)

### Anonymous Q&A (`/qa`)
- `GET /qa` — Get all public community questions for the live feed (Public)
- `POST /qa/ask` — Ask a 100% anonymous question to the community (Public / Anonymous)
- `POST /qa/ask/{targetUserId}` — Ask a 100% anonymous question to a specific user wall (Public / Anonymous)
- `GET /qa/wall/{targetUserId}` — Get answered public questions on a user's wall (Public)
- `GET /qa/inbox` — Get authenticated user's Q&A inbox (Authenticated)
- `POST /qa/{questionId}/reply` — Reply to a question publicly or privately (Authenticated)
- `DELETE /qa/{questionId}` — Delete own question or wall-received question (Authenticated)
- `GET /qa/my-asked` — List questions asked by the current user (Authenticated)

### User Profile, Confessions & Feedback (`/users`, `/feedback`, `/vibes`)
- `GET /users/me` — Get authenticated user's profile, reputation points, ban status, and role
- `PUT /users/me` — Update user profile credentials (username/password)
- `POST /users/confession` — Submit encrypted confession (AI moderated, `-25` pts on violation)
- `PUT /users/confession/{id}` — Edit own confession within 12h window
- `DELETE /users/confession/{id}` — Delete own confession
- `POST /feedback/{confessionId}` — Add feedback comment to confession (AI moderated)
- `POST /users/feedback/{confessionId}/{feedbackId}/like` — Like or unlike comment (`+5` pts to author)
- `POST /vibes/{confessionId}/react` — React with an emoji vibe (`+5` pts to author)

### Admin & Moderation (`/admin`, `/reports`)
- `GET /admin` — List all registered users with reputation points and ban status (Admin only)
- `POST /admin/users/{userId}/unban` — Unban user account and restore 100 reputation points (Admin only)
- `POST /admin/users/{userId}/ban` — Manually suspend user with custom reason (Admin only)
- `PUT /admin/users/{userId}/points` — Manually adjust user reputation points (Admin only)
- `GET /admin/report` / `PATCH /admin/report/Reviewed/{id}` — Review flagged reports
- `GET /admin/logs` / `DELETE /admin/logs` — Inspect or clear runtime error logs (Admin only)
- `POST /admin/logs/client` — Ingest client-side error telemetry (Public / Client)
- `GET /admin/ai-status` & `POST /admin/ai-test` — Inspect live Groq AI health and trigger ping tests (Admin only)

---

## Getting Started

### 1. Set up environment variables

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `GROQ_APIKEY` | Groq API Key (`gsk_...`) — obtain free from [console.groq.com/keys](https://console.groq.com/keys) |
| `GROQ_MODEL` | Primary Groq LLM for AI Polish & VibeBot (default: `openai/gpt-oss-120b`) |
| `GROQ_SAFEGUARD_MODEL` | Ultra-fast moderation model (default: `qwen/qwen3.8-27b`) |
| `ENCRYPTION_KEY` | Base64-encoded 32-byte AES key — generate via `openssl rand -base64 32` |
| `JWT_SECRET` | Base64-encoded 48-byte secret — generate via `openssl rand -base64 48` |
| `SPRING_DATA_MONGODB_URI` | MongoDB Atlas connection URI |
| `SPRING_DATA_REDIS_URL` | Redis connection URL |
| `ALLOWED_ORIGINS` | Frontend URL for CORS (e.g. `http://localhost:5173,https://vibewall.me`) |
| `SERVER_PORT` | Port to run on (default `8080`) |

### 2. Run with Maven

```bash
./mvnw clean spring-boot:run
```

The server starts on `http://localhost:8080/api/v3`.  
Swagger UI is available at `http://localhost:8080/api/v3/swagger-ui.html`.

### 3. Run with Docker Compose

```bash
docker-compose up --build -d
```
