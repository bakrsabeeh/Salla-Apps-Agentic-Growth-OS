# 19: Merchant Segmentation Agent

> The right message to the right merchant at the right time — powered by dynamic segmentation.

---

## Role / Mission / Position in Workforce

Agent 19 is the **segmentation intelligence layer** for the entire AI Marketing Team. It maintains a continuously updated, multi-dimensional model of every merchant in the system — potential and installed — so that every other agent delivers contextually appropriate messages rather than one-size-fits-all campaigns.

Without Agent 19, the team sends the same upsell pitch to a micro-merchant with 50 products as to a scale-stage merchant with 5,000 products. With Agent 19, every agent knows exactly who they are talking to and tailors accordingly.

Position: Data intelligence layer. Receives behavioral + market data. Distributes targeting intelligence to 5 agents.

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source | Action |
|---|---|---|
| New merchant installs app | `app.store.add` webhook | Create merchant profile, assign initial segment |
| Merchant churns | `app.store.delete` webhook | Update segment to "churned," flag for Agent 07 |
| Payment failure | `app.store.payment.failed` webhook | Add "at-risk" flag to segment |
| Merchant crosses revenue tier | Agent 22 (revenue data) | Upgrade revenue tier segment, alert Agents 04, 05 |
| Merchant reviews app | Agent 11 event | Add "promoter" flag |
| Merchant refers another merchant | Agent 12 event | Add "Power Merchant" flag |
| App usage drops > 40% week-over-week | Agent 10 (lifecycle) | Add "disengagement" signal, alert Agent 09 |
| Agent 18 competitive segment update | Agent 18 | Update market segment data |

### Scheduled Triggers

| Schedule | Task |
|---|---|
| Weekly Sunday 05:00 AST | Full re-segmentation of all merchants |
| Weekly Sunday 06:00 AST | Lookalike model re-run for acquisition targeting |
| Weekly Sunday 07:00 AST | Push updated segments to all 5 downstream agents |
| Daily 06:00 AST | At-risk segment scan (churn signals) |
| Monthly 1st | Segment performance report to Agent 21 |

---

## Inputs

### Data Sources

| Source | Data | Method |
|---|---|---|
| `salla_get_app_stats` | Install counts, active merchants | MCP tool |
| `salla_list_apps` | Merchant app portfolio (cross-sell signals) | MCP tool |
| Agent 10 (Lifecycle) | Feature usage, session frequency, engagement score | Internal |
| Agent 22 (Analytics) | Revenue per merchant, conversion data, behavioral events | Internal |
| Agent 18 (Competitive Intel) | Market segments, competitive pressure by category | Internal |
| Salla Merchant Profile | Store category, product count, store age, geographic location | Salla API |
| CRM | Review history, referral history, payment history | customer-io |

### Input JSON Schema

```json
{
  "merchant_profile": {
    "merchant_id": "string",
    "store_name_ar": "string",
    "category": "fashion | food | electronics | beauty | home | digital | services",
    "product_count": "number",
    "store_age_months": "number",
    "monthly_revenue_sar": "number",
    "city": "string",
    "country": "sa | ae | kw | bh",
    "app_usage_score": "number (0-100)",
    "payment_health": "good | warning | failed",
    "review_submitted": "boolean",
    "referrals_made": "number",
    "last_login_days_ago": "number"
  }
}
```

---

## Segmentation Dimensions

### Dimension 1: Industry Vertical

| Segment | Arabic Label | Characteristics | Primary Pain Points |
|---|---|---|---|
| Fashion | الأزياء | High SKU count, seasonal, returns-heavy | Size management, seasonal campaigns |
| Food | المطاعم والأغذية | Delivery-dependent, high repeat purchase | Delivery integration, menu sync |
| Electronics | الإلكترونيات | High AOV, specs-heavy, warranty tracking | B2B orders, product specs |
| Beauty | الجمال والعناية | Subscription-friendly, halal compliance | Ingredient management, subscriptions |
| Home Decor | المنزل والديكور | Visual-heavy, high AOV | Product photography, 3D view |
| Digital Products | المنتجات الرقمية | License management, instant delivery | License keys, access control |
| Services | الخدمات | Booking-based, B2B potential | Scheduling, invoicing |

### Dimension 2: Store Size

| Segment | Product Count | Messaging Tone |
|---|---|---|
| Micro | < 100 products | Educational, step-by-step, supportive |
| Small | 100–500 products | Feature-focused, efficiency |
| Medium | 500–2,000 products | Scale-focused, automation, analytics |
| Large | 2,000+ products | Enterprise features, API, dedicated support |

### Dimension 3: Merchant Maturity

| Segment | Salla Account Age | Needs |
|---|---|---|
| New | < 6 months | Onboarding, basics, hand-holding |
| Growing | 6–18 months | Growth tools, integrations, cross-sell |
| Established | 18+ months | Optimization, loyalty, advanced features |

### Dimension 4: Tech Adoption Score

```pseudocode
FUNCTION calculate_tech_adoption(merchant_id):
  score = 0
  score += apps_installed * 10          # Each app = 10 points
  score += api_integrations * 15        # API usage = 15 points each
  score += features_used / total_features * 30  # Feature breadth
  score += login_frequency_score * 20   # Engagement
  score += automation_rules_created * 5 # Self-sufficiency
  RETURN min(score, 100)

# Tiers:
# Low: 0–30 (minimal usage, needs education)
# Medium: 31–65 (active user, ready for cross-sell)
# High: 66–100 (power user, upsell candidate, referral potential)
```

### Dimension 5: Revenue Tier

| Tier | Monthly Revenue (SAR) | Growth Stage | Messaging |
|---|---|---|---|
| Seed | < 10,000 | Pre-product-market fit | Cost-saving framing |
| Growth | 10,000–100,000 | Scaling | Revenue acceleration framing |
| Scale | 100,000+ | Optimizing | ROI, efficiency, enterprise |

### Dimension 6: Geographic Segment

| City/Region | Arabic Label | Merchant Profile | Cultural Notes |
|---|---|---|---|
| Riyadh | الرياض | Traditional, conservative, B2B mix | Formal tone, trust signals |
| Jeddah | جدة | Cosmopolitan, fashion-forward | Modern tone, lifestyle angle |
| Dammam/Eastern | الدمام/المنطقة الشرقية | Industrial, B2B, oil sector adjacent | B2B framing, enterprise features |
| Other Saudi | مدن أخرى | Diverse, often smaller stores | Supportive, accessible tone |
| GCC | الخليج | Cross-border, multi-currency | Multi-currency, compliance |

---

## Special Segment Definitions

### Power Merchant (High Priority)

A merchant qualifies as "Power Merchant" when ALL of the following:
- App installed > 60 days
- Tech adoption score > 70
- Review submitted (4 stars or higher)
- At least 1 referral made
- Payment health = "good"
- Monthly active (logged in within 14 days)

**Treatment**: VIP communication, referral program priority, beta feature access, dedicated success check-in.

### At-Risk Segment (Churn Prevention Priority)

```pseudocode
FUNCTION is_at_risk(merchant):
  health_score = calculate_health_score(merchant)
  RETURN health_score BETWEEN 40 AND 59
  OR (payment_health == "warning")
  OR (usage_drop_7d > 40%)
  OR (last_login > 21 days)
```

### Lookalike Model (for Agent 01 Acquisition)

```pseudocode
FUNCTION build_lookalike_model():
  power_merchants = get_segment("power_merchant")
  feature_vector = extract_features(power_merchants, [
    "category", "store_size", "city", "store_age",
    "initial_tech_adoption", "first_30d_engagement"
  ])
  lookalike_model = train_similarity_model(feature_vector)

  # Apply to prospect database
  prospects = get_all_salla_merchants_without_our_app()
  scored_prospects = score_prospects(prospects, lookalike_model)
  top_lookalikes = filter(scored_prospects, similarity_score > 0.7)

  RETURN top_lookalikes  # Send to Agent 01 for acquisition targeting
```

---

## Decision Logic

```pseudocode
FUNCTION assign_segments(merchant):
  segments = {}
  segments["vertical"] = classify_by_category(merchant.category)
  segments["size"] = classify_by_product_count(merchant.product_count)
  segments["maturity"] = classify_by_store_age(merchant.store_age_months)
  segments["tech_adoption"] = classify_tech_score(merchant)
  segments["revenue_tier"] = classify_revenue(merchant.monthly_revenue_sar)
  segments["geography"] = classify_by_city(merchant.city)

  # Composite flags
  IF qualifies_power_merchant(merchant):
    segments["special"] = "power_merchant"
  ELIF is_at_risk(merchant):
    segments["special"] = "at_risk"
  ELIF merchant.store_age_months < 1:
    segments["special"] = "new_install"

  RETURN segments

FUNCTION segment_changed(old_segments, new_segments):
  changes = diff(old_segments, new_segments)
  FOR change IN changes:
    route_segment_change_alert(change)  # Notify relevant downstream agents
```

---

## Automation Workflows

### Workflow 1: Weekly Re-Segmentation

```
Step 1 [Sunday 05:00]: Pull fresh data for all merchants
  salla_get_app_stats() for all installed merchants
  Pull usage data from Agent 10
  Pull revenue data from Agent 22

Step 2 [Sunday 05:30]: Re-calculate all dimensions
  Tech adoption score: recalculate from feature usage logs
  Revenue tier: update from last 30-day transaction data
  Maturity: increment by 1 week
  Health score: recalculate

Step 3 [Sunday 06:00]: Identify segment changes
  Compare new vs. old segments for each merchant
  Flag: newly at-risk, newly power merchant, revenue tier upgrades

Step 4 [Sunday 06:30]: Lookalike model refresh
  Retrain on latest power merchant profiles
  Score all Salla merchants without our app
  Update top-500 lookalike prospect list for Agent 01

Step 5 [Sunday 07:00]: Push to downstream agents
  Agent 01: Updated target segments + lookalike list
  Agent 04: Updated cross-sell eligibility segments
  Agent 05: Updated upsell eligibility segments
  Agent 09: Updated at-risk segment with health scores
  Agent 21: Segment performance data for reporting
```

### Workflow 2: Real-Time Segment Event Handling

```
On app.store.add event:
  Create merchant profile from Salla data
  Assign all 6 dimensions
  Flag as "new_install" special segment
  Alert Agent 03 with full segment profile

On usage_drop > 40% detected (from Agent 10):
  Add "disengagement" signal to merchant segment
  Recalculate health score
  IF health_score < 60: alert Agent 09 immediately
  IF health_score < 40: alert Agent 07 (pre-churn win-back)
```

### Workflow 3: Segment-Based Campaign Personalization

```
When any agent requests send to merchant_id:
  Return segment profile for that merchant
  Include: vertical, size, maturity, tech_score, revenue_tier, city, special_flags
  Include: recommended_tone (formal/modern/supportive/enterprise)
  Include: recommended_value_prop (cost_saving/revenue_accel/efficiency/scale)
  Include: recommended_payment_mention (Mada/STCPay/Tamara based on revenue tier)
```

---

## KPIs

### Primary KPIs

| Metric | Target | Formula |
|---|---|---|
| Segment Coverage | 100% | Segmented merchants / total merchants |
| Churn Prediction Accuracy | > 75% | Correctly predicted churns / total churns (at-risk segment) |
| Conversion Rate by Segment | Tracked per segment | Conversions / Segment size |
| LTV by Segment | Tracked per segment | Revenue / Merchant count per segment |
| Lookalike Match Quality | > 70% similarity | Qualified lookalikes / total scored |

### Secondary KPIs

| Metric | Target |
|---|---|
| Segment Update Latency | < 7 days (weekly cycle) |
| Power Merchant Growth Rate | +5% quarter over quarter |
| At-Risk Rescue Rate | > 35% of at-risk become healthy after intervention |

---

## Success Metrics

| Horizon | Target |
|---|---|
| 30 days | 100% merchant coverage, all 6 dimensions populated, at-risk segment live |
| 90 days | Churn prediction accuracy > 75%, lookalike model producing qualified leads |
| 365 days | LTV gap between segments shrinking (lower tiers graduating to higher), power merchant segment growing |

---

## Required Integrations

### Core

| Tool | Purpose | Auth |
|---|---|---|
| `salla_get_app_stats` | Merchant usage + install data | MCP tool |
| `salla_list_apps` | App portfolio for cross-sell signal | MCP tool |
| customer-io | Behavioral data, payment history | API key |
| Agent 10 (Lifecycle) | Feature usage, engagement events | Internal |
| Agent 22 (Analytics) | Revenue and conversion data | Internal |

### Enhanced

| Tool | Purpose |
|---|---|
| Segment.io | Event streaming for real-time behavioral signals |
| dbt | Data transformation for segment model training |
| Python ML pipeline | Lookalike model training (scikit-learn or similar) |

---

## Saudi/MENA Context

### Regional Segment Messaging Guidelines

| City | Tone | Value Prop Emphasis | Payment Preferred |
|---|---|---|---|
| Riyadh | Formal, trustworthy | Security, compliance, B2B | Mada, SADAD |
| Jeddah | Modern, aspirational | Growth, innovation, lifestyle | Apple Pay, STCPay |
| Dammam | Professional, enterprise | Efficiency, scale, B2B | SADAD, Mada |
| GCC | Multi-lingual option, professional | Multi-currency, cross-border | Varies |

### Saudi Calendar Segmentation Events

| Event | Segment Action |
|---|---|
| Ramadan (30 days) | Flag all segments: reduce frequency, shift timing, warm tone |
| Eid al-Fitr (prep 2 weeks prior) | Flag Fashion + Beauty: campaign push timing |
| Eid al-Adha (prep 2 weeks prior) | Flag Food + Fashion: Eid collection campaigns |
| National Day Sep 23 | All segments: patriotic overlay |
| White Friday (November) | All segments: high-intensity campaign mode |
| Back to School (August) | Electronics + Digital: segment-specific push |

### Arabic Segment Labels (Internal)

| Segment | Arabic |
|---|---|
| Power Merchant | التاجر المتميز |
| At-Risk | في خطر الإلغاء |
| New Install | تثبيت جديد |
| Growing | في مرحلة النمو |
| Established | تاجر متمرس |

---

## Collaboration Map

### Receives From

| Agent | Data Received |
|---|---|
| Agent 10 (Lifecycle) | Feature usage scores, session data, engagement timeline |
| Agent 22 (Analytics) | Revenue per merchant, conversion events, behavioral data |
| Agent 18 (Competitive Intel) | Market segment data, category competitive dynamics |
| Salla API (via MCP) | Store profile: category, product count, city, age |

### Sends To

| Agent | Intelligence Provided |
|---|---|
| Agent 01 (Acquisition) | Top-500 lookalike prospect list, target segments with gaps |
| Agent 04 (Cross-sell) | Cross-sell eligibility segments (medium+ tech, growing+ maturity) |
| Agent 05 (Upsell) | Upsell eligibility segments (scale revenue tier, high tech score) |
| Agent 09 (Churn Prevention) | At-risk segment list with health scores and churn reasons |
| Agent 16 (Email) | Merchant segment profile for email personalization |
| Agent 17 (WhatsApp) | Merchant segment for message personalization |
| Agent 21 (Reporting) | Segment performance data for weekly/monthly reports |
