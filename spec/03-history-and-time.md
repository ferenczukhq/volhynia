# 3. History and time

**A past you can prove.** The ledger keeps a history that cannot be quietly changed, and it can answer what was true at any moment.

---

## VOL-3.1 Tamper-evident log

**Statement.** Entries are never edited, and each is linked to the one before by a hash.

**Rules.**
1. Committed transactions MUST be immutable. The ledger MUST NOT offer an operation that edits or deletes them.
2. Each committed transaction MUST include a cryptographic hash of its own content and of the previous transaction in the same book.
3. The ledger MUST provide a way to verify the chain from any point, and verification MUST detect any alteration, insertion or removal.
4. The hash algorithm MUST be named in the record, so that it can be replaced in future versions without breaking verification of past entries.

**Rationale.** Auditors and regulators need assurance that history was not rewritten. A hash chain turns that assurance from a claim into a check anyone can run.

**Example.**

| Entry | Link |
|---|---|
| #5120 | prev `1f9c…` |
| #5121 | prev `7a02…` |
| #5122 | prev `c4e8…` |

Changing #5121 changes its hash, which no longer matches the link stored in #5122.

**Related.** VOL-3.5, VOL-4.2.

---

## VOL-3.2 Two times

**Statement.** Every transaction records when it took effect and when it was booked.

**Rules.**
1. Every transaction MUST carry an **effective time** (when the economic event happened) and a **booking time** (when the ledger committed it).
2. Booking time MUST be assigned by the ledger and MUST NOT be supplied by the client.
3. Effective time MAY be earlier than booking time. Whether it may be later MUST be a declared policy of the installation.
4. A transaction MUST NOT be accepted with an effective time inside a period that has been closed, unless the installation's policy allows it and the actor is recorded.

**Rationale.** Late events are normal: a card authorization at 23:58 on March 31 may be booked at 00:03 on April 1. Reports need the event's date; audits need the booking's.

**Example.**

| One transaction | Time |
|---|---|
| Effective | Mar 31 · 23:58 |
| Booked | Apr 1 · 00:03 |

It belongs to March, and it was recorded in April.

**Related.** VOL-3.3.

---

## VOL-3.3 Point-in-time balances

**Statement.** Any balance can be rebuilt as of any past moment.

**Rules.**
1. The ledger MUST return the balance and volumes of any account or aggregate as of any past moment.
2. A point-in-time read MUST state which time it uses: effective time or booking time.
3. The same point-in-time query MUST always return the same result, except for effective-time reads that legitimately include later-booked transactions with earlier effective times; such reads MUST be able to report what changed and when.

**Rationale.** Month-end close, disputes and regulatory requests ask what a balance was, not what it is. Galicia states the moment of every read it makes.

**Example.**

| `@merchants:cafe` · USD | Balance |
|---|---|
| Mar 31 · close | 1,180.00 |
| Apr 1 · 09:00 | 1,240.50 |
| Now | 750.00 |

**Related.** VOL-3.2, VOL-2.4.

---

## VOL-3.4 Versioned posting rules

**Statement.** Rules such as fee splits are versioned, and each transaction records which one it used.

**Rules.**
1. Reusable posting rules (for example, how a sale is split among merchant, fees and network) MUST be stored with a version.
2. A new version MUST NOT alter an existing version; it MUST have its own validity period.
3. Every transaction created from a rule MUST record the rule and version it used.
4. The ledger MUST be able to list all transactions created by a given rule version.

**Rationale.** Pricing changes. When a merchant disputes a fee, the institution must show which rule applied on that date, not the rule in force today.

**Example.**

| Fee split rule | Version |
|---|---|
| Until Jun 30 | v3 |
| From Jul 1 | v4 |
| Sale on Jul 2 | used v4 |

**Related.** VOL-3.1, VOL-4.2.

---

## VOL-3.5 Reversals

**Statement.** Errors are corrected by compensating transactions, never by deletion.

**Rules.**
1. A correction MUST be recorded as a new transaction that reverses the original, in full or in part.
2. A reversal MUST reference the transaction it reverses, and the ledger MUST NOT allow the total reversed to exceed the original.
3. Both the original and the reversal MUST remain in the log and in point-in-time reads.

**Rationale.** Deleting a mistake hides it. A reversal keeps both the error and its correction visible, which is what an audit expects.

**Example.**

| Transaction | Amount |
|---|---|
| #5120 · sale | 50.00 |
| #5133 · reversal of #5120 | −50.00 |

**Related.** VOL-3.1, VOL-1.1.
