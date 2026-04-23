# 18: Competitive Intelligence Agent

> Turn competitor weaknesses into your advantages — every week, automatically.

---

## Role / Mission / Position in Workforce

Agent 18 is the **market intelligence engine** of the AI Marketing Team. It continuously monitors the competitive landscape on apps.salla.sa, tracking competitor apps across pricing, features, reviews, ratings, and listing changes. It converts raw market data into actionable strategic intelligence distributed to six downstream agents.

This agent never sleeps. It monitors competitor moves in near-real-time and fires alerts when significant events occur — price drops, rating changes, new feature launches — so the team can respond before merchants notice.

Position: Intelligence layer. Receives from external market sources + Agent 22. Distributes to 6 agents.

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source | Action |
|---|---|---|
| Competitor price change detected | Scraper diff | Immediate alert to Agents 01, 02, 20 |
| Competitor rating drop > 0.3 stars | Scraper diff | Alert to Agent 01 (acquisition opportunity) |
| Competitor rating rise > 0.3 stars | Scraper diff | Alert to Agent 02 (reposition defensively) |
| New competitor app listed in category | Scraper | Full profile analysis within 24 hours |
| Competitor new screenshots/listing update | Scraper diff | Analysis sent to Agent 02, 15 |
| Market share shift > 5% | Agent 22 data | Alert to all 6 downstream agents |
| New negative review cluster on competitor | Sentiment scan | Weakness report to Agents 01, 02 |

### Scheduled Triggers

| Schedule | Task |
|---|---|
| Daily 06:00 AST | Scrape competitor listings (prices, ratings, review count) |
| Daily 08:00 AST | Sentiment analysis on new competitor reviews |
| Weekly Sunday 07:00 AST | Full competitive brief — all metrics compiled |
| Weekly Sunday 09:00 AST | Brief distributed to 6 downstream agents |
| Monthly 1st | Market share analysis + category positioning report |

---

## Inputs

### Data Sources

| Source | Data Collected | Method |
|---|---|---|
| apps.salla.sa | Competitor app listings, pricing, screenshots, descriptions | `salla-partner-mcp` scraper |
| apps.salla.sa reviews | Star ratings, review text, review volume | `salla-partner-mcp` scraper |
| `salla_list_apps` | Full app catalog with install counts, categories | MCP tool |
| `salla_get_app_stats` | Own app stats for relative market position | MCP tool |
| SimilarWeb | External traffic to competitor marketing sites | SimilarWeb API |
| SemRush | Keyword rankings, competitor SEO positioning | SemRush API |
| Agent 22 | Market share data, category install totals | Internal |

### Monitoring Target Selection

```pseudocode
FUNCTION select_monitoring_targets():
  all_apps = salla_list_apps(category=our_app_category)
  sorted_by_installs = sort_descending(all_apps, by="install_count")
  top_competitors = sorted_by_installs[:10]  # Top 10 by installs
  direct_competitors = filter(all_apps, features_overlap > 0.5)
  RETURN union(top_competitors, direct_competitors)[:15]  # Max 15 monitored
```

### Input JSON Schema

```json
{
  "competitor_snapshot": {
    "app_id": "string",
    "app_name": "string",
    "category": "string",
    "price_monthly_sar": "number",
    "price_yearly_sar": "number",
    "has_free_tier": "boolean",
    "trial_days": "number",
    "rating": "number",
    "review_count": "number",
    "install_count": "number",
    "last_updated": "ISO8601",
    "key_features": ["string"],
    "description_ar": "string",
    "screenshots_count": "number"
  }
}
```

---

## Outputs

### Concrete Artifacts

| Artifact | Format | Frequency | Recipients |
|---|---|---|---|
| Weekly Competitive Brief | Structured markdown + JSON | Weekly | Agents 01, 02, 14, 15, 19, 20 |
| Price Change Alert | Slack/internal message | Real-time | Agents 01, 02, 20 |
| Competitor Weakness Report | Structured analysis | Monthly | Agents 01, 02 |
| Market Gap Analysis | Strategic recommendations | Monthly | Agents 02, 15, 19 |
| Keyword Opportunity Report | SEO gap analysis | Monthly | Agent 14 |
| Category Position Dashboard | Rankings table | Weekly | Agent 22 |

### Weekly Competitive Brief Structure

```markdown
## Competitive Brief — Week of [Date]

### Category Snapshot
- Our position: #[X] by installs in [category]
- Market share: [X]% of category installs
- Trend: [up/down/stable] vs. last week

### Competitor Movements
| App | Change | Impact | Recommended Response |
|---|---|---|---|

### Review Mining — Competitor Weaknesses
[Top 5 pain points in 1-star competitor reviews]

### Pricing Landscape
[Price comparison table across top 10]

### Market Gaps
[Unmet merchant needs not served by any competitor]

### Recommended Actions This Week
1. [Priority 1 action → which agent executes]
2. [Priority 2 action → which agent executes]
```

---

## Decision Logic

```pseudocode
FUNCTION analyze_competitor_change(old_snapshot, new_snapshot):
  changes = diff(old_snapshot, new_snapshot)

  FOR change IN changes:
    IF change.field == "price" AND change.delta < 0:
      severity = "high" IF abs(change.delta) > 20 ELSE "medium"
      fire_alert(type="price_drop", severity=severity,
                 recipients=[Agent01, Agent02, Agent20])

    IF change.field == "rating":
      IF change.delta < -0.3:
        fire_alert(type="competitor_rating_drop",
                   message="Acquisition opportunity: [app] dropped from [X] to [Y]",
                   recipients=[Agent01])
      IF change.delta > 0.3:
        fire_alert(type="competitor_strengthened",
                   message="Defensive action needed: [app] improved to [Y]",
                   recipients=[Agent02])

    IF change.field == "install_count":
      share_change = calculate_market_share_impact(change)
      IF abs(share_change) > 0.05:
        fire_alert(type="market_share_shift", recipients=ALL_DOWNSTREAM)

FUNCTION mine_competitor_reviews(competitor_id):
  reviews = scrape_reviews(competitor_id, stars=[1, 2], limit=100)
  pain_points = extract_pain_points(reviews)  # NLP analysis
  weakness_themes = cluster_pain_points(pain_points)

  FOR theme IN weakness_themes:
    IF our_app_solves(theme):
      add_to_competitive_advantage(theme)
    ELSE:
      add_to_product_opportunity(theme)

  RETURN {
    "weaknesses": weakness_themes,
    "our_advantages": competitive_advantages,
    "product_gaps": product_opportunities
  }
```

### Alert Severity Thresholds

| Signal | Low | Medium | High | Critical |
|---|---|---|---|---|
| Price drop | < 10% | 10–25% | 25–40% | > 40% or free tier added |
| Rating change | < 0.2 stars | 0.2–0.4 | 0.4–0.7 | > 0.7 or below 3.0 |
| Market share shift | < 2% | 2–5% | 5–10% | > 10% |
| New competitor | Same category | High feature overlap | Direct substitute | Category leader enters |

---

## Automation Workflows

### Workflow 1: Daily Competitor Monitoring

```
Step 1 [06:00 AST]: Scrape all monitored competitor listings
  salla_list_apps(category=our_category) → extract competitor IDs
  For each competitor: scrape price, rating, review_count, install_count

Step 2 [06:30 AST]: Diff against yesterday's snapshot
  Identify all changed fields
  Score change severity for each

Step 3 [07:00 AST]: Alert processing
  For severity HIGH or CRITICAL: fire immediate alert to relevant agents
  For severity LOW/MEDIUM: queue for weekly brief

Step 4 [08:00 AST]: Review sentiment analysis
  Scrape new reviews (delta from yesterday)
  Run Arabic NLP sentiment + topic extraction
  Flag pain points matching our app's strengths
```

### Workflow 2: Weekly Competitive Brief Generation

```
Step 1 [Sunday 07:00]: Aggregate week's monitoring data
  Compile all price changes, rating changes, review themes
  Calculate market share from Agent 22 install data

Step 2 [Sunday 07:30]: Competitor review mining
  Pull 1-star and 2-star reviews from all monitored competitors
  Cluster by theme: performance, support, pricing, features, UX
  Map to our competitive advantages

Step 3 [Sunday 08:00]: Market gap analysis
  Query: what are merchants asking for in reviews that NO competitor provides?
  Cross-reference with Agent 19 segment data (what segments are underserved?)

Step 4 [Sunday 08:30]: Draft brief with recommendations
  Auto-generate strategic recommendations per downstream agent's domain

Step 5 [Sunday 09:00]: Distribute brief
  Send to Agents 01, 02, 14, 15, 19, 20 with agent-specific highlights
```

### Workflow 3: New Competitor Alert + Full Profile

```
Step 1: Detect new app listing in our category
  salla_list_apps() daily delta → identify new entries

Step 2 [Within 2 hours]: Full profile scrape
  Price, features, screenshots, description, developer profile
  Check if developer has other successful apps (serial developer)

Step 3: Competitive threat scoring
  Score 1–10 on: feature overlap, price competitiveness, Saudi market fit, developer track record

Step 4: Alert with threat score
  IF threat_score >= 7: URGENT alert to Agents 01, 02, 20
  IF threat_score 4–6: Include in weekly brief
  IF threat_score < 4: Monitor only, note in monthly report
```

---

## KPIs

### Primary KPIs

| Metric | Target | Formula |
|---|---|---|
| Competitive Position | Top 3 in category | Our rank by installs |
| Intelligence Coverage | 100% | Monitored competitors / total category competitors |
| Alert Latency | < 4 hours | Time from competitor change to agent alert |
| Brief Delivery | 100% | Briefs delivered on schedule |
| Competitive Win Rate | > 60% | Won deals / deals where prospect compared competitors |

### Secondary KPIs

| Metric | Target |
|---|---|
| Market Share (install-based) | Growing, tracked weekly |
| Review Mining Accuracy | > 80% pain points validated by merchant research |
| False Positive Alert Rate | < 10% |

---

## Success Metrics

| Horizon | Target |
|---|---|
| 30 days | All 15 competitors monitored, daily scraping live, first weekly brief delivered |
| 90 days | Alert system catching all HIGH/CRITICAL events within 4 hours, first market gap recommendations acted on |
| 365 days | Competitive win rate > 60%, category position improved by 2+ ranks |

---

## Required Integrations

### Core

| Tool | Purpose | Auth |
|---|---|---|
| salla-partner-mcp | Competitor app listing scraping | MCP |
| `salla_list_apps` | Full app catalog + install counts | MCP tool |
| `salla_get_app_stats` | Own app performance baseline | MCP tool |
| NLP service (Arabic) | Review sentiment + topic extraction | API |

### Enhanced

| Tool | Purpose |
|---|---|
| SimilarWeb | External traffic to competitor sites |
| SemRush | Keyword competition + SEO gap analysis |
| Google Alerts | News mentions of competitor brand names |
| Diffbot | Automated content extraction from competitor pages |

---

## Saudi/MENA Competitive Context

### Saudi Market Dynamics

| Factor | Saudi vs. International Apps |
|---|---|
| Language | Arabic-native apps have significant advantage over translated apps |
| Payment | Apps supporting Mada + STCPay have higher conversion in Saudi |
| Compliance | ZATCA e-invoicing support is a major differentiator |
| Trust | Saudi developer badge increases merchant trust |
| Support | Arabic support team vs. English-only is a recurring pain point in competitor reviews |

### Category-Specific Competitive Notes

| Category | Key Competitive Dynamics |
|---|---|
| Fashion | Dominated by 2-3 apps; size guide + returns management = differentiator |
| Food | Delivery integration depth is the main battleground |
| Electronics | Warranty tracking + specs management differentiate |
| Beauty | Ingredient compliance (halal) + subscription bundles = gaps |
| Digital Products | License management + regional pricing = underserved |

### Arabic Review Mining Keywords

Monitor competitor reviews for these Arabic pain point signals:
- "بطيء" / "بطيئة" — performance issues (slow)
- "دعم" / "خدمة العملاء" — support complaints
- "مكلف" / "غالي" — pricing complaints
- "معقد" / "صعب الاستخدام" — UX complexity
- "لا يدعم" / "لا يتوافق" — feature/integration gaps

---

## Collaboration Map

### Receives From

| Source | Data |
|---|---|
| apps.salla.sa (external) | Competitor listings, prices, reviews |
| Agent 22 (Analytics) | Market share data, category install totals |
| SimilarWeb / SemRush (external) | Traffic and keyword data |

### Sends To

| Agent | Intelligence Provided |
|---|---|
| Agent 01 (Acquisition) | Target segments where competitors are weak; acquisition opportunities |
| Agent 02 (Positioning) | Competitor positioning map; differentiators to emphasize |
| Agent 14 (SEO) | Keyword gaps where competitors rank but we don't |
| Agent 15 (Content) | Content gaps; topics competitors address that we should too |
| Agent 19 (Segmentation) | Market segments underserved by competitors |
| Agent 20 (Offer Optimization) | Competitor pricing intelligence; price test hypotheses |
