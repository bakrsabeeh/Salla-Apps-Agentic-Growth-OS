# Merchant Acquisition Workflow — From Discovery to First Install

---

## Overview

This workflow covers the full journey from identifying a potential merchant to completing their first install. It spans 6 agents and typically takes 7-21 days from first contact to install, depending on channel.

**Goal**: Acquire high-quality Salla merchants who are likely to activate, stay, and grow.
**North Star**: Install-to-Activation rate (not just install count)
**Primary Channel**: WhatsApp (Saudi Arabia #1 messaging platform)

---

## Agent Orchestration Map

```
Agent 18 (Competitive Intelligence)
    ↓ identifies keyword gaps, competitor weaknesses, market opportunity
Agent 19 (Merchant Segmentation)
    ↓ defines ideal customer profiles and prioritizes target segments
Agent 01 (Merchant Acquisition)
    ↓ executes outreach across identified channels
Agent 15 (Content Marketing)
    ↓ provides content that attracts organic installs
Agent 14 (SEO Growth)
    ↓ improves marketplace and web visibility
Agent 02 (App Install Conversion)
    ↓ converts marketplace visitors and outreach responses to installs
Agent 03 (Activation)
    ↓ receives new installs and begins activation workflow
```

---

## Step-by-Step Workflow

### Phase 1: Intelligence Gathering (Agent 18 + Agent 19)

**Agent 18 — Weekly Market Intelligence Scan**:

1. Scrape Salla marketplace for competitive positioning data (via salla-partner-mcp)
2. Identify keywords with high search volume + low competition in the app category
3. Analyze competitor reviews for unmet needs ("wished this app had X...")
4. Monitor competitor pricing changes (signal for acquisition opportunity)
5. Output: `market_intelligence_brief` → Agent 19, Agent 15, Agent 01

**Agent 19 — Segment Prioritization**:

1. Receive market intelligence brief
2. Cross-reference with existing merchant base (who are our best merchants?)
3. Define ICP (Ideal Customer Profile) for current acquisition cycle:
   - Merchant age on Salla (< 12 months = growth-oriented, > 36 months = stable)
   - Merchant category (fashion, food, electronics — which converts best?)
   - Store revenue tier (estimated from Salla data signals)
   - Geography within KSA (Riyadh, Jeddah, Dammam are primary)
4. Output: `target_segment_brief` → Agent 01

**Decision Gate 1**: Is the identified segment large enough?
- Minimum viable segment: > 500 merchants in Salla matching ICP
- If < 500: broaden ICP criteria and re-run
- If > 500: proceed to Phase 2

---

### Phase 2: Outreach Execution (Agent 01)

**Agent 01 — Merchant Acquisition Sequencing**:

**Channel Priority for Saudi Arabia**:

| Channel | Saudi Context | Expected Response Rate |
|---|---|---|
| WhatsApp direct message | #1 preferred business channel | 40-60% read, 15-25% reply |
| Salla merchant community forums | Warm — existing Salla users | 10-20% engagement |
| Twitter/X (Arabic content) | High-reach for Saudi SMBs | 2-5% CTR |
| Email | Acceptable, lower priority | 20-30% open, 3-8% click |
| LinkedIn | Primarily B2B founders | 5-15% for owner-operators |
| Saudi merchant WhatsApp groups | High trust, group dynamics | 5-10% install rate when posted |

**Outreach Sequence (WhatsApp Primary)**:

```
Day 0: Identify merchant → qualify against ICP → find WhatsApp number

Day 1: First message (personalized intro)
  ↓
Day 3: If no reply → follow-up message (add value, not pressure)
  ↓
Day 7: If no reply → final message (different angle — seasonal or competitor framing)
  ↓
Day 10: If no reply → move to email or Twitter touchpoint
  ↓
Day 14: If still no reply → mark as "not now", return to list in 45 days
```

**Arabic WhatsApp Outreach — Message 1 (Personalized Intro)**:

```
السلام عليكم [اسم التاجر]،

وجدتك على منصة سلة — متجرك في [المجال] يبدو ممتازًا 👏

أنا [الاسم] من فريق [اسم التطبيق]. تطبيقنا يساعد تجار سلة على [الفائدة الرئيسية بجملة واحدة].

عندنا [عدد] تاجر نشط على سلة يستخدمونه الآن.

أرسل لك رابط تجربة مجانية ١٤ يومًا؟ لا يحتاج بطاقة ائتمانية.
```

**Arabic WhatsApp Outreach — Message 2 (Value-Add Follow-Up)**:

```
مرحبًا [اسم التاجر]،

مجرد تذكير بسيط 😊

كتبت لك الأسبوع الماضي بخصوص [اسم التطبيق].

شاركنا هذا الأسبوع كيف ساعد تاجر في [نفس مجالك] على تحقيق [نتيجة محددة].

لو تحب أشارك معك التفاصيل، ما عليك إلا قول "نعم" وأرسل لك الكل.
```

**Arabic WhatsApp Outreach — Message 3 (Final Attempt — Seasonal Angle)**:

```
السلام عليكم [اسم التاجر]،

آخر رسالة مني — وعد 😄

قبل [رمضان / الجمعة البيضاء / عيد]، كثير من التجار يبحثون عن طرق لتحسين [المشكلة].
[اسم التطبيق] يحل هذا بالضبط.

لو مناسب، التجربة المجانية مفتوحة لك: [رابط]

بالتوفيق في مبيعاتك ✨
```

**Decision Gate 2**: Does the merchant respond positively?
- Positive response (expressed interest or clicked link) → move to Phase 3
- Neutral response (opened but no reply) → add to retargeting list
- Negative response (explicitly said no) → remove, do not re-contact for 90 days

---

### Phase 3: Marketplace Conversion (Agent 02 + Agent 14 + Agent 15)

**Agent 02 — App Listing Conversion Optimization**:

When an outreach-warmed merchant visits the app listing, Agent 02 ensures maximum conversion:

1. App listing elements Agent 02 maintains:
   - Title: keyword-rich, in Arabic
   - Description: opens with merchant pain point, not feature list
   - Screenshots: show outcome screens (results), not empty UI
   - Video demo: < 60 seconds, shows first value in 30 seconds
   - Reviews featured: most credible, most relevant to segment

2. A/B test elements tracked by Agent 20:
   - Two description variants (pain-led vs. outcome-led)
   - CTA button text variants
   - Screenshot order variants

3. Install trigger: Salla `app.store.add` webhook fired → Agent 03 notified immediately

**Agent 14 — SEO and Organic Discovery**:

While outreach drives immediate installs, SEO compounds over time:

1. Target keywords identified by Agent 18 and Agent 14:
   - Arabic: "تطبيق [الوظيفة] لسلة"
   - Arabic: "[المشكلة] تجار سلة"
   - Long-tail: "أفضل تطبيق [الوظيفة] لمتاجر الأزياء سلة"

2. On-page SEO elements Agent 14 optimizes:
   - App listing URL and metadata
   - External blog content (via Agent 15) linking to app listing
   - Salla developer documentation references

**Agent 15 — Content-Driven Organic Acquisition**:

Content types that drive installs (in priority order for Saudi market):

| Content Type | Channel | Expected Install Attribution |
|---|---|---|
| "How to [solve problem] on Salla" Arabic guides | Salla help community | High |
| Twitter/X threads about Saudi e-commerce tips | Twitter/X | Medium |
| WhatsApp broadcast educational content | WhatsApp Business | High |
| Arabic YouTube demo video | YouTube + app listing | Medium |
| Case study: "[Merchant name] increased X by Y%" | Email + WhatsApp | High |

---

### Phase 4: Install Event and Handoff (Agent 02 → Agent 03)

**Install Event Triggered** (Salla `app.store.add` webhook):

```json
{
  "event": "app.store.add",
  "merchant_id": "string",
  "merchant_name": "string",
  "merchant_category": "string",
  "install_timestamp": "ISO8601",
  "attribution": {
    "source": "whatsapp_outreach | organic | partner | referral | paid",
    "campaign_id": "string | null",
    "outreach_sequence_step": "number | null"
  }
}
```

Agent 22 ingests this event immediately:
- Increments install count
- Creates merchant record
- Assigns to cohort (week of install)
- Logs attribution

Agent 03 receives notification within 30 seconds:
- Starts the 72-hour activation clock
- Triggers WhatsApp welcome message (< 5 minutes after install)

---

## Saudi-Specific Acquisition Channels

### WhatsApp Merchant Groups
Saudi merchants participate in WhatsApp groups organized by category (fashion merchants, food merchants, etc.) and by city (Riyadh merchants, Jeddah merchants). These groups are high-trust environments.

**Approach**:
- Identify groups where target ICP merchants participate
- Build trust by contributing value before promoting the app
- Share a case study or tip that naturally leads to the app
- Never spam groups — one quality mention is worth more than 10 generic messages

**Expected conversion**: 5-10% of group members who see a genuine mention will install

### Twitter/X — Saudi Merchant Community
Saudi entrepreneurs are highly active on Twitter/X. Arabic content about e-commerce, Salla tips, and business growth performs well.

**Approach**:
- Agent 15 publishes 2-3 Arabic threads per week on Salla merchant success topics
- Each thread ends with natural mention of the app
- Engage with replies from Saudi merchants (Agent 01 monitors mentions)
- Target Saudi e-commerce hashtags: #سلة #التجارة_الإلكترونية #متجرك

### Salla Community Forums
Salla operates community forums and help sections where merchants ask questions. Agent 01 monitors for questions relevant to the app's category and responds with helpful answers (and a mention of the app).

### Cold WhatsApp Outreach — Timing Optimization

**Best contact times for Saudi merchants (AST)**:
- Sunday 09:00-11:00 (first workday of Saudi week — fresh start mindset)
- Tuesday 10:00-12:00 (mid-week, active business hours)
- Thursday 15:00-17:00 (pre-weekend, wrapping up week)

**Avoid**:
- Friday (weekend in Saudi Arabia)
- Saturday (weekend)
- Ramadan daytime hours (09:00-15:00) — many merchants are fasting, low responsiveness
- During Eid holidays

---

## Conversion Funnel Metrics and Targets

| Funnel Stage | Metric | Target |
|---|---|---|
| Merchant Identified | ICP-qualified merchants in pipeline | > 200/month |
| Outreach Sent | % of pipeline contacted | > 80% |
| First Message Read | WhatsApp read receipt | > 60% |
| Positive Response | Reply or link click | > 20% of outreach |
| App Listing Visit | Marketplace page view | > 15% of outreach |
| Install | App.store.add event | > 8% of outreach (gross) |
| Activation (First Value) | Activation milestone reached | > 50% of installs |

**Effective Acquisition CAC Target**: < SAR 150 per activated merchant (not just installed)

---

## Quality Filters — Avoiding Low-Value Installs

Not all installs are equal. Agent 01 applies quality filters to prioritize merchants most likely to pay and stay:

```pseudocode
FUNCTION qualify_merchant(merchant_id):

  store_data = fetch_salla_store_data(merchant_id)

  quality_signals = {
    "store_age_months": store_data.age_months,          # > 3 months preferred
    "has_products_listed": store_data.product_count > 5,
    "category_fit": store_data.category in target_categories,
    "estimated_revenue_tier": store_data.revenue_signals,
    "has_active_subscription": store_data.salla_plan != "free"
  }

  quality_score = calculate_quality_score(quality_signals)

  IF quality_score >= 70:
    priority = "HIGH" — immediate outreach
  ELIF quality_score >= 50:
    priority = "MEDIUM" — outreach in batch
  ELSE:
    priority = "LOW" — monitor only, no direct outreach

  RETURN {merchant_id, quality_score, priority}
```

---

## Handoff Protocol to Agent 03 (Activation)

When Agent 02 confirms install event:

```
Signal to Agent 03:
{
  "trigger": "new_install",
  "merchant_id": "string",
  "merchant_profile": {
    "name": "string",
    "category": "string",
    "quality_score": "number",
    "acquisition_source": "string",
    "language_preference": "ar | en",
    "whatsapp_number": "string"
  },
  "activation_clock_start": "ISO8601",
  "priority_level": "HIGH | MEDIUM | STANDARD"
}
```

Agent 03 must confirm receipt within 60 seconds. If no confirmation: Agent 22 re-sends and flags for manual review.
