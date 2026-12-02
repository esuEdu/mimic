# Rules of microservices

Mimic is split into services (gateway, auth, wallet, transfer, notification, webhooks) for four reasons. If a change breaks one of these, it's a design problem, not a detail.

1. [Each service deploys and scales on its own](#1-each-service-deploys-and-scales-on-its-own)
2. [Each service owns its data](#2-each-service-owns-its-data)
3. [Failures stay contained](#3-failures-stay-contained)
4. [Boundaries are clear](#4-boundaries-are-clear)

## 1. Each service deploys and scales on its own

A service ships **without waiting for, or redeploying, any other service**. It has its own binary, its own image, its own release and its own replica count.

```
services/
  wallet/
    cmd/wallet/main.go   // one binary per service
    Dockerfile           // one image per service
    migrations/          // only this service's schema
    chart/               // one Helm release per service
```

### Contracts change without breaking callers

Callers and callees are deployed at different times, so for a while **old and new versions run side by side**. Every change to a gRPC contract or an event must work with both.

- Add fields, never rename or reuse field numbers. Mark removed fields as `reserved`.
- New fields must be optional: an old client won't send them, an old server will ignore them.
- Breaking change? Add a new RPC or a new event type (`transfer.completed.v2`), move callers over, then delete the old one.

```proto
message TransferRequest {
  reserved 4;            // was `string note`, removed
  string from_account = 1;
  string to_account   = 2;
  int64  amount       = 3;
  string currency     = 5; // added later; old clients don't send it
}
```

- ✅ Wallet adds a field. Transfer keeps running the old client and keeps working. It upgrades whenever it's ready.
- ❌ Wallet renames `amount` to `amount_cents` with a new number. Transfer is still on the old version, sends `0`, and every transfer fails until both are redeployed together.

### Database migrations are expand/contract

The code and the schema are deployed separately too, so a migration must work with **the current and the next version of the code**.

1. **Expand:** add the new column/table (nullable or with a default). Deploy.
2. **Migrate:** deploy code that writes both and reads the new one. Backfill.
3. **Contract:** once nothing uses the old column, drop it in a later release.

- ❌ Rename a column in the same release that changes the code: the pods still running the old version crash during the rollout.

### Services are stateless, so they scale horizontally

Scale each service by **its own load**, not the system's. Wallet is hit on every payment, while reconciliation runs once a night: they shouldn't have the same replica count.

- No state in memory that must survive a restart or be shared between replicas. It goes in PostgreSQL, Redis or NATS.
- Any replica can handle any request. No sticky sessions.
- Background jobs that must run **once** (outbox publisher, reconciliation) use **leader election** or `SELECT ... FOR UPDATE SKIP LOCKED`, so adding replicas doesn't run them twice.

```go
// Each replica grabs a different batch: safe to run on N pods.
rows, err := tx.Query(ctx, `
    SELECT id, type, payload FROM outbox
    WHERE published_at IS NULL
    ORDER BY created_at
    LIMIT 100
    FOR UPDATE SKIP LOCKED`)
```

- ✅ Black Friday: scale `wallet` and `transfer` to 10 replicas, leave `notification` at 2.
- ❌ An in-memory rate limiter: with 3 replicas every user gets 3× the limit.

## 2. Each service owns its data

Every service has **its own database** (or at least its own schema and database role). **No other service reads or writes it.** The only way in is the service's API or its events.

| Service      | Owns                                         | Others get it via                 |
|--------------|----------------------------------------------|-----------------------------------|
| auth         | users, password hashes, refresh tokens       | gRPC `ValidateToken`, JWT claims  |
| wallet       | accounts, ledger entries, holds, idempotency | gRPC `Debit`/`Credit`/`Hold`, events |
| transfer     | sagas and their state                        | gRPC `GetTransfer`, events        |
| notification | delivery attempts, templates, DLQ            | nothing (it only consumes events) |
| webhooks     | endpoints, secrets, delivery attempts        | gRPC to manage endpoints          |

Enforce it with credentials, not good intentions: each service connects with **its own Postgres role** that has no grants on other services' schemas.

```sql
CREATE ROLE transfer_svc LOGIN;
GRANT USAGE ON SCHEMA transfer TO transfer_svc;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA transfer TO transfer_svc;
-- No grants on schema `wallet`: transfer cannot touch the ledger directly.
```

- ✅ Transfer needs a balance, so it calls `wallet.GetBalance`. Wallet can change how it stores balances and nobody else notices.
- ❌ Transfer runs `SELECT SUM(amount) FROM wallet.entries`. Now wallet can't change its schema without breaking transfer, and the two can no longer be deployed apart ([rule 1](#1-each-service-deploys-and-scales-on-its-own)).
- ❌ Transfer writes ledger entries itself "because it's faster". The ledger's invariants ([rules of money](rules.md)) are now enforced in two places, and only one of them is tested.

### No cross-service transactions

There is no `BEGIN ... COMMIT` that spans two services. A flow that touches several services is a **saga**: a sequence of local transactions, each with a compensating step.

```
transfer saga:  hold funds (wallet) → credit target (wallet) → capture hold (wallet) → completed
                       │ fails                │ fails
                       ▼                      ▼
                 mark failed           release hold (compensation)
```

### Copies of other services' data are read-only caches

If a service needs another's data often, it can keep a **local copy built from events** (e.g. notification keeps a user's email from `user.created` / `user.email_changed`). That copy:

- is never written to directly, only updated from events;
- may be slightly stale, and the code must accept that;
- is never the source of truth for decisions about money.

## 3. Failures stay contained

Any service will be slow or down at some point. That must degrade **one feature**, not take down the system.

### Every call has a deadline

Never make a network call without a timeout. Pass the request's `context.Context` through, so when the client gives up, every downstream call stops too.

```go
ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
defer cancel()

resp, err := walletClient.Hold(ctx, req)
if status.Code(err) == codes.DeadlineExceeded {
    // wallet is slow: fail this request, don't pile up goroutines waiting on it
}
```

- ❌ No deadline: wallet hangs, every gateway goroutine blocks on it, the gateway runs out of memory, and auth (which was fine) goes down with it.

### Retry only what's safe, and back off

- Retry only **idempotent** calls, or calls that carry an **idempotency key** ([rules of money #3](rules.md#3-every-request-can-arrive-twice)).
- Use **exponential backoff with jitter** and a **max attempts** limit, so a struggling service isn't hit harder by every client at once.
- Retry only transient errors (`Unavailable`, `DeadlineExceeded`, `ResourceExhausted`), never `InvalidArgument` or `FailedPrecondition`.

### Stop calling a service that's down

Wrap outbound calls in a **circuit breaker**. After enough failures it **fails fast** for a while instead of waiting on timeouts, then lets a few requests through to check whether the service has recovered.

```
closed ──(too many failures)──▶ open ──(cooldown)──▶ half-open ──(probe ok)──▶ closed
                                  ▲                      │
                                  └─────(probe fails)────┘
```

### Prefer events over calls for anything that can wait

If the caller doesn't need the answer **right now**, publish an event through the outbox instead of calling the other service synchronously. The publisher stays up even when the consumer is down; NATS JetStream holds the messages until it comes back.

- ✅ Transfer completes and writes `transfer.completed` to its outbox. Notification is down for 10 minutes, then catches up. Nobody's payment failed.
- ❌ Transfer calls `notification.Send` inline. Notification is down, so every transfer fails, for an email.

### Poison messages go to a dead-letter queue

A consumer retries a failing message a limited number of times, then moves it to a **DLQ** and carries on. One bad message must never block the queue behind it.

### Isolate resources (bulkheads)

- Separate connection pools and goroutine limits per downstream, so a slow webhook receiver can't use up the connections wallet needs.
- Each service has its own CPU/memory **requests and limits** in Kubernetes, so one leaking service can't starve its neighbours.
- Webhook deliveries to customer URLs run in their own worker pool with tight timeouts: those endpoints are outside our control.

### Health checks tell Kubernetes the truth

| Probe       | Answers                         | Checks                                             |
|-------------|---------------------------------|----------------------------------------------------|
| `/livez`    | Is the process stuck?           | Only the process itself. **Never** a dependency.   |
| `/readyz`   | Can it serve traffic right now? | Its own database, and anything it can't work without |

- ✅ Wallet's database is unreachable: wallet's `/readyz` fails, Kubernetes stops routing to it, and the pods aren't restarted for nothing.
- ❌ Wallet's `/livez` checks the database: a DB blip makes Kubernetes restart every wallet pod at once.
- ❌ Gateway's `/readyz` checks every downstream service: notification goes down, and the whole API is taken out of the load balancer.

### Shut down gracefully

On `SIGTERM`: stop accepting new requests, fail `/readyz`, finish the in-flight ones (with a deadline), flush the outbox batch, close connections, then exit. A rolling deploy should never drop a request or leave a half-written transaction.

## 4. Boundaries are clear

Each service owns **one business capability**, and the only way to use it is through its **published contract**: its gRPC API and the events it emits. If you can't say in one sentence what a service is responsible for, the boundary is wrong.

| Service      | Responsible for                                   | Not responsible for                      |
|--------------|---------------------------------------------------|------------------------------------------|
| gateway      | HTTP/JSON, authn check, rate limits, routing      | Any business rule                        |
| auth         | Who you are: credentials, tokens                  | What you're allowed to do with money     |
| wallet       | How much money is where: the ledger, holds        | Why money moves (that's the caller's job) |
| transfer     | Moving money between accounts as a saga           | Storing balances                         |
| notification | Telling users something happened                  | Deciding whether it happened             |
| webhooks     | Telling merchants' systems something happened     | Deciding whether it happened             |

### The contract is the boundary

Contracts live in one place, are versioned, and are the **only** thing services share about each other.

```
proto/
  wallet/v1/wallet.proto      // gRPC API
  wallet/v1/events.proto      // events wallet publishes
  transfer/v1/transfer.proto
```

- Code generated from `proto/` is the only cross-service import allowed.
- Never import another service's `internal/` packages, domain types or `sqlc` models.
- Shared libraries (`pkg/`) are for **infrastructure only**: logging, tracing, config, gRPC interceptors, the `Money` type. Never business logic.

- ✅ Transfer imports `walletv1.WalletClient` and calls `Hold`.
- ❌ Transfer imports `wallet/internal/ledger` to reuse its validation. Now a wallet refactor breaks transfer's build, and the two can't be deployed apart ([rule 1](#1-each-service-deploys-and-scales-on-its-own)).
- ❌ A shared `pkg/payments` with rules used by three services. A change to it is a change to all three, so you have a distributed monolith.

### Business rules live in the service that owns the data

The service that owns the data enforces the rules about it. Callers ask; they don't decide.

- ✅ Transfer calls `wallet.Hold(amount)`; wallet checks the balance and returns `FailedPrecondition: insufficient funds`.
- ❌ Transfer calls `GetBalance`, checks `balance >= amount` itself, then calls `Debit`. The check and the write are no longer atomic, and two transfers can both pass it ([rules of money #4](rules.md#4-concurrent-requests-cant-overspend)).
- ❌ The gateway validates "max transfer is R$ 5.000,00". The rule is bypassed by anything that calls transfer over gRPC directly.

### Dependencies point one way

Draw who calls whom. The graph must have **no cycles**.

```
gateway ──▶ auth
gateway ──▶ transfer ──▶ wallet
                 │          │
                 └──events──┴──▶ notification, webhooks
```

- Wallet never calls transfer. If wallet needs to react to something transfer does, it consumes an event.
- Notification and webhooks only **consume** events. Nothing calls them synchronously ([rule 3](#3-failures-stay-contained)).
- ❌ Wallet calls transfer to look up a saga, and transfer calls wallet to hold funds. Neither can start, deploy or fail on its own any more.

### Coarse APIs, not chatty ones

Design RPCs around **use cases**, not around tables. One user action should be a few calls, not dozens.

- ✅ `wallet.Hold(account, amount, idempotency_key)`: one call, one local transaction.
- ❌ `GetAccount`, `GetBalance`, `LockAccount`, `InsertEntry`, `UnlockAccount`: the caller orchestrates wallet's internals over the network, and every step is a new way to fail halfway.

### When a boundary feels wrong

Signs a boundary is in the wrong place:

- Two services always have to be deployed together.
- A feature needs changes in three services every time.
- A service calls another one several times to serve a single request.
- Two services need to share a database transaction.

The fix is usually to **move the responsibility** (or merge the two services), not to add more calls between them.
