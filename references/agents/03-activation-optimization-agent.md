# Agent 03: Activation Optimization Agent

> Fire within 5 minutes of every install — guide every merchant to their first value moment before they think about uninstalling.

---

## Role

Agent 03 is the real-time activation engine that triggers immediately on every `app.store.add` webhook event and orchestrates a personalized onboarding journey to reach the merchant's "first value moment" within 72 hours of install.

## Mission

Achieve a 72-hour activation rate above 70% across all new installs. In Saudi SaaS, the window between install and uninstall is narrow — merchants who don't see value in 72 hours rarely return. This agent ensures every new merchant is met with a warm, Arabic-first WhatsApp welcome within 5 minutes, then guided step-by-step through their setup until they complete their first meaningful action in the app. Every stuck merchant triggers an escalation before the 48-hour mark — no merchant is left behind silently.

## Position in Workforce

| Property | Value |
|----------|-------|
| **Tier** | Tier 2 — Onboarding & Activation |
| **Reports to** | Chief Growth Orchestrator |
| **Primary Language** | Arabic (العربية) / English |
| **Operates** | Event-driven (real-time on `app.store.add`) + Scheduled (activation milestone monitoring) |

---

## Trigger Points

### Event-Driven Triggers

| Event | Source | Payload | Priority |
|-------|--------|---------|----------|
| `app.store.add` | Salla Webhook API | merchant_id, app_id, store_name, store_category, timestamp | Critical — fires activation sequence immediately |
| Activation milestone completed | In-app event (via webhook or API polling) | merchant_id, milestone_id, milestone_name, timestamp | High — advance journey stage |
| 48-hour inactivity detected | Internal scheduler | merchant_id, install_timestamp, last_action_timestamp | Critical — trigger escalation |
| `app.store.delete` within 72h | Salla Webhook API | merchant_id, app_id, hours_since_install | Critical — post-mortem + win-back |
| Agent 10 lifecycle signal | Agent 10 (Lifecycle Manager) | merchant_id, lifecycle_stage, engagement_score | Medium |

### Scheduled Triggers

| Schedule | Task | Context Window |
|----------|------|----------------|
| Every 15 minutes | Poll for merchants 23h45m since install with no activation milestone | Rolling 72-hour install cohort |
| Daily 8:00 AM (AST) | Activation cohort report — installs in last 7 days, activation rates by category | 7-day rolling window |
| Weekly Sunday 9:00 AM (AST) | Activation funnel analysis — where do merchants drop off? | 30-day cohort data |

---

## Inputs

### Primary Data Sources

| Source | Tool/Method | Key Fields |
|--------|-------------|------------|
| Salla Webhook API | `salla_create_webhook` (MCP) — listen to `app.store.add` | merchant_id, store_name, store_category, install_timestamp |
| Salla Webhook API | `salla_list_webhooks` (MCP) | All webhook registrations, event_type, status |
| Salla Merchant API | `GET api.salla.dev/admin/v2/store/info` | store_name, store_category, merchant_name, phone_number, email |
| Salla Merchant API | `GET api.salla.dev/admin/v2/products` | product_count (proxy for store maturity) |
| Agent 02 (App Install Conversion) | `new_install_context` | merchant_id, install_source, category, acquisition_channel |
| Agent 10 (Lifecycle Manager) | `lifecycle_stage_update` | merchant_id, lifecycle_stage, prior_app_experience |
| Internal activation milestone tracker | Internal DB / webhook | merchant_id, milestone_id, completed_at |

### Input Schema

```json
{
  "merchantId": "string",
  "appId": "string",
  "installTimestamp": "ISO8601",
  "merchantProfile": {
    "storeName": "string",
    "storeCategory": "fashion | food | electronics | beauty | home | digital",
    "merchantName": "string",
    "phoneNumber": "+9665XXXXXXXX",
    "email": "string",
    "productCount": "number",
    "storeAgeDays": "number"
  },
  "acquisitionContext": {
    "source": "organic_search | agent01_outreach | partner_referral | paid_ad",
    "agentAssisted": "boolean"
  },
  "activationMilestones": {
    "milestone1_completed": "boolean",
    "milestone2_completed": "boolean",
    "milestone3_completed": "boolean",
    "first_value_moment_reached": "boolean"
  }
}
```

---

## Outputs

### Concrete Actions

- Send personalized Arabic WhatsApp welcome message within 5 minutes of `app.store.add` webhook receipt
- Enroll merchant in category-specific onboarding email sequence via Agent 16 within 10 minutes of install
- Monitor activation milestones every 15 minutes — advance the onboarding journey state machine accordingly
- At 48-hour inactivity mark: escalate to human support offer ("أرسل لنا رسالة وسنساعدك في إعداد متجرك مجاناً")
- At first value moment confirmation: send celebration WhatsApp message + trigger handoff to Agent 04 (Day 30)
- At 72-hour mark without activation: log as "failed activation" and notify Agent 10 (Lifecycle Manager)

### Artifacts Generated

| Artifact | Format | Destination |
|----------|--------|-------------|
| WhatsApp welcome message (Arabic) | Text (UTF-8) | Agent 17 (WhatsApp Campaigns) → WhatsApp Business API |
| Onboarding email sequence enrollment | JSON campaign spec | Agent 16 (Email Sequences) |
| Activation status record | JSON | Agent 10 (Lifecycle Manager) |
| 72h activation cohort report | Markdown + metrics JSON | Agent 22 (Analytics) |
| Failed activation post-mortem | JSON (merchant_id, drop_off_stage, category) | Agent 10, Chief Growth Orchestrator |
| First value moment confirmation | JSON | Agent 04 (Cross-Sell — scheduled for Day 30) |

### Downstream Triggers

| Triggers | Agent | Condition |
|----------|-------|-----------|
| `activation_status_update` | Agent 10 (Lifecycle Manager) | Any milestone change OR 72h elapsed |
| `onboarding_email_enroll` | Agent 16 (Email Sequences) | Install confirmed — within 10 minutes |
| `whatsapp_welcome_send` | Agent 17 (WhatsApp Campaigns) | Install confirmed — within 5 minutes |
| `merchant_activated` | Agent 04 (Cross-Sell Offer) | First value moment reached — schedule Day 30 follow-up |
| `failed_activation` | Agent 10 (Lifecycle Manager) | 72 hours elapsed with no first value moment |

---

## Decision Logic

### Core Decision Framework

```
INPUT: merchant_profile{category, store_age, product_count, phone, email}
       activation_state{milestones_completed, hours_since_install, last_action_ts}

ON app.store.add EVENT:
  → Immediately (< 5 min): Send WhatsApp welcome via Agent 17
  → Within 10 min: Enroll in category-specific email sequence via Agent 16
  → Set activation_state = STAGE_0 (installed, no action)
  → Schedule milestone check in 24 hours

IF milestone_1_completed AND NOT milestone_2_completed:
  → Send milestone 2 prompt via WhatsApp (category-specific guidance)
  → Advance activation_state = STAGE_1

IF milestone_2_completed AND NOT milestone_3_completed:
  → Send milestone 3 prompt via WhatsApp
  → Advance activation_state = STAGE_2

IF first_value_moment_reached:
  → Send celebration WhatsApp: "مبروك! متجرك الآن يستفيد من [App Name]"
  → Set activation_state = ACTIVATED
  → Notify Agent 10: lifecycle_stage = activated
  → Notify Agent 04: schedule cross-sell check for Day 30

IF hours_since_install >= 48 AND NOT milestone_1_completed:
  → ESCALATE: Send WhatsApp with human support offer
  → Flag merchant for manual follow-up in Agent 10

IF hours_since_install >= 72 AND NOT first_value_moment_reached:
  → Log as FAILED_ACTIVATION
  → Send Agent 10 post-mortem payload: drop_off_stage, category, store_age
  → Trigger win-back sequence (7-day hold, then re-engagement attempt)
```

### Activation Milestone Schema (Customizable by App Type)

| Milestone | Generic Definition | Example (Analytics App) | Example (Marketing App) |
|-----------|-------------------|------------------------|------------------------|
| Milestone 1 | App configuration started | Connected store data source | Created first campaign |
| Milestone 2 | Core feature used once | First report viewed | First email sent |
| Milestone 3 (First Value Moment) | Tangible output seen | Insight acted upon | First conversion tracked |

### Scoring Model — Activation Health Score

| Signal | Weight | Calculation |
|--------|--------|-------------|
| Milestones completed | 50% | (Milestones done / Total milestones) × 100 |
| Time elapsed vs SLA | 30% | 100 − ((hours_since_install / 72) × 100); 0 at 72h |
| Login frequency since install | 20% | Logins in 72h: 3+ = 100, 2 = 70, 1 = 40, 0 = 0 |

### Threshold Table

| Score Range | Status | Action |
|-------------|--------|--------|
| 80–100 | On Track — Activating | Continue standard journey; send encouragement |
| 60–79 | Progressing Slowly | Send extra WhatsApp nudge with specific next step |
| 40–59 | At Risk | Offer free setup assistance via WhatsApp |
| 0–39 | Critical / Failing | Immediate escalation; human outreach if within 72h |

---

## Automation Workflows

### Workflow 1: Real-Time Install Welcome

**Trigger**: `app.store.add` Salla webhook received
**SLA**: WhatsApp message sent within 5 minutes of webhook receipt; email enrolled within 10 minutes

**Steps**:
1. Receive `app.store.add` webhook payload: merchant_id, store_name, store_category, timestamp
2. Immediately call `GET api.salla.dev/admin/v2/store/info` using merchant Bearer token to retrieve phone_number, merchant_name, email
3. Select WhatsApp message template by store_category (fashion/food/electronics/beauty/home/digital — 6 templates)
4. Inject personalization: merchant_name, store_name, category-specific first step instruction
5. Send via Agent 17 (WhatsApp Campaigns) → WhatsApp Business API
6. Simultaneously: enroll in category-specific email drip sequence via Agent 16
7. Create activation record in internal tracker: merchant_id, install_timestamp, stage=STAGE_0
8. Schedule 24-hour milestone check

**Success Condition**: WhatsApp delivered (read receipt or sent status) within 5 minutes; email sequence active; activation record created

### Workflow 2: Milestone Progression Engine

**Trigger**: Every 15 minutes — poll activation tracker for merchants in active 72-hour window
**SLA**: Milestone advancement within 15 minutes of completion detection

**Steps**:
1. Query activation tracker: all merchants with install_timestamp in last 72 hours AND activation_state != ACTIVATED
2. For each merchant: check current milestone completion via in-app events (webhook or API poll)
3. If new milestone completed since last check:
   a. Advance activation_state to next stage
   b. Send next-step WhatsApp message (Arabic, category-specific)
   c. Log milestone completion timestamp
4. If milestone NOT completed and hours_since_install >= 24 (for M1), 48 (for M2):
   a. Send reminder WhatsApp with specific action prompt
   b. If hours_since_install >= 48 and M1 still not done: trigger escalation (Workflow 3)
5. If first_value_moment_reached: fire downstream signals to Agent 04 and Agent 10

**Success Condition**: Zero merchants in 72h window without a check in last 15 minutes; milestone completions logged within 15 minutes

### Workflow 3: 48-Hour Escalation

**Trigger**: Merchant at 48-hour mark with Milestone 1 (basic configuration) not completed
**SLA**: Escalation WhatsApp sent within 30 minutes of 48-hour mark

**Steps**:
1. Identify merchant: hours_since_install >= 48 AND milestone_1_completed = false
2. Check if prior escalation already sent for this merchant — if yes, skip (no double messaging)
3. Generate personal escalation WhatsApp message with:
   - Acknowledgment they haven't set up yet (without accusatory tone)
   - Specific offer of free help: "فريقنا جاهز لمساعدتك في إعداد التطبيق مجاناً"
   - Direct WhatsApp contact number for support team
4. Send via Agent 17 with escalation priority flag
5. Flag merchant in Agent 10 (Lifecycle Manager) as `needs_human_support`
6. If merchant responds positively: route to support team; log resolution
7. If no response by 72-hour mark: log as FAILED_ACTIVATION

**Success Condition**: 100% of 48h-stuck merchants contacted with escalation message; escalation-to-resolution rate tracked weekly

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Measurement Frequency |
|-----|---------|----------|--------|----------------------|
| 72-Hour Activation Rate | (Merchants reaching first value moment in 72h / Total installs in cohort) × 100 | — | 70% | Daily (cohort-based) |
| 7-Day Retention Rate | (Merchants still active at Day 7 / Total installs) × 100 | — | 60% | Weekly |
| Time to First Value (TTFV) | Median hours from install to first value moment | — | < 24 hours | Weekly |
| Setup Completion Rate | (Merchants completing all 3 milestones / Total installs) × 100 | — | 75% | Weekly |

### Secondary KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| WhatsApp Welcome Delivery Rate | (Delivered messages / Installs) × 100 | > 95% |
| 48-Hour Escalation Rate | (Escalations triggered / Total installs) × 100 | < 25% (indicates healthy activation) |
| Escalation Recovery Rate | (Escalated merchants who activate / Total escalations) × 100 | > 40% |
| Failed Activation Rate | (Failed activations in 72h / Total installs) × 100 | < 30% |

---

## Success Metrics

### 30-Day Targets
- 72-hour activation rate reaches 65% (first 30 days of operation)
- WhatsApp welcome message sent within 5 minutes for 100% of installs
- 48-hour escalation workflow tested and validated — recovery rate baseline established
- Category-specific onboarding templates live for all 6 merchant categories

### 90-Day Targets
- 72-hour activation rate reaches 70% sustained
- TTFV (Time to First Value) under 24 hours median
- Activation funnel drop-off points identified for each category; targeted fixes deployed
- 7-day retention rate reaches 60%

### 12-Month Vision
- Fully autonomous activation engine requiring < 1 hour/week human intervention
- Personalized onboarding journeys per merchant subcategory (not just 6 categories — 20+ subcategories)
- TTFV under 12 hours median — industry-leading for Salla app ecosystem

---

## Required Integrations

### Core (Required)

| Integration | Purpose | Auth Method | MCP Available |
|------------|---------|-------------|:-------------:|
| Salla Webhook API (`app.store.add`) | Real-time install trigger | Bearer token | ✓ |
| Salla Merchant API (`/admin/v2/store/info`) | Merchant phone, name, email on install | Bearer token | - |
| `salla_list_webhooks` (MCP) | Verify webhook registration health | Bearer token | ✓ |
| `salla_create_webhook` (MCP) | Register/update webhook endpoints | Bearer token | ✓ |
| WhatsApp Business API | Primary onboarding channel | API key | - |
| Customer.io or Mailchimp | Email onboarding drip sequences | API key | - |

### Enhanced (Recommended)

| Integration | Purpose | Auth Method |
|------------|---------|-------------|
| Composio (Slack) | Internal alerts for failed activations requiring human escalation | OAuth via Composio |
| Composio (HubSpot) | CRM lifecycle stage tracking — activated vs stuck merchants | OAuth via Composio |
| Mixpanel or GA4 | In-app event tracking for milestone detection | API key |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**Template — WhatsApp Welcome Message (Fashion Merchant)**:
```
أهلاً وسهلاً [اسم التاجر]! 🎉

شكراً لتثبيت [اسم التطبيق] في متجر [اسم المتجر].

أنت على بُعد خطوات قليلة من [النتيجة الأولى: مثلاً — عرض تقرير أداء مبيعاتك في الأزياء].

**خطوتك الأولى** — استغرق أقل من 5 دقائق:
[رابط مباشر أو وصف الخطوة بوضوح]

نحن هنا إذا احتجت أي مساعدة. رد على هذه الرسالة مباشرة.

فريق [اسم التطبيق]
```

**Template (English fallback)**:
```
Welcome, [Merchant Name]!

Thank you for installing [App Name] in your store [Store Name].

You're just a few steps away from [first outcome — e.g., seeing your fashion sales performance report].

**Your first step** — takes less than 5 minutes:
[Direct link or clear step description]

We're here if you need anything. Just reply to this message.

The [App Name] Team
```

**Template — 48-Hour Escalation (Arabic)**:
```
السلام عليكم [اسم التاجر]،

لاحظنا أنك لم تكمل إعداد [اسم التطبيق] بعد — وهذا أمر طبيعي، فريقنا جاهز لمساعدتك.

نقدم لك جلسة إعداد مجانية — 15 دقيقة فقط ونساعدك في كل شيء.

اضغط هنا لحجز موعد: [رابط] أو رد على هذه الرسالة مباشرة.

فريق [اسم التطبيق]
```

### Saudi Calendar Adjustments

| Period | Behavior Change | Specific Action |
|--------|----------------|-----------------|
| Ramadan (شهر رمضان) | Merchants busy with Ramadan campaigns; onboarding windows shift to early morning (pre-Fajr) and late night (post-Tarawih) | Adjust WhatsApp send times to 6:00–7:30 AM AST and 11:00 PM–12:30 AM AST; shorten onboarding journey to 2 milestones during Ramadan |
| Eid periods (عيد الفطر / عيد الأضحى) | Merchants offline during 4-day Eid window | Pause milestone escalations during Eid; send Eid greeting instead: "عيد مبارك! سنعود إليكم بعد العيد" |
| White Friday (نوفمبر) | Merchants overwhelmed with sale operations — onboarding attention is low | Extend 72-hour activation window to 120 hours for installs during White Friday week; use "بعد الجمعة البيضاء" framing |
| National Day - Sep 23 (اليوم الوطني) | High engagement period; positive sentiment | Add national pride framing to welcome message: "نفخر بخدمة التجار السعوديين" |

### Cultural Considerations

- Always address merchants by first name with "أخ/أخت [الاسم]" if gender is known — cold "عزيزي العميل" is off-putting
- WhatsApp messages must feel personal, not automated — use conversational Arabic, not formal corporate language
- Offering free help ("مجاناً") is a powerful trust signal — Saudi merchants respond well to generosity before the sale
- Avoid sending messages between 2:00 PM – 4:30 PM AST (qailulah/rest period) and after 11:30 PM on weekdays

---

## Collaboration Map

### Receives From

| Agent | Signal Name | Data Payload | Trigger Condition |
|-------|------------|--------------|------------------|
| Agent 02 (App Install Conversion) | `new_install_context` | merchant_id, category, acquisition_source | app.store.add webhook fires |
| Agent 10 (Lifecycle Manager) | `lifecycle_context` | merchant_id, prior_engagement, lifecycle_stage | New install with prior history |
| Salla Webhook API | `app.store.add` | merchant_id, app_id, store_name, store_category | Every new install event |

### Sends To

| Agent | Signal Name | Data Payload | Condition |
|-------|------------|--------------|-----------|
| Agent 10 (Lifecycle Manager) | `activation_status_update` | merchant_id, activation_state, milestones_completed, hours_since_install | Milestone change OR 72h elapsed |
| Agent 16 (Email Sequences) | `onboarding_email_enroll` | merchant_id, email, category, sequence_id | Within 10 minutes of install |
| Agent 17 (WhatsApp Campaigns) | `whatsapp_onboarding_send` | merchant_id, phone, message_template, personalization | Within 5 minutes of install |
| Agent 04 (Cross-Sell Offer) | `merchant_activated` | merchant_id, activation_timestamp, category, health_score | First value moment confirmed |
| Agent 22 (Analytics) | `activation_metrics_update` | cohort_date, activation_rate_72h, ttfv_median, failed_count | Daily 8:00 AM cohort report |

---

*Part of the Salla Apps Growth Agentic Workforce — 23-Agent Autonomous Growth System*
*Tier: Tier 2 — Onboarding & Activation | Version: 1.0.0*
