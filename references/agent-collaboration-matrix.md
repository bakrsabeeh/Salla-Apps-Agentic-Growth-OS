# Agent Collaboration Matrix — 23-Agent System

---

## How to Read This Matrix

- **Rows** = source agent (who sends the signal)
- **Columns** = destination agent (who receives the signal)
- **Cells** = signal name (see Signal Legend below for descriptions)
- **"—"** = no direct signal between these agents
- Agents communicate through Agent 22 as the central event hub in many cases; the matrix shows direct point-to-point signals only
- Salla webhooks and external systems are not shown (see salla-integrations.md)

---

## Collaboration Matrix

| From \ To | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **01** Merchant Acquisition | — | install_ready | — | — | — | — | — | — | — | — | — | — | — | — | content_req | — | outreach_msg | — | icp_request | — | — | acq_event | partner_lead |
| **02** App Install Conversion | — | — | new_install | — | — | — | — | — | — | — | — | — | — | seo_req | content_req | — | — | — | — | ab_test_req | — | install_event | — |
| **03** Activation | — | — | — | cross_sell_ready | upsell_ready | — | — | — | failed_activation | stage_update | review_req | — | — | — | — | email_trigger | wa_trigger | — | — | — | — | activation_event | — |
| **04** Cross-Sell | — | — | — | — | — | — | — | — | — | stage_update | — | — | revenue_update | — | content_req | email_trigger | wa_trigger | — | segment_req | ab_test_req | — | cross_sell_event | — |
| **05** Upsell | — | — | — | — | — | — | — | — | — | stage_update | — | — | revenue_update | — | content_req | email_trigger | wa_trigger | — | segment_req | ab_test_req | — | upsell_event | — |
| **06** Revenue Recovery | — | — | — | — | — | — | — | — | — | payment_status | — | — | — | — | — | dunning_email | dunning_wa | — | — | — | — | recovery_event | — |
| **07** Win-Back | — | — | — | — | — | — | — | — | — | reactivation | — | — | revenue_update | — | content_req | winback_email | winback_wa | — | churn_segment | ab_test_req | — | winback_event | — |
| **08** Retention | — | — | — | cross_sell_prompt | upsell_prompt | — | — | — | escalate_at_risk | stage_update | review_req | — | — | — | content_req | email_trigger | wa_trigger | — | segment_req | — | — | retention_event | — |
| **09** Churn Prevention | — | — | — | — | — | — | winback_trigger | — | — | stage_update | — | — | — | — | — | email_trigger | wa_trigger | — | segment_req | — | churn_alert | churn_event | — |
| **10** Lifecycle Tracking | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | lifecycle_event | — |
| **11** Reviews & Reputation | — | listing_update | — | — | — | — | — | — | — | — | — | ranking_signal | — | — | review_content | — | review_req | — | — | — | rating_update | review_event | — |
| **12** Ranking | — | listing_update | — | — | — | — | — | — | — | — | — | — | — | seo_signal | content_brief | — | — | competitor_rank | — | — | ranking_update | ranking_event | — |
| **13** Revenue Expansion | — | — | — | cross_sell_brief | upsell_brief | — | — | — | — | — | — | — | — | — | — | — | — | — | segment_revenue | — | revenue_report | revenue_event | — |
| **14** SEO Growth | — | seo_update | — | — | — | — | — | — | — | — | — | — | — | — | keyword_brief | — | — | keyword_data | — | — | — | seo_event | — |
| **15** Content Marketing | — | listing_copy | — | — | — | — | — | — | — | — | — | — | — | — | — | email_content | wa_content | keyword_req | — | content_test | — | content_event | partner_content |
| **16** Email | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | email_event | — |
| **17** WhatsApp | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | wa_event | — |
| **18** Competitive Intel | acq_brief | — | — | — | — | — | — | — | — | — | competitor_review | ranking_insight | pricing_signal | keyword_gap | content_brief | — | — | — | market_brief | — | competitor_alert | intel_event | — |
| **19** Segmentation | icp_update | — | — | segment_data | segment_data | — | churn_segment | segment_data | at_risk_segment | — | — | — | segment_revenue | — | segment_brief | — | — | — | — | — | segment_report | segment_event | — |
| **20** Offer Performance | — | ab_result | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ab_event | — |
| **21** Executive Dashboard | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | report_sent | — |
| **22** Performance Analytics | acq_metrics | — | — | — | — | — | — | needs_attention | risk_flag | — | — | — | revenue_metrics | — | — | — | — | — | health_dist | ab_significance | weekly_rollup | — | — |
| **23** Partner Intelligence | partner_opp | — | — | — | — | — | — | — | — | — | — | — | — | — | partner_content | — | — | — | — | — | partner_report | partner_event | — |

---

## Signal Legend

| Signal Name | Description | Sending Agent(s) |
|---|---|---|
| `install_ready` | Outreach has warmed a merchant; app listing URL provided for conversion | 01 |
| `new_install` | Salla app.store.add webhook confirmed; activation clock starts | 02 |
| `cross_sell_ready` | Merchant has activated; cross-sell eligibility evaluated | 03 |
| `upsell_ready` | Merchant has activated; upsell eligibility evaluated | 03 |
| `failed_activation` | Merchant did not reach FVM in 7 days | 03 |
| `stage_update` | Merchant lifecycle stage has changed | 03, 04, 05, 06, 07, 08, 09 |
| `review_req` | Request Agent 11 to solicit a review from this merchant | 03, 08, 11 |
| `revenue_update` | MRR changed due to upgrade, downgrade, or expansion | 04, 05, 07, 13 |
| `payment_status` | Payment event: recovered or still failed | 06 |
| `dunning_email` | Trigger email dunning message for failed invoice | 06 |
| `dunning_wa` | Trigger WhatsApp dunning message for failed invoice | 06 |
| `winback_trigger` | Churned merchant; begin win-back sequence | 09 |
| `winback_email` | Send win-back email campaign | 07 |
| `winback_wa` | Send win-back WhatsApp campaign | 07 |
| `reactivation` | Merchant reactivated after churn | 07 |
| `cross_sell_prompt` | Retention agent identifies cross-sell opportunity | 08 |
| `upsell_prompt` | Retention agent identifies upsell opportunity | 08 |
| `escalate_at_risk` | Merchant downgraded to At Risk tier; escalate to Agent 09 | 08 |
| `churn_alert` | Critical merchant detected; developer and Agent 21 alerted | 09 |
| `lifecycle_event` | Any merchant lifecycle milestone logged | 10 |
| `rating_update` | App rating changed (up or down) | 11 |
| `review_event` | New review received and logged | 11 |
| `listing_update` | App store listing should be updated based on review/ranking data | 11, 12 |
| `ranking_signal` | Review count and rating sent as input for ranking algorithm | 11 |
| `ranking_update` | App ranking position updated | 12 |
| `ranking_event` | Ranking changed; logged to Agent 22 | 12 |
| `competitor_rank` | Competitor ranking data for Agent 12 context | 18 |
| `seo_signal` | Ranking data to inform SEO keyword strategy | 12 |
| `revenue_report` | Aggregated MRR, ARPU, NRR, expansion metrics | 13 |
| `revenue_event` | Any revenue-affecting event logged | 13, 04, 05, 07 |
| `cross_sell_brief` | Which products/plans are most cross-sell eligible by segment | 13 |
| `upsell_brief` | Which plans are most upsell eligible by segment | 13 |
| `seo_update` | SEO improvements made; app listing updated | 14 |
| `seo_event` | SEO action logged | 14 |
| `keyword_brief` | Priority keywords from SEO for content to target | 14 |
| `keyword_data` | Current keyword rankings and gaps | 14 |
| `keyword_gap` | Keywords where competitor ranks but we do not | 18 |
| `keyword_req` | Request keyword data for content planning | 15 |
| `content_req` | Request content creation for specific purpose | Multiple |
| `content_event` | Content published and logged | 15 |
| `content_brief` | Competitor-informed content topics and angles | 18 |
| `listing_copy` | Updated app listing copy from content team | 15 |
| `partner_content` | Co-marketing content for partner initiatives | 15 |
| `email_trigger` | Instruction to Agent 16 to send a specific email | Multiple |
| `email_content` | Pre-written email content for Agent 16 to use | 15 |
| `email_event` | Email sent/opened/clicked/converted | 16 |
| `wa_trigger` | Instruction to Agent 17 to send a specific WhatsApp message | Multiple |
| `wa_content` | Pre-written WhatsApp content for Agent 17 to use | 15 |
| `wa_event` | WhatsApp message sent/delivered/replied | 17 |
| `acq_brief` | Acquisition intelligence brief: target segments, messaging angles | 18 |
| `market_brief` | Market intelligence summary for segmentation | 18 |
| `competitor_alert` | Significant competitor action detected | 18 |
| `intel_event` | Competitive intelligence event logged | 18 |
| `competitor_review` | Competitor review data (common complaints, praised features) | 18 |
| `pricing_signal` | Competitor pricing change detected | 18 |
| `ranking_insight` | Marketplace ranking data for competitive context | 18 |
| `icp_request` | Request updated ICP from segmentation agent | 01 |
| `icp_update` | Updated ideal customer profile definition | 19 |
| `segment_data` | Merchant segment classification data | 19 |
| `segment_req` | Request merchant segment classification | Multiple |
| `segment_brief` | Segment summary for content targeting | 19 |
| `segment_revenue` | Revenue metrics per segment | 19 |
| `at_risk_segment` | At-risk merchant segment profile for intervention targeting | 19 |
| `churn_segment` | Churned merchant segment classification for win-back targeting | 19 |
| `segment_report` | Full segment health report | 19 |
| `segment_event` | Segment assignment changed | 19 |
| `ab_test_req` | Request A/B test setup for specific experiment | Multiple |
| `ab_result` | A/B test results delivered | 20 |
| `ab_event` | A/B test milestone logged | 20 |
| `content_test` | Request A/B test on content variants | 15 |
| `ab_significance` | Statistical significance calculation result | 22 |
| `weekly_rollup` | Full weekly metrics package for executive dashboard | 22 |
| `acq_event` | Merchant acquisition action logged | 01 |
| `activation_event` | Activation milestone logged | 03 |
| `cross_sell_event` | Cross-sell action/outcome logged | 04 |
| `upsell_event` | Upsell action/outcome logged | 05 |
| `recovery_event` | Revenue recovery action/outcome logged | 06 |
| `winback_event` | Win-back action/outcome logged | 07 |
| `retention_event` | Retention action logged | 08 |
| `churn_event` | Churn prevention action/outcome logged | 09 |
| `install_event` | Install event logged for attribution | 02 |
| `report_sent` | Executive report delivered | 21 |
| `needs_attention` | Agent 22 flags merchants needing attention to Agent 08 | 22 |
| `risk_flag` | Agent 22 flags At Risk or Critical merchant to Agent 09 | 22 |
| `health_dist` | Health score distribution summary | 22 |
| `acq_metrics` | Acquisition funnel metrics for Agent 01 performance review | 22 |
| `revenue_metrics` | Revenue metrics for Agent 13 | 22 |
| `partner_opp` | Partner referral opportunity or warm lead | 23 |
| `partner_content` | Co-marketing content request | 23 |
| `partner_report` | Weekly partner ecosystem report | 23 |
| `partner_event` | Partner action/outcome logged | 23 |
| `partner_lead` | Partner-referred merchant lead | 01 |

---

## Key Collaboration Patterns

The following five multi-agent loops represent the most impactful collaboration patterns in the system.

### Pattern 1: The Install-to-Revenue Loop
The most important value chain in the system.

```
01 (Acquisition) → 02 (Conversion) → new_install
→ 03 (Activation) → cross_sell_ready / upsell_ready
→ 04 (Cross-Sell) + 05 (Upsell) → revenue_update
→ 13 (Revenue Expansion) → revenue_report
→ 22 (Analytics) → weekly_rollup
→ 21 (Dashboard) → developer decision
```

Every install that successfully converts to revenue travels this path. Agent 22 measures the conversion rate at each step. Agent 21 surfaces it to the developer.

### Pattern 2: The Health Score Intervention Loop
The system's retention backbone.

```
22 (Analytics) — continuous health score calculation
→ risk_flag to 09 (Churn Prevention) when score < 60
→ 09 sends intervention via 16 (Email) + 17 (WhatsApp)
→ 09 sends stage_update to 10 (Lifecycle)
→ 22 ingests all events, recalculates health score
→ If recovered: 22 notifies 08 (Retention) to continue nurture track
→ If not recovered: 09 triggers winback_trigger to 07 (Win-Back)
```

This loop runs continuously for every merchant. It is the primary churn defense mechanism.

### Pattern 3: The Review-Ranking Flywheel
How merchant satisfaction translates to organic growth.

```
03 (Activation) or 08 (Retention) → review_req to 11 (Reviews)
→ 11 solicits review via 17 (WhatsApp)
→ Review submitted → 11 sends rating_update + listing_update to 12 (Ranking)
→ 12 analyzes ranking impact, sends seo_signal to 14 (SEO)
→ 14 optimizes listing → sends seo_update to 02 (Conversion)
→ Better listing → higher conversion rate → more installs
→ More installs → 22 logs install velocity → ranking improves further
```

This flywheel is self-reinforcing. Each positive review makes the next install slightly more likely.

### Pattern 4: The Competitive Intelligence Pipeline
How market intelligence flows through to acquisition and content.

```
18 (Competitive Intel) → acq_brief to 01 (Acquisition)
→ 18 → content_brief to 15 (Content)
→ 18 → keyword_gap to 14 (SEO)
→ 18 → market_brief to 19 (Segmentation)
→ 19 → segment_brief to 15 (Content)
→ 15 publishes content → content_event to 22 (Analytics)
→ 22 measures traffic and install attribution from content
→ 22 → acq_metrics to 01 (Acquisition) — which content drove installs?
```

Agent 18 is the intelligence input; Agent 22 is the measurement output. Together they tell the developer what the market wants and whether the response is working.

### Pattern 5: The Revenue Recovery Chain
How a payment failure is handled end-to-end.

```
Salla Webhook: app.store.payment.failed
→ 22 (Analytics) logs event, updates health score
→ 22 → risk_flag to 06 (Revenue Recovery)
→ 06 → dunning_wa to 17 (WhatsApp) + dunning_email to 16 (Email)
→ 17 + 16 deliver dunning sequence
→ IF recovered: 06 → payment_status to 10 (Lifecycle) → merchant ACTIVE
→ IF not recovered after 14 days:
    → 09 (Churn Prevention) → winback_trigger to 07 (Win-Back)
    → 07 begins win-back sequence via 16 + 17
    → All events logged to 22 → recovery_rate updated
    → 21 receives monthly recovery report
```

This chain handles both involuntary churn (payment failure) and voluntary churn (cancellation after failure), and has multiple recovery opportunities at each stage.
