# Tomato Live

Order dispatch and live tracking backend. Node.js, Express, PostgreSQL, Redis. API docs at `/docs`.

## Run
    docker compose up --build          # http://localhost:3000/docs
    npm test                           # needs a running server with EVAL_MODE=true
    npm run simulate                   # 200 orders, 100 moving riders

## Architecture
    HTTP API ──> PostgreSQL (orders, offers, payments: source of truth)
       │  └────> Redis GEO (rider locations) and pub/sub
       └─ enqueue ──> Redis delayed queue ──> dispatch worker ──> offers
    SSE gateway <── Redis pub/sub <── status changes and location pings

One deployable; modules are in `src/`.

## Flow
1. Customer creates an order (`PLACED`, payment `PENDING`).
2. Signed webhook marks it `PAID`. Only then can the restaurant set `ACCEPTED`.
3. Restaurant sets `READY`, which queues dispatch.
4. The worker offers it to the nearest online rider with free capacity (30 s).
5. Rider accepts, then sets `PICKED_UP` and `DELIVERED`.

Cancellation: customer while `PLACED`; restaurant while `PLACED`/`ACCEPTED`; admin up to `READY`.

## Tracking (SSE)
`GET /api/orders/:id/track` with a Bearer header or `?token=`. Events: `snapshot` (on connect), `status`,
`location` (rider position and `eta_seconds`). A `: ping` comment is sent every 15 s.
ETA is straight-line distance × 1.3 at 20 km/h, plus estimated preparation time before pickup.

## No double assignment
- Dispatch and accept run in Postgres transactions that lock the order row, then the rider row.
- A partial unique index allows only one `PENDING`/`ACCEPTED` offer per order.
- Capacity is counted under the rider lock; pending offers reserve a slot.
- The queue claims jobs atomically (Lua), and dispatch is safe to run twice.

## Late accept
Accept compares `expires_at` with the database clock under a lock. A late call gets `409 OFFER_EXPIRED`
and the order is queued for the next rider. A sweeper also expires unanswered offers.

## Location scaling
A ping is `GEOADD` + `ZADD` in Redis, with no Postgres write. 1,000 riders at one ping per 5 s is about
200 pings/s. To grow: add app instances (state is in Redis/Postgres), then split GEO keys by city or zone.
Riders silent for 60 s are excluded from search and swept out.

## Payments
HMAC-SHA256 over `t.rawBody`, constant-time compare, 5 minute window, amount check.
Event ids are stored; a replay returns `200 {"duplicate":true}` and changes nothing.

## AI support
`POST /api/support/ask` `{question, order_id?}`. With `ANTHROPIC_API_KEY`, the model reads order data through
tool calls, and replies that claim a state the order is not in are discarded. Without a key, or on failure,
a template built from the same data is returned (`source` says which). Admins: `GET /api/support/delays`.

## Bonus
Batching (riders already collecting from the same restaurant for a nearby drop are preferred) and
Redis-backed rate limiting. Waiting orders are dispatched oldest first. Surge pricing is not implemented.

## Configuration
`DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `WEBHOOK_SECRET`, `EVAL_MODE`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`,
`ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`, `OFFER_TTL_SECONDS`, `DISPATCH_RADIUS_KM`.

## Deploy (Render)
New → Blueprint → select this repository. `render.yaml` creates the app, Postgres and Redis.
Free instances sleep when idle, so open `/health` before testing.
