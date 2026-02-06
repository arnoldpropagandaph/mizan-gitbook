# HITL Governance

## Overview

Human-in-the-Loop (HITL) governance is the core regulatory strategy for MIZAN. Every material financial decision has a clear human accountability point.

---

## Authority Levels

### Level 0: Autonomous

Agent can execute without human involvement. All actions logged.

**Examples:**
- Balance inquiries
- Transaction history requests
- Product information
- FAQ responses

### Level 1: Logged Review

Agent executes with asynchronous human review. Flagged items escalate.

**Examples:**
- Small transfers (<₱10,000)
- Account information updates
- Notification preferences

### Level 2: Human Approval

Agent prepares transaction. Human must approve before execution.

**Examples:**
- Medium transfers (₱10,000-100,000)
- Account opening
- Product applications

### Level 3: Senior Approval

Agent prepares with recommendation. Senior reviewer approves.

**Examples:**
- Large transfers (>₱100,000)
- Loan decisions
- Investment recommendations

### Level 4: Committee

Multiple human approvals required.

**Examples:**
- Sukuk issuance
- Policy changes
- System configuration

---

## Authority Matrix

| Operation | Carlos | Maria | Hassan | Rashid | Fatima | Sophia |
|-----------|--------|-------|--------|--------|--------|--------|
| Balance inquiry | L0 | L0 | L0 | L0 | L0 | L0 |
| Transfer <₱10K | L1 | L1 | — | — | L1 | L1 |
| Transfer ₱10K-100K | L2 | L2 | — | — | L2 | L2 |
| Transfer >₱100K | — | — | — | — | L3 | L3 |
| Loan assessment | — | L2 | — | — | — | L3 |
| Shariah validation | — | — | L1 | — | — | — |
| Sukuk preparation | — | — | — | L2 | — | L3 |
| Investment advice | — | — | — | — | L2 | — |

**Legend:** L0-L4 = Authority level. — = Cannot perform.

---

## Escalation Flow

```
Agent Action Request
        │
        ▼
┌───────────────────┐
│ Check Authority   │
│ Matrix            │
└───────────────────┘
        │
        ├─── Level 0 ──→ Execute → Log
        │
        ├─── Level 1 ──→ Execute → Log → Queue for Review
        │
        ├─── Level 2 ──→ Prepare → Route to Reviewer
        │                              │
        │                              ▼
        │                        Human Reviews
        │                              │
        │                    ┌─────────┴─────────┐
        │                    │                   │
        │                 Approve             Reject
        │                    │                   │
        │                    ▼                   ▼
        │                 Execute            Notify Agent
        │                    │                   │
        │                    ▼                   ▼
        │                  Log              Agent Informs
        │                                    Customer
        │
        ├─── Level 3 ──→ Prepare + Recommend → Senior Reviewer
        │
        └─── Level 4 ──→ Prepare + Document → Committee Queue
```

---

## Reviewer Interface

Human reviewers see:

1. **Agent summary:** What the agent understood and recommends
2. **Full context:** Customer history, transaction details
3. **Risk indicators:** Automated flags and scores
4. **Similar cases:** How similar requests were handled
5. **Action buttons:** Approve / Reject / Request info / Escalate

---

## Configuration

Institutions can adjust:

```yaml
hitl_config:
  transfer_thresholds:
    level_1_max: 10000  # PHP
    level_2_max: 100000
    level_3_max: 1000000
  
  loan_approval:
    always_human: true
    max_agent_recommendation: 500000
  
  review_sla:
    level_2: 4h  # Must review within 4 hours
    level_3: 24h
    level_4: 72h
```

All configuration changes are:
- Logged with timestamp and approver
- Recorded to Hedera (immutable)
- Require senior approval to modify

---

## Audit Trail

Every HITL interaction generates:

```json
{
  "hitl_event_id": "HITL-2026-001234",
  "timestamp": "2026-03-15T10:25:12Z",
  "agent": "maria",
  "operation": "loan_application",
  "authority_level": 2,
  "customer_id": "CUST-789",
  "agent_recommendation": "approve",
  "agent_reasoning": "Strong repayment history, adequate collateral",
  "reviewer_id": "reviewer_456",
  "reviewer_decision": "approved",
  "reviewer_notes": "Agreed with agent assessment",
  "decision_timestamp": "2026-03-15T14:30:45Z",
  "execution_id": "TXN-2026-005678",
  "hedera_tx": "0.0.12345@1647345678.123456789"
}
```

---

## Regulatory Compliance

HITL governance provides:

1. **Clear accountability:** Named human responsible for each decision
2. **Audit trail:** Complete record of who decided what, when
3. **Configurable controls:** Adjust thresholds per regulatory guidance
4. **Override capability:** Humans can always override agent recommendations
5. **Escalation paths:** Clear routes for complex or unusual cases

---

## Further Reading

- [Agent Professionals](agent-professionals.md) — Agent capabilities and limits
- [Audit Trail Architecture](../cross-cutting/audit-trail.md) — How events are recorded
- [BSP Compliance](../../regulators/bsp-compliance.md) — Regulatory mapping
