# MIZAN Core

## Agent-First Islamic Core Banking Platform

**Sukuk-Native • MCP-Compliant • Regulator-Ready**

---

## What is MIZAN Core?

MIZAN Core is a purpose-built Islamic core banking platform designed for regulatory compliance and operational efficiency. Unlike conventional banking systems with Islamic modules bolted on, MIZAN implements Islamic financial instruments as native primitives.

### Three Foundational Advantages

| Advantage | Description |
|-----------|-------------|
| **Sukuk-Native** | Islamic instruments as first-class primitives, not configurations |
| **Agent-First + HITL** | AI agents handle operations with human-in-the-loop governance |
| **Regulator-Ready** | Built for BSP sandbox approval with full audit trails |

---

## Why MIZAN?

### The Problem

Islamic finance ($4.5T AUM) runs on legacy core banking systems designed for conventional banking. This creates:

- **Compliance overhead** — Manual Shariah review workflows, custom sukuk development
- **Operational inefficiency** — Dual accounting, integration complexity
- **Regulatory risk** — Fragmented audit trails, difficult compliance demonstration
- **No AI governance** — Banks cannot deploy AI without proper HITL framework

### The Solution

MIZAN addresses these with a three-layer architecture:

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 3: INTERFACE                                         │
│  Multi-channel: Mobile, WhatsApp, Voice, SMS, Branch        │
├─────────────────────────────────────────────────────────────┤
│  LAYER 2: AGENT INTELLIGENCE                                │
│  Governed operations: MCP tools, HITL oversight, audit      │
├─────────────────────────────────────────────────────────────┤
│  LAYER 1: FOUNDATION                                        │
│  Sukuk-native: Engine, PostgreSQL, Hedera, LNC patent       │
└─────────────────────────────────────────────────────────────┘
```

---

## Human-in-the-Loop Governance

The core regulatory strategy. All agent actions subject to configurable human oversight:

| Transaction Type | Agent Authority | Human Oversight |
|-----------------|-----------------|-----------------|
| Balance inquiry | Full autonomy | Logged only |
| Transfer <₱10K | Execute + log | Async review |
| Transfer >₱10K | Prepare only | Approval required |
| Loan application | Gather info | Human decision |
| Sukuk issuance | Assist docs | Multiple approvals |

Thresholds are configurable per institution and adjustable as regulators gain confidence.

---

## Key Products

### Islamic Banking Core
- Deposits, transfers, payments
- Murabaha, Ijara, Musharakah financing
- Sukuk issuance and lifecycle management
- Shariah-compliant profit distribution

### BCB (Bioactive Carbon Bonds)
- Agent-guided farmer enrollment
- Satellite-based MRV integration
- Sukuk-structured carbon payments
- 80-85% farmer share (vs 40-60% traditional)

---

## Documentation Sections

### [For Regulators](regulators/README.md)
BSP compliance framework, HITL authority matrix, audit trail architecture, Shariah governance model.

### [For Farmers](farmers/README.md)
How to open an account, meet your banking agents, understand BCB carbon payments.

### [For Investors](investors/README.md)
Market opportunity, competitive landscape, technology differentiation, roadmap.

### [Technical Architecture](architecture/README.md)
Three-layer design, MCP services, sukuk engine, LNC compression.

### [API Reference](api/README.md)
Authentication, MCP tool definitions, webhooks and events.

### [Development](development/README.md)
Local setup, technology stack, contributing guidelines.

---

## Current Status

**Phase:** Pre-seed / Early Development

**Target:** BSP Regulatory Sandbox Q2-Q3 2026

See [Project Status](status/README.md) for current progress and [Changelog](status/changelog.md) for updates.

---

## Contact

- **Website:** mizan-labs.com
- **Email:** [contact email]
- **Documentation issues:** [GitHub issues link]

---

*MIZAN (ميزان) means "balance" in Arabic — the scales of justice, fairness in transactions, and equilibrium in finance.*
