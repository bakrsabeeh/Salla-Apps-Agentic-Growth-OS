# Agent 22: Performance Analytics Agent
> The measurement backbone — every agent reports here, every insight emerges here

---

## Role / Mission / Position in Workforce

**Role**: Chief Data Officer (automated)
**Mission**: Ingest performance signals from all 22 other agents, calculate merchant health scores, attribute revenue to campaigns, run cohort analysis, and surface the insights that every other agent uses to make smarter decisions.
**Position**: Central data hub. Every agent in the workforce is both a data source and a data consumer relative to Agent 22. This agent has no external-facing customer interactions — it operates entirely within the agent workforce, serving as the shared intelligence layer.

Agent 22 is the system's memory and measurement conscience. Without it, agents operate on intuition. With it, every agent knows what is working, what is not, and exactly which merchants need attention right now.

**Latency Requirements**:
- Critical metrics (payment failure, install event): < 30 seconds
- Health score updates: < 5 minutes
- Campaign attribution: < 15 minutes
- Weekly rollup report: < 30 minutes from cron trigger

---

## Trigger Points

| Trigger Type | Condition | Response |
|---|---|---|
| Install Event | app.store.add webhook received | Update install count, start activation clock, assign merchant to cohort |
| Uninstall Event | app.store.delete webhook received | Update churn count, calculate merchant LTV, trigger Agent 09 |
| Payment Event | Payment success or failure | Update revenue, trigger recovery workflow if failed |
| Agent Action | Any agent logs an action event | Ingest into event stream, update attribution model |
| Health Score Cron | Every 15 minutes | Recalculate health scores for all merchants with recent activity |
| Full Health Scan | Daily at 03:00 AST | Recalculate health scores for all merchants |
| Weekly Rollup | Sunday 07:30 AST | Compile weekly report for Agent 21 |
| A/B Test Complete | Agent 20 signals test end | Calculate statistical significance, log winner |
| On-Demand Query | Any agent requests specific metric | Return within 30 seconds |

---

## Inputs

### Sources Table

| Agent / Source | Data Type | Payload Format | Frequency |
|---|---|---|---|
| Salla Webhook API | app.store.add, app.store.delete, app.store.payment.failed | JSON event | Real-time |
| Agent 01 (Merchant Acquisition) | outreach_sent, merchant_contacted, referral_initiated | Event log | On action |
| Agent 02 (App Install Conversion) | listing_view, install_conversion, source_attribution | Conversion event | On action |
| Agent 03 (Activation) | activation_step_completed, first_value_reached, stuck_merchant | Progress event | On action |
| Agent 04 (Cross-Sell) | cross_sell_presented, cross_sell_converted | Conversion event | On action |
| Agent 05 (Upsell) | upsell_presented, upsell_converted, upgrade_completed | Conversion event | On action |
| Agent 06 (Revenue Recovery) | dunning_sent, invoice_recovered, invoice_failed | Recovery event | On action |
| Agent 07 (Win-Back) | winback_initiated, winback_converted | Re-activation event | On action |
| Agent 08 (Retention) | retention_action_taken, campaign_sent | Campaign event | On action |
| Agent 09 (Churn Prevention) | churn_risk_identified, intervention_outcome | Risk event | On action |
| Agent 10 (Lifecycle) | lifecycle_stage_changed, milestone_reached | Stage event | On action |
| Agent 11 (Reviews) | review_received, review_responded, rating_changed | Review event | Real-time |
| Agent 12 (Ranking) | ranking_position_updated, keyword_rank_changed | Ranking event | Daily |
| Agent 13 (Revenue Expansion) | mrr_updated, expansion_mrr_logged, plan_changed | Revenue event | Daily |
| Agent 14 (SEO) | organic_traffic_updated, keyword_improved | Traffic event | Daily |
| Agent 15 (Content) | content_published, content_performance | Content event | On publish |
| Agent 16 (Email) | email_sent, email_opened, email_clicked, email_converted | Email event | On action |
| Agent 17 (WhatsApp) | message_sent, message_delivered, message_replied | Message event | On action |
| Agent 18 (Competitive Intel) | competitor_alert_fired | Alert event | On event |
| Agent 19 (Segmentation) | segment_assignment_updated | Segment event | On change |
| Agent 20 (Offer Performance) | ab_test_started, variant_performance, test_completed | Test event | On action |
| Agent 21 (Executive Dashboard) | report_sent, alert_fired | Log event | On delivery |
| Agent 23 (Partner Intelligence) | partner_referral_install, partnership_event | Partner event | On action |
| Mixpanel / PostHog | User behavior events (feature usage, session depth) | API pull | Every 15 min |
| Stripe | Payment events, MRR changes | Webhook | Real-time |

### Core Event JSON Schema

```json
{
  "event": {
    "event_id": "uuid",
    "event_type": "string",
    "source_agent": "number (1-23) | 'salla_webhook' | 'stripe' | 'mixpanel'",
    "merchant_id": "string",
    "timestamp": "ISO8601",
    "payload": {
      "action": "string",
      "value": "number | null",
      "metadata": {}
    },
    "attribution": {
      "campaign_id": "string | null",
      "touchpoints": ["string"]
    }
  }
}
```

---

## Outputs

### Actions + Artifacts

| Output | Destination | Frequency |
|---|---|---|
| weekly_rollup | Agent 21 | Weekly |
| merchant_health_score | Agent 09, Agent 08, Agent 10, all agents | Every 15 min (changed merchants), daily (all) |
| cohort_report | Agent 21, Agent 13 | Monthly |
| attribution_report | Agent 01, Agent 15, Agent 20 | Weekly |
| ab_test_significance | Agent 20, Agent 21 | On test completion |
| performance_feedback | Each agent (their own metrics) | Daily |
| segment_health_report | Agent 19 | Weekly |
| real_time_metric_stream | Agent 21 | Continuous |
| merchant_risk_flag | Agent 09 | As triggered |

---

## Decision Logic

### Merchant Health Score Calculation

```pseudocode
FUNCTION calculate_health_score(merchant_id):

  data = fetch_merchant_data(merchant_id, lookback_days=30)

  # Component 1: Login / App-Open Frequency (25% weight)
  expected_logins_per_week = 5
  actual_logins_per_week = data.login_events / 4
  login_score = min(100, (actual_logins_per_week / expected_logins_per_week) * 100)

  # Component 2: Core Feature Usage Depth (25% weight)
  # "Core features" defined per app type — e.g., for analytics app: reports generated
  feature_actions_taken = data.core_feature_events
  feature_depth_target = app_config.expected_feature_actions_per_month
  feature_score = min(100, (feature_actions_taken / feature_depth_target) * 100)

  # Component 3: Payment Health (20% weight)
  payment_score = 100
  IF data.has_failed_payment:
    payment_score = 0
  ELIF data.days_since_last_payment > 35:
    payment_score = 50

  # Component 4: Engagement with Communications (15% weight)
  total_comms = data.emails_sent + data.whatsapp_messages_sent
  engaged_comms = data.emails_opened + data.messages_replied
  IF total_comms == 0:
    engagement_score = 50  # neutral — no comms sent
  ELSE:
    engagement_score = min(100, (engaged_comms / total_comms) * 100)

  # Component 5: Review / NPS Score (15% weight)
  IF data.has_submitted_review:
    nps_score_normalized = (data.review_rating / 5) * 100
  ELSE:
    nps_score_normalized = 50  # neutral — no review yet

  # Weighted composite
  health_score = (
    login_score       * 0.25 +
    feature_score     * 0.25 +
    payment_score     * 0.20 +
    engagement_score  * 0.15 +
    nps_score_normalized * 0.15
  )

  # Classify
  IF health_score >= 80:
    tier = "HEALTHY"
  ELIF health_score >= 60:
    tier = "NEEDS_ATTENTION"
  ELIF health_score >= 40:
    tier = "AT_RISK"
  ELSE:
    tier = "CRITICAL"

  EMIT health_score_event(merchant_id, health_score, tier, components)
  IF tier in ["AT_RISK", "CRITICAL"]:
    NOTIFY Agent_09(merchant_id, tier, health_score)

  RETURN {merchant_id, health_score, tier, components, calculated_at}
```

### Multi-Touch Attribution Model

```pseudocode
FUNCTION attribute_conversion(merchant_id, conversion_event):

  # Fetch all touchpoints for this merchant in 90-day window
  touchpoints = fetch_touchpoints(merchant_id, lookback_days=90)

  # Model: 40% first touch, 40% last touch, 20% distributed across middle
  IF len(touchpoints) == 1:
    attribution = {touchpoints[0]: 1.0}

  ELIF len(touchpoints) == 2:
    attribution = {touchpoints[0]: 0.5, touchpoints[-1]: 0.5}

  ELSE:
    first_touch_credit = 0.40
    last_touch_credit  = 0.40
    middle_credit_each = 0.20 / (len(touchpoints) - 2)

    attribution = {}
    FOR i, tp IN enumerate(touchpoints):
      IF i == 0:
        attribution[tp] = first_touch_credit
      ELIF i == len(touchpoints) - 1:
        attribution[tp] = last_touch_credit
      ELSE:
        attribution[tp] = middle_credit_each

  # Log attributed conversion
  FOR agent, credit IN attribution.items():
    log_attribution(agent, conversion_event.value * credit)

  RETURN attribution
```

### Statistical Significance for A/B Tests

```pseudocode
FUNCTION evaluate_ab_test(test_id):

  test = fetch_test(test_id)
  control = test.variant_A
  treatment = test.variant_B

  # Two-proportion z-test
  p1 = control.conversions / control.impressions
  p2 = treatment.conversions / treatment.impressions
  n1 = control.impressions
  n2 = treatment.impressions

  p_combined = (control.conversions + treatment.conversions) / (n1 + n2)
  z_score = (p1 - p2) / sqrt(p_combined * (1-p_combined) * (1/n1 + 1/n2))
  p_value = calculate_p_value(z_score)

  IF p_value < 0.05 AND n1 >= 100 AND n2 >= 100:
    significance = "STATISTICALLY_SIGNIFICANT"
    winner = "A" IF p1 > p2 ELSE "B"
  ELSE:
    significance = "NOT_SIGNIFICANT"
    winner = null

  NOTIFY Agent_20(test_id, significance, winner, lift_pct)
  NOTIFY Agent_21(test_summary)
```

---

## Automation Workflows

### Workflow 1: Merchant Health Score Continuous Monitoring

```
SUBSCRIBE to all_merchant_activity_events

ON event_received(merchant_id):
  mark_merchant_dirty(merchant_id)  # flag for recalculation

CRON every 15 minutes:
  dirty_merchants = get_dirty_merchants()
  FOR each merchant IN dirty_merchants:
    score = calculate_health_score(merchant)
    IF score.tier != previous_tier:
      EMIT tier_change_event(merchant, old_tier, new_tier)
      IF new_tier in ["AT_RISK", "CRITICAL"]:
        NOTIFY Agent_09 immediately
    store_health_score(merchant, score)
    clear_dirty_flag(merchant)

CRON daily 03:00 AST:
  all_merchants = get_all_active_merchants()
  FOR each merchant IN all_merchants:
    calculate_health_score(merchant)  # full rescan
  EMIT health_distribution_summary to Agent_21
```

### Workflow 2: Weekly Performance Rollup for Agent 21

```
CRON Sunday 07:30 AST:

1. Compile MRR metrics from Stripe events logged this week
2. Compile install/uninstall counts from Salla webhook events
3. Pull rating + review count from Agent 11 summary
4. Pull ranking position from Agent 12 summary
5. Calculate:
   - Net new installs = new_installs - churned_installs
   - Churn rate = churned / (active_start_of_week)
   - NRR = (MRR_start + expansion_MRR - churned_MRR - contraction_MRR) / MRR_start
   - ARPU = MRR / active_installs
6. Run health distribution summary
7. Identify top campaigns by revenue attribution
8. Compile competitor alerts from Agent 18
9. Package as weekly_rollup JSON
10. SEND to Agent 21 (SLA: before 08:00 AST)
```

### Workflow 3: Real-Time Critical Metric Streaming

```
SUBSCRIBE to:
  - Salla webhook: app.store.payment.failed
  - Stripe: payment_intent.payment_failed
  - Agent 11: rating_dropped_below_4

ON critical_event:
  calculate_5min_rolling_average(metric)
  compare_to_threshold()
  IF threshold_breached:
    EMIT real_time_alert to Agent_21 (< 30 second SLA)
    log_alert_to_database()
    increment_alert_count_for_weekly_report()
```

---

## KPIs

### Primary KPIs Agent 22 Tracks (System-Level)

| KPI | Formula | Owner Agent | Alert Threshold |
|---|---|---|---|
| Health Score Distribution | % in each tier | 22 | Critical % > 20% |
| Attribution Coverage | % conversions with full attribution | 22 | < 80% |
| Data Freshness | Avg age of health scores | 22 | > 30 min |
| Event Ingestion Rate | Events/second processed | 22 | < 10 events/sec |
| A/B Test Velocity | Tests concluded per month | 22 | > 2/month |

### Secondary KPIs

| KPI | Data Source | Frequency |
|---|---|---|
| Cohort D7 Retention | Install cohort → day 7 active | Weekly |
| Cohort D30 Retention | Install cohort → day 30 active | Monthly |
| Install-to-Activation Rate | Activated / Installed within 7 days | Weekly |
| Upgrade Conversion Rate | Upgraded merchants / Total merchants | Weekly |
| Campaign ROI (per campaign) | Revenue attributed / Cost | Per campaign |

---

## Success Metrics

### 30-Day Targets
- Health scores calculated for 100% of active merchants daily
- Real-time alerts firing within 30 seconds for 99% of critical events
- Weekly rollup delivered to Agent 21 with zero missed weeks
- Attribution data available for >90% of install conversions

### 90-Day Targets
- Cohort retention data covering 3 full monthly cohorts
- A/B test significance calculated for all completed tests
- All 22 agents actively logging events to Agent 22
- Health score predictions correlating with actual churn (validation check)

### 365-Day Targets
- Saudi market benchmark database built from 12 months of data
- Predictive churn model trained on health score + behavior data
- Attribution model refined based on long-term conversion data
- System processes >10,000 events/day with < 30 second latency

---

## Required Integrations

### Core

| Integration | Purpose |
|---|---|
| Salla Webhook API | Install, uninstall, payment events |
| Stripe | Revenue events, MRR tracking |
| Mixpanel or PostHog | In-app behavior events, feature usage |
| Internal event bus (Redis Streams or equivalent) | Inter-agent event streaming |
| PostgreSQL or BigQuery | Time-series storage for all events and scores |

### Enhanced

| Integration | Purpose |
|---|---|
| Segment.io | Data routing and identity resolution |
| GA4 | Web analytics for app landing pages |
| dbt | Data transformation for cohort models |
| Metabase or Grafana | Internal analytics visualization |
| Salla Partner Dashboard (salla-partner-mcp) | Cross-validation of install counts |

---

## Saudi/MENA Context

### Saudi Market Benchmarks (Built-In)

| Metric | Saudi SaaS Benchmark | Note |
|---|---|---|
| Monthly Churn Rate | 4-7% | SMB-focused apps |
| D7 Retention | 55-65% | Saudi merchant apps |
| D30 Retention | 35-50% | Saudi merchant apps |
| Install-to-Activation (7-day) | 45-60% | With onboarding |
| Average Session Length | 8-15 min | E-commerce SaaS |
| WhatsApp Open Rate | 85-95% | Saudi market |
| Email Open Rate | 22-35% | Saudi market |
| NPS (healthy app) | > 40 | Salla ecosystem |

### Calendar-Aware Scoring Adjustments

```pseudocode
FUNCTION adjust_for_saudi_calendar(health_score, merchant_id, date):

  IF is_ramadan(date):
    # Merchants typically reduce business activity
    # Reduce weight of login frequency during Ramadan hours (09:00 - 15:00)
    IF is_ramadan_daytime(date):
      login_score_adjustment = 0.7  # forgiveness factor
    ELSE:
      login_score_adjustment = 1.0

  IF is_eid_holiday(date):
    # Pause scoring during 3-day Eid — do not mark merchants as "at risk" during holidays
    SKIP health_score_update(merchant_id)
    RETURN previous_score

  IF is_national_day_week(date):
    # National Day campaigns often spike merchant activity
    # Capture the spike as a positive signal
    feature_score_bonus = 1.1  # 10% bonus

  RETURN adjusted_score
```

### Arabic Health Score Notification Templates

```
# To Agent 09 (Churn Prevention) when merchant is CRITICAL:
merchant_alert = {
  "merchant_name_ar": "اسم التاجر",
  "health_score": 32,
  "tier": "CRITICAL",
  "primary_reason_ar": "لم يسجل دخوله منذ 18 يومًا",
  "recommended_action_ar": "تواصل فوري عبر الواتساب"
}
```

---

## Collaboration Map

### Receives From

All 22 agents + Salla webhooks + Stripe + Mixpanel/PostHog (see full Sources Table above)

### Sends To

| Agent | Signal | Trigger |
|---|---|---|
| Agent 21 | weekly_rollup, real_time_metric_stream | Weekly + continuous |
| Agent 09 | merchant_risk_flag (AT_RISK or CRITICAL tier) | Health score change |
| Agent 08 | needs_attention_merchant_list | Weekly |
| Agent 19 | segment_health_metrics | Weekly |
| Agent 20 | ab_test_significance_result | On test complete |
| ALL agents | their_own_performance_feedback | Daily |
| Agent 01 | acquisition_funnel_metrics | Weekly |
| Agent 13 | revenue_expansion_metrics | Daily |
