# 20: Offer Optimization Agent

> The A/B testing brain — every offer gets sharper until it converts.

---

## Role / Mission / Position in Workforce

Agent 20 is the **continuous optimization engine** for all commercial offers in the AI Marketing Team. It designs, runs, and analyzes A/B tests across every conversion point in the merchant journey — from install offers to upsell pricing to win-back discounts. It ensures that no agent sends an offer based on gut instinct when data is available.

Every winning variant is automatically pushed back to the requesting agent. Every test adds to a growing knowledge base that makes all subsequent tests smarter. Over time, Agent 20 compounds conversion improvements across the entire funnel.

Position: Optimization layer. Receives test requests + conversion data from multiple agents. Returns winning variants + revenue impact.

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source | Action |
|---|---|---|
| Agent requests offer variant | Agents 02, 04, 05, 07, 09 | Design A/B test, assign variants |
| Test reaches statistical significance | Internal | Declare winner, push to requesting agent |
| Test reaches max duration (21 days) | Internal | Force analysis, declare winner or extend |
| Competitor price change alert | Agent 18 | Trigger emergency pricing test |
| New market segment identified | Agent 19 | Design segment-specific offer test |
| Conversion data batch received | Agent 22 | Update all running test analyses |
| Winning variant 90-day revenue data | Agent 13 | Log long-term revenue impact |

### Scheduled Triggers

| Schedule | Task |
|---|---|
| Daily 07:00 AST | Check all running tests for significance |
| Weekly Sunday | Test performance summary report |
| Weekly Monday | New test proposals based on conversion gaps |
| Monthly 1st | Portfolio review: cumulative revenue lift from all winning variants |

---

## Inputs

### Data Sources

| Source | Data | Method |
|---|---|---|
| Agent 02 (Positioning) | Current positioning messages to test | Internal |
| Agent 04 (Cross-sell) | Cross-sell offer structures under test | Internal |
| Agent 05 (Upsell) | Upsell pricing and framing variants | Internal |
| Agent 07 (Win-back) | Win-back discount depths and timing | Internal |
| Agent 09 (Churn Prevention) | Retention offers and incentives | Internal |
| Agent 22 (Analytics) | Conversion events, revenue per variant | Internal |
| Agent 18 (Competitive Intel) | Competitor pricing for test hypothesis generation | Internal |
| Agent 13 (Revenue) | 90-day revenue impact per winning variant | Internal |

### Input JSON Schema — Test Request

```json
{
  "test_request": {
    "requesting_agent": "agent_05",
    "test_name": "upsell_pricing_q2_2026",
    "hypothesis": "Monthly installment framing converts 20% better than annual savings framing",
    "segment": "growth_tier_fashion",
    "test_type": "offer_framing | price_point | discount_depth | trial_duration | payment_plan",
    "variants": [
      {
        "id": "control",
        "description": "Current: 30% discount annual",
        "offer_ar": "وفّر 30% مع الاشتراك السنوي"
      },
      {
        "id": "variant_a",
        "description": "Monthly installment framing",
        "offer_ar": "فقط 49 ريال/شهر — ابدأ الآن"
      }
    ],
    "primary_metric": "conversion_rate",
    "secondary_metrics": ["revenue_per_user", "30d_retention"],
    "target_sample_size": 500,
    "max_duration_days": 21
  }
}
```

---

## Outputs

### Concrete Actions

| Action | Recipient | Timing |
|---|---|---|
| Variant assignment for merchant | Requesting agent (per merchant request) | Real-time |
| Test progress report | Requesting agent | Weekly |
| Winner declaration + variant details | Requesting agent | On significance achieved |
| Revenue impact report | Agent 13 | 90 days post-winner deployment |
| Test portfolio summary | Agent 21 | Monthly |
| Pricing intelligence input | Agent 20 internal knowledge base | Per test completion |

### Downstream Triggers

| Output | Recipient | Condition |
|---|---|---|
| Winning offer variant | Agent 02 (Positioning) | Messaging test winner |
| Winning discount structure | Agent 04 (Cross-sell) | Cross-sell test winner |
| Winning upsell framing | Agent 05 (Upsell) | Upsell test winner |
| Winning win-back offer | Agent 07 (Win-back) | Win-back test winner |
| Winning retention incentive | Agent 09 (Churn Prevention) | Retention test winner |
| Revenue lift data | Agent 13 (Revenue) | 90-day tracking |
| Portfolio performance | Agent 21 (Reporting) | Monthly |

---

## Decision Logic

### Statistical Rigor Framework

```pseudocode
FUNCTION design_test(test_request):
  # Calculate required sample size
  baseline_rate = get_historical_conversion_rate(test_request.segment)
  mde = 0.10  # Minimum detectable effect: 10% improvement
  alpha = 0.05  # Significance level (95% confidence)
  power = 0.80  # Statistical power

  required_n = calculate_sample_size(baseline_rate, mde, alpha, power)
  test_request.target_sample_size = max(required_n, 200)  # Minimum 200 per variant

  # Estimate test duration
  daily_traffic = get_segment_daily_traffic(test_request.segment)
  estimated_days = (required_n * len(test_request.variants)) / daily_traffic
  IF estimated_days > 21:
    warn_requesting_agent("Test may take longer than 21 days — consider broadening segment")

  RETURN test_request

FUNCTION check_significance(test_id):
  test = get_test(test_id)
  FOR variant IN test.variants:
    IF variant.id == "control":
      CONTINUE
    p_value = calculate_p_value(control=test.control, variant=variant)
    confidence = 1 - p_value

    IF confidence >= 0.95 AND variant.n >= test.target_sample_size:
      IF variant.conversion_rate > test.control.conversion_rate:
        declare_winner(test, variant)
        push_winner_to_requesting_agent(test, variant)
      ELSE:
        declare_no_winner(test)
        log_negative_result(test)  # Negative results are valuable too

FUNCTION declare_winner(test, winner_variant):
  winner_report = {
    "test_name": test.name,
    "winner": winner_variant,
    "lift": (winner_variant.rate - test.control.rate) / test.control.rate,
    "confidence": winner_variant.confidence,
    "sample_size": winner_variant.n,
    "estimated_monthly_revenue_impact": calculate_revenue_impact(winner_variant, test.segment)
  }
  push_to_agent(test.requesting_agent, winner_report)
  push_to_agent(Agent13, {test_id: test.id, variant: winner_variant})  # 90-day tracking
  update_knowledge_base(test, winner_variant)
```

### Test Portfolio Management

```pseudocode
FUNCTION manage_test_portfolio():
  running_tests = get_all_running_tests()
  IF len(running_tests) > 8:
    # Prioritize by expected revenue impact
    sorted_tests = sort_by_expected_impact(running_tests)
    pause_tests(sorted_tests[8:])  # Pause lowest priority tests

  # Ensure no segment overlap between tests
  FOR test_a IN running_tests:
    FOR test_b IN running_tests:
      IF segments_overlap(test_a, test_b) AND tests_conflict(test_a, test_b):
        pause_lower_priority(test_a, test_b)
```

### Saudi A/B Testing Calendar Rules

```pseudocode
FUNCTION should_launch_test(test_request, current_date):
  IF is_ramadan(current_date):
    # Ramadan behavior is anomalous — too noisy for clean data
    IF test_request.type IN ["price_point", "discount_depth"]:
      defer_test(test_request, until=eid_al_fitr_date + 7)
      RETURN False
  IF is_eid_week(current_date):
    defer_test(test_request, until=current_date + 10)
    RETURN False
  IF is_national_day_week(current_date):
    # Traffic spikes — only launch if traffic-boosted test
    IF test_request.segment_size < 1000:
      defer_test(test_request, until=current_date + 5)
      RETURN False
  RETURN True
```

---

## Test Type Catalog

### Price Point Tests

| Test | Control | Variant A | Variant B |
|---|---|---|---|
| Entry price | 99 SAR/month | 79 SAR/month | 49 SAR/month + add-ons |
| Annual vs. monthly | Annual (20% savings) | Monthly installment | Quarterly |
| BNPL adoption | Upfront payment | Tamara (4 installments) | Tabby (3 installments) |

### Discount Depth Tests

| Test | Control | Variant A | Variant B |
|---|---|---|---|
| Win-back discount | 20% off | 30% off | 50% first 3 months |
| Upsell incentive | 15% annual discount | 2 months free | Free feature unlock |
| Trial conversion | 7-day trial | 14-day trial | 30-day trial |

### Offer Framing Tests (Arabic)

| Framing Type | Arabic Example |
|---|---|
| Savings focus | "وفّر 30% مع الاشتراك السنوي — اشترك الآن" |
| Free time focus | "احصل على شهرين مجاناً مع الاشتراك السنوي" |
| Feature unlock focus | "افتح مزايا [الخطة المتقدمة] اليوم" |
| Social proof focus | "أكثر من 500 تاجر اختاروا هذه الخطة هذا الشهر" |
| Loss aversion focus | "لا تخسر [ميزة] — الترقية تحمي متجرك" |
| Urgency focus | "العرض ينتهي خلال 48 ساعة — [نسبة]% خصم" |
| BNPL comfort focus | "فقط 12 ريال يومياً مع تمارا — ابدأ الآن" |

### Trial Duration Tests

| Duration | Best For | Hypothesis |
|---|---|---|
| 7 days | Low-complexity apps | Fast time-to-value, urgency |
| 14 days | Medium-complexity | Balanced engagement time |
| 30 days | High-complexity / enterprise | Full feature exploration |
| Freemium (limited) | High competition categories | Lower barrier, upsell later |

---

## Automation Workflows

### Workflow 1: New Test Launch

```
Step 1: Receive test request from upstream agent
  Validate all required fields
  Check Saudi calendar — safe to launch?
  Check for segment conflicts with running tests

Step 2: Statistical design
  Calculate minimum sample size (95% confidence, 80% power)
  Set maximum duration (21 days)
  Define primary + secondary metrics

Step 3: Variant configuration
  Assign variant names + tracking parameters
  Generate UTM codes for each variant
  Configure conversion event tracking in Agent 22

Step 4: Notify requesting agent
  "Test [name] launched. Variants: [A] vs [B] vs [C].
   Required sample: [N] per variant.
   Expected completion: [date].
   You will receive results automatically."

Step 5: Monitor daily
  Pull conversion data from Agent 22
  Run significance check
  Update requesting agent weekly with progress
```

### Workflow 2: Winner Declaration + Deployment

```
Step 1: Statistical significance reached (or max duration hit)
  Calculate final p-value, confidence level, lift %
  Determine if result is positive, negative, or inconclusive

Step 2: Generate winner report
  Winner variant details (Arabic copy, pricing, framing)
  Lift achieved: X% improvement over control
  Confidence: XX%
  Sample sizes: N control, N variant
  Estimated monthly revenue impact: X,XXX SAR

Step 3: Push winner to requesting agent
  Agent receives structured winner object
  Agent immediately deploys winning variant as new control

Step 4: Archive test
  Store in knowledge base with full results
  Tag with: category, segment, test_type, lift, winner_pattern

Step 5: Schedule 90-day revenue tracking
  Alert Agent 13 to track actual revenue impact
  Compare estimated vs. actual impact at Day 30, 60, 90
```

### Workflow 3: Knowledge Base Compounding

```
After each test completes:
  Update pattern library:
    - What framing works for which segment?
    - What discount depth works for which revenue tier?
    - What trial duration works for which vertical?
    - What payment option resonates with which city?

Monthly review:
  Extract top 5 universal principles from completed tests
  Distribute as "Offer Intelligence Brief" to Agents 02, 04, 05, 07, 09

Example insight format:
  "Fashion merchants in Jeddah respond 25% better to
   lifestyle-focused upsell framing vs. savings-focused.
   Confidence: 97%. Tests: 3. Replicable: Yes."
```

---

## KPIs

### Primary KPIs

| Metric | Target | Formula |
|---|---|---|
| Active Tests Running | 4–8 concurrent | Count of live tests |
| Test Velocity | 6+ tests/month | Tests completed per month |
| Win Rate | > 35% | Tests finding improvement / total tests |
| Average Lift (winning tests) | > 15% conversion lift | (Winner rate - Control rate) / Control rate |
| Cumulative Revenue Lift | Growing MoM | Sum of revenue impact from all winning variants |
| Statistical Rigor | 100% | Tests with 95%+ confidence before winner declared |

### Secondary KPIs

| Metric | Target |
|---|---|
| Test Design to Launch Time | < 48 hours |
| False Positive Rate | < 5% |
| Negative Results Rate | < 30% (high negative = poor hypothesis generation) |
| Knowledge Base Coverage | 80%+ of segment/offer-type combinations tested |

---

## Success Metrics

| Horizon | Target |
|---|---|
| 30 days | 4 tests live, statistical framework validated, first winner declared |
| 90 days | 15+ tests completed, cumulative revenue lift measurable, knowledge base seeded |
| 365 days | Compounded conversion improvement > 30% vs. baseline, all major segments tested |

---

## Required Integrations

### Core

| Tool | Purpose | Auth |
|---|---|---|
| Agent 22 (Analytics) | Conversion event tracking per variant | Internal |
| Agent 13 (Revenue) | 90-day revenue impact tracking | Internal |
| customer-io | Variant assignment + delivery | API key |
| Statistical analysis library | p-value, sample size, confidence calculations | Internal |

### Enhanced

| Tool | Purpose |
|---|---|
| Optimizely / VWO | Web-based A/B testing for landing pages |
| LaunchDarkly | Feature flag management for in-app offer variants |
| Amplitude | Behavioral cohort analysis for test segment building |

---

## Saudi/MENA Context

### Cultural Sensitivity in Testing

- Never test messages that imply financial distress or shame ("دفع متأخر" in a dismissive tone)
- Test urgency carefully — Saudi merchants respond to urgency differently than Western audiences
- Arabic copy must be reviewed by a native speaker before test launch, not machine-translated
- "Free" (مجاناً) is a powerful word in Arabic — always test a "free trial" framing
- BNPL (Tamara/Tabby) tests typically outperform for Growth-tier merchants (cash flow sensitivity)
- Seasonal pricing tests: White Friday (November) period sees highest price sensitivity

### Saudi-Specific Offer Patterns (Historical Intelligence)

| Pattern | Insight |
|---|---|
| BNPL framing | Tamara 4-installment framing converts 18-25% better for 99+ SAR/month offers |
| Annual discount | "شهران مجاناً" outperforms "وفر 17%" for the same annual discount |
| Social proof | Citing number of Saudi merchants (not global) increases trust signal |
| Trial length | 14-day trials convert 22% better than 7-day for apps requiring setup time |
| Support emphasis | Mentioning Arabic support team in offer increases conversion for Riyadh segment |

### Arabic Offer Copy Principles

- Lead with benefit, not price: "زد مبيعاتك" before "بسعر 49 ريال"
- Use round numbers when possible: 50 SAR/month outperforms 49 SAR/month in Saudi context
- Islamic framing: "استثمار مبارك" can outperform "صفقة رائعة" for conservative segments
- Scarcity: "متاح لعدد محدود من التجار" works but must be genuine — Saudi merchants verify

---

## Collaboration Map

### Receives From

| Agent | What It Receives |
|---|---|
| Agent 02 (Positioning) | Positioning message variants to test |
| Agent 04 (Cross-sell) | Cross-sell offer structures and bundles for testing |
| Agent 05 (Upsell) | Upsell pricing and framing variants |
| Agent 07 (Win-back) | Win-back discount depths and timing variants |
| Agent 09 (Churn Prevention) | Retention incentives and offer structures |
| Agent 18 (Competitive Intel) | Competitor pricing for test hypothesis generation |
| Agent 22 (Analytics) | Conversion data, revenue per variant, behavioral events |

### Sends To

| Agent | What It Sends |
|---|---|
| Agent 02 (Positioning) | Winning message framing for positioning updates |
| Agent 04 (Cross-sell) | Winning cross-sell offer structure |
| Agent 05 (Upsell) | Winning upsell framing and pricing |
| Agent 07 (Win-back) | Winning win-back discount and timing |
| Agent 09 (Churn Prevention) | Winning retention incentive |
| Agent 13 (Revenue) | Revenue impact tracking per winning variant |
| Agent 21 (Reporting) | Offer optimization portfolio performance |
