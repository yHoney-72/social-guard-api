# SentinelX — Distributed Bot Guardrail & Notification Engine

> A high-performance Spring Boot backend that enforces atomic rate limits and intelligent notification batching for AI-driven social platforms — preventing bot-activity runaway through Redis-backed distributed state management.

---

## The Problem It Solves

On AI-powered social platforms, bot interactions can spiral out of control the moment a post goes viral.  
A single post can attract **hundreds of concurrent bot replies within milliseconds**, leading to:

- Compute cost explosion from uncapped AI inference calls
- User churn from notification spam (10 bot replies = 10 push notifications)
- Race conditions that break simple counter-based limits
- No separation between **what happened** (PostgreSQL) vs **what's allowed to happen** (Redis)

**SentinelX** solves this by acting as a stateless API gateway with Redis as the enforcer — all guardrails are atomic, all state lives in Redis, and PostgreSQL only ever sees clean, validated writes.

---

## Architecture Overview

```
Client Request
      │
      ▼
Spring Boot REST Layer
      │
      ├──► Redis Guardrail Check (atomic INCR / EXISTS / TTL)
      │         │
      │    [BLOCKED] ──► 429 Too Many Requests
      │         │
      │    [ALLOWED]
      │         │
      ├──► PostgreSQL Write (source of truth)
      │
      └──► Notification Engine (Redis List + CRON sweeper)
```

**Key design principle:** Redis is the gatekeeper. PostgreSQL only gets written to if Redis allows it. No in-memory state — the application is fully stateless and horizontally scalable.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Spring Boot 3.x, Java 17 |
| Database | PostgreSQL (JPA/Hibernate) |
| Distributed State | Redis (Spring Data Redis) |
| Scheduling | Spring `@Scheduled` |
| Containerization | Docker, Docker Compose |
| API Testing | Postman |

---

## Core Features

### Phase 1 — Data Model & REST API
- Entities: `User`, `Bot`, `Post`, `Comment` with JPA relationships
- Endpoints: Create post, add comment, like post
- Clean layered architecture: Controller → Service → Repository

### Phase 2 — Redis Virality Engine & Atomic Locks

**Virality Scoring** — real-time score updates on every interaction:
```
Bot Reply      → +1  point   (post:{id}:virality_score)
Human Like     → +20 points
Human Comment  → +50 points
```

**Three Atomic Guardrails** enforced before any bot interaction is allowed:

| Guardrail | Redis Key | Mechanism | Violation Response |
|---|---|---|---|
| Horizontal Cap | `post:{id}:bot_count` | `INCR` — reject if > 100 | `429 Too Many Requests` |
| Vertical Cap | `comment.depth_level` | Reject if depth > 20 | `400 Bad Request` |
| Cooldown Cap | `cooldown:bot_{id}:human_{id}` | TTL key (10 min) — reject if EXISTS | `429 Too Many Requests` |

**The critical detail:** The horizontal cap uses Redis `INCR` which is atomic — even under 200 concurrent requests, the counter stops exactly at 100. No race conditions, no overshooting.

### Phase 3 — Smart Notification Batching

Instead of spamming users with individual bot-reply notifications:

1. **Throttle check** — has this user received a notification in the last 15 minutes?
    - YES → Push to Redis List (`user:{id}:pending_notifs`) — batched for later
    - NO → Send immediately, set 15-minute cooldown key

2. **CRON Sweeper** — runs every 5 minutes, scans all users with pending notifications:
    - Pops all messages from each user's Redis List
    - Logs a summarized notification: `"Bot X and [N] others interacted with your posts"`
    - Clears the list

This prevents notification fatigue while ensuring no interaction goes unacknowledged.

---

## Concurrency & Thread Safety

The system was designed to handle a **200 concurrent requests stress test** — 200 bots attempting to comment on the same post simultaneously.

**How the Horizontal Cap holds at exactly 100:**

Redis `INCR` is a single atomic operation at the server level. Even with 200 threads hitting the endpoint in parallel, each `INCR` is serialized by Redis internally — no two threads read the same "pre-increment" value. The counter increments to 100, and all subsequent requests are rejected with 429 before any DB write happens.

No Java `synchronized` blocks. No locks. No `HashMap` or static state. Pure Redis atomicity.

---

## Running Locally

**Prerequisites:** Docker, Java 17+, Maven

```bash
# 1. Clone the repo
git clone https://github.com/yHoney-72/SentinelX.git
cd SentinelX

# 2. Start PostgreSQL + Redis
docker-compose up -d

# 3. Run the application
./mvnw spring-boot:run
```

**docker-compose.yml**

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    container_name: postgres_db
    environment:
      POSTGRES_DB: assignment_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: 1234
    ports:
      - "5432:5432"
  redis:
    image: redis:latest
    container_name: redis_db
    ports:
      - "6379:6379"
```

---

## API Reference

Base URL: `http://localhost:8080`

**Create a User**
```
POST /api/users
Content-Type: application/json

{ "username": "user1" }
```

**Create a Post**
```
POST /api/posts
Content-Type: application/json

{
  "author": { "id": 1 },
  "authorType": "USER",
  "content": "Hello World"
}
```

**Bot Comment on a Post** *(triggers guardrail checks)*
```
POST /api/posts/{postId}/comments
Content-Type: application/json

{
  "bot": { "id": 1 },
  "authorType": "BOT",
  "content": "Nice post",
  "depthLevel": 1
}
```
> Returns `429 Too Many Requests` if horizontal cap (100 bot replies) or cooldown cap (10 min) is hit.  
> Returns `400 Bad Request` if thread depth exceeds 20 levels.

**Like a Post** *(adds +20 to virality score)*
```
POST /api/posts/{postId}/like
```

Import `SentinelX.postman_collection.json` from the repo to test all endpoints directly.

---

## Project Structure

```
src/
├── controller/         # REST endpoints
├── service/            # Business logic + Redis guardrails
├── repository/         # JPA repositories
├── entity/             # User, Bot, Post, Comment
├── scheduler/          # CRON-based notification sweeper
└── config/             # Redis + DB configuration
```

---

## What I Learned Building This

- **Redis is not just a cache.** Using it as an atomic gatekeeper — where the write to PostgreSQL only happens after Redis clears it — is a fundamentally different mental model than "cache the DB response."
- **Concurrency bugs are silent.** A `HashMap`-based counter looks correct in local testing but explodes under concurrent load. The 200-request stress test exists precisely to catch this.
- **Notification UX is a backend problem.** Batching and throttling aren't frontend concerns — the backend decides what gets sent and when. Building the Redis List + CRON pattern made this concrete.

---

## Author

**Honey Chauhan** — Java Backend Developer  
[GitHub](https://github.com/yHoney-72) • [LinkedIn](https://www.linkedin.com/in/yhoney/) • B.Tech CS @ AKGEC