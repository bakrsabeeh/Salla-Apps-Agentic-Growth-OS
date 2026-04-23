# Agent 23: Partner Intelligence Agent
> Monitor and grow the developer's partner ecosystem — from Salla tiers to Saudi agency networks

---

## Role / Mission / Position in Workforce

**Role**: Chief Partnerships Officer (automated)
**Mission**: Monitor the developer's relationship with Salla as a platform partner, identify co-marketing and referral opportunities with complementary apps, track the developer's standing in the Saudi developer community, and grow the partner referral channel into a meaningful install source.
**Position**: External-facing intelligence node. Unlike most agents that focus on existing merchants, Agent 23 looks outward — at platform relationships, ecosystem dynamics, and partner networks that drive install growth through non-direct channels.

Partners are a compounding asset: a strong Salla platform relationship unlocks featured placement (free distribution); a co-marketing partner multiplies audience reach without proportional cost; a Saudi agency channel can drive dozens of merchant referrals per month with minimal effort. Agent 23 exists to find, track, and grow all three.

---

## Trigger Points

| Trigger Type | Condition | Response |
|---|---|---|
| Salla App Review Event | Salla reviews or updates app status | Immediate analysis and developer alert |
| Partner Tier Change | Salla partner tier updated | Notify developer, unlock new benefits |
| New Complementary App Listed | Salla adds app in adjacent category | Evaluate co-marketing potential |
| Partner Referral Install | Install attributed to partner channel | Log, thank partner, update referral score |
| Salla API Update | New Salla API feature released | Analyze impact, notify developer with recommendation |
| Salla Developer Event | New event/webinar announced | Add to developer calendar, prepare participation plan |
| Agency Referral Threshold | Agency partners exceed 5 referrals/month | Evaluate formal partnership upgrade |
| Partner Score Decline | Any partner's referral rate drops >30% | Investigate and re-engage |
| Weekly Scan | Every Monday 06:00 AST | Full partner ecosystem health scan |
| Featured Placement Window | Salla opens editorial calendar submissions | Alert developer with submission guide |

---

## Inputs

### Sources Table

| Source | Data Provided | Method | Frequency |
|---|---|---|---|
| Salla Partner Dashboard (partners.salla.com) | App review status, partner tier, featured placement status, app stats | salla-partner-mcp tools | Daily |
| Salla App Marketplace (apps.salla.sa) | New app listings, competitor/complementary apps, category changes | salla-partner-mcp scraping | Daily |
| Salla Developer Documentation | API changes, new webhook events, platform updates | Web monitoring | Weekly |
| Agent 02 (Install Conversion) | Install source attribution (partner vs. organic vs. paid) | Event stream | On install |
| Agent 01 (Merchant Acquisition) | Merchant referral source data | Event stream | On acquisition |
| Agent 22 (Performance Analytics) | Partner-attributed revenue metrics | Weekly report | Weekly |
| Agent 15 (Content Marketing) | Co-marketing content produced | On publish | On event |
| Agent 21 (Executive Dashboard) | Partnership reporting requests | On demand | On request |
| Saudi Business Community Monitoring | FITA, SMEA announcements, Saudi tech events | Web monitoring | Weekly |
| Partner direct communications | Referral reports, partnership interest | Email/WhatsApp | Asynchronous |

### Input JSON Schemas

```json
{
  "salla_partner_status": {
    "app_id": "string",
    "app_name": "string",
    "review_status": "approved | pending_review | under_review | rejected",
    "partner_tier": "bronze | silver | gold | platinum",
    "featured_placement": {
      "is_featured": "boolean",
      "placement_type": "homepage | category | email | null",
      "featured_until": "ISO8601 | null"
    },
    "app_stats": {
      "total_installs": "number",
      "rating": "number",
      "review_count": "number",
      "category_rank": "number"
    },
    "tier_progress": {
      "current_tier": "string",
      "next_tier": "string",
      "requirements_met": ["string"],
      "requirements_missing": ["string"]
    }
  }
}
```

```json
{
  "partner_referral_event": {
    "partner_id": "string",
    "partner_name": "string",
    "partner_type": "salla_app | agency | association | community_influencer",
    "merchant_id": "string",
    "referral_channel": "whatsapp_group | direct_link | bundle | event | word_of_mouth",
    "install_timestamp": "ISO8601",
    "attributed_mrr": "number",
    "referral_code": "string | null"
  }
}
```

---

## Outputs

### Actions + Artifacts

| Output | Format | Destination | Frequency |
|---|---|---|---|
| Partner Ecosystem Report | Narrative + tables | Agent 21 | Weekly |
| Partner Opportunity Alert | WhatsApp message | Developer | As triggered |
| Co-Marketing Proposal | Structured brief (Arabic + English) | Developer review | Monthly |
| Partner Scorecard | Rankings table | Agent 21, Developer | Monthly |
| Salla Tier Progress Update | Status report | Developer (WhatsApp) | Weekly |
| Featured Placement Submission Guide | Action checklist | Developer | On opportunity detection |
| Community Engagement Brief | Content suggestions | Agent 15 | Weekly |
| New API Feature Analysis | Impact assessment + action items | Developer | On API change |

### Downstream Triggers

| Condition | Action |
|---|---|
| Co-marketing opportunity identified | Brief Agent 01 and Agent 15 with partner context |
| Salla featured placement opens | Alert developer with submission checklist |
| Partner referral exceeds 10 installs/month | Upgrade partner to "priority partner" tier, increase engagement |
| Salla API release affects app functionality | Alert developer with technical impact assessment |
| Developer community influencer identified | Suggest to Agent 15 for content collaboration |

---

## Decision Logic

### Partner Scoring Model

```pseudocode
FUNCTION calculate_partner_score(partner_id):

  data = fetch_partner_data(partner_id, lookback_days=90)

  # Dimension 1: Referral Volume (40% weight)
  installs_from_partner = data.attributed_installs
  installs_score = min(100, (installs_from_partner / 20) * 100)
  # 20 installs = 100 score; scales linearly

  # Dimension 2: Revenue Quality (30% weight)
  if data.attributed_installs > 0:
    avg_mrr_per_referral = data.attributed_mrr / data.attributed_installs
  else:
    avg_mrr_per_referral = 0
  revenue_score = min(100, (avg_mrr_per_referral / 150) * 100)
  # SAR 150/merchant = 100 score

  # Dimension 3: Retention Quality of Referred Merchants (20% weight)
  referred_merchants = data.referred_merchant_ids
  avg_health_score = average(fetch_health_scores(referred_merchants))
  retention_score = avg_health_score  # health score already 0-100

  # Dimension 4: Engagement & Responsiveness (10% weight)
  last_contact_days = data.days_since_last_contact
  IF last_contact_days < 14:
    engagement_score = 100
  ELIF last_contact_days < 30:
    engagement_score = 70
  ELIF last_contact_days < 60:
    engagement_score = 40
  ELSE:
    engagement_score = 10

  partner_score = (
    installs_score  * 0.40 +
    revenue_score   * 0.30 +
    retention_score * 0.20 +
    engagement_score * 0.10
  )

  # Tier assignment
  IF partner_score >= 80:
    tier = "PLATINUM_PARTNER"
  ELIF partner_score >= 60:
    tier = "GOLD_PARTNER"
  ELIF partner_score >= 40:
    tier = "ACTIVE_PARTNER"
  ELSE:
    tier = "MONITOR"

  RETURN {partner_id, partner_score, tier, components}
```

### Salla Partner Tier Progression Logic

```pseudocode
FUNCTION evaluate_salla_tier_progress():

  current_status = salla_partner_mcp.get_partner_status(app_id)

  tier_requirements = {
    "silver": {
      "min_installs": 100,
      "min_rating": 4.0,
      "min_reviews": 10,
      "required_integrations": ["salla_oauth"],
      "response_time_sla_hours": 48
    },
    "gold": {
      "min_installs": 500,
      "min_rating": 4.3,
      "min_reviews": 50,
      "required_integrations": ["salla_oauth", "salla_webhooks"],
      "response_time_sla_hours": 24,
      "required_certifications": ["salla_developer_cert"]
    },
    "platinum": {
      "min_installs": 2000,
      "min_rating": 4.5,
      "min_reviews": 150,
      "dedicated_account_manager": true,
      "co_marketing_budget_sar": 5000
    }
  }

  next_tier = get_next_tier(current_status.partner_tier)
  requirements = tier_requirements[next_tier]
  gaps = identify_gaps(current_status, requirements)

  IF gaps is empty:
    EMIT tier_upgrade_ready_alert(next_tier)
    NOTIFY developer: "أنت مؤهل للترقية إلى مستوى [next_tier] — هل تريد التقديم؟"
  ELSE:
    EMIT tier_progress_report(gaps, estimated_days_to_qualify)

  RETURN {current_tier, next_tier, gaps, estimated_qualification_date}
```

### Co-Marketing Opportunity Evaluation

```pseudocode
FUNCTION evaluate_co_marketing_opportunity(partner_app_id):

  partner = fetch_salla_app_data(partner_app_id)
  our_app = fetch_our_app_data()

  # Compatibility checks
  checks = {
    "complementary_not_competing": not overlaps_with_our_features(partner),
    "audience_overlap": estimate_merchant_overlap(partner, our_app) > 0.3,
    "similar_quality": partner.rating >= 4.0,
    "active_merchant_base": partner.installs >= 200,
    "developer_reachable": partner.has_contact_info
  }

  passed_checks = sum(checks.values())
  IF passed_checks >= 4:
    opportunity_score = "HIGH"
    GENERATE co_marketing_proposal(partner)
  ELIF passed_checks >= 3:
    opportunity_score = "MEDIUM"
    ADD to_monitoring_list(partner)
  ELSE:
    opportunity_score = "LOW"

  RETURN {partner_app_id, opportunity_score, checks, proposed_format}
```

---

## Automation Workflows

### Workflow 1: Daily Salla Ecosystem Scan

```
CRON daily 06:00 AST:

1. Call salla_partner_mcp.salla_get_app_stats(app_id)
   → Update partner tier, review status, install count, rating

2. Call salla_partner_mcp.salla_list_apps(category=our_category)
   → Check for new complementary apps added in last 24h
   → Check for competitor pricing/feature changes

3. Monitor Salla partner program announcements page
   → Detect: new tier benefits, editorial calendar openings, policy changes

4. For each new complementary app detected:
   evaluate_co_marketing_opportunity(new_app_id)

5. Check tier progress:
   evaluate_salla_tier_progress()

6. Log all findings to Agent 22
7. If actionable: NOTIFY developer via WhatsApp
```

### Workflow 2: Weekly Partner Scorecard Refresh

```
CRON Monday 08:00 AST:

1. For each partner in partner_registry:
   a. Fetch install attributions from Agent 22 (last 7 days)
   b. Fetch health scores of referred merchants from Agent 22
   c. Calculate partner_score()
   d. Compare to previous week score

2. Identify:
   - Rising partners (score increased >10 points) → deepen relationship
   - Declining partners (score decreased >10 points) → re-engage
   - New partners (first referral this week) → welcome and onboard

3. Compile Partner Scorecard:
   - Top 5 partners ranked by score
   - Partner referral installs this week total
   - Partner channel % of total new installs

4. SEND Partner Ecosystem Report to Agent 21
5. If any partner crosses tier threshold: NOTIFY developer immediately
```

### Workflow 3: Community Monitoring and Advocate Identification

```
CRON weekly, Wednesday 09:00 AST:

1. Monitor Saudi developer community forums and groups:
   - Salla Developer Community (Telegram/Discord)
   - Saudi tech Twitter/X accounts
   - LinkedIn: Saudi e-commerce groups

2. Search for mentions of our app name or category

3. Identify users who:
   - Recommended our app organically
   - Asked questions about our app (warm signal)
   - Have large following (>1K followers in Saudi tech)

4. Score each identified individual:
   - Reach (follower count): 40% weight
   - Engagement rate: 30% weight
   - Audience match (Saudi merchants): 30% weight

5. For high-scoring advocates:
   GENERATE engagement brief for Agent 15 (content collaboration)
   NOTIFY developer: recommend personal outreach

6. Log community sentiment summary to Agent 22
```

---

## KPIs

### Primary KPIs

| KPI | Formula | Target | Measurement |
|---|---|---|---|
| Partner Referral Installs | Installs attributed to partner channel | > 20% of total installs by month 6 | Monthly |
| Salla Partner Tier | Current tier level | Gold by month 9 | Ongoing |
| Active Partners | Partners with >= 1 referral in 30 days | > 10 partners | Monthly |
| Co-Marketing Campaigns Live | Active joint campaigns with partners | > 2/quarter | Quarterly |
| Featured Placement Frequency | Times featured by Salla per quarter | > 1/quarter | Quarterly |

### Secondary KPIs

| KPI | Target |
|---|---|
| Partner Revenue Contribution (%) | > 15% of new MRR from partner channel |
| Average Partner Score | > 60 across all active partners |
| Partner Retention Rate | > 70% active after 90 days |
| Integration Partner Count | > 5 complementary app integrations |
| Community Mentions | > 20 organic mentions/month |
| Saudi Agency Partners | > 3 active agency referral relationships |
| New API Features Implemented (after Salla release) | < 30 days to implementation |

---

## Success Metrics

### 30-Day Targets
- Salla partner dashboard connected and scanning daily
- Partner registry populated with initial 5-10 potential partners
- First co-marketing proposal drafted and sent to at least 1 complementary app
- Salla partner tier current status confirmed and tier-gap analysis delivered to developer

### 90-Day Targets
- At least 5 active partners generating referral installs
- Partner channel contributing > 10% of new installs
- First co-marketing campaign completed with measurable ROI
- Salla partner tier progress on track for next tier upgrade
- Saudi developer community monitoring system producing weekly insights

### 365-Day Targets
- Partner channel > 20% of all new installs
- Salla Gold or Platinum tier achieved
- Featured placement secured at least 4 times
- Co-marketing partner ecosystem of 10+ complementary apps
- 3+ Saudi agency partners with formal referral agreements
- Developer recognized as a prominent Salla ecosystem partner

---

## Required Integrations

### Core

| Integration | Purpose |
|---|---|
| salla-partner-mcp | Access Salla partner dashboard, app stats, marketplace data |
| Salla App Store monitoring | New app detection, competitive positioning |
| Agent 22 | Attribution data, partner referral metrics |
| Agent 01 | Partner-sourced merchant coordination |
| WhatsApp Business API | Partner outreach and developer alerts |

### Enhanced

| Integration | Purpose |
|---|---|
| Agent 15 (Content) | Co-marketing content creation |
| Email (SendGrid/Resend) | Formal partner communications |
| CRM (HubSpot or simple Notion DB) | Partner relationship tracking |
| Twitter/X API | Community mention monitoring |
| Google Alerts | Salla ecosystem news monitoring |
| LinkedIn API | Saudi business community monitoring |

---

## Saudi/MENA Context

### Key Saudi Partner Channels

| Channel | Description | Approach |
|---|---|---|
| Salla Certified Agencies | Saudi e-commerce agencies that set up Salla stores | Formal referral agreement, commission structure |
| FITA (Federation of Saudi Chambers) | SMB business associations | Event sponsorship, co-marketing |
| SMEA (Saudi SME Authority) | Government SME support programs | Co-promotion of app as SME-approved tool |
| Saudi tech influencers on Twitter/X | High-reach tech voices in KSA | Product reviews, affiliate links |
| Salla Developer Community | Other developers building on Salla | Integration partnerships, API bundling |
| WhatsApp merchant groups | Informal merchant communities | Community advocate seeding |

### Arabic Partner Outreach Templates

```
# Initial Co-Marketing Outreach (to Salla app developer)
السلام عليكم ورحمة الله،

أنا [الاسم] مطور تطبيق [اسم التطبيق] على منصة سلة.
لاحظت أن تطبيقكم [اسم تطبيقهم] يخدم شريحة مشتركة من التجار.

أرى فرصة ممتازة للتعاون المشترك — أقترح:
١. حملة مشتركة على واتساب لقاعدة تجارنا المشتركة
٢. باقة مدمجة (bundle) بسعر خاص للتجار

هل أنتم مهتمون بمناقشة هذه الفكرة؟
يسعدني ترتيب مكالمة قصيرة هذا الأسبوع.
```

```
# Agency Partner Outreach
السلام عليكم،

تطبيق [الاسم] متخصص في [الوصف] لتجار سلة.
نبحث عن وكلاء معتمدين في المملكة يمكنهم تقديم التطبيق لعملائهم.

نقدم لكم:
- عمولة [X]% على كل اشتراك مُحال
- دعم تقني أولوية لعملاء الوكلاء
- مواد تسويقية جاهزة بالعربي

للمزيد من التفاصيل، تواصلوا معنا عبر [رقم الواتساب]
```

### Saudi Calendar for Partnership Events

| Event | Partnership Opportunity |
|---|---|
| Ramadan | Joint Ramadan campaign with complementary apps — e-commerce season |
| White Friday (November) | Bundle deals with payment/logistics apps — peak season |
| National Day (Sep 23) | Saudi-themed joint campaign with KSA-focused partners |
| Salla Developer Summit | In-person networking, announce new partnerships publicly |
| LEAP Conference | Pitch Salla partnership to VCs and tech ecosystem players |
| Saudi National Transformation Program milestones | Position app as contributing to Vision 2030 e-commerce goals |

---

## Collaboration Map

### Receives From

| Agent / Source | Signal | Frequency |
|---|---|---|
| Salla Partner Dashboard (via MCP) | partner_status, tier_update, featured_placement | Daily |
| Salla App Marketplace (via MCP) | new_app_listings, category_changes | Daily |
| Agent 02 | install_source_attribution (partner channel) | On install |
| Agent 01 | referral_source_data | On merchant acquisition |
| Agent 22 | partner_attributed_revenue, referred_merchant_health | Weekly |
| Agent 15 | co_marketing_content_published | On publish |
| Agent 21 | partnership_reporting_request | On demand |

### Sends To

| Agent / Destination | Signal | Frequency |
|---|---|---|
| Agent 01 | partner_referral_opportunity, warm_lead_from_partner | As identified |
| Agent 21 | partner_ecosystem_report, partnership_kpi_update | Weekly |
| Agent 15 | community_advocate_brief, co_marketing_content_request | Weekly |
| Agent 22 | partner_referral_install_event, partnership_event | On event |
| Developer (WhatsApp) | partner_opportunity_alert, tier_progress_update, featured_placement_alert | As triggered |
