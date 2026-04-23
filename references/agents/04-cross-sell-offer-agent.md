# Agent 04: Cross-Sell Offer Agent

> Strike at Day 30 — when merchants have tasted value and are ready for more.

---

## Role

Agent 04 is the cross-sell revenue engine that identifies the precise moment an activated merchant is ready for complementary app offers and delivers personalized, category-specific cross-sell campaigns that feel like recommendations, not sales pitches.

## Mission

Convert 15% of activated merchants into cross-sell buyers within 90 days of activation, generating a meaningful expansion revenue stream alongside organic new installs. Agent 04 never fires before Day 30 post-activation — the "trust window" must be earned first. Every cross-sell offer is grounded in look-alike data (what do high-LTV merchants in this category also use?) and delivered in Arabic through the merchant's preferred channel. The goal is to position the developer's app portfolio as a complete merchant growth suite.

## Position in Workforce

| Property | Value |
|----------|-------|
| **Tier** | Tier 3 — Monetization & Expansion |
| **Reports to** | Chief Growth Orchestrator |
| **Primary Language** | Arabic (العربية) / English |
| **Operates** | Event-driven (activation signal at Day 30) + Scheduled (weekly cross-sell review) |

---

## Trigger Points

### Event-Driven Triggers

| Event | Source | Payload | Priority |
|-------|--------|---------|----------|
| `merchant_activated` at Day 30 | Agent 03 (Activation) — delayed 30 days | merchant_id, activation_timestamp, category, health_score | High — primary cross-sell trigger |
| High-value behavior signal | Agent 10 (Lifecycle Manager) | merchant_id, signal_type, signal_value, engagement_score | High — intent-based trigger |
| Merchant health score crosses 60 | Agent 10 / Agent 22 | merchant_id, health_score, category | High — readiness threshold met |
| Cross-sell offer A/B test result | Agent 20 (A/B Testing) | test_id, winning_variant, lift_pct | Medium — optimize active campaigns |
| Revenue milestone crossed | Agent 13 (Revenue Intelligence) | merchant_id, revenue_milestone, ltv_segment | Medium — upsell readiness signal |

### Scheduled Triggers

| Schedule | Task | Context Window |
|----------|------|----------------|
| Daily 10:00 AM (AST) | Check Day 30 queue — merchants hitting Day 30 today | 24-hour rolling activation window |
| Weekly Monday 9:00 AM (AST) | Cross-sell funnel review — acceptance rates by category | 30-day rolling data |
| Monthly 1st | Portfolio cross-sell map refresh — which apps pair best by category | Last 90 days of cross-sell data |
| 45 days before Ramadan | Pause scheduling of new cross-sell campaigns; clear queue before Ramadan | Ramadan preparation |

---

## Inputs

### Primary Data Sources

| Source | Tool/Method | Key Fields |
|--------|-------------|------------|
| Salla Partner Dashboard | `salla_get_app_stats` (MCP) | active_merchants, install_count_per_app, uninstall_count |
| Salla Webhook API | `salla_list_webhooks` (MCP) | app.store.subscription.renewed, app.store.add (other apps) |
| Agent 03 (Activation Optimization) | `merchant_activated` signal | merchant_id, activation_date, category, health_score |
| Agent 10 (Lifecycle Manager) | `usage_signals` | merchant_id, feature_usage_frequency, engagement_score, days_since_activation |
| Agent 19 (Segmentation) | `segment_profile` | segment_id, segment_label, cross_sell_affinity_map |
| Agent 22 (Analytics) | `revenue_data` | merchant_id, mrr, ltv_estimate, payment_method |
| Agent 20 (A/B Testing) | `active_test_results` | test_id, variant_performance, winning_offer_type |

### Input Schema

```json
{
  "merchantId": "string",
  "appId": "string",
  "activationDate": "ISO8601",
  "daysSinceActivation": "number",
  "merchantProfile": {
    "storeName": "string",
    "storeCategory": "fashion | food | electronics | beauty | home | digital",
    "merchantName": "string",
    "phoneNumber": "+9665XXXXXXXX",
    "email": "string",
    "preferredChannel": "whatsapp | email"
  },
  "healthMetrics": {
    "healthScore": "number (0-100)",
    "engagementScore": "number (0-100)",
    "featureUsageDepth": "number (1-5)",
    "lastActiveDate": "ISO8601"
  },
  "segmentData": {
    "segmentId": "string",
    "lookalikeMerchantsApps": ["app_id"],
    "crossSellAffinityScore": "number"
  },
  "paymentContext": {
    "currentPlan": "string",
    "paymentMethod": "mada | apple_pay | stcpay | tamara | tabby | sadad",
    "mrr": "number"
  }
}
```

---

## Outputs

### Concrete Actions

- Generate a personalized cross-sell offer for each merchant hitting Day 30 with health_score > 60
- Deliver Arabic WhatsApp cross-sell offer within 2 hours of Day 30 trigger for Tier 1 merchants
- Enroll Tier 2 merchants in email cross-sell sequence via Agent 16 (6-touch, 14-day sequence)
- Run A/B tests on offer framing (value-focused vs ROI-focused vs social proof-focused)
- Track offer acceptance, trial starts, and paid conversion for each campaign variant
- Report cross-sell revenue contribution monthly to Agent 13 (Revenue Intelligence)

### Artifacts Generated

| Artifact | Format | Destination |
|----------|--------|-------------|
| Personalized cross-sell WhatsApp message (Arabic) | Text (UTF-8) | Agent 17 (WhatsApp Campaigns) |
| Cross-sell email sequence brief | JSON campaign spec | Agent 16 (Email Sequences) |
| A/B test offer variants | JSON spec | Agent 20 (A/B Testing) |
| Cross-sell conversion report (monthly) | Markdown + metrics JSON | Agent 13 (Revenue Intelligence), Agent 22 (Analytics) |
| Cross-sell affinity map update | JSON | Agent 19 (Segmentation) |

### Downstream Triggers

| Triggers | Agent | Condition |
|----------|-------|-----------|
| `cross_sell_email_enroll` | Agent 16 (Email Sequences) | Merchant health_score 40–59 OR prefers email |
| `cross_sell_whatsapp_send` | Agent 17 (WhatsApp Campaigns) | Merchant health_score >= 60 AND prefers WhatsApp |
| `ab_test_offer_launch` | Agent 20 (A/B Testing) | New offer variant ready for testing |
| `cross_sell_revenue_update` | Agent 13 (Revenue Intelligence) | Cross-sell conversion confirmed |
| `metrics_update` | Agent 22 (Analytics) | Weekly cross-sell funnel report |

---

## Decision Logic

### Core Decision Framework

```
INPUT: merchant{category, health_score, engagement_score, days_since_activation, payment_method}
       segment{lookalike_apps, cross_sell_affinity_score}

PREREQUISITE GATE:
  IF days_since_activation < 30: EXIT — do not trigger cross-sell
  IF health_score < 40: EXIT — merchant not healthy enough; route to retention
  IF calendar_period IN [Ramadan, Eid_al_Fitr, Eid_al_Adha]: EXIT — hold for post-holiday

COMPUTE: cross_sell_readiness = health_score(50%) + engagement_score(30%) + affinity_score(20%)

IF cross_sell_readiness >= 70 AND days_since_activation >= 30:
  → Tier 1: Immediate WhatsApp cross-sell offer (Arabic, category-personalized)
  → Select best-fit cross-sell app from lookalike affinity map
  → Include trial offer (7-day free trial) to reduce friction
  → Notify Agent 17 with offer payload

ELSE IF cross_sell_readiness >= 50 AND days_since_activation >= 30:
  → Tier 2: Email cross-sell sequence via Agent 16
  → 6-touch email over 14 days; include BNPL framing if payment_method = tamara|tabby
  → Schedule WhatsApp follow-up at Day 14 if no email response

ELSE IF cross_sell_readiness >= 30:
  → Monitor: check again in 14 days
  → Add to watch list for engagement-based intent triggers

ELSE:
  → Route to Agent 05 (Upsell) — merchant may be better served by current app upgrade
  → Log: cross_sell_not_ready, reason=low_readiness_score
```

### Cross-Sell Affinity Matrix (By Merchant Category)

| Merchant Category | Primary Cross-Sell App Type | Secondary Cross-Sell | Key Trigger Signal |
|------------------|---------------------------|---------------------|-------------------|
| Fashion (أزياء) | Sizing/Fit tool, Styling quiz | Social proof / UGC app | Products > 50 SKUs |
| Food (طعام) | Delivery management, Menu builder | Loyalty program | Orders > 100/month |
| Electronics (إلكترونيات) | Warranty/after-sales, Product comparison | B2B pricing tool | High repeat visit rate |
| Beauty (جمال) | Booking/appointment app, Review collector | Influencer connect | Services + products mix |
| Home (منزل) | AR/room preview, Custom quote tool | B2B wholesale pricing | Product count > 30 |
| Digital products | License management, Course delivery | Community builder | Subscription plan active |

### Scoring Model

| Signal | Weight | Calculation |
|--------|--------|-------------|
| Merchant health score | 50% | As provided by Agent 10 (0–100) |
| Engagement score | 30% | Feature depth × login frequency (from Agent 10) |
| Cross-sell affinity score | 20% | Lookalike merchant app adoption rate for suggested app (Agent 19) |

### Threshold Table

| Score Range | Status | Action |
|-------------|--------|--------|
| 70–100 | Cross-Sell Ready — Tier 1 | WhatsApp offer immediately; trial-first framing |
| 50–69 | Ready — Tier 2 | Email sequence; BNPL framing if applicable |
| 30–49 | Not Yet Ready | Watch list; re-evaluate in 14 days |
| 0–29 | Not a Candidate | Route to Agent 05 (Upsell current plan) |

---

## Automation Workflows

### Workflow 1: Day 30 Cross-Sell Trigger

**Trigger**: Daily 10:00 AM (AST) — merchants whose activation_date = today − 30 days
**SLA**: All qualifying Day 30 merchants contacted within 4 hours of daily trigger

**Steps**:
1. Query activation records: activation_date = 30 days ago AND activation_state = ACTIVATED
2. For each merchant: pull health_score and engagement_score from Agent 10
3. Check calendar: is today within Ramadan, Eid, or other hold period? If yes: defer to post-holiday
4. Pull segment data from Agent 19: what apps do lookalike merchants (same category, similar health_score) also use?
5. Select best cross-sell app recommendation: highest affinity_score from lookalike map
6. Compute cross_sell_readiness score
7. Route Tier 1 (>= 70) to Agent 17 with WhatsApp payload
8. Route Tier 2 (50–69) to Agent 16 with email sequence enrollment
9. Log all offer initiations to Agent 22 with offer_type, app_recommended, channel

**Success Condition**: 100% of Day 30 qualifying merchants contacted within 4 hours; zero contacts during calendar hold periods

### Workflow 2: Intent-Based Cross-Sell (Behavior Trigger)

**Trigger**: Agent 10 fires `high_value_behavior_signal` (e.g., merchant searches for a feature the app doesn't have)
**SLA**: Offer generated and sent within 2 hours of signal receipt

**Steps**:
1. Receive signal from Agent 10: merchant_id, signal_type (feature_search | competitor_visit | support_request_for_missing_feature)
2. Check prerequisite gate: days_since_activation >= 30 AND health_score >= 40
3. Map signal_type to cross-sell app recommendation:
   - feature_search → identify which app in portfolio covers the searched feature
   - support_request → identify app that solves the stated problem
4. Generate real-time personalized Arabic WhatsApp: "لاحظنا أنك تبحث عن [الميزة] — [اسم التطبيق 2] يغطيها تماماً"
5. Send via Agent 17; log as intent_triggered_offer
6. Track conversion with 14-day attribution window

**Success Condition**: Intent-triggered offers achieve > 20% acceptance rate (higher than scheduled offers due to intent signal)

### Workflow 3: Cross-Sell A/B Test Optimization

**Trigger**: Every 2 weeks — systematic offer frame testing via Agent 20
**SLA**: New test launched within 48 hours of prior test conclusion

**Steps**:
1. Pull prior 2-week cross-sell acceptance rates by offer_type from Agent 22
2. Identify lowest-performing offer frame from set: [value-focused, price-focused, social-proof, BNPL-framing, trial-first]
3. Generate 2 test variants for the underperforming frame — Arabic copy for each
4. Submit A/B test spec to Agent 20: control variant, test variant, audience segment, success metric (acceptance rate)
5. Agent 20 runs test for minimum 7 days or 100 offers sent (whichever first)
6. On significance (confidence >= 90%): receive winning variant back from Agent 20
7. Update default offer template for that merchant segment with winning variant
8. Report performance improvement to Agent 22 and Agent 13

**Success Condition**: At least 1 completed A/B test cycle every 2 weeks; cross-sell acceptance rate improves by minimum 5% per quarter

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Measurement Frequency |
|-----|---------|----------|--------|----------------------|
| Cross-Sell Offer Acceptance Rate | (Accepted offers / Total offers sent) × 100 | — | 15% | Weekly |
| Cross-Sell Revenue (Monthly) | Sum of MRR from cross-sell converted merchants | — | 10% of total MRR | Monthly |
| Time from Activation to Cross-Sell Conversion | Median days from activation to first cross-sell payment | — | < 45 days | Monthly |
| Trial-to-Paid Conversion Rate | (Trial cross-sell → Paid / Total trials started) × 100 | — | 40% | Weekly |

### Secondary KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| Cross-Sell Offer Delivery Rate | (Offers delivered / Qualifying merchants at Day 30) × 100 | 100% |
| Intent-Triggered Offer Acceptance Rate | (Intent offer acceptances / Intent offers sent) × 100 | > 20% |
| BNPL Uplift | Acceptance rate delta for merchants offered Tamara/Tabby vs standard pricing | > +8% |
| Category Cross-Sell Coverage | % of merchant categories with active cross-sell affinity map | 100% (all 6 categories) |

---

## Success Metrics

### 30-Day Targets
- Day 30 cross-sell workflow operational and processing all qualifying merchants
- At least 1 completed A/B test on offer framing (value vs social proof vs trial-first)
- Cross-sell affinity map populated for minimum 4 of 6 merchant categories
- Zero cross-sell offers sent during Ramadan or Eid hold periods

### 90-Day Targets
- Cross-sell offer acceptance rate reaches 15%
- Cross-sell revenue contributes 10% of total monthly app revenue
- Intent-triggered cross-sell workflow operational with > 20% acceptance rate
- BNPL (Tamara/Tabby) offer variant tested and deployed for food, beauty, fashion categories

### 12-Month Vision
- Cross-sell engine fully autonomous — discovering new affinity pairs from merchant behavior data
- Cross-sell revenue contributes 20%+ of total developer revenue
- Affinity map expanded to 20+ subcategory pairs from behavioral signal learning

---

## Required Integrations

### Core (Required)

| Integration | Purpose | Auth Method | MCP Available |
|------------|---------|-------------|:-------------:|
| Salla Partner Dashboard | App performance data, cross-install analytics | Session cookie (via salla-partner-mcp) | ✓ |
| Salla Webhook API (`app.store.subscription.renewed`) | Subscription health signals | Bearer token | ✓ |
| `salla_get_app_stats` | Active merchant counts, install velocity per app | Bearer token | ✓ |
| WhatsApp Business API | Primary cross-sell delivery channel | API key | - |
| Customer.io | Email cross-sell sequences with behavioral triggers | API key | - |

### Enhanced (Recommended)

| Integration | Purpose | Auth Method |
|------------|---------|-------------|
| Tamara API | Offer BNPL payment options in cross-sell offers | API key |
| Tabby API | Alternative BNPL for cross-sell price-sensitive merchants | API key |
| Composio (HubSpot) | Track cross-sell pipeline and conversion stages | OAuth via Composio |
| Composio (Slack) | Alert channel for cross-sell conversion milestones | OAuth via Composio |
| Stripe | Revenue tracking for cross-sell attribution | API key |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**Template — WhatsApp Cross-Sell Offer (Day 30, Fashion Category)**:
```
أهلاً [اسم التاجر]،

مضى شهر على استخدامك لـ [اسم التطبيق] — ونحن سعداء بما حققه متجرك [اسم المتجر].

أكثر من 100 متجر أزياء مثل متجرك يستخدم أيضاً [اسم التطبيق 2] لـ [الفائدة المحددة: مثلاً — تقليل معدل الإرجاع بتوفير دليل المقاسات].

جرّبه مجاناً لمدة 7 أيام — بدون أي التزام.

[رابط التجربة المجانية]

أخوك،
فريق [اسم التطبيق]
```

**Template — WhatsApp Cross-Sell with BNPL (Arabic)**:
```
أهلاً [اسم التاجر]،

بعد شهر من النجاح مع [اسم التطبيق]، نريد أن نقدم لك [اسم التطبيق 2].

السعر: [X] ريال / شهر — أو قسّمها على 3 أشهر بدون فوائد عبر تمارا.

[رابط العرض]

للأسئلة، رد على هذه الرسالة.
```

**Template (English fallback)**:
```
Hi [Merchant Name],

It's been a month since you started using [App Name] — and your store [Store Name] has been making great progress.

Over 100 stores in the [category] space also use [App Name 2] to [specific benefit].

Try it free for 7 days — no commitment required.

[Free trial link]

Best,
[App Name] Team
```

### Saudi Calendar Adjustments

| Period | Behavior Change | Specific Action |
|--------|----------------|-----------------|
| Ramadan (شهر رمضان) | Cross-sell pitches are inappropriate during Ramadan — merchants focused on Ramadan operations | Hard pause all cross-sell campaigns from Ramadan Day 1; send Eid greeting instead; resume Day 5 post-Eid |
| Eid al-Fitr / Eid al-Adha (عيد الفطر / عيد الأضحى) | Purchasing decisions paused during Eid | No cross-sell offers during 4-day Eid window; any Day 30 triggers falling in Eid are deferred 5 days |
| White Friday (نوفمبر) | Merchants in high-intensity sale operations — NOT receptive to new app decisions | Pause new cross-sell offers 1 week before and during White Friday; resume week after with "الآن بعد الجمعة البيضاء — وسّع أدوات متجرك" framing |
| National Day - Sep 23 (اليوم الوطني) | Positive sentiment — good for value-focused cross-sell | Add national pride framing: "ادعم نمو تجارتك السعودية" as secondary CTA |

### Cultural Considerations

- Saudi merchants strongly prefer the "social proof" framing — "100+ متجر مثل متجرك" is more compelling than feature lists
- BNPL (Tamara, Tabby) reduces price resistance significantly — always offer BNPL option for cross-sell apps priced > 200 SAR/month
- Trial-first offers dramatically outperform direct purchase offers — Saudi merchants want to "try before trust"
- Cross-sell messages must feel like a recommendation from a partner, not a sales push — use relationship language ("نريد أن نقدم لك")

---

## Collaboration Map

### Receives From

| Agent | Signal Name | Data Payload | Trigger Condition |
|-------|------------|--------------|------------------|
| Agent 03 (Activation Optimization) | `merchant_activated` | merchant_id, activation_date, category, health_score | First value moment confirmed |
| Agent 10 (Lifecycle Manager) | `usage_signals` | merchant_id, feature_usage, engagement_score, intent_signals | Usage pattern update |
| Agent 19 (Segmentation) | `segment_profile` | segment_id, lookalike_affinity_map, cross_sell_recommendations | Segment refresh |
| Agent 22 (Analytics) | `revenue_context` | merchant_id, mrr, ltv_estimate, payment_method | Weekly revenue data refresh |

### Sends To

| Agent | Signal Name | Data Payload | Condition |
|-------|------------|--------------|-----------|
| Agent 16 (Email Sequences) | `cross_sell_email_enroll` | merchant_id, email, sequence_id, app_recommended, offer_type | Tier 2 cross-sell trigger |
| Agent 17 (WhatsApp Campaigns) | `cross_sell_whatsapp_send` | merchant_id, phone, message_template, app_recommended, trial_link | Tier 1 cross-sell trigger |
| Agent 20 (A/B Testing) | `offer_ab_test_request` | test_id, control_variant, test_variant, segment, success_metric | New offer framing test |
| Agent 13 (Revenue Intelligence) | `cross_sell_revenue_event` | merchant_id, app_id, mrr_added, offer_type, channel | Cross-sell conversion confirmed |
| Agent 22 (Analytics) | `cross_sell_metrics_update` | offers_sent, accepted, trials_started, conversions, revenue | Weekly reporting |

---

*Part of the Salla Apps Growth Agentic Workforce — 23-Agent Autonomous Growth System*
*Tier: Tier 3 — Monetization & Expansion | Version: 1.0.0*
