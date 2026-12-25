# VibeWall Backend API

**Spring Boot 3.5 REST API for AI-Moderated Anonymous Confessions, Community Opinion Polls, and Masked Q&A Walls**

*Repository: [https://github.com/TornovDutta/VibeWall](https://github.com/TornovDutta/VibeWall) | Live Platform: [https://vibewall.me](https://vibewall.me)*

---

## Overview & Why Use This Backend

**VibeWall Backend** implements a privacy-first REST service designed to eliminate the two primary failure modes of anonymous platforms: unmoderated harassment and indefinite plaintext storage. Every confession and comment is encrypted at rest using `AES-256-GCM`, automatically expired via native MongoDB TTL indexes, cached in Redis for high-throughput reads, and screened by a dual-layer AI moderation pipeline before database persistence.

### Architectural Advantages
- **Zero-Bypass Dual Moderation**: Combines deterministic `ContentSafetyFilter` regex/leet-speak inspection with **Groq LPU** semantic moderation (`qwen/qwen3.8-27b` primary safeguard with fallback to `openai/gpt-oss-120b` and `openai/gpt-oss-20b`), returning `422 Unprocessable Entity` for policy violations without stalling legitimate submissions.
- **Cryptographic Privacy & Ephemerality**: Encrypts confession and feedback payloads at rest via `AES/GCM/NoPadding` (256-bit, deterministic SHA-256 IV derivation) and enforces automatic MongoDB TTL expiration (`12h` confessions, `7d` polls/notifications/logs, `30d` Q&A).
- **High-Throughput Redis Read Path**: Serves serialized public feed payloads from Redis (`confession-feed`, `12h` TTL) with deterministic `@CacheEvict` invalidation on writes.
- **Production Observability & Quality Assurance**: Integrates Spring AOP logging (`LoggingAspect`, `ReportAspect`), centralized `@ControllerAdvice` exception handling, 7-day `SystemLog` persistence, Admin AI latency diagnostics, and JUnit 5/Mockito coverage across 10 service classes.

---

## Functional Scope

### Backend Domain Scope

| Module | In-Scope Backend Responsibilities | Key Guardrails |
|---|---|---|
| **Auth & Session Service** | User registration, login, Firebase Google token verification, 1-hour JWT issuance, 7-day refresh rotation, and logout revocation | BCrypt hashing, `ROLE_USER` / `ROLE_ADMIN` RBAC |
| **Confession & Encryption Service** | Encrypt/decrypt bodies via `AES-256-GCM` (SHA-256 IV derivation), manage 12h edit/delete ownership, and evict `confession-feed` cache | `PT12H` MongoDB TTL auto-purge |
| **Feed & Cache Layer** | Serve serialized public confessions from Redis (`confession-feed`) to offload MongoDB read queries | `@Cacheable` + targeted `@CacheEvict` on mutations |
| **Polls Engine** | Create 2–6 option categorized polls, execute atomic single-vote ballots (`$addToSet`/`$inc`), and manage 7-day cleanup (`PT168H`) | Duplicate vote rejection, creator/admin-only deletion |
| **Anonymous Q&A Engine** | Accept masked community/wall inquiries, deliver inbox notifications, support public/private replies, and retain threads for 30 days (`PT720H`) | Asker identity hidden from wall owners & feed responses |
| **AI Moderation & Companion** | Execute `ContentSafetyFilter` + Groq LPU moderation, `/ai/enhance` safe reframing, `/vibes/check` screening, and `/chat` responses | Fails safe without letting abusive text bypass persistence |
| **Reputation & Ban Engine** | Initialize accounts at `100` pts, award `+5` pts per positive interaction, deduct `-25` pts on `422` violations, and trigger auto-bans below `0` | Only `ROLE_ADMIN` can unban or manually adjust points |
| **Admin, Reports & Telemetry** | Review abuse reports, persist 7-day runtime logs (`P7D` TTL), ingest client errors, and run live Groq API health/latency pings | Strictly locked to `hasRole("ADMIN")` |

### Backend Boundaries & Non-Goals

- **No Plaintext Confession Persistence**: Confession and comment text is never written unencrypted to MongoDB collections.
- **No Unscreened User-Generated Writes**: Confessions, comments, polls, and Q&A inputs/replies cannot reach repositories if flagged unsafe (`422 Unprocessable Entity`).
- **No Public Identity Correlation on Q&A**: `/qa` public and `/qa/wall/{targetUserId}` DTOs omit asker identifiers.

---

## Engineering Impact (XYZ Summary)

All engineering metrics follow the **X-Y-Z format** (*Accomplished [X] as measured by [Y], by doing [Z]*) using estimated operational benchmarks aligned with system architecture:

- **API Latency Reduction**: Reduced API response latency by an estimated **50%** by caching frequently accessed public feed endpoints (`confession-feed`) in **Redis** (`12h` TTL) with Jackson JSON serialization.
- **Database Query Offloading**: Reduced primary MongoDB Atlas queries by an estimated **60%** by serving repeat read traffic from **Redis** alongside targeted `@CacheEvict` cache invalidation on writes.
- **Automated Moderation Offloading**: Reduced manual moderation workload by an estimated **60%** by deploying a dual-layer **LLM moderation pipeline** (`ContentSafetyFilter` + **Groq LPU** semantic checks) and proactive **AI Polish** safe reframing (`/api/v3/ai/enhance`).
- **Session & Route Security**: Secured user and administrator accounts by implementing **JWT refresh-token rotation**, role-based access control (`ROLE_USER` / `ROLE_ADMIN`), Firebase Google OAuth validation, and Spring Security filter chains.
- **Automated Service Verification**: Tested **10 core service classes** (`AdminServiceTest`, `ConfessionServiceTest`, `FeedBackServiceTest`, `FeedServiceTest`, `NotificationServiceTest`, `PollServiceTest`, `QuestionServiceTest`, `RegistrationServiceTest`, `ReportServiceTest`, `UsersServiceTest`) using **JUnit 5** and **Mockito**, complemented by centralized exception handling and AOP logging.

### Estimated Backend Efficiency Snapshot

| Metric | Mechanism | Estimated Impact |
|---|---|---|
| **Endpoint Response Latency** | Redis `confession-feed` in-memory cache | **~50% reduction** on cached read endpoints |
| **Database Read Queries** | Redis read-through cache + `@CacheEvict` | **~60% reduction** in MongoDB read calls |
| **Moderator Workload** | `ContentSafetyFilter` + Groq LPU (`422` + `-25` pts) | **~60% reduction** in manual review load |
| **At-Rest Data Window** | `AES-256-GCM` + `@Indexed(expireAfter = "PT12H")` | **Automatic 12-hour purge** |
| **Unit Test Coverage** | JUnit 5 + Mockito service test suites | **10 service classes** verified |

---

## Market Comparison & Technical Example

### Example: Preventing Policy Violations & Database Pollution
- **Standard Anonymous APIs (NGL / Saraha Clones)**: Accept unvalidated text directly into persistent SQL/NoSQL storage using brittle blocklists; obfuscated insults bypass filtering and remain stored permanently in plaintext.
- **VibeWall Spring Boot API**:
  1. Clients optionally call `POST /api/v3/ai/enhance` (`AI Polish`) to detect `unsafeInput` and convert hostile wording into constructive, policy-compliant alternatives.
  2. Write endpoints (`POST /users/confession`, `/users/feedback/{confessionId}`, `/polls`, `/qa/ask`) pass payloads through `ContentSafetyFilter` and Groq LPU; violations immediately return `422 Unprocessable Entity`, deduct `-25` reputation points via `ReputationServiceImpl` (auto-banning below `0`), log telemetry, and prevent persistence.

### Backend Architecture Comparison Matrix

| Capability | VibeWall Spring Boot API | Standard Anonymous SaaS API | Generic Forum CRUD API |
|---|---|---|---|
| **Caching Layer** | Redis (`~50%` faster reads / `~60%` fewer DB calls) | Direct DB reads on refresh | Optional query caching |
| **At-Rest Payload Security** | `AES-256-GCM` + SHA-256 IV derivation | Plaintext / default disk crypto | Plaintext columns |
| **Retention Governance** | Native MongoDB TTL (`12h` / `7d` / `30d`) | Retained indefinitely | Retained indefinitely |
| **Moderation Pipeline** | Deterministic filter + Groq LPU (`422` + `-25` pts) | Basic keyword list | Post-hoc user flags |
| **Q&A Asker Anonymity** | Masked from recipients and public feeds | Often leaked via "paid hints" | User IDs exposed |
| **Poll Vote Atomicity** | Atomic MongoDB `$addToSet` / `$inc` | Prone to race duplicates | Basic join-table checks |
| **Deployment & Docs** | Multi-stage `Dockerfile`, Compose, OpenAPI 3 | Closed SaaS | Varies |

---

## Technology Stack

| Layer | Technology |
|---|---|
| **Language & Runtime** | Java 17 LTS |
| **Framework** | Spring Boot 3.5.6 (`Web`, `Security`, `AOP`, `Cache`, `Validation`) |
| **Database** | MongoDB Atlas (TTL indexes, atomic updates) |
| **Cache** | Redis (`GenericJackson2JsonRedisSerializer`, 12h TTL) |
| **Authentication & RBAC** | Spring Security 6, JJWT (`0.11.5`), BCrypt, Firebase Auth |
| **Encryption** | `AES/GCM/NoPadding` (256-bit) with deterministic SHA-256 IV derivation |
| **AI Integration** | Groq LPU (`qwen/qwen3.8-27b`, `openai/gpt-oss-120b`, `openai/gpt-oss-20b`) |
| **Testing & API Docs** | JUnit 5, Mockito, SpringDoc OpenAPI 3 (`/api/v3/swagger-ui.html`) |
| **Containerization** | Maven 3.8+ (`./mvnw`), Docker, Docker Compose |

---

## Quick Start & Local Setup

### 1. Configure Environment Variables

```bash
cp .env.example .env
```

| Variable | Description | Example / Generator |
|---|---|---|
| `GROQ_APIKEY` | Groq API Key (`gsk_...`) | [console.groq.com/keys](https://console.groq.com/keys) |
| `GROQ_MODEL` | Primary LLM for AI Polish & VibeBot | `openai/gpt-oss-120b` |
| `GROQ_SAFEGUARD_MODEL` | Primary safeguard classifier model | `qwen/qwen3.8-27b` |
| `ENCRYPTION_KEY` | Base64-encoded 32-byte AES-256 key | `openssl rand -base64 32` |
| `JWT_SECRET` | Base64-encoded 48-byte JWT signing key | `openssl rand -base64 48` |
| `SPRING_DATA_MONGODB_URI` | MongoDB Atlas connection URI | `mongodb+srv://user:pass@cluster.mongodb.net/vibewall` |
| `SPRING_DATA_REDIS_URL` | Redis connection URL | `redis://default:pass@host:6379` |
| `ALLOWED_ORIGINS` | Allowed CORS frontend origins | `http://localhost:5173,https://vibewall.me` |
| `SERVER_PORT` | HTTP server port *(default `8080`)* | `8080` |

### 2. Run Locally with Maven

```bash
# macOS / Linux
./mvnw clean spring-boot:run

# Windows
.\mvnw.cmd clean spring-boot:run
```

### 3. Run Service Unit Tests

```bash
./mvnw test
```

### 4. Run with Docker Compose

```bash
docker-compose up --build -d
```

- **Base URL**: `http://localhost:8080/api/v3`
- **Swagger UI**: `http://localhost:8080/api/v3/swagger-ui.html`
- **OpenAPI Spec**: `http://localhost:8080/api/v3/api-docs`

---

## REST API Reference (`/api/v3`)

All endpoints share the Spring Boot context path `/api/v3`. Authenticated routes require `Authorization: Bearer <accessToken>`.

### Authentication (`/auth`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Register user account (initializes at 100 reputation points) |
| `POST` | `/auth/login` | Public | Authenticate credentials and receive JWT access + refresh tokens |
| `POST` | `/auth/google` | Public | Authenticate via Firebase Google ID token |
| `POST` | `/auth/refresh` | Public | Rotate refresh token and issue new access token |
| `POST` | `/auth/logout` | Public | Revoke active refresh session |

### Live Wall, AI, Vibes & System (`/feed`, `/ai`, `/vibes`, `/chat`, `/stats`, `/support`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/feed/` | Public (Redis Cached) | Retrieve cached public confessions feed |
| `POST` | `/ai/enhance` | Public | **AI Polish** grammar refinement and safe non-insulting reframing |
| `POST` | `/vibes/check` | Public | **Vibe Check** emotional tone and safety pre-screener |
| `GET` | `/vibes/daily` | Public | Retrieve daily wellness affirmation |
| `GET` | `/vibes/random` | Public | Retrieve random inspiration affirmation |
| `POST` | `/chat` | Public | Interact with the **VibeBot** empathetic companion |
| `GET` | `/stats/summary` | Public | Retrieve platform summary metrics |
| `GET` | `/support/helplines` | Public | Retrieve verified 24/7 crisis support helplines |
| `GET` | `/health` | Public | Service health check |

### Confessions, Comments & Reactions (`/users/confession`, `/users/feedback`, `/feed/reactions`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/users/confession` | `USER` (JWT) | Submit encrypted confession (AI moderated, `-25` pts on violation, 12h TTL) |
| `PUT` | `/users/confession/{id}` | `USER` (Owner) | Update own confession within 12-hour window |
| `DELETE` | `/users/confession/{id}` | `USER` (Owner) | Delete own confession and evict Redis cache |
| `POST` | `/users/feedback/{confessionId}` | `USER` (JWT) | Post encrypted comment or `@mention` reply (AI moderated) |
| `POST` | `/users/feedback/{confessionId}/{feedbackId}/like` | `USER` (JWT) | Toggle comment like (`+5` pts to author) |
| `PUT` | `/users/feedback/{confessionId}/{feedbackId}` | `USER` (Owner) | Edit own comment |
| `DELETE` | `/users/feedback/{confessionId}/{feedbackId}` | `USER` (Owner) | Delete own comment |
| `GET` | `/feed/reactions/{confessionId}` | Public | Fetch reaction counts for a confession |
| `POST` | `/feed/reactions/{confessionId}/{type}` | `USER` (JWT) | Toggle emoji reaction (`+5` pts to author) |

### Opinion Polls (`/polls`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/polls` | Public | List active polls with vote counts and percentages |
| `GET` | `/polls/{id}` | Public | Retrieve single poll details |
| `POST` | `/polls` | `USER` (JWT) | Create poll with `2–6` options (AI moderated, 7-day TTL) |
| `POST` | `/polls/{id}/vote` | `USER` (JWT) | Cast atomic single-vote ballot |
| `DELETE` | `/polls/{id}` | `USER` (Owner / Admin) | Delete poll (owner or administrator only) |

### Anonymous Q&A (`/qa`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/qa` | Public | Fetch public community Q&A threads |
| `POST` | `/qa/ask` | Public / Anon | Ask a 100%-masked anonymous community question |
| `POST` | `/qa/ask/{targetUserId}` | Public / Anon | Send a 100%-masked question to a user's wall |
| `GET` | `/qa/wall/{targetUserId}` | Public | Fetch answered public questions on a user's wall |
| `GET` | `/qa/inbox` | `USER` (JWT) | Retrieve personal Q&A inbox |
| `GET` | `/qa/my-asked` | `USER` (JWT) | List questions asked by current user |
| `GET` | `/qa/pending-count` | `USER` (JWT) | Retrieve unanswered inbox question count |
| `POST` | `/qa/{questionId}/reply` | `USER` (Owner) | Reply publicly or privately to an inbox question (AI moderated) |
| `DELETE` | `/qa/{questionId}` | `USER` (Asker / Owner) | Delete own asked question or wall-received question |

### User Profile, Notifications & Reports (`/users`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/users/me` | `USER` (JWT) | Fetch profile, live reputation points, ban state, and role |
| `PUT` | `/users/me` | `USER` (JWT) | Update username or password |
| `DELETE` | `/users/me` | `USER` (JWT) | Permanently delete user account |
| `GET` | `/users/notifications` | `USER` (JWT) | Retrieve in-app notifications (7-day TTL) |
| `GET` | `/users/notifications/unread-count` | `USER` (JWT) | Retrieve unread notification badge count |
| `PATCH` | `/users/notifications/{id}/read` | `USER` (JWT) | Mark notification as read |
| `PATCH` | `/users/notifications/read-all` | `USER` (JWT) | Mark all notifications as read |
| `DELETE` | `/users/notifications/{id}` | `USER` (JWT) | Delete single notification |
| `DELETE` | `/users/notifications` | `USER` (JWT) | Clear all notifications |
| `GET` / `POST` / `PUT` / `DELETE` | `/users/report/` | `USER` (JWT) | Manage abuse reports |

### Admin & Telemetry (`/admin`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/admin` | `ADMIN` | List all users, roles, reputation scores, and ban status |
| `POST` | `/admin` | `ADMIN` | Create a new administrator account |
| `PUT` / `DELETE` | `/admin/me` | `ADMIN` | Update or delete own administrator account |
| `POST` | `/admin/users/{userId}/unban` | `ADMIN` | Unban user and restore reputation points |
| `POST` | `/admin/users/{userId}/ban` | `ADMIN` | Ban user with moderation reason |
| `PUT` | `/admin/users/{userId}/points` | `ADMIN` | Override user reputation points |
| `GET` / `PATCH` | `/admin/report/**` | `ADMIN` | Inspect pending/all reports and mark `Reviewed/{id}` |
| `GET` / `DELETE` | `/admin/logs` | `ADMIN` | Inspect or clear 7-day system and client error logs |
| `POST` | `/admin/logs/client` | Public | Ingest frontend runtime telemetry errors |
| `GET` | `/admin/ai-status` | `ADMIN` | Inspect active Groq model configuration and health |
| `POST` | `/admin/ai-test` | `ADMIN` | Execute live Groq API connectivity & latency ping |

---

## Author

Designed, architected, and developed by **Tornov Dutta**.

- **GitHub**: [https://github.com/TornovDutta](https://github.com/TornovDutta)
- **Live Platform**: [https://vibewall.me](https://vibewall.me)
