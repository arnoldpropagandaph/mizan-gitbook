# Audit Trail & Immutability

Every transaction in MIZAN Core creates a cryptographically verifiable audit trail.

---

## Dual-Write Architecture

```
Transaction Request
        │
        ▼
┌───────────────────┐
│    PostgreSQL     │ ◄── Fast operations, full data
│    (Primary)      │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Hedera + LNC     │ ◄── Immutable proof, compressed
│  (Audit Trail)    │
└───────────────────┘
```

**Every transaction is written to both systems:**
- PostgreSQL for operational banking (queries, reports, real-time access)
- Hedera blockchain for immutable audit (tamper-evident, cryptographic proof)

---

## LNC Compression

USPTO Patent #12513012 enables **87.5% storage cost reduction** for blockchain audit trails.

| Without LNC | With LNC |
|-------------|----------|
| Full transaction data on-chain | Hash + metadata on-chain |
| Expensive at scale | Economically viable |
| Limited to sampling | Every transaction recorded |

---

## Verification Process

Any auditor can verify any transaction:

1. **Provide transaction ID** from PostgreSQL
2. **Retrieve blockchain hash** and Hedera transaction ID
3. **Query Hedera** for on-chain record
4. **Compute hash** of PostgreSQL data
5. **Compare hashes** — must match exactly

If they don't match, the PostgreSQL data has been tampered with.

---

## What's Recorded

For each transaction:
- Transaction ID and timestamp
- Account IDs involved
- Amount and currency
- Transaction type
- Shariah validation result
- Agent involvement (if any)
- Human approval (if required)

---

## Retention

- PostgreSQL: 10+ years (configurable)
- Hedera: Permanent (public ledger)

---

[Back to Regulators Overview](README.md)
