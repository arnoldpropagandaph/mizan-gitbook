# Layer 2: Agent Intelligence

## Purpose

Layer 2 provides governed AI operations with configurable human oversight. Agents handle routine transactions and customer interactions while operating within strictly defined authority limits.

**Key principle:** Agents assist and prepare. Humans approve and govern.

---

## Components

### Agent Professionals

Six specialized agents with defined expertise domains:

| Agent | Specialization | Primary Functions |
|-------|---------------|-------------------|
| **Carlos** | General banking | Onboarding, account inquiries, basic transactions |
| **Maria** | Agricultural finance | Farm loans, BCB enrollment, seasonal planning |
| **Hassan** | Shariah compliance | Fatwa consultation, product validation |
| **Rashid** | Sukuk operations | Issuance support, investor relations |
| **Fatima** | Wealth management | Investment guidance, financial planning |
| **Sophia** | Institutional | Complex transactions, multi-party coordination |

Each agent has:
- Defined MCP tools they can invoke
- Authority limits for each operation type
- Escalation paths to human reviewers
- Audit logging for all actions

See [Agent Professionals](agent-professionals.md) for detailed specifications.

### HITL Governance

Human-in-the-loop governance is the core regulatory strategy.

**Authority Matrix:**

| Operation | Agent Can | Requires Human |
|-----------|-----------|----------------|
| Read account balance | ✓ Execute | Logged |
| Transfer <₱10K | ✓ Execute | Async review |
| Transfer ₱10K-100K | Prepare only | Approval |
| Transfer >₱100K | Prepare + recommend | Senior approval |
| Open account | Gather info, verify | Final approval |
| Approve loan | Assess, recommend | Credit decision |
| Issue sukuk | Document prep | Multiple approvals |

**Configuration:**
- Thresholds adjustable per institution
- Authority levels modifiable based on regulator guidance
- All configuration changes logged and auditable

See [HITL Governance](hitl-governance.md) for implementation details.

### MCP Tool Calling

Agents interact with Layer 1 services through Model Context Protocol (MCP) tools.

**Properties:**
- Each tool is a discrete, auditable operation
- Parameters are type-checked and validated
- Authorization enforced at tool level
- Every invocation logged with full context

**Example tools:**
```
get_account_balance(account_id) → balance
prepare_transfer(from, to, amount) → transfer_request
validate_shariah(product_type, terms) → validation_result
```

### Multi-Agent Coordination

Complex operations may involve multiple agents:

1. **Handoff:** Maria hands customer to Hassan for Shariah question
2. **Consultation:** Rashid consults Fatima on sukuk investor suitability
3. **Escalation:** Any agent escalates to Sophia for institutional matters

All handoffs are logged with context preservation.

See [Multi-Agent Coordination](multi-agent.md) for orchestration patterns.

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| LLM | Anthropic Claude | Agent reasoning and conversation |
| Protocol | MCP | Tool invocation and constraints |
| Orchestration | Custom framework | Multi-agent coordination |
| Audit | PostgreSQL + Hedera | Action logging and immutability |

---

## Regulatory Benefits

1. **Clear accountability:** Every financial decision has a human approval point
2. **Auditable actions:** Complete log of agent reasoning and tool calls
3. **Configurable controls:** Institutions can adjust thresholds per regulatory guidance
4. **Graceful degradation:** If agents fail, banking continues via human operators

---

## Data Flow

```
Customer Message
      │
      ▼
┌─────────────┐
│   Agent     │ ← Reasoning, tool selection
│   (Layer 2) │
└─────────────┘
      │
      ▼
┌─────────────┐
│ Authority   │ ← Check: Can agent execute?
│ Check       │
└─────────────┘
      │
      ├─── Within authority ──→ Execute via MCP → Layer 1
      │
      └─── Exceeds authority ─→ Prepare + Escalate to Human
                                      │
                                      ▼
                               Human Decision
                                      │
                                      ▼
                               Execute via MCP → Layer 1
```

---

## Further Reading

- [Agent Professionals](agent-professionals.md) — Detailed agent specifications
- [HITL Governance](hitl-governance.md) — Authority matrix and escalation
- [Multi-Agent Coordination](multi-agent.md) — Orchestration patterns
- [Layer 1: Foundation](../layer-1/README.md) — Services that agents invoke
- [Layer 3: Interface](../layer-3/README.md) — How agents communicate with users
