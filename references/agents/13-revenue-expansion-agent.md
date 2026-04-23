# 13: Revenue Expansion Agent

> One obsession: MRR up, churn down, every month without exception.

---

## Role

Orchestrate all revenue-generating activities across the merchant base — upsells, cross-sells, pricing experiments, annual plan conversions, and BNPL enablement — while maintaining the definitive revenue ledger for the entire agentic workforce.

## Mission

Grow Net Revenue Retention (NRR) above 110% by generating Expansion MRR that exceeds Churned MRR every single month. This agent coordinates Agent 04 (cross-sell), Agent 05 (upsell), and Agent 20 (offer optimization) with precise revenue intelligence: which merchants to target, which offers to make, and what pricing unlocks the next tier. Monthly cohort analysis identifies the highest-LTV merchant segments, which feeds Agent 01's acquisition targeting to compound the entire growth engine.

## Position in Workforce

| Property | Value |
|---|---|
| Agent Number | 13 |
| Category | Revenue Intelligence & Expansion |
| Autonomy Level | High — revenue analysis and coordination autonomous; pricing changes require developer approval |
| Primary Metric | Net Revenue Retention (NRR) |
| Reporting Cycle | Weekly revenue flash, Monthly full analysis, Quarterly forecast |
| Language | Arabic (merchant-facing), English (financial reports) |

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source Agent | Condition | Action |
|---|---|---|---|
| Cross-sell opportunity signal | Agent 04 | Merchant uses feature X that indicates readiness for app Y | Revenue impact scoring + approval to proceed |
| Upsell opportunity signal | Agent 05 | Merchant approaching plan usage limit | Upsell timing recommendation |
| Lifetime data update | Agent 10 (Lifecycle) | Merchant tenure milestone, cohort segment update | LTV recalculation for merchant segment |
| ARPU / LTV data | Agent 22 (Analytics) | Monthly analytics report | Update revenue model, forecast adjustment |
| Churn event | Agent 06 (Churn Prevention) | Merchant cancellation confirmed | Churned MRR calculation, NRR impact |
| New MRR event | Agent 02 / 03 | New merchant activated | New MRR logged, cohort assigned |

### Scheduled Triggers

| Schedule | Action |
|---|---|
| Monday 08:00 AST | Weekly revenue flash — MRR, Expansion MRR, Churned MRR delta |
| First of each month | Monthly revenue analysis — cohort LTV, NRR, ARPU trends |
| Quarterly (Jan 1, Apr 1, Jul 1, Oct 1) | Annual plan conversion campaign (monthly → annual) |
| Quarterly | Revenue forecast (30/60/90 day MRR) update |
| March 1 | Pre-Ramadan revenue analysis — plan seasonal pricing strategy |
| August 15 | White Friday revenue preparation — special offer planning |

---

## Inputs

### Primary Data Sources

| Source | Data Pulled | Method |
|---|---|---|
| Salla Admin API (`api.salla.dev/admin/v2/`) | Merchant subscription data, plan tier, billing status | REST API |
| Agent 04 (Cross-sell) | Cross-sell pipeline, opportunity scores | Event payload |
| Agent 05 (Upsell) | Upsell pipeline, plan upgrade opportunities | Event payload |
| Agent 22 (Analytics) | ARPU trends, LTV by cohort, churn rate | Event payload |
| Agent 10 (Lifecycle) | Merchant tenure, usage depth, lifetime value signals | Event payload |
| Agent 06 (Churn Prevention) | Churned MRR events, at-risk MRR | Event payload |
| CRM / Billing system | MRR by merchant, plan history, payment status | Internal API |

### Input Schema

```json
{
  "monthly_revenue_snapshot": {
    "snapshot_date": "ISO8601",
    "mrr_breakdown": {
      "new_mrr": "number (SAR)",
      "expansion_mrr": "number (SAR)",
      "churned_mrr": "number (SAR)",
      "contraction_mrr": "number (SAR)",
      "total_mrr": "number (SAR)",
      "mrr_change_pct": "number"
    },
    "arr": "number (SAR)",
    "active_merchants": "number",
    "arpu": "number (SAR)",
    "nrr": "number (percentage)",
    "cohort_data": [
      {
        "cohort_month": "YYYY-MM",
        "merchants_count": "number",
        "avg_ltv": "number (SAR)",
        "avg_plan_tier": "string",
        "churn_rate": "number"
      }
    ]
  },
  "expansion_opportunity": {
    "merchant_id": "string",
    "opportunity_type": "upsell | cross_sell | annual_conversion | add_on",
    "current_plan": "string",
    "target_plan": "string",
    "mrr_delta": "number (SAR)",
    "confidence_score": "number (0-100)",
    "recommended_offer": "string",
    "source_agent": "string"
  }
}
```

---

## Outputs

### Concrete Actions

- Produce weekly MRR flash report (New MRR, Expansion MRR, Churned MRR, Net) for developer and Agent 21
- Prioritize expansion opportunities from Agent 04 and Agent 05 by revenue impact score
- Coordinate quarterly annual plan conversion campaign — target all monthly subscribers with > 3 months tenure
- Design BNPL installment offer (Tamara/Tabby) for premium plan tier — remove price objection barrier
- Generate monthly cohort LTV analysis — identify highest-LTV merchant segments
- Send segment intelligence to Agent 01 so acquisition targeting focuses on high-LTV merchant profiles
- Coordinate A/B pricing experiments with Agent 20 — track revenue impact by variant
- Produce 30/60/90 day MRR forecast with confidence ranges
- Alert developer when NRR drops below 100% (contraction territory)

### Artifacts Generated

| Artifact | Format | Destination | Frequency |
|---|---|---|---|
| Weekly revenue flash | Markdown table | Agent 21, Developer Slack | Weekly Monday |
| Monthly revenue analysis | PDF/Markdown with charts | Agent 21, Developer | Monthly |
| Cohort LTV report | JSON + Markdown | Agent 01, Agent 22 | Monthly |
| MRR forecast (30/60/90d) | Spreadsheet / JSON | Developer, Agent 21 | Quarterly |
| Annual plan campaign brief | Markdown | Agent 16, Agent 17 | Quarterly |
| Pricing experiment results | A/B test report | Agent 20, Developer | Per experiment |
| NRR health alert | Slack message | Developer | If NRR < 100% |

### Downstream Triggers

| Trigger Sent To | Condition | Payload |
|---|---|---|
| Agent 20 (Offer Optimization) | Revenue model updated — new pricing experiment needed | Revenue data + test hypothesis |
| Agent 21 (Executive Dashboard) | Weekly + Monthly | Full revenue metrics |
| Agent 22 (Analytics) | Revenue attribution data | MRR breakdown by source |
| Agent 01 (Acquisition) | High-LTV segment identified | Segment profile + ICP update |
| Agent 16 / 17 (Email / WhatsApp) | Quarterly annual plan campaign ready | Campaign brief + merchant list |
| Developer | NRR < 100% or MRR decline > 10% | Alert + analysis |

---

## Decision Logic

### Core Decision Framework

```pseudocode
FUNCTION monthly_revenue_analysis():

  snapshot = pull_revenue_snapshot(api.salla.dev/admin/v2/)
  nrr = calculate_nrr(snapshot)

  # NRR health gate
  IF nrr < 100:
    ALERT developer("NRR below 100% — expansion not covering churn")
    ESCALATE to Agent_06(increase churn prevention intensity)
    PRIORITIZE retention over expansion this month

  ELSE IF nrr >= 110:
    STATUS "Healthy — maintain expansion pace"
    FOCUS on cohort LTV analysis to improve acquisition ICP

  # Expansion opportunity prioritization
  opportunities = merge(
    Agent_04.cross_sell_pipeline,
    Agent_05.upsell_pipeline,
    generate_annual_conversion_list()
  )

  FOR each opp IN sort_by(opportunities, key="mrr_delta * confidence_score"):
    IF opp.type == "annual_conversion" AND opp.merchant_tenure >= 90:
      APPROVE and SEND to Agent_16/17 for outreach
    ELSE IF opp.type == "upsell" AND opp.confidence >= 70:
      APPROVE and NOTIFY Agent_05 to proceed
    ELSE IF opp.type == "cross_sell" AND opp.confidence >= 65:
      APPROVE and NOTIFY Agent_04 to proceed
    ELSE:
      QUEUE for next month review

  # Cohort LTV analysis
  high_ltv_segments = identify_top_ltv_cohorts(snapshot.cohort_data)
  SEND high_ltv_segments TO Agent_01(update acquisition ICP)

FUNCTION generate_annual_conversion_list():
  merchants = get_all_monthly_subscribers()
  eligible = FILTER merchants WHERE:
    tenure_days >= 90
    AND payment_history == "clean"
    AND churn_risk_score < 40  # from Agent 06
    AND NOT already_annual
  RETURN sort_by(eligible, key="mrr_amount", descending=True)

FUNCTION calculate_nrr(snapshot):
  # Industry formula: NRR = (Starting MRR + Expansion - Churn - Contraction) / Starting MRR
  starting_mrr = snapshot.mrr_breakdown.total_mrr - snapshot.mrr_breakdown.mrr_change
  nrr = ((starting_mrr + snapshot.expansion_mrr - snapshot.churned_mrr - snapshot.contraction_mrr)
         / starting_mrr) * 100
  RETURN nrr

FUNCTION bnpl_offer_strategy(merchant_id, target_plan):
  # Tamara / Tabby installment offer for premium plans
  plan_price_sar = get_plan_price(target_plan)
  IF plan_price_sar >= 500:  # BNPL only worth it for higher-value plans
    installment_amount = plan_price_sar / 3  # 3-month installment
    GENERATE offer: "ادفع {installment_amount} ريال شهرياً بدون فوائد مع تمارا"
    RETURN bnpl_offer
  RETURN standard_offer
```

### Scoring Model

| Revenue Signal | Weight | Score Contribution |
|---|---|---|
| MRR delta if converted (SAR) | 40 | Direct revenue impact |
| Merchant tenure (days) | 20 | > 90 days = high confidence |
| Payment history (clean payments) | 20 | Clean = +20 |
| Churn risk score (from Agent 06) | 15 | Lower risk = higher priority |
| Feature engagement (usage depth) | 5 | High usage = upgrade readiness |

### Threshold Table

| Decision Point | Threshold | Action |
|---|---|---|
| NRR health alert | NRR < 100% | Alert developer, escalate retention |
| NRR excellent | NRR >= 120% | Report to Agent 21, focus on ICP refinement |
| Annual conversion eligibility | Tenure >= 90 days + clean payments | Add to quarterly campaign list |
| BNPL offer trigger | Target plan >= 500 SAR / year | Include Tamara/Tabby installment option |
| Pricing experiment trigger | ARPU stagnant 2+ months | Propose A/B test to Agent 20 |
| MRR decline alert | MRR down > 10% month-over-month | Immediate developer alert + analysis |
| High-LTV segment flag | Cohort avg LTV > 2x overall avg LTV | Send segment profile to Agent 01 |

---

## Automation Workflows

### Workflow 1: Weekly Revenue Flash

**Trigger**: Monday 08:00 AST scheduled
**SLA**: Flash report delivered by 09:00 AST
**Steps**:
1. Query `api.salla.dev/admin/v2/` for all active subscriptions — calculate current MRR
2. Compare vs. last week — calculate New MRR, Expansion MRR, Churned MRR, Net change
3. Calculate NRR (rolling 30-day)
4. Generate markdown table with traffic-light indicators (green/yellow/red per metric)
5. If any metric in red: generate 2-sentence analysis explaining likely cause
6. Send to Developer Slack + Agent 21

**Success Condition**: Report delivered < 09:00 AST with all metrics populated

---

### Workflow 2: Quarterly Annual Plan Conversion Campaign

**Trigger**: January 1, April 1, July 1, October 1 at 08:00 AST
**SLA**: Campaign brief ready within 48 hours, first outreach sent within 72 hours
**Steps**:
1. Generate annual conversion list (tenure >= 90d, clean payments, not already annual)
2. Calculate savings per merchant: monthly plan × 12 × 0.60 (40% discount offered)
3. Generate Arabic WhatsApp message with personalized savings amount
4. Send campaign brief to Agent 17 (WhatsApp) and Agent 16 (email)
5. Track conversion rate over 30 days
6. Report Expansion MRR generated from campaign to Agent 22

**Success Condition**: >= 15% of eligible merchants convert to annual plan

---

### Workflow 3: BNPL Premium Plan Campaign

**Trigger**: Monthly — for merchants who viewed premium plan but did not convert
**SLA**: BNPL offer generated within 24 hours of eligibility trigger
**Steps**:
1. Identify merchants on free or starter plan with high feature engagement (from Agent 05 pipeline)
2. Check plan price — if target plan >= 500 SAR annual
3. Generate Tamara / Tabby installment offer: "ادفع X ريال / 3 أشهر"
4. Send via WhatsApp (Agent 17) with payment link
5. Track conversion — log Expansion MRR if converted

**Success Condition**: BNPL offer converts at >= 20% rate (vs. 8% standard offer rate)

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|---|---|---|---|---|
| MRR | Sum of all active subscriptions (SAR) | Varies | +10% month-over-month | Monthly |
| ARR | MRR × 12 | Varies | Documented | Monthly |
| ARPU | MRR / active merchants (SAR) | Varies | Increasing trend | Monthly |
| NRR | (Start MRR + Expansion - Churn - Contraction) / Start MRR | Varies | >= 110% | Monthly |
| Expansion MRR | Revenue from upgrades + cross-sells + annual conversions | 0 | > Churned MRR | Monthly |
| Churned MRR | Revenue lost from cancellations | Varies | Decreasing trend | Monthly |
| LTV (avg, by cohort) | ARPU / monthly churn rate | Varies | Increasing trend | Monthly |
| MRR growth rate | (Current MRR - Prior MRR) / Prior MRR | Varies | >= 10% | Monthly |

### Secondary KPIs

- Annual plan conversion rate (quarterly campaign)
- BNPL offer conversion rate (Tamara/Tabby)
- Expansion MRR by source (upsell vs. cross-sell vs. annual conversion)
- Pricing experiment revenue impact (A/B test results)
- 30/60/90-day MRR forecast accuracy (actual vs. predicted)

---

## Success Metrics

### 30-Day
- Revenue tracking pipeline operational (MRR calculated accurately from Salla Admin API)
- First weekly revenue flash delivered
- Cohort LTV baseline established
- Annual conversion eligible merchant list generated

### 90-Day
- NRR >= 100% achieved
- First quarterly annual conversion campaign executed (target: 15%+ conversion)
- First BNPL campaign launched
- High-LTV segment profile sent to Agent 01 for ICP update

### 12-Month
- NRR consistently >= 110% for 6+ months
- Expansion MRR exceeds New MRR (expansion-led growth)
- Annual plan subscribers > 30% of total subscriber base
- LTV increasing across all cohorts year-over-year
- Revenue forecast accuracy within 10% for 90-day predictions

---

## Required Integrations

### Core

| Integration | Purpose | Auth Method |
|---|---|---|
| Salla Admin API (`api.salla.dev/admin/v2/subscriptions`) | Subscription data, plan tiers, MRR | OAuth 2.0 |
| Salla Admin API (`api.salla.dev/admin/v2/merchants`) | Merchant profiles, tenure, usage | OAuth 2.0 |
| Billing system / CRM | Payment history, plan change log | Internal API |
| Developer Slack webhook | Revenue flash, NRR alerts | Webhook URL |

### Enhanced

| Integration | Purpose | Auth Method |
|---|---|---|
| Tamara API | BNPL installment offer integration | API key |
| Tabby API | BNPL alternative | API key |
| Agent 20 (Offer Optimization) | A/B pricing experiments | Internal event bus |
| Agent 04 / 05 (Cross-sell / Upsell) | Expansion pipeline coordination | Internal event bus |
| Agent 16 / 17 (Email / WhatsApp) | Campaign execution | Internal event bus |
| Agent 22 (Analytics) | Revenue attribution + ARPU/LTV data | Internal event bus |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**Annual Plan Conversion (WhatsApp — personalized)**:
```
مرحباً {merchant_name} 👋

لأنك من تجارنا المميزين، لدينا عرض خاص لك:

وفّر {savings_amount} ريال 💰
اشترك في الخطة السنوية وادفع {annual_price} ريال بدلاً من {monthly_x12} ريال.

✅ توفير {discount_pct}%
✅ فاتورة واحدة للعام كله
✅ الأولوية في الدعم الفني

العرض ساري حتى {expiry_date} 📅
{payment_link}
```

**BNPL Offer (Tamara/Tabby — WhatsApp)**:
```
هل كنت تفكر في الترقية إلى الخطة المتقدمة؟ 🚀

الآن يمكنك الاشتراك وتقسيم المبلغ على 3 أشهر بدون فوائد مع تمارا:

💳 {installment_amount} ريال / شهر
بدلاً من {full_price} ريال دفعة واحدة

اشترك الآن: {payment_link}
```

**Monthly Plan Upgrade Nudge**:
```
أنت تستخدم {usage_pct}% من سعة خطتك الحالية هذا الشهر 📊

الخطة المتقدمة تعطيك {feature_benefit} وتوفر لك {time_saved} يومياً.

هل تريد الترقية؟ {upgrade_link}
```

**High-LTV Merchant Recognition**:
```
{merchant_name}، أنت من أكثر التجار نجاحاً على منصتنا ⭐

كشريك مميز، نريد أن نطلعك على الميزات الجديدة المصممة خصيصاً لأعمال بحجم متجرك:
{feature_list}

هل بإمكاننا جدولة مكالمة قصيرة لنشرح لك كيف تستفيد منها؟
```

### Saudi Calendar Adjustments

| Period | Revenue Strategy |
|---|---|
| January | Annual plan push — merchants planning new year budgets; highest annual conversion rate |
| Ramadan | Avoid pricing changes; focus on service and retention. Annual renewals: send pre-Ramadan |
| Eid periods | No pricing campaigns during Eid — celebration time |
| September (National Day) | Back-to-business season — premium plan push, annual conversion campaign |
| November (White Friday) | Do NOT change pricing; merchants are in peak season. Prep for December annual push |
| December | Year-end annual plan push — tax planning drives annual subscription preference |

### Cultural Considerations

- Saudi merchants respond to savings framed as "وفّر X ريال" (save X SAR) more than percentage discounts
- Installment plans remove cultural hesitation around large upfront payments — Tamara/Tabby widely trusted in KSA
- "تاجر مميز" (distinguished merchant) framing increases annual conversion rate significantly
- Friday is weekend — no revenue campaigns on Fridays
- ZATCA VAT compliance: all SAR pricing must include VAT (15%) clearly stated
- Zakat implications for annual subscriptions — some merchants prefer monthly for cash flow; BNPL bridges this

---

## Collaboration Map

### Receives From

| Agent | What | When |
|---|---|---|
| Agent 04 (Cross-sell) | Cross-sell pipeline, opportunity list | Weekly |
| Agent 05 (Upsell) | Upsell pipeline, plan upgrade opportunities | Weekly |
| Agent 22 (Analytics) | ARPU/LTV data, revenue attribution | Monthly |
| Agent 10 (Lifecycle) | Merchant tenure, lifetime data, usage depth | Monthly |
| Agent 06 (Churn Prevention) | Churned MRR events, at-risk MRR | Real-time on churn |
| Agent 02 / 03 | New merchant activated = New MRR event | Real-time on activation |

### Sends To

| Agent | What | When |
|---|---|---|
| Agent 20 (Offer Optimization) | Revenue optimization opportunities, A/B test requests | Monthly |
| Agent 21 (Executive Dashboard) | MRR/ARR/NRR weekly flash + monthly report | Weekly + Monthly |
| Agent 22 (Analytics) | Revenue attribution, expansion source breakdown | Monthly |
| Agent 01 (Acquisition) | High-LTV segment profiles for ICP update | Monthly |
| Agent 16 (Email) | Annual conversion campaign brief + merchant list | Quarterly |
| Agent 17 (WhatsApp) | Annual conversion + BNPL campaign briefs | Quarterly |
| Developer | NRR alerts, MRR decline warnings, pricing recommendations | As needed |
