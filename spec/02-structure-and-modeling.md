# 2. Structure and modeling

**Any chart of accounts.** The ledger can model the accounts of any institution, without asking applications to encode structure in names they parse themselves.

---

## VOL-2.1 Hierarchical accounts

**Statement.** Structured addresses describe the whole chart of accounts.

**Rules.**
1. Every account MUST have an address made of one or more segments separated by `:`, such as `@customers:4471:wallet:main`.
2. Segments MUST be limited to a declared character set, and an address MUST be unique within a book.
3. Accounts MUST be creatable implicitly by their first use, subject to schema enforcement (VOL-4.4).
4. The address MUST be stable: renaming an account MUST NOT alter the history recorded under it.

**Rationale.** Institutions organize money by customer, product, partner and purpose. Addresses that carry this structure let the ledger answer questions about groups of accounts directly.

**Example.**

| Address under `@customers:4471` | Balance |
|---|---|
| `…:wallet:main` | 310.00 |
| `…:wallet:savings` | 120.00 |
| `…:wallet:cashback` | 8.40 |

**Related.** VOL-2.2, VOL-4.4.

---

## VOL-2.2 Aggregation

**Statement.** Balances roll up under any part of an address.

**Rules.**
1. The ledger MUST return the aggregate balance of all accounts matching an address pattern, where `*` matches exactly one segment.
2. An aggregate MUST be computed per asset; balances in different assets MUST NOT be summed.
3. An aggregate read MUST satisfy VOL-1.5: it reflects one consistent moment for every account it covers.

**Rationale.** Treasury, reconciliation and regulatory reports ask about groups: all customer wallets, all funds at one bank. Galicia reads these aggregates directly.

**Example.** `@customers:*:wallet:main`, USD:

| Account | Balance |
|---|---|
| `customers:4471` | 310.00 |
| `customers:5102` | 95.25 |
| `customers:6630` | 1,204.75 |
| **Aggregate** | **1,610.00** |

**Related.** VOL-2.1, VOL-1.5.

---

## VOL-2.3 Multi-asset accounts

**Statement.** One account holds a separate balance for each currency or unit.

**Rules.**
1. An account MUST be able to hold balances in any number of assets.
2. Each asset's balance MUST be kept and reported separately.
3. The ledger MUST NOT convert between assets implicitly. An exchange MUST be recorded as postings in each asset, typically through a designated conversion account.

**Rationale.** Settlement and treasury accounts routinely hold several currencies. Separate accounts per currency multiply the chart of accounts without adding information.

**Example.**

| `@treasury:settlement` | Balance |
|---|---|
| USD/2 | 12,500.00 |
| BRL/2 | 3,200.00 |
| MXN/2 | 900.00 |

**Related.** VOL-2.5, VOL-1.1.

---

## VOL-2.4 Balances and volumes

**Statement.** Total credits and debits are kept alongside every balance.

**Rules.**
1. For every account and asset, the ledger MUST maintain the cumulative total of credits and the cumulative total of debits.
2. The balance MUST always equal credits minus debits, or debits minus credits for accounts whose normal side is debit (VOL-2.6).
3. Volumes MUST be readable as of any past moment, as balances are (VOL-3.3).

**Rationale.** A balance alone hides activity. Volumes let analysts and auditors see turnover, and they make an independent check of the balance possible.

**Example.**

| `@merchants:cafe` · USD | Amount |
|---|---|
| Credits | 2,000.00 |
| Debits | 1,250.00 |
| Balance | 750.00 |

**Related.** VOL-2.6, VOL-3.3.

---

## VOL-2.5 Exact integers

**Statement.** Amounts are integers in the smallest unit, never floating point.

**Rules.**
1. Every amount MUST be stored and computed as an integer count of the asset's smallest unit.
2. Every asset MUST declare its precision (the number of decimal places of its major unit), and the precision MUST NOT change once the asset has been used.
3. Floating-point arithmetic MUST NOT be used anywhere in the computation of balances, aggregates or volumes.
4. The integer range MUST be large enough that no realistic balance or volume overflows. Overflow MUST be detected and the transaction rejected.

**Rationale.** Binary floating point cannot represent most decimal amounts exactly. Rounding errors in money accumulate and become reconciliation breaks.

**Example.**

| Stored | Shown |
|---|---|
| `4999` · USD/2 | 49.99 USD |
| `123456` · BRL/2 | 1,234.56 BRL |
| `7` · JPY/0 | 7 JPY |

**Related.** VOL-1.1, VOL-2.3.

---

## VOL-2.6 Accounting classes

**Statement.** Every account has a class and a normal balance.

**Rules.**
1. Every account MUST carry one accounting class: asset, liability, equity, revenue or expense.
2. Every account MUST carry a normal side, debit or credit, consistent with its class unless explicitly overridden with a recorded reason.
3. Class and normal side MAY be inherited from a schema rule (VOL-4.4).
4. Changing an account's class MUST be recorded with its actor and reason (VOL-4.2), and MUST NOT alter past entries.

**Rationale.** A product ledger feeds the general ledger. Classes assigned at the source make that mapping a lookup rather than a monthly interpretation exercise.

**Example.**

| Account | Class · normal side |
|---|---|
| `@cash:partner` | asset · debit |
| `@customer_funds` | liability · credit |
| `@fees:revenue` | revenue · credit |

**Related.** VOL-2.4, VOL-4.4.
