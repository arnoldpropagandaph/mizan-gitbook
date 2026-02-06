# HITL Decision Authority

**Human-In-The-Loop: Exactly who approves what, at what thresholds**

---

## Core Principle

> **MIZAN Core is not autonomous banking. It is human-governed banking with intelligent assistance. Every critical decision has a human accountability point.**

---

## Four-Level Escalation System

### Level 1: Agent Autonomous

**Threshold:** Routine queries, transactions < ₱50,000

**Agent Authority:**
- Execute with full logging
- No human approval required before action
- Subject to async QA review

**Examples:**
- Balance inquiries
- Transaction history requests
- Small transfers to known recipients
- Account information updates
- General banking questions

**Oversight:**
- 2% random sampling for QA review
- Automated anomaly detection
- Weekly aggregate reporting

---

### Level 2: Asynchronous Human Review

**Threshold:** Transactions ₱50,000 - ₱500,000, unusual patterns, new recipients

**Agent Authority:**
- Queue for human review before execution
- Provide full context and recommendation
- Flag specific concerns

**Human Authority:**
- Review within 24-hour SLA
- Approve, modify, or reject
- Add notes to customer file

**Examples:**
- Medium-value transfers
- First-time recipient transactions
- Account changes (address, contact info)
- Product applications (simple cases)

**Oversight:**
- All decisions logged with reviewer ID
- Monthly review of approval patterns
- Escalation metrics tracked

---

### Level 3: Synchronous Human Consultation

**Threshold:** Novel structures, complex risk assessment, customer escalation requests

**Agent Authority:**
- Cannot proceed without human input
- Present analysis and options
- Facilitate human-customer conversation

**Human Authority:**
- Real-time decision required
- Full authority to override agent recommendation
- Can bring in additional experts

**Examples:**
- Complex financing structures
- Shariah compliance edge cases
- Customer complaints requiring judgment
- Multi-party coordination issues

**Oversight:**
- Human supervisor enters same conversation thread
- Full context visible to supervisor
- Decision rationale documented

---

### Level 4: Human Control

**Threshold:** > ₱500,000, strategic decisions, regulatory submissions, crisis events

**Agent Authority:**
- Analysis and scenario modeling only
- No execution capability
- Documentation support

**Human Authority:**
- Full decision-making power
- Multiple approvers may be required
- Board involvement for largest decisions

**Examples:**
- Large financing facilities
- BCB sukuk issuances
- Regulatory report attestations
- Crisis management decisions
- New product launches

**Oversight:**
- Formal approval workflows
- Multiple signatures where required
- Board reporting

---

## Decision Authority Matrix

| Decision Type | Agent Authority | Human Authority | Escalation Trigger |
|---------------|-----------------|-----------------|-------------------|
| Balance inquiry, transaction history | Full autonomy | QA sampling (2% of interactions) | Customer requests human |
| Transfer < ₱50,000 | Execute with logging | Async review queue | Unusual pattern, new recipient |
| Transfer ₱50,000 - ₱500,000 | Prepare + recommend | Approval required before execution | Always |
| Transfer > ₱500,000 | Analysis only | Full human control | Always |
| Financing proposal < ₱500,000 | Prepare + recommend | Approval required | Always |
| Financing proposal > ₱500,000 | Analysis + scenario modeling | Full underwriting + approval | Always |
| Novel Shariah structure | Flag for review, no action | Shariah Board ruling required | No precedent in encoded rules |
| Sukuk issuance (BCB) | Calculate terms, prepare documentation | Carbon verification + Shariah sign-off | Every issuance |
| Regulatory submission | Generate report drafts | CCO review + attestation required | Every filing |
| Customer complaint | Initial response + escalation offer | Human takes over if requested | Customer dissatisfaction signals |
| Crisis / incident response | Coordinate information, model scenarios | Human executive decision authority | Any material issue |

---

## Specific Agent Constraints

### Carlos (Account Management)
- **Can:** Answer questions, process routine transactions, explain products
- **Cannot:** Approve financing, override limits, waive fees without authorization

### Maria (Agricultural Finance)
- **Can:** Calculate loan scenarios, explain terms, recommend structures
- **Cannot:** Commit to financing terms, approve disbursement

### Hassan (Shariah Compliance)
- **Can:** Validate transactions against encoded rulings, flag violations
- **Cannot:** Create new rulings, override board precedent

### Rashid (Sukuk & BCB)
- **Can:** Calculate carbon projections, explain BCB terms, prepare issuance docs
- **Cannot:** Issue tokens without human sign-off, certify carbon verification

### Fatima (Investment)
- **Can:** Explain investment options, model portfolio scenarios
- **Cannot:** Execute trades, commit to returns

### Sophia (Institutional)
- **Can:** Coordinate multi-party discussions, prepare consortium proposals
- **Cannot:** Bind any party to terms, approve institutional facilities

---

## Human Supervisor Integration

When escalation occurs, the human supervisor (Ricardo role) enters the same conversation thread:

1. **Context Transfer:** Supervisor sees full conversation history, agent analysis, and flagged concerns
2. **Seamless Handoff:** Customer experiences continuous conversation, not "please hold while I transfer you"
3. **Agent Assist:** Agent remains available to provide information, calculations, or documentation as supervisor requests
4. **Resolution Logging:** Outcome, rationale, and any precedent created are logged for training

---

## Quality Assurance

### Weekly Sampling
- 50 interactions randomly selected across all agents
- Reviewed by QA team for accuracy, appropriateness, compliance
- Scores feed back to agent tuning

### Monthly Patterns
- Escalation rate by agent, category, time
- Override patterns (when humans disagreed with agent recommendation)
- Customer satisfaction correlation

### Quarterly Board Review
- Shariah board reviews Hassan's decision patterns
- New rulings encoded based on edge cases
- Agent behavior adjustments as needed

---

## Audit Trail

Every decision includes:

```json
{
  "decision_id": "uuid",
  "timestamp": "ISO-8601",
  "decision_type": "financing_proposal",
  "amount": 250000,
  "currency": "PHP",
  "customer_id": "uuid",
  
  "agent_involvement": {
    "agent": "Maria",
    "recommendation": "approve",
    "confidence": 0.87,
    "reasoning": "...",
    "tools_called": ["credit_check", "collateral_valuation", "shariah_validation"],
    "flags_raised": []
  },
  
  "human_involvement": {
    "level": 2,
    "reviewer_id": "employee_uuid",
    "decision": "approved",
    "modifications": [],
    "notes": "Standard agricultural financing, good repayment history",
    "review_duration_seconds": 342
  },
  
  "blockchain_hash": "0x...",
  "verification_url": "https://..."
}
```

---

## Regulatory Access

BSP examiners can:
- Query any decision by ID, customer, date range, type
- View aggregate escalation statistics
- Audit human reviewer decision patterns
- Verify blockchain audit trail integrity

We provide a regulatory dashboard for real-time oversight.

---

## Questions?

For compliance inquiries: [compliance@reterra.earth](mailto:compliance@reterra.earth)
