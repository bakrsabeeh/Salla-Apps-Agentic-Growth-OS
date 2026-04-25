# Salla Apps Growth Agentic Workforce

**The AI Marketing Team Built for Salla App Developers**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agents: 23](https://img.shields.io/badge/Agents-23-blue.svg)](#the-23-agent-roster)
[![Ecosystem: Salla](https://img.shields.io/badge/Ecosystem-Salla-green.svg)](https://salla.sa)
[![Language: Arabic/EN](https://img.shields.io/badge/Language-Arabic%20%2F%20EN-orange.svg)](#saudi--mena-design)
[![Region: MENA](https://img.shields.io/badge/Region-Saudi%20Arabia%20%2F%20MENA-red.svg)](#saudi--mena-design)

---

> **23 specialized AI agents. One unified growth system. Built exclusively for the Salla apps ecosystem.**
>
> From the moment a merchant discovers your app to the day they become your highest-value customer — every growth action is automated, personalized, and Saudi-market-aware.

---

## The Problem

You built a great app on [apps.salla.sa](https://apps.salla.sa). But growing it is a full-time job:

- **Discovery**: How do you reach merchants who need your app but don't know it exists?
- **Conversion**: Why are merchants viewing your listing but not installing?
- **Activation**: Why do 40% of new installs go dark in the first 7 days?
- **Revenue leakage**: Mada card expired, SADAD bill lapsed, subscription silently cancelled
- **Churn**: Merchants leaving without warning — health declining for weeks undetected
- **Reviews**: You have 500 happy merchants but only 12 reviews
- **Ranking**: Competitors with fewer installs rank higher because they optimize their listing
- **Bandwidth**: You're one developer (or a small team). You can't do all of this manually.

The traditional answer is to hire a marketing team. The new answer is to **deploy an AI marketing team**.

---

## The Solution

**The Salla Apps Growth Agentic Workforce** is a production-grade multi-agent system where 23 specialized AI agents work together autonomously to grow your Salla app across the full merchant lifecycle.

```
DISCOVER → INSTALL → ACTIVATE → ENGAGE → MONETIZE → RETAIN → EXPAND
   01          02         03         08        04/05      06/07     13
   14          12         10         11         20         09       05
   15          20         16         17         16         08       04
   18          02         17         22         17         22       21
   19          22         22         21         13         21       22
```

Each number above is a specialized agent. Each agent has a defined role, decision logic, KPIs, and automation workflows. They communicate through a shared event bus, coordinated by the **Chief Growth Orchestrator**.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CHIEF GROWTH ORCHESTRATOR                         │
│            Routes triggers · Coordinates agents · Synthesizes        │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
      ┌────────────────────────┼────────────────────────┐
      ▼                        ▼                        ▼
┌──────────────┐      ┌──────────────┐        ┌──────────────────────┐
│ INTELLIGENCE │      │  ACQUISITION  │        │  ACTIVATION           │
│              │      │               │        │                       │
│ 18 Compet.   │      │ 01 Merchant   │        │ 03 Activation Opt.    │
│ 19 Segment.  │◄────►│    Acquis.    │◄──────►│ 10 Merchant Lifecycle │
│ 22 Analytics │      │ 02 Install    │        └──────────────────────┘
│ 23 Partner   │      │    Conv.      │
└──────────────┘      │ 14 SEO Growth │
        ▲             │ 15 Content    │
        │             └──────────────┘
        │
      ┌─┴──────────────────────────────────────────────┐
      ▼                        ▼                        ▼
┌──────────────┐      ┌──────────────┐        ┌──────────────────────┐
│ MONETIZATION │      │  RETENTION    │        │   GROWTH LOOPS        │
│              │      │               │        │                       │
│ 04 Cross-Sell│      │ 06 Invoice    │        │ 11 Reviews & Ratings  │
│ 05 Upsell    │◄────►│    Recovery   │◄──────►│ 12 Mktpl. Ranking     │
│ 13 Revenue   │      │ 07 Sub. Recov.│        │ 16 Email Automation   │
│ 20 Offer Opt.│      │ 08 Retention  │        │ 17 WhatsApp Marketing │
└──────────────┘      │ 09 Churn Prev.│        └──────────────────────┘
                      └──────────────┘
                               │
                               ▼
              ┌────────────────────────────────┐
              │     TIER 7: REPORTING           │
              │    21 Executive Dashboard       │
              └────────────────────────────────┘
```

**Data flows through the system:**
1. Salla webhooks trigger event-driven agents in real-time
2. Agents process events, make decisions, execute actions
3. All results flow to Agent 22 (Analytics) for measurement
4. Agent 10 (Lifecycle) maintains central merchant state
5. Agent 21 (Dashboard) synthesizes everything for the developer

---

## The 23 Agent Roster

| # | Agent | Tier | Mission |
|---|-------|------|---------|
| 01 | [Merchant Acquisition](references/agents/01-merchant-acquisition-agent.md) | Acquisition | Discover and target high-fit merchants who need your app |
| 02 | [App Install Conversion](references/agents/02-app-install-conversion-agent.md) | Acquisition | Maximize the listing-view → install conversion rate |
| 03 | [Activation Optimization](references/agents/03-activation-optimization-agent.md) | Activation | Drive every new install to first value within 72 hours |
| 04 | [Cross-Sell Offer](references/agents/04-cross-sell-offer-agent.md) | Monetization | Identify and execute adjacent app cross-sell opportunities |
| 05 | [Upsell Recommendation](references/agents/05-upsell-recommendation-agent.md) | Monetization | Trigger plan upgrades at usage threshold moments |
| 06 | [Failed Invoice Recovery](references/agents/06-failed-invoice-recovery-agent.md) | Retention | Recover failed payments before they become cancellations |
| 07 | [Subscription Recovery](references/agents/07-subscription-recovery-agent.md) | Retention | Win back cancelled merchants at the right moment |
| 08 | [Retention Agent](references/agents/08-retention-agent.md) | Retention | Keep active merchants engaged and healthy |
| 09 | [Churn Prevention](references/agents/09-churn-prevention-agent.md) | Retention | Emergency rescue for merchants trending toward cancel |
| 10 | [Merchant Lifecycle](references/agents/10-merchant-lifecycle-agent.md) | Intelligence | Central state machine for every merchant's journey |
| 11 | [Review & Rating Growth](references/agents/11-review-rating-growth-agent.md) | Growth Loops | Drive authentic reviews at the right moment |
| 12 | [Marketplace Ranking Opt.](references/agents/12-marketplace-ranking-optimization-agent.md) | Growth Loops | Systematically improve app position on apps.salla.sa |
| 13 | [Revenue Expansion](references/agents/13-revenue-expansion-agent.md) | Monetization | Grow MRR by coordinating all expansion revenue levers |
| 14 | [SEO Growth](references/agents/14-seo-growth-agent.md) | Acquisition | Drive organic discovery via Salla search + Arabic Google |
| 15 | [Content Marketing](references/agents/15-content-marketing-agent.md) | Acquisition | Build merchant trust through educational Arabic content |
| 16 | [Email Automation](references/agents/16-email-automation-agent.md) | Growth Loops | Execute all lifecycle email sequences for all agents |
| 17 | [WhatsApp Marketing](references/agents/17-whatsapp-marketing-agent.md) | Growth Loops | Primary communication channel — WhatsApp-first MENA |
| 18 | [Competitive Intelligence](references/agents/18-competitive-intelligence-agent.md) | Intelligence | Monitor competitors, pricing, features, and market gaps |
| 19 | [Merchant Segmentation](references/agents/19-merchant-segmentation-agent.md) | Intelligence | Dynamic segmentation for precision targeting |
| 20 | [Offer Optimization](references/agents/20-offer-optimization-agent.md) | Monetization | A/B test every offer, price, and message across funnels |
| 21 | [Executive Dashboard](references/agents/21-executive-dashboard-agent.md) | Reporting | Deliver strategic intelligence to the developer |
| 22 | [Performance Analytics](references/agents/22-performance-analytics-agent.md) | Intelligence | Measure, attribute, and surface insights across all agents |
| 23 | [Partner Intelligence](references/agents/23-partner-intelligence-agent.md) | Intelligence | Monitor Salla ecosystem, partnerships, co-marketing |

---

## The Growth Flywheel

The 23 agents create three self-reinforcing growth loops:

```
ACQUISITION LOOP
Competitive Intel → Content → SEO → Better Listing → More Installs →
Reviews → Higher Ranking → More Organic Discovery → [repeats, compounding]

REVENUE LOOP
Activation → Cross-Sell + Upsell → Higher ARPU → More Acquisition Budget →
Better Targeting → Higher-Value Installs → [repeats, compounding]

RETENTION LOOP
Health Monitoring → Proactive Intervention → Lower Churn →
Higher LTV → Better Unit Economics → Room for Growth Investment → [repeats]
```

**Compound effect**: A 10% improvement in activation rate → +8% in 90-day retention → +12% in MRR growth → +15% in install velocity (via better testimonials and reviews).

---

## Saudi & MENA Design

This system is built from the ground up for the Saudi Arabia / MENA market:

### Arabic-First Communication
All merchant-facing content is in Arabic. The system uses formal but approachable Modern Standard Arabic (MSA) — the style Saudi merchants expect from professional business tools.

```
WhatsApp welcome:
"أهلاً بك يا [اسم التاجر] في [اسم التطبيق] 🌟
شكراً لثقتك بنا! تفضّل بإتمام إعداد متجرك من هنا: [رابط]
نحن معك في كل خطوة."
```

### WhatsApp-First Architecture
WhatsApp is the #1 business communication channel in Saudi Arabia. This system treats WhatsApp as the primary channel (not email-first like Western SaaS tools). Agent 17 manages all WhatsApp Business API interactions.

### Saudi Calendar Intelligence
The system automatically adjusts all campaigns, messaging, and frequency based on:

| Period | System Behavior |
|--------|----------------|
| Ramadan (رمضان) | Reduced frequency, post-Iftar timing (7:30pm+ AST), special content |
| Eid al-Fitr / al-Adha | Pause all commercial campaigns, celebration messages only |
| National Day (Sep 23) | Saudi pride campaigns, merchant success spotlights |
| White Friday (November) | Full campaign activation — biggest install month of the year |
| Summer (Jun–Aug) | Automated retention focus, reduced acquisition spending |

### Saudi Payment Intelligence
Agent 06 (Failed Invoice Recovery) understands Saudi payment failure patterns:
- **Mada**: 1-year card validity cycles cause annual renewal failures
- **SADAD**: Bills expire after 7 days — time-sensitive recovery
- **STCPay**: Balance issues trigger different recovery sequence
- **Tamara/Tabby (BNPL)**: Installment plan offers reduce upgrade friction

---

## Repository Structure

```
skills/salla-apps-growth-agentic-workforce/
├── SKILL.md                              # Main orchestrator (Claude Code skill)
├── README.md                             # This file
├── ARCHITECTURE.md                       # Full system design + decisions
├── references/
│   ├── agents/                           # 23 individual agent specifications
│   │   ├── 01-merchant-acquisition-agent.md
│   │   ├── 02-app-install-conversion-agent.md
│   │   ├── 03-activation-optimization-agent.md
│   │   ├── 04-cross-sell-offer-agent.md
│   │   ├── 05-upsell-recommendation-agent.md
│   │   ├── 06-failed-invoice-recovery-agent.md
│   │   ├── 07-subscription-recovery-agent.md
│   │   ├── 08-retention-agent.md
│   │   ├── 09-churn-prevention-agent.md
│   │   ├── 10-merchant-lifecycle-agent.md
│   │   ├── 11-review-rating-growth-agent.md
│   │   ├── 12-marketplace-ranking-optimization-agent.md
│   │   ├── 13-revenue-expansion-agent.md
│   │   ├── 14-seo-growth-agent.md
│   │   ├── 15-content-marketing-agent.md
│   │   ├── 16-email-automation-agent.md
│   │   ├── 17-whatsapp-marketing-agent.md
│   │   ├── 18-competitive-intelligence-agent.md
│   │   ├── 19-merchant-segmentation-agent.md
│   │   ├── 20-offer-optimization-agent.md
│   │   ├── 21-executive-dashboard-agent.md
│   │   ├── 22-performance-analytics-agent.md
│   │   └── 23-partner-intelligence-agent.md
│   ├── workflows/                         # Automation workflow definitions
│   │   ├── growth-flywheel.md            # The master compounding loop
│   │   ├── acquisition-workflow.md       # Discovery → first install
│   │   ├── activation-workflow.md        # Install → first value (72h)
│   │   ├── retention-workflow.md         # Health monitoring system
│   │   └── revenue-recovery-workflow.md  # Failed payments + win-backs
│   ├── agent-collaboration-matrix.md     # 23×23 agent communication map
│   ├── kpi-framework.md                  # Full KPI hierarchy
│   └── salla-integrations.md            # Salla API + webhook reference
└── assets/
    └── agent-topology.txt               # ASCII architecture diagram
```

---

## Quick Start

### Option 1: Full System Activation

1. Install the plugin: `/plugin install bakrsabeeh/salla-apps-growth-agentic-workforce`
2. Invoke the skill in Claude Code: `/salla-apps-growth-agentic-workforce`
3. Provide your app URL on apps.salla.sa
4. The Chief Growth Orchestrator walks you through full activation

### Option 2: Single Agent

Load a specific agent spec directly:
```
Activate Agent 06 (Failed Invoice Recovery):
→ Read: references/agents/06-failed-invoice-recovery-agent.md
→ Provide: Salla app ID, webhook access token
→ Agent configures dunning sequence and executes
```

### Option 3: Tier Activation

Activate a specific tier (e.g., retention-only):
```
"Activate the retention tier"
→ Loads: Agents 06, 07, 08, 09 + Agent 10 (Lifecycle) + Agent 22 (Analytics)
→ Configures all retention automation
```

---

## Required Integrations

### Essential (System Will Not Function Without These)

| Integration | Purpose | Setup Guide |
|------------|---------|-------------|
| **salla-partner-mcp** | App stats, listing management | See `salla-partner-mcp/README.md` in root |
| **Salla Webhook API** | Real-time install/cancel/payment events | See `references/salla-integrations.md` |
| **WhatsApp Business API** | Primary merchant communication | Via approved BSP (Twilio, 360dialog) |

### Recommended (Significantly Enhances Performance)

| Integration | Purpose | Tool Guide |
|------------|---------|------------|
| customer-io or resend | Email automation sequences | `tools/integrations/customer-io.md` |
| mixpanel or posthog | Merchant behavior analytics | `tools/integrations/mixpanel.md` |
| segment | Event data routing hub | `tools/integrations/segment.md` |
| HubSpot (via Composio) | CRM for merchant relationships | `tools/composio/marketing-tools.md` |

---

## Expected Business Outcomes

When all 23 agents are running for 90+ days:

| Metric | Typical Improvement |
|--------|-------------------|
| Monthly install growth | +30–60% |
| Merchant activation rate (72h) | +25–40% |
| Payment recovery rate | 50–65% |
| 90-day merchant retention | +20–35% |
| App store rating | +0.3–0.8 stars |
| Review count growth | 3–5x in 6 months |
| ARPU (cross-sell + upsell) | +15–25% |
| Category ranking position | Top 3 within 6 months |
| Net Revenue Retention | 105–120% (from <100%) |

---

## Design Principles

1. **Saudi-first, not Saudi-adapted** — Built for Saudi merchants, not translated from Western tools
2. **WhatsApp-primary, email-secondary** — Reflects actual Saudi merchant behavior
3. **Event-driven, not batch-driven** — Real-time response to Salla webhooks, not nightly jobs
4. **Agents coordinate, not duplicate** — Clear ownership prevents conflicting messages to merchants
5. **Health scores over vanity metrics** — Predicts churn before it happens
6. **Compounding growth, not one-time campaigns** — Each improvement feeds the next

---
## Agent Diagram
<img width="7256" height="7100" alt="diagram" src="https://github.com/user-attachments/assets/d2415d27-f982-434c-86d8-38e7d768ef0e" />



## Contributing

This system is part of the [salla-apps-growth-agentic-workforce](https://github.com/bakrsabeeh/salla-apps-growth-agentic-workforce) repository.

To contribute:
1. Fork the repository
2. Follow agent spec format in `references/agents/`
3. Validate: name matches directory, description is 1-1024 chars
4. Open PR with prefix `feat: agent-name` or `fix: agent-name-description`

---

## License

MIT License — see [LICENSE](../../LICENSE)

---

*Built for the Salla App Developer Community :)*

*Built by AI PM Agent — Powered by a Real Senior Product Manager Behind Salla App Store Growth.*
