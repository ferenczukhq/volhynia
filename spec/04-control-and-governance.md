# 4. Control and governance

**Under your control.** Every rule that protects money is declared, enforced by the ledger and attributable to whoever set it.

---

## VOL-4.1 Balance policies

**Statement.** Each account can forbid going negative, allow a bounded overdraft, or run unrestricted with a recorded reason.

**Rules.**
1. Every account MUST have exactly one balance policy per asset: **no overdraft**, **bounded overdraft** with a stated limit, or **unbounded**.
2. The default policy for a new account MUST be no overdraft, unless a schema rule (VOL-4.4) states otherwise.
3. Setting an account to unbounded MUST require a recorded reason and actor (VOL-4.2).
4. Policies MUST be enforced at commit, as required by VOL-1.4.

**Rationale.** Customer wallets must never go negative; settlement accounts often must be allowed to. Declaring the difference makes it reviewable.

**Example.**

| Account | Policy |
|---|---|
| `@wallets:4471` | no overdraft |
| `@credit:88` | limit −500.00 |
| `@settlement` | unbounded (reason recorded) |

**Related.** VOL-1.4, VOL-4.2.

---

## VOL-4.2 Actor attribution

**Statement.** Every operation records who or what performed it.

**Rules.**
1. Every transaction and every change to configuration (policies, schemas, rules, classes) MUST record the actor that performed it.
2. An actor MUST be one of: a person, a service or a scheduled job, each with a stable identifier.
3. The ledger MUST NOT accept an operation without an authenticated actor.
4. Actor records MUST be part of the tamper-evident history (VOL-3.1).

**Rationale.** In an investigation, the first question is who did it. Anonymous changes to financial records are not acceptable to auditors or regulators.

**Example.**

| Actor type | Identifier |
|---|---|
| Operator | `ops@bank.example` |
| Service | `svc:settlement` |
| Scheduled job | `job:eod-close` |

**Related.** VOL-3.1, VOL-4.1.

---

## VOL-4.3 Metadata

**Statement.** Queryable business context travels with transactions and accounts.

**Rules.**
1. Transactions and accounts MUST accept metadata as key-value pairs.
2. Metadata on a committed transaction MUST be immutable, like the transaction itself. Metadata on an account MAY change, and every change MUST be recorded with its actor.
3. The ledger MUST support finding transactions and accounts by metadata values.
4. Metadata MUST NOT affect balances. It is context, not accounting.

**Rationale.** Support, disputes and reporting need to find a transaction by order number, merchant category or channel, without a separate index in every application.

**Example.** Transaction #5120:

| Key | Value |
|---|---|
| `order_id` | `ord-77310` |
| `mcc` | `5814` |
| `channel` | `pos` |

**Related.** VOL-4.2.

---

## VOL-4.4 Schema enforcement

**Statement.** Accounts are created only when they match a declared rule.

**Rules.**
1. A book MAY declare a schema: a set of address patterns with named segments, such as `customers:{id}:wallet:{name}`.
2. When a book has a schema, the ledger MUST reject any transaction that would create an account matching no pattern.
3. A pattern MAY set defaults for new accounts: accounting class, normal side and balance policy.
4. Schema changes MUST be versioned and attributed, and MUST NOT invalidate accounts that already exist.

**Rationale.** With implicit account creation, a typo in an address becomes a new account that silently holds money. A schema turns that typo into a rejected request.

**Example.** Rule `customers:{id}:wallet:{name}`:

| Address | Result |
|---|---|
| `customers:4471:wallet:main` | Accepted |
| `customer:4471` | Rejected |

**Related.** VOL-2.1, VOL-2.6, VOL-4.1.

---

## VOL-4.5 Books

**Statement.** Independent books share one installation, never money.

**Rules.**
1. An installation MUST support any number of books.
2. A transaction MUST belong to exactly one book, and all its postings MUST be between accounts of that book.
3. The same address in two books MUST denote two different accounts.
4. Access rights MUST be grantable per book.
5. Each book MUST have its own hash chain (VOL-3.1).

**Rationale.** A platform serving several banks, or one bank serving several programs, must keep their records apart. Separation enforced by the ledger is stronger than separation by convention.

**Example.**

| Book · account | Balance |
|---|---|
| `book:bank-a` · `@cash:main` | 4,000.00 |
| `book:bank-b` · `@cash:main` | 9,250.00 |

**Related.** VOL-3.1, VOL-4.2.
