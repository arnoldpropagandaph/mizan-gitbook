# Architecture Overview

MIZAN Core uses a three-layer architecture designed for regulatory compliance, operational efficiency, and governed AI operations.

---

## Design Principles

### 1. Regulator-Ready by Design

Every architectural decision considers regulatory approval. HITL governance, immutable audit trails, and configurable oversight are not add-ons—they're foundational.

### 2. Dependencies Flow Upward

Each layer depends only on the layers below it. If Layer 3 fails, Layer 1 and 2 continue operating.

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 3: INTERFACE                                         │
│  Multi-channel delivery (Mobile, WhatsApp, Voice, Branch)   │
│  If fails: Agents continue via API, no user interface       │
├─────────────────────────────────────────────────────────────┤
│  LAYER 2: AGENT INTELLIGENCE                                │
│  Governed operations with HITL oversight                    │
│  If fails: Banking continues via direct API/manual          │
├─────────────────────────────────────────────────────────────┤
│  LAYER 1: FOUNDATION                                        │
│  Sukuk-native primitives, audit trail, core banking         │
│  If fails: Banking stops (hardened infrastructure)          │
└─────────────────────────────────────────────────────────────┘
```

### 3. Sukuk-Native, Not Bolt-On

Conventional banking cores assume loans are the primary instrument. We assume sukuk (asset-backed, profit-sharing instruments) are primary.

This isn't a configuration difference. It's a foundational architectural decision that affects:
- Ledger structure (profit-sharing accounts, not interest-bearing)
- Calculation engine (mudarabah ratios, not APR)
- Compliance validation (Shariah pre-validation, not post-audit)
- Product definition (sukuk lifecycle, not loan amortization)

### 4. Agent-First with Human Governance

Agents handle routine operations. Humans govern material decisions. Every financial action has a clear accountability point—either automated within defined parameters, or escalated to human approval.

### 5. Auditable by Default

Every action is logged with full context. Hedera provides immutable audit trail. LNC compression (USPTO #12513012) makes this economically viable at scale.

---

## Layer 1: Foundation

**Purpose:** Reliable, auditable, compliant banking operations.

**Components:**
- [Sukuk Engine](layer-1/sukuk-engine.md) — Native issuance, lifecycle, profit distribution
- [MCP Services](layer-1/mcp-services.md) — Rust-based tools with type safety and audit logging
- [Database & Blockchain](layer-1/database-blockchain.md) — PostgreSQL for operations, Hedera for immutability
- [LNC Compression](layer-1/lnc-compression.md) — 87.5% blockchain storage reduction

**Technology:** Rust, PostgreSQL, Hedera Hashgraph

**Regulatory benefit:** Proven technology stack that BSP auditors understand. Immutable audit trail exceeds current requirements.

---

## Layer 2: Agent Intelligence

**Purpose:** Governed AI operations with configurable human oversight.

**Components:**
- [Agent Professionals](layer-2/agent-professionals.md) — Six specialists with defined authorities
- [HITL Governance](layer-2/hitl-governance.md) — Configurable escalation thresholds
- [MCP Tool Calling](layer-2/mcp-tools.md) — Constrained, auditable operations
- [Multi-Agent Coordination](layer-2/multi-agent.md) — Handoffs for complex workflows

**Technology:** Claude (Anthropic), MCP protocol, authority matrix

**Regulatory benefit:** Clear human accountability for all financial decisions. Agents cannot exceed defined authority levels.

### HITL Authority Matrix

| Transaction Type | Agent Authority | Human Oversight |
|-----------------|-----------------|-----------------|
| Balance inquiry | Full autonomy | Logged only |
| Transfer <₱10,000 | Execute with logging | Async review |
| Transfer >₱10,000 | Prepare transaction | Human approval required |
| Loan application | Gather information | Human decision |
| Sukuk issuance | Assist documentation | Multiple human approvals |

Thresholds are configurable per institution and adjustable as regulators gain confidence.

---

## Layer 3: Interface

**Purpose:** Render agent interactions across multiple channels.

**Components:**
- [Generative UI](layer-3/generative-ui.md) — Svelte components from JSON schemas
- [Multi-Channel Delivery](layer-3/multi-channel.md) — Mobile, WhatsApp, Voice, SMS, Branch

**Technology:** Svelte, Capacitor, WhatsApp Business API, IVR

**Regulatory benefit:** Same compliance controls regardless of channel. Unified audit trail.

---

## Cross-Cutting Concerns

These span all three layers:

- [Security Architecture](cross-cutting/security.md) — AuthN, AuthZ, encryption, fraud detection
- [Compliance Framework](cross-cutting/compliance.md) — BSP sandbox, Shariah board, AML/KYC
- [MRV Integration](cross-cutting/mrv-integration.md) — Satellite verification for BCB

---

## Technology Stack Summary

| Component | Technology | Rationale |
|-----------|------------|-----------|
| Core MCP Services | **Rust** | Memory safety at trust boundaries |
| Blockchain Connector | **Rust** | Byte-level optimization for LNC |
| Supporting Services | **Go** | Simpler for I/O-bound services |
| Data Pipeline | **Python** | pandas/numpy for MRV analytics |
| Frontend | **Svelte** | Compile-time optimized, small bundles |
| Database | **PostgreSQL** | Proven, ACID compliant, auditor-familiar |
| Blockchain | **Hedera + LNC** | Immutable audit, 87.5% cost reduction |
| AI | **Anthropic Claude** | Safety-focused, enterprise-ready |

---

## Data Flow Example: Governed Loan Application

**Scenario:** Farmer requests expansion loan via Maria agent.

```
1. FARMER: "Maria, I want to expand my rice farm"
   └─→ Layer 2: Maria receives via WhatsApp (Layer 3)

2. MARIA: Retrieves customer context, farm history
   └─→ Layer 2 → Layer 1: MCP calls (logged, authorized)

3. MARIA: Validates against Shariah rules
   └─→ Layer 2 → Layer 1: Shariah Compliance service

4. MARIA: Calculates financing scenarios
   └─→ Layer 2: Internal reasoning, constrained by authority

5. MARIA: Prepares proposal (CANNOT approve—exceeds authority)
   └─→ Layer 2: Escalates to human (HITL Level 3)

6. HUMAN REVIEWER: Reviews Maria's recommendation
   └─→ Reviews context, approves/modifies/rejects

7. MARIA: Communicates decision to farmer
   └─→ Layer 3: WhatsApp message with details

8. IF APPROVED: Transaction executes
   └─→ Layer 1: Ledger, Sukuk services (immutable record)

9. AUDIT: Complete trail on Hedera
   └─→ Layer 1: LNC-compressed, tamper-proof
```

**Key insight:** Maria assists but cannot approve. Human accountability is clear.

---

## Service Architecture

### Core Banking Services (11 total)

**Core Banking:**
1. Account Management Service
2. Transaction Processing Service
3. Ledger Service
4. Authentication & Authorization Service

**Islamic Compliance:**
5. Shariah Compliance Service (pre-validation)
6. Profit Distribution Service

**Sukuk Engine:**
7. Sukuk Issuance & Lifecycle Service
8. Asset Registry Service

**Supporting:**
9. Notification Service
10. Reporting & Analytics Service
11. Blockchain Connector Service (LNC-enabled)

### MCP Server Layer

Each service exposed through Model Context Protocol:
- Standardized tool definitions
- Type-safe parameters
- Authorization enforcement per agent
- Comprehensive audit logging
- Transaction limits enforced at protocol level

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLOUD (GCP/AWS)                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   K8s       │  │  PostgreSQL │  │   Hedera    │         │
│  │   Cluster   │  │   (Cloud)   │  │  (Mainnet)  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
                            │
                   ┌────────┴────────┐
                   │                 │
          ┌────────▼────────┐ ┌──────▼───────┐
          │  Regional Edge  │ │  Regional    │
          │  (Philippines)  │ │  (Indonesia) │
          │  Offline-sync   │ │  Offline     │
          └─────────────────┘ └──────────────┘
```

**Edge nodes** enable offline operation. Transactions sync when connectivity returns. All syncs logged to Hedera.

---

## Further Reading

- [Layer 1: Foundation](layer-1/README.md)
- [Layer 2: Agent Intelligence](layer-2/README.md)
- [Layer 3: Interface](layer-3/README.md)
- [Regulatory Compliance](../regulators/README.md)
- [API Reference](../api/README.md)
