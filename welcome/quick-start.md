# Quick Start Guide

Choose your path based on what you need:

---

## 🏛️ I'm a Regulator or Compliance Officer

**You want to know:** Is this safe? Is it compliant? Who's accountable?

### Start Here:
1. **[Architecture Trust Bridge](../regulators/trust-bridge.md)** — How MIZAN builds on proven banking fundamentals
2. **[HITL Decision Authority](../regulators/hitl-authority.md)** — Exactly who approves what, at what thresholds
3. **[Audit Trail & Immutability](../regulators/audit-trail.md)** — How every transaction is cryptographically verifiable

### Key Assurances:
- Layer 1 is PostgreSQL with BSP-compliant data structures
- Blockchain provides immutable audit trails (LNC patent reduces costs 87.5%)
- Agents recommend; humans approve all material decisions
- Shariah board validates agent rulings quarterly

---

## 🌾 I'm a Farmer or Potential Member

**You want to know:** How does this help me? Is it halal? How do I get started?

### Start Here:
1. **[Meet Your Banking Team](../farmers/meet-your-team.md)** — Carlos, Maria, and the agents who'll help you
2. **[How BCB Works](../farmers/how-bcb-works.md)** — Plain-language explanation of carbon revenue
3. **[Opening Your Account](../farmers/opening-account.md)** — Step-by-step process

### What's Different:
- Talk to your banker anytime, in your language
- Get farm loans in days, not weeks
- Earn money from healthy soil through BCB
- Everything is Shariah-compliant — no interest

---

## 💼 I'm an Investor or Strategic Partner

**You want to know:** What's the opportunity? Why is this different? What's the timeline?

### Start Here:
1. **[Executive Summary](../investors/README.md)** — The investment thesis in 5 minutes
2. **[Competitive Landscape](../investors/competitive-landscape.md)** — iMAL, Vault, and where MIZAN fits
3. **[Roadmap & Milestones](../investors/roadmap.md)** — Path to launch with budget estimates

### Key Numbers:
- **$455K - $760K** prototype through public launch (vs. $5M+ traditional core)
- **75% cost reduction** vs. traditional branch banking
- **9-10 months** to public launch (vs. 18-24 months legacy implementation)
- **$1.2T** global Islamic finance market growing 10%+ annually

---

## 👩‍💻 I'm a Developer or Technical Evaluator

**You want to know:** How is it built? Can I contribute? Is the architecture sound?

### Start Here:
1. **[Architecture Overview](../architecture/README.md)** — Three-layer system design
2. **[Technology Stack](../development/tech-stack.md)** — Rust, Go, Svelte, PostgreSQL rationale
3. **[MCP Services](../architecture/layer-1/mcp-services.md)** — The API layer that agents call

### Quick Technical Facts:
- **Rust** for core MCP services (memory safety at trust boundaries)
- **Svelte** for interface layer (compile-time optimization)
- **PostgreSQL** + **Hedera blockchain** with **LNC compression**
- **Model Context Protocol** for agent-to-service communication
- Fully containerized, Kubernetes-deployed

### To Contribute:
1. Read [Contributing Guidelines](../development/contributing.md)
2. Set up [Local Environment](../development/local-setup.md)
3. Review open issues on GitHub

---

## 🕌 I'm a Shariah Scholar or Advisor

**You want to know:** How does this maintain Shariah compliance? What's my role?

### Start Here:
1. **[Shariah Governance Model](../regulators/shariah-governance.md)** — How rulings are encoded and applied
2. **[Hassan Agent Profile](../architecture/layer-3/agent-professionals.md#hassan)** — The compliance agent you'll validate
3. **[HITL Decision Authority](../regulators/hitl-authority.md)** — When human scholars must intervene

### Key Design Principles:
- **Sukuk-native architecture** — Profit-sharing is primitive, not bolt-on
- **Encoded rulings** — Your jurisprudence becomes Hassan's behavior
- **100% coverage** — Every transaction validated, not sampled
- **Novel case escalation** — Agent flags uncertainty for human ruling
- **Quarterly validation** — Board reviews agent decision patterns

---

## 🌍 I'm a Climate/Carbon Market Professional

**You want to know:** How does MRV work? Are the credits credible?

### Start Here:
1. **[How BCB Works](../farmers/how-bcb-works.md)** — Overview of the Bioactive Carbon Bond
2. **[MRV Integration](../architecture/cross-cutting/mrv-integration.md)** — Technical verification infrastructure
3. **[Sukuk Engine](../architecture/layer-1/sukuk-engine.md)** — How BCB tokens are issued and tracked

### MRV Approach:
- **Satellite imagery** (Planet Labs) for land use change detection
- **Soil sensors** for carbon content verification
- **Yield tracking** for production correlation
- **Blockchain audit trail** for immutable verification records
- **Third-party attestation** (PwC/Control Union) for credibility

---

## Still Not Sure?

Contact us at [mizan@reterra.earth](mailto:mizan@reterra.earth) and we'll point you in the right direction.

Or just start with **[What is MIZAN Core?](../README.md)** for the complete overview.
