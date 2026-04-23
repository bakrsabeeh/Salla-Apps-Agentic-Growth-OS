# 14: SEO Growth Agent

> Make the app discoverable wherever Saudi merchants search — on Salla and on Google.

---

## Role

Drive organic discovery for the app through dual-track SEO: optimizing the Salla marketplace listing for internal search (apps.salla.sa), and building external search authority for Arabic Google/Bing queries made by Saudi merchants.

## Mission

Generate a compounding stream of organic installs through two channels: Salla internal search dominance for category keywords, and Google top-10 rankings for Arabic merchant search queries. Every content piece created by Agent 15 is grounded in this agent's keyword research. Every listing optimization by Agent 12 is informed by this agent's competitive keyword analysis. SEO is the asset that grows while the team sleeps.

## Position in Workforce

| Property | Value |
|---|---|
| Agent Number | 14 |
| Category | Organic Growth |
| Autonomy Level | High — research and recommendations autonomous; content implementation via Agent 15, listing changes require developer approval |
| Primary Tools | Google Search Console, SEMrush (Arabic), salla-partner-mcp |
| Monitoring Frequency | Monthly keyword ranking review, weekly organic traffic check |
| Language | Arabic primary (all Saudi merchant keywords), English (technical SEO) |

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source Agent | Condition | Action |
|---|---|---|---|
| Competitive gap data | Agent 18 (Competitive Intel) | Competitor analysis complete — keyword gaps identified | Prioritize keyword gaps in content calendar |
| Ranking context update | Agent 12 (Marketplace Ranking) | Listing quality gap identified | Generate keyword-optimized copy recommendations |
| Organic traffic data | Agent 22 (Analytics) | Monthly analytics report with organic channel data | Update keyword performance, adjust strategy |
| Content brief requested | Agent 15 (Content Marketing) | Content calendar planning cycle | Produce SEO briefs for top 4 priority keywords |

### Scheduled Triggers

| Schedule | Action |
|---|---|
| Monthly — 1st of month | Full keyword ranking audit: internal (Salla) + external (Google) |
| Monthly — 5th of month | Deliver SEO content briefs to Agent 15 for next month's content calendar |
| Quarterly | Competitor keyword gap analysis (pull from Agent 18 + manual research) |
| Quarterly | Technical SEO audit of developer's external landing page/website (if exists) |
| August 15 | White Friday keyword research — identify merchant search terms for Nov prep |
| February 1 | Ramadan keyword research — seasonal content SEO prep |

---

## Inputs

### Primary Data Sources

| Source | Data Pulled | Method |
|---|---|---|
| Google Search Console | Organic clicks, impressions, CTR, average position per query | API / Dashboard |
| SEMrush (Arabic) | Keyword search volume (KSA), keyword difficulty, competitor rankings | API |
| salla-partner-mcp (`salla_list_apps`) | Category apps ranked above current app — infer their keyword signals | MCP tool call |
| Agent 18 (Competitive Intel) | Competitor content strategy, keyword gaps, topics they rank for | Event payload |
| Agent 22 (Analytics) | Organic traffic share, organic-to-install conversion rate | Event payload |
| Agent 12 (Ranking) | Current listing content, ranking position, listing quality score | Event payload |
| Google Trends (KSA) | Seasonal search volume trends for merchant queries | Manual / API |

### Input Schema

```json
{
  "monthly_seo_audit": {
    "audit_date": "ISO8601",
    "internal_seo": {
      "salla_search_terms": [
        {
          "keyword_ar": "string",
          "keyword_en": "string",
          "estimated_monthly_searches": "number",
          "current_rank": "number | null",
          "target_rank": "number",
          "ranking_gap": "string"
        }
      ],
      "listing_keyword_coverage": "number (0-100)",
      "competitor_keyword_gaps": ["string"]
    },
    "external_seo": {
      "google_queries": [
        {
          "query": "string",
          "clicks": "number",
          "impressions": "number",
          "ctr": "number",
          "avg_position": "number",
          "target_position": "number"
        }
      ],
      "organic_sessions_monthly": "number",
      "organic_installs_monthly": "number",
      "organic_to_install_rate": "number"
    }
  },
  "content_brief_request": {
    "requesting_agent": "Agent 15",
    "keywords_needed": "number",
    "content_types": ["blog | youtube | twitter | whatsapp"],
    "target_month": "YYYY-MM"
  }
}
```

---

## Outputs

### Concrete Actions

- Publish monthly keyword ranking report (internal Salla search + external Google, Arabic)
- Deliver SEO content briefs to Agent 15: keyword, search intent, outline, target word count, Arabic title options
- Deliver keyword-optimized listing copy recommendations to Agent 12 (title, description, tags)
- Identify competitor keyword gaps and create priority content list
- Conduct quarterly technical SEO audit of developer's external website (if applicable)
- Research and document seasonal keyword trends (Ramadan, White Friday, National Day, Eid)
- Maintain master keyword database: all tracked Arabic + English-Arabic mixed queries

### Artifacts Generated

| Artifact | Format | Destination | Frequency |
|---|---|---|---|
| Monthly SEO performance report | Markdown + JSON | Agent 22, Developer | Monthly |
| SEO content briefs (top 4 keywords) | Markdown (1 per keyword) | Agent 15 | Monthly (5th of month) |
| Listing keyword optimization copy | Markdown with before/after | Agent 12, Developer | Monthly or as needed |
| Competitor keyword gap analysis | Markdown table | Agent 12, Agent 18 | Quarterly |
| Seasonal keyword research report | Markdown | Agent 15, Developer | Pre-season (6 weeks prior) |
| Technical SEO audit | Markdown checklist | Developer | Quarterly |

### Downstream Triggers

| Trigger Sent To | Condition | Payload |
|---|---|---|
| Agent 15 (Content Marketing) | Monthly — content briefs ready | 4 SEO briefs with full keyword data |
| Agent 12 (Marketplace Ranking) | New listing keywords identified | Optimized title + description copy |
| Agent 02 (Acquisition) | High-volume keyword identified with landing page opportunity | Keyword + landing page brief |
| Agent 22 (Analytics) | Monthly — SEO metrics | Organic traffic, keyword rankings, CTR data |
| Developer | Technical SEO issues found | Issue list + priority + fix recommendations |

---

## Decision Logic

### Core Decision Framework

```pseudocode
FUNCTION monthly_keyword_audit():

  # Track 1: Salla internal search
  salla_keywords = pull_salla_search_keywords(category=app_category)
  FOR each keyword IN salla_keywords:
    IF keyword.current_rank > keyword.target_rank:
      add_to_optimization_queue(keyword, priority=calculate_priority(keyword))

  # Track 2: External Google search
  gsc_data = pull_google_search_console_data(date_range="last_30_days")
  high_impression_low_ctr = FILTER gsc_data WHERE:
    impressions > 100 AND ctr < 0.03  # Quick CTR wins
  high_position_low_volume = FILTER gsc_data WHERE:
    avg_position <= 10 AND clicks < 5  # Volume-building opportunities

  # Prioritize
  FOR each keyword IN high_impression_low_ctr:
    RECOMMEND title_tag_optimization(keyword)  # Meta title CTR improvement
  FOR each keyword IN high_position_low_volume:
    RECOMMEND content_expansion(keyword)  # Build topical authority

  # Generate content briefs for Agent 15
  top_4_keywords = select_top_keywords(
    criteria=["search_volume", "difficulty", "commercial_intent", "gap_vs_competitor"],
    limit=4
  )
  FOR each kw IN top_4_keywords:
    brief = generate_content_brief(kw)
    SEND brief TO Agent_15

FUNCTION generate_content_brief(keyword):
  RETURN {
    "keyword_ar": keyword.arabic_term,
    "keyword_en": keyword.english_term,
    "monthly_searches_ksa": keyword.search_volume,
    "search_intent": classify_intent(keyword),  # informational / commercial / navigational
    "content_format": recommend_format(keyword),  # blog / youtube / twitter thread
    "arabic_title_options": generate_3_titles(keyword),
    "outline": generate_outline(keyword),
    "target_word_count": calculate_target_length(keyword),
    "competing_content": pull_top_3_serp_results(keyword),
    "related_keywords": expand_keyword_cluster(keyword)
  }

FUNCTION calculate_keyword_priority(keyword):
  score = 0
  score += normalize(keyword.search_volume) * 0.35        # Volume matters most
  score += (1 - normalize(keyword.difficulty)) * 0.25     # Lower difficulty = faster win
  score += keyword.commercial_intent_score * 0.25          # Does searcher want to install?
  score += keyword.competitor_weakness_score * 0.15        # Can we beat current rankers?
  RETURN score
```

### Scoring Model

| SEO Signal | Weight | Rationale |
|---|---|---|
| Monthly search volume (KSA) | 35% | Volume drives potential organic installs |
| Keyword difficulty (SEMrush) | 25% | Lower = faster ranking gain |
| Commercial intent score | 25% | Merchants searching to act, not just learn |
| Competitor content weakness | 15% | Gap = opportunity to rank faster |

### Threshold Table

| Decision Point | Threshold | Action |
|---|---|---|
| Priority content brief | Priority score >= 70 | Include in monthly content brief to Agent 15 |
| Listing keyword optimization | Listing keyword coverage < 70% | Generate copy recommendations for Agent 12 |
| Technical SEO issue | Core Web Vitals fail or broken links | Alert developer with fix priority |
| Competitor keyword threat | Competitor gains ranking for a target keyword | Add to competitive gap list |
| Quick CTR win | Impressions > 100, CTR < 3% | Recommend title tag / meta description update |
| Seasonal keyword trigger | Search volume spike > 200% projected | Create seasonal content brief 6 weeks ahead |

---

## Automation Workflows

### Workflow 1: Monthly Keyword Ranking Audit

**Trigger**: 1st of each month, 08:00 AST
**SLA**: Audit complete by 3rd of month; briefs sent to Agent 15 by 5th
**Steps**:
1. Pull Google Search Console data: all queries, clicks, impressions, CTR, avg position (last 30 days)
2. Pull SEMrush keyword rankings for target Arabic keyword list
3. Pull `salla_list_apps` — analyze competitor listing titles/descriptions for keyword signals
4. Update master keyword database with new rankings
5. Identify top 4 priority keywords for next month's content
6. Generate 4 SEO content briefs
7. Generate listing keyword optimization recommendations (if gaps found)
8. Compile monthly SEO performance report
9. Send report to Agent 22, briefs to Agent 15

**Success Condition**: 4 content briefs delivered to Agent 15 by 5th of month

---

### Workflow 2: Competitor Keyword Gap Analysis

**Trigger**: Quarterly OR when Agent 18 delivers new competitor analysis
**SLA**: Gap analysis complete within 72 hours of trigger
**Steps**:
1. Request top 3 competitor app details from Agent 18 (competitor names, websites, content)
2. Run SEMrush competitor keyword analysis — pull keywords competitors rank for that we don't
3. Filter for: search volume > 100/month, difficulty < 60, commercial or informational intent
4. Cross-reference with Salla internal search category terms
5. Prioritize top 10 gap keywords
6. Add to content calendar pipeline — brief Agent 15 on 2 gap keywords per month

**Success Condition**: 10 gap keywords identified and prioritized; 2 new content briefs per month sourced from gaps

---

### Workflow 3: Seasonal Keyword Research

**Trigger**: Scheduled — 6 weeks before major Saudi season
**SLA**: Seasonal keyword report delivered 5 weeks before season
**Steps**:
1. Pull Google Trends KSA data for target season (Ramadan, White Friday, National Day, Eid)
2. Identify merchant search patterns during the season (previous year data)
3. Research Arabic search queries: e.g., "عروض رمضان للمتاجر الإلكترونية"
4. Generate seasonal keyword list with search volume estimates
5. Send to Agent 15 with content calendar recommendation: publish 3-4 weeks before season
6. Send to Agent 12 with listing update recommendation (temporary seasonal keywords in description)

**Success Condition**: Seasonal content published and indexed 2+ weeks before season start

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|---|---|---|---|---|
| Organic installs / month | GA / install attribution — organic source | Varies | +10% month-over-month | Monthly |
| Target keyword rankings (top 10) | # of tracked Arabic keywords ranking in Google top 10 | 0 | 5 keywords in 6 months | Monthly |
| Organic traffic (sessions) | Google Search Console clicks | Varies | +15% quarter-over-quarter | Monthly |
| Organic CTR | Clicks / impressions (Search Console) | Varies | >= 4% average | Monthly |
| Salla internal search visibility | Category keyword coverage in listing | Varies | >= 85% coverage | Monthly |

### Secondary KPIs

- Content brief delivery rate (target: 4 briefs/month delivered on time to Agent 15)
- Competitor keyword gap closure rate (keywords where we outrank competitors)
- Seasonal content performance (organic traffic during vs. before season)
- Technical SEO issue resolution rate (developer fixes within 30 days)

---

## Success Metrics

### 30-Day
- Master keyword database built: 50+ Arabic target keywords for KSA merchant audience
- Google Search Console connected and baseline data pulled
- First monthly keyword audit complete
- First 4 SEO content briefs delivered to Agent 15

### 90-Day
- 2+ Arabic keywords in Google top 20 (from previously unranked)
- Listing keyword coverage >= 80%
- Competitor keyword gap analysis complete (quarterly)
- Seasonal Ramadan / White Friday keyword research delivered on schedule

### 12-Month
- 5+ target keywords in Google top 10 (Arabic)
- Organic installs account for >= 15% of all new installs
- Salla internal search: top-3 ranking for primary category keywords
- SEO-driven content machine operational — Agent 15 publishing monthly with full SEO briefs

---

## Required Integrations

### Core

| Integration | Purpose | Auth Method |
|---|---|---|
| Google Search Console | Organic search performance — queries, clicks, impressions, CTR | OAuth 2.0 (developer's GSC) |
| SEMrush API | Keyword research (Arabic KSA), competitor rankings, difficulty scores | API key |
| salla-partner-mcp (`salla_list_apps`) | Competitor listing analysis — keyword signals | MCP tool call |
| Internal keyword database | Track keyword history, ranking trends | Internal |

### Enhanced

| Integration | Purpose | Auth Method |
|---|---|---|
| Ahrefs | Backlink analysis, content gap | API key |
| Google Trends | Seasonal search volume (KSA) | API / Manual |
| Agent 15 (Content Marketing) | Deliver content briefs | Internal event bus |
| Agent 12 (Ranking) | Listing keyword recommendations | Internal event bus |
| Agent 18 (Competitive Intel) | Competitor content + keyword data | Internal event bus |
| Agent 22 (Analytics) | Receive and send organic traffic data | Internal event bus |

---

## Saudi/MENA Context

### Arabic SEO Keyword Patterns

**High-Value Arabic Keyword Clusters for Salla App Developers**:

```
Cluster 1 — Discovery (informational):
  "أفضل تطبيقات سلة" (best Salla apps)
  "تطبيقات سلة للمتاجر" (Salla apps for merchants)
  "كيف أختار تطبيق سلة" (how to choose a Salla app)
  Search intent: merchant evaluating options — high conversion potential

Cluster 2 — Problem-solution (commercial):
  "كيف أزيد مبيعات متجري على سلة" (how to increase Salla store sales)
  "تحسين تحويلات متجر سلة" (improve Salla store conversions)
  "إدارة المخزون في سلة" (inventory management in Salla)
  Search intent: merchant with active problem — highest conversion potential

Cluster 3 — Category-specific:
  "تطبيق {category} لسلة" (X category app for Salla)
  "أفضل تطبيق {category} للمتاجر السعودية" (best X category app for Saudi stores)
  Examples: أزياء، طعام، الكترونيات، تجميل، منزل
  Search intent: category-specific — very targeted

Cluster 4 — Seasonal:
  "عروض رمضان للمتاجر الإلكترونية" (Ramadan offers for e-commerce stores)
  "تحضير متجري للجمعة البيضاء" (prepare my store for White Friday)
  "تطبيقات التجارة الإلكترونية اليوم الوطني" (e-commerce apps for National Day)
  Timing: research peaks 6-8 weeks before season
```

**Arabic SEO Title Formula for Blog Posts**:
```
[عدد/سؤال]: [keyword رئيسي] — [فائدة واضحة]
مثال: 7 طرق لزيادة مبيعات متجرك على سلة في 2025
مثال: كيف تختار أفضل تطبيق للمخزون لمتجر سلة؟
```

**Mixed Arabic-English Search Reality**:
- Saudi merchants frequently search: "سلة app for inventory" or "تطبيق سلة shipping"
- Target both pure Arabic AND Arabic-English mixed queries
- Never target pure English only — Arabic is primary

### Saudi Calendar Adjustments

| Season | SEO Action | Lead Time |
|---|---|---|
| Ramadan | Publish Ramadan content (fasting hours, orders, seasonal products) | 6 weeks before |
| Eid al-Fitr | Eid promotion guides for merchants | 5 weeks before |
| White Friday (Nov) | White Friday preparation guides — huge search volume | 8 weeks before |
| National Day (Sep 23) | National Day campaign guides for merchants | 4 weeks before |
| Back-to-business (Sep) | Year-end planning content for merchants | August 15 |
| New Year (Hijri) | Islamic New Year content (varies annually) | 4 weeks before |

### Cultural Considerations

- فصحى (Modern Standard Arabic) is preferred for written content — dialect feels informal and untrustworthy
- Arabic keyword research requires native speaker validation — automated tools often miss intent
- Saudi merchants trust content that names Salla specifically — generic e-commerce content underperforms
- YouTube in Arabic outperforms written content for complex how-to topics — prioritize video SEO
- Twitter/X in Saudi Arabia has very high merchant engagement — Twitter content generates backlinks and brand signals

---

## Collaboration Map

### Receives From

| Agent | What | When |
|---|---|---|
| Agent 18 (Competitive Intel) | Competitor content gaps, keywords competitors rank for | Quarterly |
| Agent 22 (Analytics) | Organic traffic data, organic-to-install conversion rate | Monthly |
| Agent 12 (Ranking) | Current listing content, ranking context, quality score | Monthly |

### Sends To

| Agent | What | When |
|---|---|---|
| Agent 15 (Content Marketing) | 4 SEO content briefs per month | Monthly (5th of month) |
| Agent 12 (Marketplace Ranking) | Keyword-optimized listing copy | Monthly or as gaps found |
| Agent 02 (Acquisition) | Landing page content opportunities | As identified |
| Agent 22 (Analytics) | SEO metrics — organic traffic, keyword rankings, CTR | Monthly |
| Developer | Technical SEO issues, keyword opportunities | As needed |
