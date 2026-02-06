# Technology Stack

Why we chose each technology for MIZAN Core.

---

## Design Principle

> **We chose technologies that get better as AI improves, not technologies with the biggest hiring pool.**

With agentic coding, the compiler is your quality gate. Rust's strictness catches what AI gets wrong. AI handles the verbosity that makes Rust tedious for humans.

---

## Core Services: Rust

**Why Rust over Node.js or Python?**

| Concern | Node.js | Python | Rust |
|---------|---------|--------|------|
| Memory Safety | Runtime errors | Runtime errors | Compile-time guaranteed |
| Null Handling | Undefined/null bugs | None bugs | Option type enforced |
| Concurrency | Callback complexity | GIL limitations | Fearless concurrency |
| Performance | JIT, variable | Slow for compute | Near-C performance |
| AI Coding | Easy, error-prone | Easy, error-prone | Harder, compiler validates |

**For trust boundaries (account, transaction, ledger), we need:**
- Zero null pointer exceptions
- Memory safety without GC pauses
- Compile-time verification of AI-generated code

**Agentic coding acceleration:** 2-3x (lower than simpler languages, but compiler catches errors)

---

## Supporting Services: Go

**Why Go for non-critical services?**

Notification and Reporting services are I/O-bound, not compute-bound. Rust's guarantees are overkill.

Go provides:
- Simple concurrency model
- Fast compilation
- Good enough type safety
- Easier to read and review

**Agentic coding acceleration:** 4-5x

---

## Frontend: Svelte

**Why Svelte over React?**

| Concern | React | Svelte |
|---------|-------|--------|
| Bundle Size | Large runtime | No runtime (compile-time) |
| Performance | Virtual DOM overhead | Direct DOM updates |
| Boilerplate | Hooks, effects, complexity | Simple, readable |
| AI Generation | More code to generate | Cleaner component model |

**For BARMM's low bandwidth**, smaller bundles matter. Compile-time optimization produces minimal JavaScript.

---

## Data Pipeline: Python

**Why Python for MRV?**

Satellite image processing, soil sensor data, carbon calculations — the ecosystem is unmatched:
- pandas for data manipulation
- numpy for numerical computation
- rasterio for satellite imagery
- scikit-learn for ML models

AI knows Python best. Data work is exploratory. This is where Python shines.

---

## Database: PostgreSQL

**Why PostgreSQL?**

- 40+ years of production proven
- ACID compliance out of the box
- BSP auditors already know how to examine it
- Excellent JSON support for flexible schemas
- Not replacing what works

We're not using a fancy new database. We're augmenting proven infrastructure with blockchain audit.

---

## Blockchain: Hedera + LNC

**Why Hedera over Ethereum or private blockchain?**

| Option | Pros | Cons |
|--------|------|------|
| Ethereum | Established, decentralized | Expensive, variable gas costs |
| Private blockchain | Cheap, controlled | Not truly immutable, trust required |
| Hedera | Predictable costs, fast finality | Less decentralized than Ethereum |

For audit trails, we need:
- Predictable costs (budgetable)
- Fast finality (real-time verification)
- Public verifiability

**LNC Patent** (USPTO #12513012) reduces storage costs 87.5%, making per-transaction audit viable.

---

## Summary Table

| Component | Technology | Primary Benefit |
|-----------|------------|-----------------|
| Core MCP Services | Rust | Memory safety at trust boundaries |
| Blockchain Connector | Rust | Byte-level control for LNC |
| Supporting Services | Go | Simpler for I/O-bound work |
| Data Pipeline | Python | Unmatched data science ecosystem |
| Frontend | Svelte | Compile-time optimization, small bundles |
| Database | PostgreSQL | 40 years proven, auditor-friendly |
| Blockchain | Hedera | Predictable costs, fast finality |
| Compression | LNC | 87.5% cost reduction |

---

[Back to Development](README.md) | [Architecture Overview](../architecture/README.md)
