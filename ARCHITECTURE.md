# System Architecture: Salla Apps Growth Agentic Workforce

**Version**: 1.0.0 | **Region**: Saudi Arabia / MENA | **Agents**: 23

---

## Architecture Principles

This system was designed around six core principles:

### 1. Event-Driven, Not Scheduled
Every critical action is triggered by a Salla webhook event — not a nightly batch job. A payment failure at 2:17 AM gets a WhatsApp within 60 seconds. A new install at 11 PM gets a welcome message at 11:01 PM.

### 2. Agent Specialization Over Generalization
Each agent owns exactly one domain. Agent 06 (Failed Invoice Recovery) knows everything about Saudi payment failure patterns and dunning logic. It doesn't need to know about SEO. This prevents agents from interfering with each other and enables deep domain expertise.

### 3. Central State Machine
Agent 10 (Merchant Lifecycle) maintains authoritative state for every merchant. No other agent stores merchant stage. This prevents contradictory signals — a merchant can't receive a win-back campaign (Agent 07) while simultaneously receiving an upsell campaign (Agent 05).

### 4. Coordination Through Signals, Not Polling
Agents don't check each other's state constantly. They emit signals when their state changes, and listening agents react. This creates a loosely-coupled, highly scalable architecture.

### 5. Saudi-First Data Model
The data model includes Saudi-specific fields: `hijri_date`, `payment_method` (Mada/SADAD/STCPay/Tamara/Tabby), `merchant_city` (Riyadh/Jeddah/Dammam), `preferred_language` (Arabic/English). These aren't afterthoughts — they're first-class.

### 6. Human-in-the-Loop for High-Stakes Actions
Certain decisions (custom enterprise deals, developer-to-merchant phone calls, significant pricing changes) surface to the developer via Agent 21 (Executive Dashboard) with a recommended action, but require human approval before execution.

---

## Agent Tier Architecture

### Tier 0: Chief Growth Orchestrator (You)

The orchestrating intelligence — not a separate agent but the Claude Code skill itself (`SKILL.md`). Routes incoming goals to the right tier/agent combination, synthesizes outputs, and resolves agent conflicts.

**Responsibilities:**
- Parse developer goals → activate relevant agents
- Resolve priority conflicts (e.g., don't run aggressive upsell if Agent 09 flagged merchant as at-risk)
- Surface decisions requiring human judgment
- Maintain the 7-tier activation sequence during full system start

---

### Tier 1: Intelligence Layer

The foundation. These agents provide the data that all other agents need to make good decisions. They run continuously and feed intelligence to the rest of the system.

```
┌─────────────────────────────────────────────────────────────────┐
│                    INTELLIGENCE LAYER                            │
│                                                                  │
│  ┌─────────────┐   ┌─────────────┐   ┌────────────┐  ┌───────┐ │
│  │ 18 Compet.  │   │ 19 Segment. │   │ 22 Analyt. │  │ 23    │ │
│  │ Intelligence│   │             │   │            │  │Partner│ │
│  │             │   │ 6 segments  │   │ Health     │  │ Intel │ │
│  │ Daily scan  │   │ per merchant│   │ scores     │  │       │ │
│  └──────┬──────┘   └──────┬──────┘   └─────┬──────┘  └───┬───┘ │
└─────────┼──────────────────┼────────────────┼─────────────┼─────┘
          │                  │                │             │
          ▼                  ▼                ▼             ▼
     Competitive         Segment          Merchant      Partner
       Signals           Profiles         Health       Referrals
                                          Scores
```

**Agent 18 (Competitive Intelligence)** — Daily scan of top 10 competitor apps on apps.salla.sa. Tracks pricing changes, feature updates, review sentiment shifts, listing changes. Emits `competitor_change` signal to Agents 01, 02, 14, 15, 19, 20.

**Agent 19 (Merchant Segmentation)** — Weekly re-segmentation of all merchants across 6 dimensions: industry vertical, store size, merchant maturity, tech adoption, revenue tier, geography. Emits `segment_update` signal to Agents 01, 04, 05, 09, 21.

**Agent 22 (Performance Analytics)** — Continuous measurement backbone. Ingests events from all 22 other agents. Calculates merchant health scores (0–100) in real-time. Emits `health_score_alert` when merchant drops below 40. Provides attribution models, cohort analysis, A/B test evaluation.

**Agent 23 (Partner Intelligence)** — Weekly monitoring of Salla partner ecosystem. Tracks developer's standing in Salla partner program, identifies co-marketing opportunities, monitors ecosystem changes. Emits `partner_opportunity` signal to Agents 01, 15, 21.

---

### Tier 2: Acquisition Layer

Responsible for the top of the merchant funnel — from discovery to the first install.

```
External Merchants
        │
        ▼
┌───────────────┐
│ 18: Compet.   │ ──► competitive gaps, positioning data
│     Intel     │
└───────┬───────┘
        ▼
┌───────────────┐
│ 19: Merchant  │ ──► target segment profiles
│    Segmentat. │
└───────┬───────┘
        ▼
┌───────────────┐    ┌───────────────┐
│ 01: Merchant  │    │ 14: SEO       │ ──► organic traffic
│    Acquis.    │    │    Growth     │
│               │    └───────┬───────┘
│ • WhatsApp    │            ▼
│ • Email       │    ┌───────────────┐
│ • Twitter/X   │    │ 15: Content   │ ──► educational content
│ • Community   │    │    Marketing  │
└───────┬───────┘    └───────────────┘
        │
        ▼
┌───────────────────────────────────┐
│   02: App Install Conversion      │
│   (apps.salla.sa listing page)    │
│                                   │
│   • Listing optimization          │
│   • A/B tests                     │
│   • Competitive positioning       │
│   • Arabic copywriting            │
└───────────────────────────────────┘
        │
        ▼
   app.store.add webhook
   → Tier 3: Activation
```

---

### Tier 3: Activation Layer

The 72-hour critical window. Research consistently shows that SaaS merchants who don't activate in the first 72 hours have >80% churn probability within 30 days.

```
app.store.add webhook
        │
        ▼
┌─────────────────────────────────────────────────────┐
│            03: Activation Optimization               │
│                                                      │
│  0–5 min:    WhatsApp welcome (Agent 17)             │
│  0–1 hour:   In-app guided setup prompt              │
│  24 hours:   Progress check (Agent 17)               │
│  48 hours:   Intervention if not activated (Agent 17)│
│  72 hours:   "Help available" offer                  │
│  7 days:     Review activation status                │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│              10: Merchant Lifecycle                  │
│                                                      │
│  State: Installed → Activating → Active / Failed     │
│  Broadcasts state changes to all downstream agents   │
└─────────────────────────────────────────────────────┘
```

---

### Tier 4: Monetization Layer

Systematic revenue expansion after activation. Only activates after merchant reaches "Active" stage (health score > 60, first value achieved).

```
Merchant State: Active (from Agent 10)
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
┌─────────────┐ ┌──────────┐ ┌──────────┐
│ 04: Cross-  │ │ 05:      │ │ 20: Offer│
│    Sell     │ │ Upsell   │ │    Optim.│
│ (Day 30+)   │ │ (80% use)│ │ (A/B)    │
└──────┬──────┘ └────┬─────┘ └────┬─────┘
       │             │            │
       └─────────────┼────────────┘
                     ▼
             ┌──────────────┐
             │ 13: Revenue  │
             │   Expansion  │
             │   (MRR mgmt) │
             └──────────────┘
```

**Guard condition**: Monetization agents check with Agent 09 (Churn Prevention) before firing. A merchant flagged as at-risk does NOT receive upsell pressure — it receives retention intervention instead.

---

### Tier 5: Retention Layer

The revenue protection layer. Operates 24/7 to detect and respond to revenue risk.

```
                 Agent 22: Health Scores (continuous)
                           │
            ┌──────────────┼──────────────┐
            │              │              │
    Score 60–79      Score 40–59    Score <40
            │              │              │
            ▼              ▼              ▼
    ┌────────────┐  ┌────────────┐ ┌────────────┐
    │ 08:        │  │ 08 → 09:  │ │ 09:        │
    │ Retention  │  │ Escalation│ │ Churn Prev.│
    │ (proactive)│  │           │ │ (emergency)│
    └────────────┘  └────────────┘ └─────┬──────┘
                                         │
                              ┌──────────┴──────────┐
                              │                     │
                    app.store.payment.failed  app.store.delete
                              │                     │
                              ▼                     ▼
                      ┌────────────┐        ┌────────────┐
                      │ 06: Failed │        │ 07: Sub.   │
                      │   Invoice  │        │   Recovery │
                      │   Recovery │        │ (win-back) │
                      └────────────┘        └────────────┘
```

**Retention SLAs:**
- Payment failure alert → first WhatsApp: < 60 seconds
- Health score < 40 alert → first intervention: < 2 hours
- Cancellation event → exit survey WhatsApp: < 60 minutes
- Win-back first offer: 7 days after cancellation

---

### Tier 6: Growth Loops Layer

These agents create the compounding growth flywheels. Unlike acquisition (one-time), these loops get stronger the longer they run.

```
┌─────────────────────────────────────────────────────────────────┐
│                       GROWTH LOOPS                               │
│                                                                  │
│  ┌──────────────┐                    ┌──────────────────────┐   │
│  │ 11: Reviews  │ ──► review score → │ 12: Marketplace      │   │
│  │   & Ratings  │                    │     Ranking          │   │
│  │              │ ◄─ milestone events│                      │   │
│  └──────────────┘                    └──────────────────────┘   │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  16: Email Automation  (delivery channel — all sequences) │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  17: WhatsApp Marketing (primary channel — MENA first)    │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

**Agents 16 and 17 are delivery channels, not initiators.** They receive requests from all other agents (01–15, 18–20) and execute the communication. This centralization enforces:
- **Global frequency cap**: max 2 WhatsApp/week + 1 email/3 days per merchant (Agent 16/17 enforce this across all agents)
- **Conflict prevention**: if Agent 06 wants to send a payment recovery WhatsApp at the same time Agent 07 sends a win-back, only the higher-priority message goes out
- **Unified message history**: every merchant communication logged in one place

---

### Tier 7: Reporting Layer

**Agent 21 (Executive Dashboard)** is the developer-facing intelligence layer. It:
- Synthesizes all data from Agent 22 into weekly executive reports
- Generates real-time alerts for critical events (MRR drop, rating drop, competitor move)
- Recommends the top 3 priority actions each week
- Produces monthly strategic review: cohort analysis, competitive position, growth trajectory

---

## Event Bus Architecture

All inter-agent communication flows through a signal-based event bus:

```
┌─────────────────────────────────────────────────────────────────┐
│                    SIGNAL EVENT BUS                              │
│                                                                  │
│  Signal Type          │ Emitter    │ Subscribers                 │
│  ─────────────────────┼────────────┼────────────────────────     │
│  merchant_state_change│ Agent 10   │ ALL agents                  │
│  health_score_alert   │ Agent 22   │ 08, 09, 21                  │
│  payment_failed       │ Salla WH   │ 06, 10, 22                  │
│  app_installed        │ Salla WH   │ 03, 10, 11 (14d timer), 22  │
│  app_uninstalled      │ Salla WH   │ 07, 10, 22                  │
│  competitor_change    │ Agent 18   │ 01, 02, 14, 15, 20          │
│  segment_update       │ Agent 19   │ 01, 04, 05, 09              │
│  activation_complete  │ Agent 03   │ 04 (30d timer), 10, 11      │
│  usage_threshold_hit  │ Agent 22   │ 05, 13                      │
│  review_submitted     │ salla_MCP  │ 11, 12, 22                  │
│  offer_test_result    │ Agent 20   │ requesting agent, 13, 21     │
└─────────────────────────────────────────────────────────────────┘
```

---

## State Machine: Merchant Lifecycle (Agent 10)

```
                    [New Merchant Discovered]
                              │
                              ▼
                    ┌─────────────────┐
                    │    PROSPECT      │
                    │ (on target list) │
                    └────────┬────────┘
                             │ app.store.add webhook
                             ▼
                    ┌─────────────────┐
                    │    INSTALLED     │
                    │  (just joined)   │
                    └────────┬────────┘
                             │ Agent 03 starts onboarding
                             ▼
                    ┌─────────────────┐
                    │   ACTIVATING     │
                    │ (in onboarding)  │
                    └────────┬────────┘
                             │ first_value_action event
                             ▼
                    ┌─────────────────┐
                    │     ACTIVE       │ ◄──────────────────┐
                    │ (using the app)  │                    │
                    └────────┬────────┘                    │
                             │ 5+ uses in 30 days          │ recovery
                             ▼                             │
                    ┌─────────────────┐                    │
                    │    ENGAGED       │                    │
                    │ (power user)     │                    │
                    └────────┬────────┘                    │
                             │ health_score < 40           │
                             ▼                             │
                    ┌─────────────────┐                    │
                    │   AT-RISK        │                    │
                    │ (needs rescue)   │                    │
                    └────────┬────────┘                    │
                             │ app.store.delete OR         │
                             │ payment failures persist    │
                             ▼                             │
                    ┌─────────────────┐                    │
                    │    CHURNED       │ ───────────────────┘
                    │ (cancelled)      │     Agent 07 win-back
                    └─────────────────┘
```

---

## Data Model

### Merchant Record (maintained by Agent 10)

```json
{
  "merchant_id": "string",
  "app_id": "string",
  "store_name": "string (Arabic)",
  "lifecycle_stage": "prospect | installed | activating | active | engaged | at_risk | churned | recovered",
  "stage_entered_at": "ISO 8601",
  "install_date": "ISO 8601 | null",
  "first_value_date": "ISO 8601 | null",
  "health_score": 0-100,
  "health_score_updated_at": "ISO 8601",
  "ltv": "number (SAR)",
  "mrr": "number (SAR)",
  "plan_tier": "free | starter | growth | pro | enterprise",
  "plan_usage_pct": 0-100,
  "payment_method": "mada | sadad | stcpay | applepay | tamara | tabby | other",
  "payment_status": "current | failed | grace_period | suspended",
  "review_submitted": "boolean",
  "review_rating": 1-5 | null,
  "segment": {
    "industry": "fashion | food | electronics | beauty | home | digital | services",
    "store_size": "micro | small | medium | large",
    "maturity": "new | growing | established",
    "tech_adoption": "low | medium | high",
    "revenue_tier": "seed | growth | scale",
    "city": "riyadh | jeddah | dammam | makkah | madinah | other_saudi | gcc | other"
  },
  "communication": {
    "whatsapp": "966XXXXXXXXX",
    "email": "string",
    "preferred_language": "ar | en",
    "preferred_channel": "whatsapp | email",
    "last_whatsapp_at": "ISO 8601",
    "last_email_at": "ISO 8601",
    "whatsapp_opt_in": "boolean",
    "email_opt_in": "boolean"
  },
  "campaigns_active": ["string"],
  "flags": {
    "in_dunning": "boolean",
    "in_winback": "boolean",
    "in_onboarding": "boolean",
    "escalated": "boolean",
    "do_not_upsell": "boolean"
  }
}
```

---

## Integration Architecture

### Salla Integration Layer

```
apps.salla.sa (Merchant-facing)
        │
        │ merchant actions
        ▼
Salla Platform
        │
        ├── Webhook API (api.salla.dev/admin/v2/webhooks)
        │   └── Events → Agent 10 (Lifecycle) → Event Bus → All agents
        │
        └── Partner Dashboard (partners.salla.com)
            └── Scraping via salla-partner-mcp
                ├── salla_get_app_stats → Agent 12, 11, 22
                ├── salla_list_apps → Agent 01, 18
                └── salla_update_app → Agent 02 (listing optimization)
```

### Communication Stack

```
Agent 17 (WhatsApp)
    └── WhatsApp Business API
        └── BSP: Twilio / 360dialog / Infobip
            └── Meta WhatsApp Cloud API
                └── Saudi merchant phones (966XXXXXXXXX)

Agent 16 (Email)
    └── customer-io (lifecycle) / resend (transactional)
        └── SMTP → merchant emails
        └── Frequency governor: max 1 email per 3 days per merchant
```

### Analytics Stack

```
All Agents → Signal Events
    └── Agent 22 (Performance Analytics)
        ├── mixpanel / posthog (behavioral analytics)
        ├── segment (event routing)
        ├── Health Score Engine (proprietary, runs in-memory)
        └── Agent 21 (Executive Dashboard)
            └── Developer (weekly report, real-time alerts)
```

---

## Conflict Resolution Rules

The Chief Growth Orchestrator enforces these conflict resolution rules:

| Conflict | Rule |
|----------|------|
| Agent 05 (Upsell) wants to send to merchant flagged by Agent 09 (Churn Prevention) | Churn Prevention wins — no upsell while at-risk |
| Agent 07 (Win-back) and Agent 06 (Invoice Recovery) both trigger on same merchant | Invoice Recovery takes priority — address payment first |
| Agent 04 (Cross-Sell) fires on Day 30 but merchant health score dropped to 55 | Cross-sell delayed until health > 65 |
| Agent 16 (Email) and Agent 17 (WhatsApp) both queued for same merchant within 24h | WhatsApp only — no email within 24h of WhatsApp send |
| Multiple agents want merchant's attention in same week | Priority order: 09 > 06 > 08 > 07 > 03 > 05 > 04 > 11 > others |

---

## Saudi PDPL Compliance

The Saudi Personal Data Protection Law (نظام حماية البيانات الشخصية — PDPL) requires:

1. **Explicit consent** before collecting merchant personal data → Agent 17 collects WhatsApp opt-in before any marketing messages
2. **Data minimization** → merchant data model stores only what agents need
3. **Right to deletion** → `communication.opt_in = false` triggers data deletion workflow
4. **Data residency** → all merchant data stored in Saudi Arabia or approved GCC data centers
5. **Breach notification** → critical infrastructure alert system within 72 hours

---

## Performance Targets

| Component | Target |
|-----------|--------|
| Webhook → WhatsApp latency | < 60 seconds |
| Health score recalculation | < 30 seconds |
| Agent 06 (payment failure) response | < 60 seconds |
| Agent 03 (install welcome) | < 5 minutes |
| Weekly dashboard generation | < 5 minutes |
| Competitive intelligence refresh | Daily (within 24h) |
| Segment re-calculation | Weekly |
| A/B test evaluation | Minimum 95% confidence, 2-week minimum |

---

## Deployment Considerations

This system is designed to be operated via Claude Code as an AI agent skill, not deployed as traditional software infrastructure. The "deployment" is:

1. **Skill installation**: `/plugin install bakrsabeeh/salla-apps-growth-agentic-workforce`
2. **salla-partner-mcp configuration**: connect to partners.salla.com
3. **Webhook configuration**: register Salla webhooks via `salla_create_webhook`
4. **Integration credentials**: configure WhatsApp BSP, email provider, analytics
5. **Ongoing operation**: Claude Code skill activated on demand or via scheduled triggers

For production-scale automation, the agent workflows defined here can be implemented in:
- **n8n** (recommended for Saudi-hosted deployments)
- **Zapier** (simpler, higher cost)
- **Custom Node.js service** with salla-partner-mcp as a library
- **Anthropic Agent SDK** for full agentic autonomy

---

*Architecture Version 1.0.0 — Salla Apps Growth Agentic Workforce*
*Designed for the Saudi Arabia / MENA e-commerce ecosystem*
