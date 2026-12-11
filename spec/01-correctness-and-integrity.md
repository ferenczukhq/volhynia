# 1. Correctness and integrity

**Always balanced.** The ledger never records a state in which money appears or disappears, and it keeps that property under retries, failures and heavy parallel traffic.

---

## VOL-1.1 Double-entry

**Statement.** Every transaction nets to zero in each asset, or it is not recorded.

**Rules.**
1. For every transaction and every asset it touches, the sum of amounts debited MUST equal the sum of amounts credited.
2. A transaction that does not net to zero in every asset MUST be rejected as a whole, before commit.
3. A posting MUST name exactly one source account, one destination account, one asset and one positive amount.
4. The ledger MUST NOT offer any operation that changes a balance outside a transaction.

**Rationale.** If any path can change a balance without an equal and opposite entry, the ledger can no longer prove where money is. The rule must live in the ledger, where no application can bypass it.

**Example.**

| Transaction · USD · card purchase | Amount |
|---|---|
| `@customers:4471` | −50.00 |
| `@merchants:cafe` | +50.00 |
| **Sum** | **0.00** |

**Related.** VOL-1.2, VOL-2.5.

---

## VOL-1.2 Atomic transactions

**Statement.** A transaction with many postings lands whole, or not at all.

**Rules.**
1. All postings of a transaction MUST commit together, or none of them MUST commit.
2. After a failure at any point, the ledger MUST be in a state where either every posting of the transaction is visible or none is.
3. A transaction MUST be able to carry postings in more than one asset, with VOL-1.1 applied to each asset separately.

**Rationale.** A sale that pays a merchant, an interchange fee and a network fee is one economic event. Recording only part of it creates balances that match no real event.

**Example.** One sale of 50.00 USD with three recipients:

| Posting | Amount |
|---|---|
| → `@merchants:cafe` | 48.50 |
| → `@fees:interchange` | 1.10 |
| → `@fees:network` | 0.40 |

Either all three postings commit, or none does.

**Related.** VOL-1.1, VOL-1.3.

---

## VOL-1.3 Idempotency

**Statement.** A retried request with the same key is recorded only once.

**Rules.**
1. A client MUST be able to attach an idempotency key to any request that creates a transaction.
2. When a request arrives with a key already used in the same book, the ledger MUST NOT create a new transaction. It MUST return the transaction created by the first request.
3. If the retried request differs in content from the original, the ledger MUST reject it and report the conflict, rather than returning the original silently.
4. Keys MUST remain effective for a retention period declared by the installation, and the period MUST be at least as long as any client retry window it supports.

**Rationale.** Networks time out after the work is done. Without idempotency, a retry after a timeout charges the customer twice.

**Example.**

| Key `auth:88213` | Result |
|---|---|
| First call | creates tx 5120 |
| Retry after timeout | returns tx 5120 |
| Transactions recorded | 1 |

**Related.** VOL-1.2, VOL-4.2.

---

## VOL-1.4 Safe concurrency

**Statement.** Balance rules hold at commit time, under heavy parallel traffic.

**Rules.**
1. Every balance policy (VOL-4.1) MUST be evaluated against the balance as it will stand at commit, not as it stood when the request was read.
2. Two transactions that together would break a policy MUST NOT both commit, regardless of their timing.
3. The ledger MUST reject, not delay indefinitely, a transaction that cannot commit without breaking a policy.

**Rationale.** Check-then-write logic in applications fails under concurrency: two requests read the same available balance and both succeed. Only the ledger sees every commit in order.

**Example.** An account with 60.00 available and a never-negative policy receives two simultaneous withdrawals:

| Request | Result |
|---|---|
| A · 40.00 | Committed |
| B · 40.00 | Rejected |
| Balance | 20.00 |

**Related.** VOL-4.1, VOL-1.5.

---

## VOL-1.5 Consistent reads

**Statement.** A balance read includes every transaction already confirmed.

**Rules.**
1. Once the ledger has confirmed a transaction to a client, every later balance read that covers its accounts MUST include it.
2. A read MUST reflect a single consistent moment: it MUST NOT include part of a transaction.
3. If an installation offers reads that may lag (for example, from replicas), those reads MUST be labeled as such and MUST NOT be the default.

**Rationale.** A customer who has just paid and then sees the old balance will pay again. Balance checks in other systems depend on the same guarantee.

**Example.**

| Read after write | Amount |
|---|---|
| Balance before | 60.00 |
| Confirmed debit | −15.00 |
| Balance read | 45.00 |

**Related.** VOL-1.2, VOL-3.3.

---

## VOL-1.6 Funds provenance

**Statement.** Units in a pooled account keep the source they came from.

**Rules.**
1. An account MAY be declared as tracking provenance. In such an account, every unit credited MUST carry the identifier of its source.
2. Debits from a provenance-tracking account MUST state, or let a declared rule determine, which sources the units are taken from.
3. The ledger MUST be able to report, for any provenance-tracking account and any moment, the balance held for each source.
4. The sum of balances by source MUST always equal the account balance.

**Rationale.** In bank-fintech arrangements, customer money pooled in one account is held at several partner banks. When a bank fails or a dispute arises, the institution must show how much belongs to each source without reconstructing it from logs.

**Example.**

| `@customer_funds` · USD | Amount |
|---|---|
| from `partner:alpha` | 700.00 |
| from `partner:beta` | 300.00 |
| **Account balance** | **1,000.00** |

**Related.** VOL-2.4, VOL-3.3.
