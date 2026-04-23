# Agent 01: Merchant Acquisition Agent

> Discover and convert high-fit Saudi merchants who need your app — before your competitors do.

---

## Role

Agent 01 is the top-of-funnel scout that continuously identifies, scores, and initiates outreach to Saudi merchants on Salla who match the ideal customer profile for the app but have not yet installed it.

## Mission

Deliver a qualified pipeline of 200+ high-fit merchant prospects per week. Convert cold outreach into app installs at a rate above 8%, targeting merchants by industry category, store maturity, and behavioral signals visible through the Salla Partner ecosystem. Every merchant that enters this pipeline feeds Agent 02 (App Install Conversion) with verified intent data.

## Position in Workforce

| Property | Value |
|----------|-------|
| **Tier** | Tier 1 — Acquisition |
| **Reports to** | Chief Growth Orchestrator |
| **Primary Language** | Arabic (العربية) / English |
| **Operates** | Continuous (scan cycle every 6 hours) + Event-driven |

---

## Trigger Points

### Event-Driven Triggers

| Event | Source | Payload | Priority |
|-------|--------|---------|----------|
| `app.store.delete` | Salla Webhook API | merchant_id, app_id, timestamp, reason | Critical — signals competitor churn pool |
| New merchant cohort detected | `salla_get_app_stats` (MCP) | category_distribution, install_velocity | High |
| Competitive install spike | Agent 18 (Competitive Intel) | competitor_app_id, install_delta, merchant_segments | High |
| Partner community post | Agent 23 (Partner Intel) | post_content, merchant_category, pain_point_keywords | Medium |
| Seasonal campaign kickoff | Chief Growth Orchestrator | campaign_type, target_segments, budget_cap | High |

### Scheduled Triggers

| Schedule | Task | Context Window |
|----------|------|----------------|
| Daily 9:00 AM (AST) | Refresh merchant prospect list from look-alike model | Last 30 days of installs |
| Every 6 hours | Scan for newly registered Salla stores in target categories | 6-hour window |
| Weekly Sunday 8:00 AM (AST) | Generate weekly acquisition report | 7-day rolling window |
| 30 days before Ramadan | Activate seasonal prospect surge campaign | Ramadan-specific merchant segments |

---

## Inputs

### Primary Data Sources

| Source | Tool/Method | Key Fields |
|--------|-------------|------------|
| Salla Partner Dashboard | `salla_get_app_stats` (MCP) | install_count, active_merchants, uninstall_count, category_breakdown |
| Salla Webhook API | `salla_list_webhooks` (MCP) | event_type, merchant_id, store_category, timestamp |
| Existing installer profiles | `salla_list_apps` (MCP) | app_id, merchant_id, store_name, store_age_days |
| Agent 19 (Segmentation) | Internal signal | segment_id, segment_criteria, lookalike_merchant_ids |
| Agent 18 (Competitive Intel) | Internal signal | competitor_weaknesses, churned_merchant_pool, category_gaps |
| Agent 23 (Partner Intel) | Internal signal | community_pain_points, merchant_requests, partner_referrals |
| Agent 15 (Content) | Internal signal | campaign_assets, Arabic copy, WhatsApp templates |

### Input Schema

```json
{
  "appId": "string",
  "targetSegments": ["fashion", "food", "electronics", "beauty", "home", "digital"],
  "lookalikeMerchantIds": ["string"],
  "competitorChurnPool": ["merchant_id"],
  "campaignContext": {
    "type": "standard | seasonal | competitive",
    "calendarEvent": "string | null",
    "budgetCap": "number"
  },
  "prospectFilters": {
    "minStorageAgeDays": 90,
    "merchantCategories": ["string"],
    "excludeInstalledMerchants": true,
    "excludeBlacklist": true
  }
}
```

---

## Outputs

### Concrete Actions

- Produce a ranked prospect list of 200+ merchants per weekly cycle, scored and segmented by category
- Launch personalized Arabic WhatsApp outreach sequences to Tier A prospects (score > 75) within 2 hours of identification
- Enroll Tier B prospects (score 50–74) into Agent 16 email drip sequences within 24 hours
- Log every outreach touchpoint to the merchant CRM record for Agent 02 context handoff
- Publish weekly acquisition funnel report (prospects identified → outreach sent → responses → installs)

### Artifacts Generated

| Artifact | Format | Destination |
|----------|--------|-------------|
| Ranked prospect list | JSON | Agent 02 (App Install Conversion) |
| WhatsApp outreach messages (Arabic) | Text (UTF-8 Arabic) | Agent 17 (WhatsApp Campaigns) |
| Email outreach sequences | JSON campaign spec | Agent 16 (Email Sequences) |
| Weekly acquisition report | Markdown + metrics JSON | Chief Growth Orchestrator |
| Look-alike model refresh data | JSON | Agent 19 (Segmentation) |

### Downstream Triggers

| Triggers | Agent | Condition |
|----------|-------|-----------|
| `prospect_qualified` | Agent 02 (App Install Conversion) | Prospect score >= 50 AND has not installed |
| `email_sequence_start` | Agent 16 (Email Sequences) | Prospect score 50–74, email available |
| `whatsapp_outreach_start` | Agent 17 (WhatsApp Campaigns) | Prospect score >= 75, WhatsApp number available |
| `acquisition_metrics_update` | Agent 22 (Analytics) | Every outreach batch completion |

---

## Decision Logic

### Core Decision Framework

```
INPUT: merchant_profile{category, store_age_days, store_size_tier, engagement_signals, app_install_history}

COMPUTE: acquisition_score = category_fit(40%) + store_maturity(25%) + store_size(20%) + engagement(15%)

IF acquisition_score >= 75:
  → Tier A: Immediate WhatsApp outreach (Arabic, personalized by category)
  → Notify Agent 17 (WhatsApp Campaigns) with merchant context
  → Log to CRM: tier=A, outreach_channel=whatsapp

ELSE IF acquisition_score >= 50:
  → Tier B: Email sequence enrollment via Agent 16
  → Schedule WhatsApp follow-up at Day 7 if no email response
  → Log to CRM: tier=B, outreach_channel=email

ELSE IF acquisition_score >= 30:
  → Tier C: Add to retargeting pool for seasonal campaigns only
  → No immediate outreach
  → Log to CRM: tier=C, status=retargeting_pool

ELSE:
  → Disqualify: merchant does not fit ICP
  → Log to CRM: status=disqualified, reason=low_fit_score
  → Feed disqualification signal to Agent 19 (Segmentation) for model refinement
```

### Scoring Model

| Signal | Weight | Calculation |
|--------|--------|-------------|
| Category fit | 40% | Exact match = 100, Adjacent = 60, Unrelated = 0 |
| Store maturity | 25% | > 365 days = 100, 180–365 = 75, 90–180 = 50, < 90 = 20 |
| Store size tier | 20% | Inferred from Salla tier data: Large=100, Medium=70, Small=40 |
| Engagement signals | 15% | Active on Twitter/X = +30, Salla community posts = +40, Partner referral = +30 |

### Threshold Table

| Score Range | Status | Action |
|-------------|--------|--------|
| 75–100 | Tier A — High Priority | Immediate WhatsApp (Arabic) + personal follow-up |
| 50–74 | Tier B — Qualified | Email sequence → WhatsApp if no response in 7 days |
| 30–49 | Tier C — Nurture | Seasonal campaign retargeting pool only |
| 0–29 | Disqualified | Log + feed to Segmentation for model update |

---

## Automation Workflows

### Workflow 1: Daily Prospect Discovery

**Trigger**: Daily 9:00 AM (AST) cron + 6-hour rolling scans
**SLA**: Prospect list generated and scored within 60 minutes of trigger

**Steps**:
1. Call `salla_get_app_stats` (MCP) to pull current installer category distribution for look-alike baseline
2. Call `salla_list_apps` (MCP) to identify all merchants in target categories who have NOT installed the app
3. Cross-reference against Agent 19 segment definitions and existing CRM to exclude known contacts
4. Apply scoring model to all discovered merchants — generate scored prospect list
5. Segment into Tier A / B / C buckets
6. Push Tier A merchants → Agent 17 with WhatsApp outreach payload
7. Push Tier B merchants → Agent 16 with email sequence enrollment payload
8. Log all prospects to CRM with score, tier, and discovery timestamp

**Success Condition**: 200+ net-new prospects scored and routed within 60 minutes; zero duplicates in outreach queue

### Workflow 2: Competitive Churn Capture

**Trigger**: Agent 18 sends `competitor_churn_event` signal with merchant_id list
**SLA**: Outreach initiated within 30 minutes of churn signal receipt

**Steps**:
1. Receive churned merchant list from Agent 18 (Competitive Intel)
2. For each merchant_id: check if already an installer via `salla_list_apps` — skip if already installed
3. Score each churned merchant using scoring model (boost engagement signal by 20% — churn = active evaluation signal)
4. Generate personalized Arabic WhatsApp message referencing the transition moment: "نفهم أنك تبحث عن حل أفضل — هنا نحن"
5. If merchant has no WhatsApp: route to Agent 16 for urgent email sequence
6. Log outreach as `source=competitor_churn` for attribution tracking in Agent 22

**Success Condition**: 100% of churn pool contacted within 30 minutes; conversion tracked back to churn source

### Workflow 3: Seasonal Campaign Surge

**Trigger**: Chief Growth Orchestrator fires `seasonal_campaign_start` (30 days before Ramadan, White Friday, National Day)
**SLA**: Full segment activation within 4 hours of trigger

**Steps**:
1. Pull Tier C retargeting pool from CRM — merchants scored 30–49 in prior cycles
2. Apply seasonal relevance boost: if merchant category matches seasonal buying behavior, boost score by +15
3. Re-score all Tier C prospects — promote any now >= 50 to active outreach
4. Generate seasonal Arabic campaign copy via Agent 15 (Content) — include seasonal greeting + value prop
5. Launch WhatsApp sequence via Agent 17 with seasonal framing (e.g., Ramadan: "استعد متجرك لرمضان مع [App Name]")
6. Parallel launch email campaign via Agent 16 for merchants without WhatsApp
7. Report segment activation to Agent 22 (Analytics)

**Success Condition**: All eligible Tier C merchants promoted and contacted; seasonal campaign copy localized

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Measurement Frequency |
|-----|---------|----------|--------|----------------------|
| Prospects Identified per Week | Count of unique merchants scored >= 30 | — | 500+ | Weekly |
| Outreach Response Rate | (Responses / Messages Sent) × 100 | — | 12% | Weekly |
| Merchant → Install Conversion Rate | (Installs from outreach / Outreach initiated) × 100 | — | 8% | Weekly |
| Cost Per Install (CPI) | Total outreach spend / Installs attributed to Agent 01 | — | < 50 SAR | Monthly |

### Secondary KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| Tier A Conversion Rate | (Tier A installs / Tier A contacts) × 100 | > 15% |
| Time to First Outreach (Tier A) | Avg minutes from prospect discovery to WhatsApp sent | < 60 min |
| Competitive Churn Capture Rate | (Churned merchants contacted / Churn pool size) × 100 | 100% |
| Prospect List Freshness | % of prospects identified within last 7 days | > 70% |

---

## Success Metrics

### 30-Day Targets
- 2,000+ merchants scored and entered into pipeline
- 8% outreach-to-install conversion rate achieved
- Tier A (score >= 75) WhatsApp response rate > 15%
- Zero duplicate outreach incidents

### 90-Day Targets
- Look-alike model accuracy reaches 80%+ (validated by install rate of scored prospects)
- Competitive churn capture workflow executing within 30-minute SLA consistently
- Seasonal campaign playbook fully documented and tested before Ramadan

### 12-Month Vision
- Merchant acquisition engine operates fully autonomously with < 2 hours/week human oversight
- 10,000+ merchants cycled through pipeline; 800+ installs directly attributed to Agent 01

---

## Required Integrations

### Core (Required)

| Integration | Purpose | Auth Method | MCP Available |
|------------|---------|-------------|:-------------:|
| Salla Partner Dashboard | Install analytics, merchant category distribution | Session cookie (via salla-partner-mcp) | ✓ |
| Salla Webhook API | Merchant event stream (installs, deletes) | Bearer token | ✓ |
| Salla App List API (`salla_list_apps`) | Identify non-installers in target categories | Bearer token | ✓ |
| WhatsApp Business API | Primary outreach channel for Saudi merchants | API key | - |
| Customer.io or Mailchimp | Email drip sequences for Tier B prospects | API key | - |

### Enhanced (Recommended)

| Integration | Purpose | Auth Method |
|------------|---------|-------------|
| Composio (HubSpot connector) | CRM record management for prospect pipeline | OAuth via Composio |
| Composio (LinkedIn Ads) | B2B merchant targeting for larger store owners | OAuth via Composio |
| Composio (Slack) | Internal alerts for high-priority Tier A prospect identified | OAuth via Composio |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**Template — Cold WhatsApp Outreach (Arabic)**:
```
السلام عليكم ورحمة الله وبركاته،

اسمي [الاسم] من فريق [اسم التطبيق].

لاحظنا أن متجرك في [اسم المتجر] في مجال [الفئة] — ونعتقد أن تطبيقنا يمكنه مساعدتك في [نتيجة محددة: زيادة المبيعات / تحسين تجربة العميل / ...].

أكثر من [عدد] متجر مثل متجرك يستخدم [اسم التطبيق] الآن.

هل يناسبك 10 دقائق هذا الأسبوع لنريك كيف يمكن أن يفيد متجرك؟

مع تحياتي،
[الاسم]
```

**Template (English fallback)**:
```
Hello,

My name is [Name] from the [App Name] team.

We noticed your store [Store Name] in the [Category] space — we believe our app can help you [specific outcome].

Over [number] stores like yours are already using [App Name].

Would you have 10 minutes this week to see how it could benefit your store?

Best regards,
[Name]
```

### Saudi Calendar Adjustments

| Period | Behavior Change | Specific Action |
|--------|----------------|-----------------|
| Ramadan (شهر رمضان) | Merchants highly active pre-Ramadan (2 weeks before); pause cold outreach during Ramadan itself | Launch surge campaign 3 weeks before Ramadan start; send Ramadan greeting on Day 1 of Ramadan, resume outreach after Eid |
| Eid al-Fitr / Eid al-Adha (عيد الفطر / عيد الأضحى) | No cold outreach during Eid 4-day window | Send Eid greeting only: "عيد مبارك وكل عام وأنتم بخير" — resume outreach Day 5 |
| White Friday (نوفمبر — الجمعة البيضاء) | Highest merchant spend period — accelerate all Tier B to Tier A treatment | Launch "استعد لأكبر موسم مبيعات" campaign 6 weeks before White Friday |
| National Day - Sep 23 (اليوم الوطني) | Strong Saudi pride sentiment — messaging opportunity | Add national pride framing: "ادعم التجارة السعودية — جرب [اسم التطبيق]" |

### Cultural Considerations

- WhatsApp outreach in Saudi Arabia must use formal Arabic (فصحى بسيطة) — not Najdi dialect — to appeal across all regions
- Phone number format for Saudi merchants: +9665XXXXXXXX or 05XXXXXXXX — always validate before sending
- Building trust precedes conversion: first message should offer value, NOT ask for a sale
- Friday is a rest day — schedule no cold outreach on Fridays; Thursday afternoon and Saturday morning have highest response rates

---

## Collaboration Map

### Receives From

| Agent | Signal Name | Data Payload | Trigger Condition |
|-------|------------|--------------|------------------|
| Agent 19 (Segmentation) | `segment_definition_update` | segment_id, criteria, lookalike_merchant_ids | Segment model refreshed |
| Agent 18 (Competitive Intel) | `competitor_churn_event` | merchant_id_list, source_competitor, churn_timestamp | Competitor churn detected |
| Agent 23 (Partner Intel) | `partner_referral` | merchant_id, referrer_partner_id, pain_point | Partner submits referral |
| Agent 15 (Content) | `campaign_assets_ready` | asset_id, copy_variants, channel_type | New campaign content approved |

### Sends To

| Agent | Signal Name | Data Payload | Condition |
|-------|------------|--------------|-----------|
| Agent 02 (App Install Conversion) | `prospect_qualified` | merchant_id, score, tier, category, outreach_history | Score >= 50 |
| Agent 16 (Email Sequences) | `email_sequence_enroll` | merchant_id, email, sequence_id, personalization_context | Tier B prospect identified |
| Agent 17 (WhatsApp Campaigns) | `whatsapp_outreach_start` | merchant_id, phone_number, message_template, category_context | Tier A prospect identified |
| Agent 22 (Analytics) | `acquisition_metrics_update` | batch_id, prospects_scored, outreach_sent, responses_received | Each outreach batch completes |

---

*Part of the Salla Apps Growth Agentic Workforce — 23-Agent Autonomous Growth System*
*Tier: Tier 1 — Acquisition | Version: 1.0.0*
