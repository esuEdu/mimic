# Rules of money

## 1. Money is an integer

Store amounts as **cents in an `int64`**, together with a **currency code** (ISO 4217, e.g. `BRL`, `USD`). **Never use a float.**

```go
type Money struct {
    Amount   int64  // minor units (cents): 1050 = 10.50
    Currency string // ISO 4217 code, e.g. "BRL"
}
```

- ✅ `{Amount: 1050, Currency: "BRL"}` → R$ 10,50
- ❌ `10.50` as `float64`: floats can't represent most decimal values exactly (`0.1 + 0.2 != 0.3`), so rounding errors build up.

## 2. Money is never created or destroyed

Record **every movement twice**, as a debit on one account and a matching credit on another (double-entry). The entries of each transaction **must sum to zero**.

**Balances are derived, never overwritten.** An account's balance is the sum of its entries. Never store a balance and update it in place.

```go
type Entry struct {
    TransactionID string
    AccountID     string
    Amount        int64  // + credit, - debit (cents)
    Currency      string
}
```

Example: Alice pays Bob R$ 10,50.

| Transaction | Account | Amount |
|-------------|---------|-------:|
| tx_1        | alice   |  -1050 |
| tx_1        | bob     |  +1050 |
|             | **sum** |  **0** |

- ✅ `balance(bob) = SUM(amount) WHERE account = 'bob'`
- ❌ `UPDATE accounts SET balance = balance + 1050 WHERE id = 'bob'`: there's no history, no audit trail, and money can appear or vanish without anyone noticing.

## 3. Every request can arrive twice

Networks fail and clients retry, so every request that moves money must carry an **idempotency key**. A retry **replays the stored response**. It never runs the payment again.

```go
type IdempotencyRecord struct {
    Key         string // sent by the client, e.g. a UUID in the Idempotency-Key header
    RequestHash string // hash of the request body, to detect key reuse with a different payload
    Response    []byte // the stored response, returned as-is on retries
    CreatedAt   time.Time
}
```

Flow:

1. The request arrives with `Idempotency-Key: 7f3a…`.
2. **Key not seen before:** process the payment, then store the key and response in the **same transaction** as the ledger entries.
3. **Key already seen, same payload:** return the stored response and don't touch the ledger.
4. **Key already seen, different payload:** reject the request (e.g. `422`).

- ✅ Client times out, retries with the same key, and gets the original `201 Created`. Bob is paid once.
- ❌ No key: the retry creates a second transaction and Bob is paid twice.

## 4. Concurrent requests can't overspend

Two requests can read the same balance at the same moment, both see enough funds, and both spend them. Before checking a balance and writing entries, **lock the account rows**, and **always lock them in the same order** (e.g. by account ID) so two transfers can't deadlock.

```go
// Lock in a deterministic order to avoid deadlocks.
ids := []string{from, to}
sort.Strings(ids)

tx.Exec(`SELECT id FROM accounts WHERE id = ANY($1) ORDER BY id FOR UPDATE`, ids)

// Only now: check the balance, then insert the ledger entries.
```

- ✅ Alice has R$ 10,00 and two R$ 10,00 payments arrive at once. The second one waits for the lock, sees R$ 0,00, and is rejected.
- ❌ No lock: both read R$ 10,00, both succeed, and Alice ends at -R$ 10,00.
- ❌ Lock in request order: A→B locks `A` then `B` while B→A locks `B` then `A`, and the two transactions deadlock.

## 5. A crash can happen between any two lines

Assume the process can die after any statement. Every multi-step flow must be able to **resume** from where it stopped without losing or duplicating money.

- **Sagas that resume:** model multi-step flows as a saga with a persisted state (`pending → debited → sent → completed`). On restart, pick up unfinished sagas and continue from their last saved step. Every step must be safe to run again (see [rule 3](#3-every-request-can-arrive-twice)).
- **Transactional outbox:** never write to the database and then publish an event in a separate step. Write the event to an `outbox` table **in the same transaction** as the ledger entries, and have a separate worker publish it.
- **Idempotent consumers:** the outbox worker may publish an event more than once, so consumers must remember the event IDs they've already processed and ignore duplicates.

```go
type OutboxEvent struct {
    ID          string // unique; consumers use it to drop duplicates
    Type        string // e.g. "payment.completed"
    Payload     []byte
    CreatedAt   time.Time
    PublishedAt *time.Time // nil until the worker publishes it
}
```

- ✅ Ledger entries and the outbox row are committed together. If the process crashes, the worker publishes the event after restart.
- ❌ Commit the payment, then call `queue.Publish(...)`. If the process crashes in between, the money moved but nobody is ever notified.
