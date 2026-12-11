# 0. Conventions

## 0.1 Keywords

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** in this specification are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in capitals.

## 0.2 Identifiers

Each primitive has an identifier of the form `VOL-c.n`, where `c` is the chapter and `n` the primitive within it. Identifiers are stable: a primitive that is withdrawn keeps its number, and the number is not reused.

## 0.3 Structure of a primitive

Every primitive is written in the same order:

1. **Statement.** One sentence that states the guarantee.
2. **Rules.** The normative requirements an implementation must meet.
3. **Rationale.** Why the guarantee belongs in the ledger rather than in applications.
4. **Example.** An illustrative case. Figures are invented.
5. **Related.** Other primitives it depends on or interacts with.

## 0.4 Core terms

- **Account.** A named container of balances, addressed as described in `VOL-2.1`.
- **Asset.** A currency or unit, written with its precision, such as `USD/2` (two decimal places) or `JPY/0`.
- **Posting.** One movement of an amount of one asset from a source account to a destination account.
- **Transaction.** A set of one or more postings recorded together as a unit.
- **Book.** An isolated set of accounts and transactions within one installation (`VOL-4.5`).
- **Commit.** The moment a transaction becomes part of the ledger. A transaction that has not committed has no effect.

Notation: account addresses are written with a leading `@`, such as `@customers:4471`. Amounts in examples are shown in major units for readability; they are stored as integers (`VOL-2.5`).

## 0.5 Out of scope for this version

This version specifies guarantees only. It does not define interfaces, wire formats, storage layouts or performance targets. Those will be specified separately, and must not weaken any guarantee stated here.
