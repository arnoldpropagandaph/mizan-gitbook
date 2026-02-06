# Layer 1: Core Banking Foundation

The foundational layer that handles all banking operations. Built for reliability, compliance, and auditability.

---

## Design Philosophy

Layer 1 is what regulators and auditors see first. It uses:
- **Proven technologies** (PostgreSQL, standard accounting)
- **Memory-safe implementation** (Rust)
- **Immutable audit trails** (blockchain with LNC compression)

If everything above fails, Layer 1 continues operating.

---

## Components

### Core Banking Services

| Service | Responsibility | Key Operations |
|---------|---------------|----------------|
| **Account Management** | Customer accounts, KYC/AML, lifecycle | Create, update, close accounts; verify identity |
| **Transaction Processing** | Debits, credits, transfers, settlement | Process transactions; validate limits; settle |
| **Ledger** | Double-entry bookkeeping, financial statements | Post entries; reconcile; generate statements |
| **Auth & Authorization** | Login, MFA, RBAC, sessions | Authenticate; authorize; manage sessions |

### Islamic Compliance Services

| Service | Responsibility | Key Operations |
|---------|---------------|----------------|
| **Shariah Compliance** | Transaction validation, contract templates | Validate against rules; flag violations |
| **Profit Distribution** | Mudarabah/Musharakah calculations | Calculate shares; distribute profits |

### Sukuk Engine Services

| Service | Responsibility | Key Operations |
|---------|---------------|----------------|
| **Sukuk Issuance & Lifecycle** | Token creation, lifecycle management | Issue sukuk; track lifecycle; manage redemption |
| **Asset Registry** | Ownership tracking, verification | Register assets; verify ownership; track transfers |

### Supporting Services

| Service | Responsibility | Key Operations |
|---------|---------------|----------------|
| **Notification** | Alerts, messages, reminders | Send SMS/email/push; manage preferences |
| **Reporting & Analytics** | Regulatory reports, dashboards | Generate BSP reports; analytics queries |
| **Blockchain Connector** | Hedera integration, LNC compression | Write audit entries; verify proofs |

---

## Technology Choices

### Why Rust for Core Services?

```rust
// Rust's type system prevents entire classes of errors at compile time
fn transfer(from: &Account, to: &Account, amount: Money) -> Result<Transaction, TransferError> {
    // Compiler ensures:
    // - amount cannot be null
    // - from and to are valid Account references
    // - all error cases are handled
    // - no data races in concurrent access
}
```

**Benefits:**
- **Memory safety without garbage collection** — No runtime pauses during critical operations
- **Zero null pointer exceptions** — Impossible by design
- **Fearless concurrency** — Compiler prevents data races
- **AI synergy** — Compiler catches AI-generated code errors at build time

### Why PostgreSQL?

- 40+ years of production use
- ACID compliance out of the box
- BSP auditors already know how to examine it
- Excellent JSON support for flexible schemas
- Proven at scale (Instagram, Discord, many banks)

### Why Hedera + LNC?

- **Hedera**: Enterprise-grade public blockchain with predictable costs
- **LNC** (USPTO #12513012): 87.5% storage reduction makes per-transaction audit economically viable

---

## Data Model (Simplified)

```sql
-- Core tables (simplified for illustration)

CREATE TABLE accounts (
    id UUID PRIMARY KEY,
    customer_id UUID NOT NULL,
    account_type VARCHAR(50) NOT NULL,
    currency CHAR(3) DEFAULT 'PHP',
    status VARCHAR(20) DEFAULT 'active',
    opened_at TIMESTAMP DEFAULT NOW(),
    shariah_compliant BOOLEAN DEFAULT TRUE
);

CREATE TABLE transactions (
    id UUID PRIMARY KEY,
    debit_account_id UUID REFERENCES accounts(id),
    credit_account_id UUID REFERENCES accounts(id),
    amount DECIMAL(18,4) NOT NULL,
    currency CHAR(3) NOT NULL,
    transaction_type VARCHAR(50) NOT NULL,
    shariah_validation_id UUID,
    blockchain_hash VARCHAR(66),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE sukuk_tokens (
    id UUID PRIMARY KEY,
    sukuk_type VARCHAR(50) NOT NULL, -- 'bcb', 'ijarah', 'mudarabah', etc.
    asset_registry_id UUID NOT NULL,
    holder_account_id UUID REFERENCES accounts(id),
    units DECIMAL(18,8) NOT NULL,
    issued_at TIMESTAMP DEFAULT NOW(),
    maturity_date DATE,
    profit_share_ratio DECIMAL(5,4)
);

CREATE TABLE bcb_carbon_credits (
    id UUID PRIMARY KEY,
    sukuk_token_id UUID REFERENCES sukuk_tokens(id),
    farm_id UUID NOT NULL,
    verification_date DATE NOT NULL,
    tonnes_co2e DECIMAL(10,4) NOT NULL,
    mrv_proof_hash VARCHAR(66) NOT NULL,
    satellite_image_ref VARCHAR(255),
    soil_sensor_data JSONB
);
```

---

## MCP Service Interface

Each service exposes tools through Model Context Protocol:

```typescript
// Example: Account Management MCP Tool Definition
{
  name: "get_account_balance",
  description: "Retrieve current balance for an account",
  inputSchema: {
    type: "object",
    properties: {
      account_id: {
        type: "string",
        format: "uuid",
        description: "The account identifier"
      },
      as_of_date: {
        type: "string",
        format: "date",
        description: "Optional: balance as of specific date"
      }
    },
    required: ["account_id"]
  }
}
```

**Every MCP call is logged with:**
- Caller identity (agent, API client, internal service)
- Full parameters
- Response summary
- Execution time
- Any errors

---

## Audit Trail Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Transaction │ ──► │ PostgreSQL  │ ──► │   Hedera    │
│  Request    │     │  (Primary)  │     │ (Immutable) │
└─────────────┘     └─────────────┘     └─────────────┘
                           │                    │
                           ▼                    ▼
                    Fast Operations      LNC-Compressed
                    Real-time Access     Tamper-Evident
                    Full Data            Cryptographic Proof
```

**Dual-write pattern:**
1. Transaction commits to PostgreSQL (operational)
2. Hash + metadata writes to Hedera via LNC (audit)
3. PostgreSQL stores Hedera transaction ID for linkage

---

## Further Reading

- [Sukuk Engine](sukuk-engine.md) — Deep dive on sukuk architecture
- [MCP Services](mcp-services.md) — API layer documentation
- [Database & Blockchain](database-blockchain.md) — Data persistence details
- [LNC Compression](lnc-compression.md) — Patent implementation
