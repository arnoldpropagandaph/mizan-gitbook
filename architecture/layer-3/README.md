# Layer 3: Interface

## Purpose

Layer 3 renders agent interactions across multiple channels. The same agent conversation can be delivered via mobile app, WhatsApp, voice call, SMS, or branch terminal.

**Key principle:** Agents emit intent. Channels render appropriately.

---

## Components

### Generative UI

Agent responses include structured data that renders into appropriate UI components.

**How it works:**
1. Agent decides what information to present
2. Agent emits structured JSON (not HTML)
3. Channel adapter renders for target platform
4. User sees native experience

**Example:**
```json
{
  "intent": "show_account_balance",
  "data": {
    "account_name": "Savings Account",
    "balance": 45230.50,
    "currency": "PHP",
    "as_of": "2026-03-15T10:00:00Z"
  },
  "suggested_actions": ["transfer", "history", "statement"]
}
```

**Renders as:**
- Mobile: Card with balance, action buttons
- WhatsApp: Text message with inline options
- Voice: Spoken balance with menu options
- Branch: Full dashboard on terminal

See [Generative UI](generative-ui.md) for component specifications.

### Multi-Channel Delivery

| Channel | Technology | Use Case |
|---------|------------|----------|
| Mobile App | Svelte + Capacitor | Primary interface, full features |
| WhatsApp | Business API | Convenient, familiar, async |
| Voice/IVR | Twilio | Accessibility, hands-free |
| SMS/USSD | Gateway | Feature phones, low bandwidth |
| Branch Terminal | Web app | Assisted service, complex ops |

**Channel parity:**
- All channels access same agent intelligence
- All channels subject to same HITL governance
- All channels logged to same audit trail

See [Multi-Channel Delivery](multi-channel.md) for integration details.

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Mobile | Svelte + Capacitor | Cross-platform native apps |
| Web | SvelteKit | Branch terminals, admin |
| Messaging | WhatsApp Business API | Chat interface |
| Voice | Twilio | IVR and voice calls |
| SMS | Twilio / local gateway | Text messaging |

---

## Regulatory Benefits

1. **Unified compliance:** Same rules apply regardless of channel
2. **Consistent audit:** All interactions logged centrally
3. **Accessibility:** Multiple channels serve different needs
4. **Graceful fallback:** If one channel fails, others continue

---

## Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                     Layer 2: Agent                          │
│                                                             │
│  Agent processes request, generates structured response     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Response JSON │
                    └───────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
    ┌──────────┐     ┌──────────┐     ┌──────────┐
    │  Mobile  │     │ WhatsApp │     │  Voice   │
    │  Render  │     │  Render  │     │  Render  │
    └──────────┘     └──────────┘     └──────────┘
          │                 │                 │
          ▼                 ▼                 ▼
    ┌──────────┐     ┌──────────┐     ┌──────────┐
    │  Native  │     │   Chat   │     │  Spoken  │
    │   App    │     │ Message  │     │  Audio   │
    └──────────┘     └──────────┘     └──────────┘
```

---

## Offline Support

For areas with intermittent connectivity:

1. **Mobile app:** Caches recent data, queues transactions
2. **Edge sync:** Local node processes when cloud unavailable
3. **Reconciliation:** Automatic sync when connection returns
4. **Conflict resolution:** Last-write-wins with audit trail

---

## Further Reading

- [Generative UI](generative-ui.md) — Component specifications
- [Multi-Channel Delivery](multi-channel.md) — Integration details
- [Layer 2: Agent Intelligence](../layer-2/README.md) — What generates the responses
- [Development Setup](../../development/README.md) — Building interfaces
