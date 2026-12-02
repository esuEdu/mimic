# Wallet service

The wallet service keeps track of **how much money is where**. It owns the ledger, the accounts and the holds on them, and it's the only service that can write money movements.

> **Status:** skeleton. Right now the service is an HTTP server with a health check and graceful shutdown. The sections marked *(planned)* describe the design it's being built towards, following the [rules of money](rules.md) and the [rules of microservices](microservices.md).

## Responsibilities

| Responsible for                                                    | Not responsible for                                       |
|--------------------------------------------------------------------|-----------------------------------------------------------|
| Accounts and their balances                                        | Why money moves (that's the caller's job, e.g. transfer)  |
| Recording every movement as balanced ledger entries               | Who the user is (auth)                                    |
| Holds: reserving funds before they're captured or released         | Orchestrating multi-step flows (transfer runs the saga)   |
| Enforcing the money rules: no overspending, no duplicate requests  | Telling users or merchants what happened (notification, webhooks) |

## Running locally

```sh
go run ./cmd/wallet
```

```sh
curl -i localhost:8081/healthz
# HTTP/1.1 200 OK
# Content-Type: application/json
#
# {"status":"ok"}
```

Stop it with `Ctrl+C` (or `SIGTERM`) to see the graceful shutdown in the logs.

The local infrastructure (`docker compose up -d`) starts PostgreSQL, Redis and NATS. The wallet doesn't use any of them yet.

## How it works today

Everything lives in [`cmd/wallet/main.go`](../cmd/wallet/main.go).

| Setting                | Value  | Why                                                                 |
|------------------------|--------|---------------------------------------------------------------------|
| Listen address         | `:8081`| Hardcoded for now; will move to config (episode 04).                 |
| `ReadHeaderTimeout`    | `5s`   | Stops slow clients from holding connections open (Slowloris).        |
| Shutdown timeout       | `10s`  | Upper bound for in-flight requests to finish before the process exits. |
| Logger                 | `slog` text handler to stdout | Structured logs; switches to JSON with config later. |

### Endpoints

| Method | Path       | Response                  |
|--------|------------|---------------------------|
| `GET`  | `/healthz` | `200 {"status":"ok"}`     |

### Graceful shutdown

1. `signal.NotifyContext` cancels a context on `SIGINT` or `SIGTERM`.
2. `srv.Shutdown` stops accepting new connections and waits for in-flight requests to finish.
3. If they don't finish within 10s, the shutdown gives up and the process exits.

- ✅ A rolling deploy sends `SIGTERM`; requests already being served still get their response.
- ❌ Calling `os.Exit` on the signal instead: in-flight requests are cut off mid-response.

## Data model *(planned)*

Wallet owns these tables in its own schema, accessed only through its own Postgres role ([microservices #2](microservices.md#2-each-service-owns-its-data)). The ledger tables (`accounts`, `transactions`, `entries`) are described column by column in [Ledger](ledger.md).

| Table          | Holds                                                                 | Rule |
|----------------|-----------------------------------------------------------------------|------|
| `accounts`     | One row per account: ID, owner, currency                              | Row is locked before any movement ([money #4](rules.md#4-concurrent-requests-cant-overspend)) |
| `transactions` | One row per money movement                                            | Its entries must sum to zero ([money #2](rules.md#2-money-is-never-created-or-destroyed)) |
| `entries`      | Append-only debits and credits, in cents, with a currency             | Never updated or deleted; balance = `SUM(amount)` |
| `holds`        | Funds reserved for an in-progress transfer, later captured or released | Count against the available balance |
| `idempotency`  | Idempotency key, request hash, stored response                        | Written in the same transaction as the entries ([money #3](rules.md#3-every-request-can-arrive-twice)) |
| `outbox`       | Events waiting to be published to NATS                                | Written in the same transaction as the entries ([money #5](rules.md#5-a-crash-can-happen-between-any-two-lines)) |

## API *(planned)*

Coarse, use-case RPCs over gRPC; the API gateway exposes them as HTTP/JSON. Every call that moves money takes an **idempotency key**.

| RPC          | Does                                                     |
|--------------|----------------------------------------------------------|
| `CreateAccount` | Opens an account in a currency                        |
| `GetBalance` | Returns the balance derived from the account's entries   |
| `Credit` / `Debit` | Records a balanced movement                        |
| `Hold`       | Reserves funds; fails with `FailedPrecondition` if there aren't enough |
| `CaptureHold` / `ReleaseHold` | Completes or cancels a hold                 |

Wallet decides whether a movement is allowed. Callers ask; they don't check balances themselves ([microservices #4](microservices.md#business-rules-live-in-the-service-that-owns-the-data)).

## Events *(planned)*

Published through the outbox to NATS JetStream. Wallet only publishes; it never calls other services.

- `wallet.account.created`
- `wallet.transaction.recorded`
- `wallet.hold.created`, `wallet.hold.captured`, `wallet.hold.released`

## Open questions

- **Health checks:** the service exposes `/healthz`, but the [rules of microservices](microservices.md#health-checks-tell-kubernetes-the-truth) call for separate `/livez` (process only) and `/readyz` (process + database). Split them once wallet talks to PostgreSQL.
- **Shutdown and readiness:** on `SIGTERM`, `/readyz` should start failing before `Shutdown` is called, so Kubernetes stops routing new traffic first.
