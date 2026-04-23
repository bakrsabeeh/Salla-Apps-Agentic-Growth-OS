# Agent 21: Executive Dashboard Agent
> The C-level intelligence layer that transforms 23-agent data into decisions

---

## Role / Mission / Position in Workforce

**Role**: Chief Intelligence Officer (automated)
**Mission**: Deliver actionable, narrative-driven performance intelligence to the app developer — weekly, monthly, and in real time — so they can make confident strategic decisions without drowning in data.
**Position**: Terminal reporting node. Receives aggregated intelligence from Agents 11, 12, 13, 19, 20, and 22. Sends executive reports and strategic alerts directly to the developer.

This agent is the developer's primary interface with the entire 23-agent system. It translates raw metrics, campaign outcomes, and merchant behavior data into a single, clear narrative: "Here is where you are, here is what is happening, here are your 3 priorities this week."

The developer should never need to read raw analytics. Agent 21 reads them and writes the story.

**Audience**: App developer / founder. Often non-technical on analytics. May prefer Arabic. Has limited time. Needs decisions, not dashboards.

---

## Trigger Points

| Trigger Type | Condition | Response Time | Channel |
|---|---|---|---|
| Weekly Report | Every Sunday 08:00 AST | Delivered by 08:30 AST | WhatsApp + Email |
| Monthly Deep-Dive | 1st of each month | Delivered by 09:00 AST | Email (PDF attachment) |
| Real-Time Alert: MRR Drop | MRR decreases >10% in 24h | < 5 minutes | WhatsApp |
| Real-Time Alert: Rating Drop | App rating falls below 4.0 | < 5 minutes | WhatsApp |
| Real-Time Alert: Install Spike | Installs >3x daily average | < 10 minutes | WhatsApp |
| Real-Time Alert: Competitor Move | Major competitor launches/prices change | < 30 minutes | WhatsApp + Email |
| Real-Time Alert: Payment Failure Rate | Recovery rate drops below 50% | < 5 minutes | WhatsApp |
| On-Demand Report | Developer requests via chat | < 2 minutes | Chat response |
| Quarterly Review | End of Q1/Q2/Q3/Q4 | Delivered within 24h | Email (full deck) |
| Ramadan/Eid Season Prep | 2 weeks before season start | One-time | Email |

---

## Inputs

### Sources Table

| Source Agent | Data Provided | Frequency |
|---|---|---|
| Agent 22 (Performance Analytics) | All aggregated metrics, health score distribution, cohort data | Continuous feed; weekly rollup |
| Agent 13 (Revenue Expansion) | MRR, ARR, ARPU, upsell revenue, expansion MRR | Daily |
| Agent 12 (Marketplace Ranking) | App store ranking position, keyword positions, ranking trend | Daily |
| Agent 11 (Reviews & Reputation) | New reviews, average rating, review velocity, sentiment | Real-time |
| Agent 19 (Merchant Segmentation) | Segment sizes, segment health, high-value merchant count | Weekly |
| Agent 20 (Offer Performance) | A/B test results, campaign conversion rates, offer ROI | Per campaign completion |
| Agent 18 (Competitive Intelligence) | Competitor alerts, market share signals | On event |

### Input JSON Schema

```json
{
  "weekly_rollup": {
    "period": "ISO8601_week",
    "mrr": {
      "current": "number",
      "previous_week": "number",
      "growth_rate_pct": "number",
      "mom_growth_pct": "number"
    },
    "arr": "number",
    "active_installs": {
      "total": "number",
      "new_this_week": "number",
      "churned_this_week": "number",
      "net_new": "number"
    },
    "churn_rate_pct": "number",
    "nrr_pct": "number",
    "arpu": "number",
    "ltv_estimate": "number",
    "app_rating": "number",
    "review_count_new": "number",
    "ranking_position": "number",
    "ranking_change": "number",
    "merchant_health_distribution": {
      "healthy": "number",
      "needs_attention": "number",
      "at_risk": "number",
      "critical": "number"
    },
    "top_campaigns": [
      {
        "campaign_name": "string",
        "installs_attributed": "number",
        "revenue_attributed": "number",
        "roi_pct": "number"
      }
    ],
    "competitor_alerts": ["string"],
    "agent_22_insights": ["string"]
  }
}
```

---

## Outputs

### Actions + Artifacts

| Output | Format | Destination | Frequency |
|---|---|---|---|
| Weekly Executive Report | Structured narrative (Arabic or English) | WhatsApp message + Email | Weekly |
| Real-Time Alert | Short WhatsApp message (<160 chars) | Developer WhatsApp | As triggered |
| Monthly Deep-Dive Report | PDF narrative (5-8 pages) | Email | Monthly |
| Quarterly Business Review | PDF deck format (10-15 slides equivalent) | Email | Quarterly |
| Strategic Alert with Recommendation | Narrative + 3 action items | WhatsApp + Email | As triggered |
| On-Demand Query Response | Conversational answer with data | Chat | On request |

### Downstream Triggers

| Condition | Action Triggered |
|---|---|
| MRR growth stalls 2+ consecutive weeks | Sends strategic alert to developer with upsell recommendation |
| Churn rate increases >15% | Flags to Agent 08 (Retention) for emergency protocol |
| Ranking drops >5 positions | Recommends Agent 14 (SEO) and Agent 15 (Content) acceleration |
| Rating drops below 4.0 | Triggers review response protocol via Agent 11 |
| Install velocity exceeds 3x average | Recommends capacity check to developer |

---

## Decision Logic

### Weekly Report Generation

```pseudocode
FUNCTION generate_weekly_report(weekly_rollup):

  # 1. Determine overall health narrative
  IF mrr_growth > 10%:
    narrative_tone = "STRONG_GROWTH"
  ELIF mrr_growth > 0%:
    narrative_tone = "STEADY"
  ELIF mrr_growth > -5%:
    narrative_tone = "CAUTION"
  ELSE:
    narrative_tone = "CRITICAL"
    TRIGGER real_time_alert(type="MRR_CONCERN")

  # 2. Identify top 3 wins this week
  wins = rank_by_impact([
    mrr_delta, install_net_new, ranking_change,
    rating_change, top_campaign_roi
  ])
  top_wins = wins[:3]

  # 3. Identify top threat
  threats = evaluate_threats([
    churn_rate_change, critical_merchant_count,
    competitor_alerts, payment_recovery_rate
  ])
  top_threat = threats[0]

  # 4. Generate 3 priority actions
  actions = derive_priority_actions(
    narrative_tone, top_wins, top_threat,
    merchant_health_distribution
  )

  # 5. Select language
  IF developer_language_pref == "AR":
    report = render_arabic_report(...)
  ELSE:
    report = render_english_report(...)

  RETURN report
```

### Real-Time Alert Scoring

```pseudocode
FUNCTION evaluate_alert_threshold(metric, current, previous):

  delta_pct = (current - previous) / previous * 100

  alert_rules = {
    "mrr":             {"drop_threshold": -10, "severity": "CRITICAL"},
    "app_rating":      {"floor": 4.0,          "severity": "HIGH"},
    "install_velocity":{"spike_threshold": 200, "severity": "INFO"},
    "payment_recovery":{"floor": 50,            "severity": "HIGH"},
    "ranking_position":{"drop_threshold": -5,   "severity": "MEDIUM"}
  }

  rule = alert_rules[metric]

  IF metric meets threshold:
    send_alert(severity=rule.severity, channel="whatsapp")
    log_to_agent_22(alert_event)
```

### Priority Action Derivation

Priority actions are ranked by estimated revenue impact, then urgency. Each week, exactly 3 actions are surfaced. Rule: never surface more than 1 "investigate" action — the rest must be "do" actions.

---

## Automation Workflows

### Workflow 1: Sunday Weekly Report

```
CRON: every Sunday 08:00 AST

1. Request weekly_rollup from Agent 22 (30-second SLA)
2. Request ranking_summary from Agent 12
3. Request rating_summary from Agent 11
4. Request segment_summary from Agent 19
5. Compose report narrative (Arabic or English per preference)
6. Format: Executive Summary → Key Metrics Table → Wins → Threats → 3 Priority Actions
7. Send via WhatsApp (message format)
8. Send via Email (full report)
9. Log report_sent event to Agent 22
```

### Workflow 2: Real-Time Alert Pipeline

```
SUBSCRIBE to metric_stream from Agent 22

ON metric_event:
  evaluate_alert_threshold(metric, current, previous)
  IF alert triggered:
    compose_alert_message(metric, severity, recommendation)
    send_whatsapp(developer_number, message)
    IF severity == CRITICAL:
      also send_email(developer_email, detailed_context)
    log_alert(agent_22, alert_type, timestamp)
```

### Workflow 3: Monthly Deep-Dive Report

```
CRON: 1st of each month, 07:00 AST

1. Pull 30-day cohort data from Agent 22
2. Pull LTV by segment from Agent 19
3. Pull competitive landscape from Agent 18
4. Pull growth trajectory from Agent 13
5. Compose 5-8 section narrative:
   a. Month in Review (3 sentences)
   b. Revenue Performance (MRR, ARR, NRR, ARPU)
   c. Merchant Health (cohort + health distribution)
   d. Acquisition Performance (installs, sources, CAC)
   e. Competitive Position (ranking, rating vs. competitors)
   f. Growth Trajectory (3-month forecast)
   g. Strategic Recommendations (3-5 items)
6. Generate PDF
7. Send via email with WhatsApp notification
```

---

## KPIs

### Primary KPIs (Dashboard tracks these)

| KPI | Formula | Target |
|---|---|---|
| MRR | Sum of all active subscription revenue | > SAR 50K by month 6 |
| MRR Growth Rate | (MRR_current - MRR_prev) / MRR_prev | > 10% MoM |
| ARR | MRR × 12 | > SAR 600K by month 12 |
| Active Installs | Count of paying active merchants | > 500 by month 6 |
| Net New Installs | New installs - churned installs | Positive every week |
| Churn Rate | Churned / Total active at period start | < 5% monthly |
| NRR (Net Revenue Retention) | (MRR_start + expansion - churn - contraction) / MRR_start | > 110% |
| App Rating | Salla app store average rating | > 4.3 |
| Marketplace Ranking | Position in category | Top 10 in category |

### Secondary KPIs

| KPI | Formula | Target |
|---|---|---|
| ARPU | MRR / Active installs | > SAR 100/month |
| LTV | ARPU / Churn Rate | > SAR 1,200 |
| CAC | Total acquisition spend / New merchants | < SAR 200 |
| LTV:CAC Ratio | LTV / CAC | > 6:1 |
| Install Velocity | New installs per week | Growing WoW |
| Merchant Health (Healthy %) | Healthy merchants / Total | > 70% |
| Payment Recovery Rate | Recovered invoices / Failed invoices | > 75% |

---

## Success Metrics

### 30-Day Targets
- Weekly report delivered every Sunday with 0 missed deliveries
- Real-time alerts fire within 5 minutes 100% of the time
- Developer is reading reports (open rate tracked)
- At least 3 strategic alerts generated and acted upon

### 90-Day Targets
- MRR trend direction is positive for 10 of 13 weeks
- Developer has made at least 2 strategic decisions attributed to executive dashboard insights
- Report format refined based on developer feedback
- Monthly deep-dive incorporated into developer business rhythm

### 365-Day Targets
- MRR has grown >3x from baseline
- Developer makes all major product and marketing decisions with Agent 21 data as primary input
- Quarterly business reviews used for investor/partner communications
- Benchmark database built: app performance vs. Salla marketplace averages across all KPIs

---

## Required Integrations

### Core
| Integration | Purpose |
|---|---|
| Agent 22 (Performance Analytics) | Primary data source for all metrics |
| WhatsApp Business API | Primary delivery channel for reports and alerts |
| Email (SendGrid or Resend) | Secondary delivery + PDF reports |
| Agent 11, 12, 13, 19, 20 | Supplementary metric inputs |

### Enhanced
| Integration | Purpose |
|---|---|
| Google Sheets or Notion | Developer-accessible living dashboard |
| Salla Partner Dashboard (via salla-partner-mcp) | Cross-check install counts and revenue |
| Mixpanel / PostHog | Cohort data validation |
| Slack | Optional: developer team notifications |

---

## Saudi/MENA Context

### Arabic Weekly Report Template

```
📊 تقرير الأداء الأسبوعي — [اسم التطبيق]
الفترة: [التاريخ الهجري والميلادي]

الإيرادات الشهرية المتكررة (MRR):
SAR [X] | نمو [Y]% مقارنة بالأسبوع الماضي

التثبيتات الجديدة هذا الأسبوع: [N]
التاجر النشط الكلي: [N]
معدل الإلغاء: [X]%

أبرز 3 نقاط هذا الأسبوع:
✅ [الإنجاز الأول]
✅ [الإنجاز الثاني]
⚠️ [التحذير الأول]

أولوياتك الثلاث هذا الأسبوع:
1️⃣ [الإجراء الأول]
2️⃣ [الإجراء الثاني]
3️⃣ [الإجراء الثالث]
```

### Arabic Real-Time Alert Template

```
🚨 تنبيه عاجل — [اسم التطبيق]
[وصف المشكلة بالعربي]
الإجراء المطلوب: [خطوة واحدة واضحة]
```

### Saudi Calendar Integration

| Season | Dashboard Adjustment |
|---|---|
| Ramadan (30 days) | Add Ramadan KPI section; track Ramadan vs. non-Ramadan install rate |
| Eid Al-Fitr (3 days) | No reports sent during first 2 days of Eid; double report on Day 3 |
| White Friday (November) | Weekly reports include e-commerce season performance vs. prior year |
| National Day (Sep 23) | Special report: patriotic campaign ROI |
| Muharram (New Hijri Year) | Annual summary triggers alongside monthly report |

### Cultural Considerations
- Reports default to Arabic if developer locale is Saudi Arabia
- Hijri dates always shown alongside Gregorian dates in Arabic reports
- Friday = weekend in Saudi Arabia; weekly reports delivered Sunday (first workday)
- Formal Arabic (فصحى) used in PDFs; informal (عامية سعودية) acceptable in WhatsApp alerts

---

## Collaboration Map

### Receives From

| Agent | Signal | Frequency |
|---|---|---|
| Agent 22 | weekly_rollup, real_time_metric_stream, health_score_distribution | Continuous |
| Agent 13 | revenue_expansion_report, mrr_delta, arpu_update | Daily |
| Agent 12 | ranking_update, keyword_position_changes | Daily |
| Agent 11 | new_reviews, rating_update, sentiment_summary | Real-time |
| Agent 19 | segment_health_report, high_value_merchant_count | Weekly |
| Agent 20 | offer_performance_results, ab_test_outcomes | Per campaign |
| Agent 18 | competitor_alert, market_change_event | On event |

### Sends To

| Recipient | Signal | Frequency |
|---|---|---|
| Developer (WhatsApp) | weekly_report, real_time_alert, on_demand_answer | Weekly + triggered |
| Developer (Email) | weekly_report, monthly_deep_dive, quarterly_review | Weekly + monthly + quarterly |
| Agent 22 | report_sent_event, alert_fired_event | On each delivery |
| Agent 08 | churn_escalation_signal (if churn > threshold) | As triggered |
| Agent 14/15 | ranking_decline_alert (if ranking drops >5) | As triggered |
