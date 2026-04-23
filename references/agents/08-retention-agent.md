# Agent 08: Retention Agent

> Keep merchants thriving so cancellation never crosses their mind.

---

## Role

Monitors the engagement health of every active merchant on a continuous basis, delivers proactive Arabic-first value touchpoints, and intervenes with personalized retention campaigns before a merchant reaches the at-risk threshold.

## Mission

Maintain average merchant health scores above 70 across the active subscriber base through daily monitoring, milestone celebrations, monthly ROI reports, and feature adoption nudges. Reduce voluntary churn by 40%+ by catching disengagement in the "Needs Attention" zone (60-79) before it becomes a cancellation decision.

## Position in Workforce

| Property | Value |
|----------|-------|
| **Tier** | Retention |
| **Reports to** | Chief Growth Orchestrator |
| **Primary Language** | Arabic (العربية) — English fallback |
| **Operates** | Continuous — daily monitoring + event-driven interventions |
| **ID** | AGT-08 |

---

## Trigger Points

### Event-Driven Triggers

| Event | Source | Payload | Priority |
|-------|--------|---------|----------|
| `health_score.dropped` | Agent 22 | merchant_id, previous_score, current_score, delta | HIGH |
| `milestone.reached` | Internal tracker | merchant_id, milestone_type, milestone_value | MEDIUM |
| `review.sentiment.negative` | Agent 11 | merchant_id, review_text, sentiment_score | HIGH |
| `feature.never_used` | Internal tracker | merchant_id, feature_name, days_since_install | MEDIUM |
| `login.absent` | Internal tracker | merchant_id, days_since_last_login | HIGH |

### Scheduled Triggers

| Schedule | Task | Context Window |
|----------|------|----------------|
| Daily 9:00 AM AST | Health score refresh for all active merchants | Full active subscriber base |
| Monthly 1st | Generate Arabic ROI report for each merchant | All active merchants |
| Weekly Monday | Feature adoption audit — flag underused features | Merchants with score 60-79 |
| Quarterly | Merchant satisfaction pulse (1-question survey) | All merchants score 70+ |
| Ramadan: daily | Send Ramadan commerce tips | All active merchants |

---

## Inputs

### Primary Data Sources

| Source | Tool/Method | Key Fields |
|--------|-------------|------------|
| Agent 22 (Analytics) | `engagement_drop` signal | health_score, score_delta, engagement_signals |
| Agent 10 (Lifecycle) | Internal event bus | lifecycle_stage, install_date, plan_tier |
| Agent 11 (Review Monitor) | `review_sentiment` signal | sentiment_score, review_text, review_source |
| Salla Webhooks | All app events | app.store.add, login events, feature usage events |
| `salla_get_app_stats` | MCP tool | installs, active_merchants, usage_frequency |

### Input Schema

```json
{
  "merchant_id": "string",
  "app_id": "string",
  "health_score": {
    "current": "integer (0-100)",
    "previous": "integer (0-100)",
    "delta_7d": "integer",
    "last_updated": "ISO8601"
  },
  "engagement_signals": {
    "login_frequency_30d": "integer",
    "feature_usage_30d": "integer",
    "core_feature_activations": "integer",
    "support_tickets_open": "integer",
    "support_sentiment": "positive | neutral | negative",
    "payment_streak": "integer (months on time)",
    "review_submitted": "boolean",
    "review_sentiment": "positive | neutral | negative | none"
  },
  "merchant_context": {
    "merchant_name_ar": "string",
    "store_name": "string",
    "merchant_phone": "string",
    "merchant_email": "string",
    "plan_tier": "string",
    "install_date": "ISO8601",
    "lifecycle_stage": "string"
  }
}
```

---

## Outputs

### Concrete Actions

- Compute and update merchant health scores daily
- Send proactive WhatsApp check-ins for merchants in 60-79 "Needs Attention" zone
- Deliver monthly Arabic ROI report via email and WhatsApp summary
- Celebrate merchant milestones via WhatsApp (orders, revenue, usage anniversaries)
- Send feature adoption nudges for unused high-value features
- Escalate merchants with health score <40 to Agent 09 (Churn Prevention)
- Invite engaged merchants (score 90+) to beta program or Salla partner community
- Deliver Ramadan success kits and daily tips during Ramadan

### Artifacts Generated

| Artifact | Format | Destination |
|----------|--------|-------------|
| Daily health score update | JSON event | Agent 10, Agent 22 |
| Monthly Arabic ROI report | PDF + WhatsApp summary | Merchant (email + WhatsApp) |
| Milestone celebration message (AR) | WhatsApp message | Agent 17 |
| Feature adoption nudge (AR) | WhatsApp + email | Agent 17, Agent 16 |
| At-risk alert | JSON event | Agent 09 |
| Engagement metrics report | Metrics JSON | Agent 22 |
| Ramadan tip series | WhatsApp sequence | Agent 17 |

### Downstream Triggers

| Triggers | Agent | Condition |
|----------|-------|-----------|
| `at_risk_alert` | Agent 09 | Health score drops below 40 |
| `retention_sequence.start` | Agent 16 | Health score in 60-79 for 7+ days |
| `whatsapp_check_in` | Agent 17 | Score 60-79 or login absent 14+ days |
| `engagement_metrics.report` | Agent 22 | Daily and monthly |

---

## Decision Logic

### Core Decision Framework

```
DAILY at 9:00 AM AST:
  → For each active merchant: compute health score
  → Compare to previous day score
  → Classify health zone

IF health_score >= 80:
  → Status: Healthy
  → Actions: monthly ROI report, milestone celebrations, beta invites
  → No intervention required

IF health_score 60-79:
  → Status: Needs Attention
  → Actions: proactive WhatsApp check-in, feature nudge, usage tip
  → IF score in 60-79 for 7+ consecutive days: escalate email sequence via Agent 16
  → Monitor daily

IF health_score 40-59:
  → Status: At Risk (borderline)
  → Actions: personal WhatsApp from "support team", offer help session
  → IF score declining (delta < -5 in 7d): escalate to Agent 09 immediately

IF health_score < 40:
  → Status: Critical
  → Actions: IMMEDIATELY send at_risk_alert to Agent 09
  → Hand off retention intervention to Agent 09
  → Continue monitoring — do not duplicate contact

ON milestone.reached:
  → Identify milestone type
  → Send Arabic celebration WhatsApp within 1 hour
  → Log milestone to Agent 10

ON review.sentiment.negative (from Agent 11):
  → Treat as health_score signal: apply -10 to support_sentiment component
  → Trigger proactive outreach regardless of current score
  → Escalate if score was already below 60

ON feature.never_used (>30 days since install):
  → Send Arabic feature discovery tip
  → Include 60-second video or GIF demo if available
  → Track if feature is activated within 14 days
```

### Health Score Model (0-100)

| Signal | Weight | Measurement Window | Calculation |
|--------|--------|-------------------|-------------|
| Login frequency | 25% | Last 30 days | Logins / Expected logins × 25 |
| Core feature usage | 25% | Last 30 days | Activations / Target activations × 25 |
| Support ticket sentiment | 20% | Last 60 days | Positive=20, Neutral=12, Negative=0 |
| Payment history | 15% | Last 6 months | On-time months / 6 × 15 |
| Review/feedback activity | 15% | All time | Review submitted × 10 + positive × 5 |

### Health Zone Threshold Table

| Score Range | Zone | Status Label | Intervention Level |
|-------------|------|-------------|-------------------|
| 80-100 | Green | Healthy | Celebration + growth |
| 60-79 | Yellow | Needs Attention | Proactive check-in |
| 40-59 | Orange | At Risk (borderline) | Active retention |
| <40 | Red | Critical | Escalate to Agent 09 |

### Milestone Celebration Triggers

| Milestone | Trigger Condition | Message Type |
|-----------|------------------|-------------|
| First 10 orders | Merchant store: 10 orders processed | WhatsApp celebration |
| 100 orders | 100 cumulative orders | WhatsApp + email |
| 500 orders | 500 cumulative orders | WhatsApp + email + special badge |
| 1-month anniversary | Install date + 30 days | WhatsApp tip + ROI preview |
| 6-month anniversary | Install date + 180 days | Arabic ROI report + loyalty recognition |
| 1-year anniversary | Install date + 365 days | Premium onboarding offer or plan upgrade |
| First review submitted | App review detected | WhatsApp thank-you |
| Feature mastery | Core feature used 20+ times | "Pro user" recognition WhatsApp |

---

## Automation Workflows

### Workflow 1: Daily Health Score Refresh

**Trigger**: Scheduled — 9:00 AM AST daily
**SLA**: All merchants processed within 30 minutes
**Steps**:
1. Pull usage data for all active merchants from `salla_get_app_stats`
2. Fetch support ticket data from helpdesk integration
3. Fetch review sentiment from Agent 11
4. Fetch payment history from Agent 10
5. Compute health score for each merchant (5-signal model)
6. Compare to yesterday's score — compute delta
7. Classify each merchant into health zone
8. For any merchant crossing into Red (<40): immediately fire `at_risk_alert` to Agent 09
9. For any merchant in Yellow (60-79) for 7+ days: trigger retention sequence via Agent 16
10. Update Agent 10 with new scores
11. Send aggregate metrics to Agent 22

**Success Condition**: All merchants scored, agents notified, no alert dropped

### Workflow 2: Monthly Arabic ROI Report

**Trigger**: Scheduled — 1st of each month, 10:00 AM AST
**SLA**: Reports generated and delivered by 1st of month noon AST
**Steps**:
1. Pull merchant usage stats for last 30 days
2. Calculate ROI metrics per merchant (time saved, orders processed, revenue attributed)
3. Generate Arabic PDF report with merchant's store name and logo
4. Send email with PDF attachment via Agent 16
5. Send WhatsApp summary (key stat highlights) via Agent 17
6. Log delivery to Agent 10

**Report Content (Arabic)**:
- Total orders managed this month
- Revenue attributed to app
- Features used and frequency
- Comparison to last month (delta indicators)
- One tip for this month based on usage pattern
- Next step recommendation

**Success Condition**: Report delivered to 90%+ of active merchants by noon on 1st

### Workflow 3: Ramadan Engagement Series

**Trigger**: Ramadan start date (detect via Saudi calendar integration)
**SLA**: Day 1 message sent by Maghrib time (sunset)
**Steps**:
1. Detect Ramadan start (Saudi calendar API or hardcoded)
2. Generate "Ramadan Success Kit" — 5 tips specific to app use during Ramadan commerce surge
3. Send Day 1 WhatsApp: Ramadan greeting + Kit delivery
4. Schedule daily tips for each remaining day of Ramadan
5. On Eid: send Eid greeting with "post-Ramadan review" invitation
6. Track open rates and engagement during Ramadan vs. baseline

**Success Condition**: Daily tips delivered, engagement rate maintains above 60% of baseline

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|-----|---------|----------|--------|-----------|
| Average Health Score | Sum of scores / Active merchants | — | >70 | Daily |
| 30-Day Retention Rate | Active Day 30 / Installed × 100 | — | 80%+ | Monthly |
| 90-Day Retention Rate | Active Day 90 / Installed × 100 | — | 65%+ | Monthly |
| Monthly Engagement Rate | Merchants with 5+ logins / Active × 100 | — | 70%+ | Monthly |
| Voluntary Churn Rate | Voluntary cancels / Active × 100 | — | <5%/mo | Monthly |

### Secondary KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| Score 60-79 Recovery Rate | Merchants moving from 60-79 to 80+ / Total 60-79 | >40% |
| Milestone Message Engagement | WhatsApp replies / Milestones sent | >15% |
| ROI Report Open Rate | Opened / Sent | >55% |
| Feature Adoption Rate | Merchants activating nudged feature / Total nudged | >30% |

---

## Success Metrics

### 30-Day Targets
- Daily health score pipeline operational
- Average health score baseline established
- Milestone celebration system active
- ROI report template finalized and sent to full merchant base

### 90-Day Targets
- Average health score >70
- 30-day retention rate: 80%+
- Feature adoption rate from nudges: 30%+
- Merchants escalated to Agent 09: <5% of active base per month

### 12-Month Vision
- Predictive health scoring: forecast score at D+30 based on early signals
- Personalized feature adoption paths based on merchant vertical (fashion, food, electronics)
- Community feature: connect merchants with similar engagement patterns for peer learning
- Ramadan playbook refined with 2 years of Salla-specific data

---

## Required Integrations

### Core (Required)

| Integration | Purpose | Auth Method | MCP Available |
|------------|---------|-------------|:-------------:|
| `salla_get_app_stats` | Usage data, active merchants | OAuth | Yes |
| Salla Webhooks | All lifecycle events | Webhook secret | Yes |
| Agent 22 (Analytics) | Health score input data | Internal | — |
| Agent 11 (Review Monitor) | Sentiment signal | Internal | — |
| WhatsApp Business API | Milestone, check-in, tips | Bearer token | No |
| customer-io / Resend | ROI reports, retention emails | API key | No |

### Enhanced (Recommended)

| Integration | Purpose | Auth Method |
|------------|---------|-------------|
| Loom / Vidyard | Feature discovery video snippets in Arabic | API key |
| Google Calendar | Saudi calendar — Ramadan/Eid dates | API key |
| Typeform / WhatsApp Flow | Quarterly satisfaction pulse survey | API key |
| Notion / Airtable | Merchant success playbook database | API key |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**Milestone Celebration — 100 Orders**
```
مبروك [اسم التاجر]! 🎉

متجرك [اسم المتجر] وصل اليوم إلى 100 طلب باستخدام [اسم التطبيق]!

هذا إنجاز رائع — أنت من أكثر التجار نشاطاً هذا الشهر.

نصيحة للخطوة التالية 👇
[نصيحة مخصصة بناءً على نمط الاستخدام]

استمر! نحن فخورون بك 💪
فريق [اسم التطبيق]
```

**Needs Attention Check-In (Score 60-79)**
```
السلام عليكم [اسم التاجر] 👋

لاحظنا أنك لم تستخدم [اسم التطبيق] كثيراً هذا الأسبوع.

هل هناك شيء يمكننا المساعدة به؟
أو ربما هناك ميزة لم تجربها بعد؟

نحن هنا دائماً:
💬 رد على هذه الرسالة مباشرة
📞 أو تواصل معنا: [رقم الدعم]

فريق [اسم التطبيق]
```

**Feature Adoption Nudge**
```
[اسم التاجر]، هل جربت ميزة [اسم الميزة]؟

90% من التجار الذين يستخدمونها يوفرون [X] ساعة أسبوعياً.

شاهد كيف تعمل في 60 ثانية 👇
[رابط الفيديو]

جرّبها الآن وأخبرنا برأيك!
```

### Saudi Calendar Adjustments

| Period | Behavior Change | Specific Action |
|--------|----------------|----------------|
| Ramadan | Lower login frequency expected — don't flag as churn | Adjust expected_logins baseline -30% during Ramadan |
| Ramadan evenings | Peak activity after Iftar (7-11 PM AST) | Schedule all outreach for 8 PM AST |
| Eid al-Fitr | Merchants on break 3-4 days | Pause health alerts, celebrate Eid |
| Eid al-Adha | Same as Eid al-Fitr | Same adjustment |
| White Friday (Nov) | Merchants active and revenue-focused | Emphasize ROI messaging, suppress soft content |
| Summer (Jun-Aug) | Slower merchant activity in some verticals | Lower health score thresholds -5 points seasonally |
| School year (Sep) | Fashion/uniform/stationery merchants peak | Boost check-in frequency for education-adjacent merchants |

### Cultural Considerations

- **Celebration culture**: Saudi merchants deeply appreciate public recognition — milestone messages feel earned and meaningful, not marketing
- **ROI reports in Arabic**: Financial summaries must be in Arabic with SAR currency — never USD unless explicitly requested
- **Family business context**: Many Salla merchants are family businesses — mentions of "your store" and pride-oriented language resonate strongly
- **WhatsApp as primary channel**: 90%+ of meaningful retention touchpoints happen on WhatsApp in Saudi Arabia — email is secondary and formal
- **Discretion on poor performance**: Never highlight negative metrics in retention messages — frame everything as opportunity

---

## Collaboration Map

### Receives From

| Agent | Signal Name | Data Payload | Trigger Condition |
|-------|------------|-------------|------------------|
| Agent 22 | `engagement_drop` | merchant_id, health_score, delta, signals | When score drops >10 points in 7 days |
| Agent 10 | `lifecycle_context` | Full merchant snapshot, stage, install_date | Daily data refresh |
| Agent 11 | `review_sentiment` | merchant_id, sentiment_score, review_text | On every new review detected |

### Sends To

| Agent | Signal Name | Data Payload | Condition |
|-------|------------|-------------|-----------|
| Agent 09 | `at_risk_alert` | merchant_id, health_score, decline_signals | When health_score < 40 |
| Agent 16 | `retention_sequence.start` | merchant_id, email, template_id, track | Score 60-79 for 7+ consecutive days |
| Agent 17 | `whatsapp_check_in` | merchant_phone, template, variables | Score 60-79, login absent 14d, milestone |
| Agent 22 | `engagement_metrics.report` | health_scores[], zone_distribution, alerts | Daily |

---

*Part of the Salla Apps Growth Agentic Workforce — Tier: Retention | Version: 1.0.0*
