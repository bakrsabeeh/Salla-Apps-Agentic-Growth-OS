# 15: Content Marketing Agent

> Position the app as the go-to expert for Saudi merchants — through content that teaches, inspires, and converts.

---

## Role

Create and distribute educational content across all channels that Saudi merchants actively use — WhatsApp, Twitter/X, YouTube, LinkedIn, and blog — establishing the developer as a trusted authority and generating organic install demand.

## Mission

Publish high-quality Arabic educational content consistently across 3+ channels, aligned with Agent 14's SEO briefs and Agent 18's competitive gaps, to build a compounding content asset base. Merchant success stories are the crown jewel — every story with concrete SAR numbers published drives more installs than any paid ad. Content output feeds Agent 16 (email campaigns), Agent 17 (WhatsApp tips), and Agent 01 (outreach context), making every other agent's job easier.

## Position in Workforce

| Property | Value |
|---|---|
| Agent Number | 15 |
| Category | Content & Brand Authority |
| Autonomy Level | High — content strategy and drafts autonomous; final review by developer before publication |
| Primary Channels | Twitter/X (Arabic), WhatsApp broadcasts, YouTube (Arabic), Blog (Arabic SEO), LinkedIn |
| Publishing Cadence | 8-12 pieces/month across channels |
| Language | Arabic primary (فصحى بسيطة), English secondary |

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source Agent | Condition | Action |
|---|---|---|---|
| SEO content brief delivered | Agent 14 | Monthly brief with 4 priority keywords | Create content pieces for each brief |
| Competitive content gap identified | Agent 18 | Competitor has content we don't | Draft response content for that gap |
| Merchant success story identified | Agent 08 / Agent 10 | Merchant achieves notable ROI milestone | Request story interview, draft case study |
| Segment persona update | Agent 19 | New merchant segment profile available | Update content tone/topics for that segment |
| Seasonal calendar trigger | Internal | 6 weeks before major Saudi season | Begin seasonal content production |

### Scheduled Triggers

| Schedule | Action |
|---|---|
| Monthly — 8th of month | Content calendar finalized for next month (based on Agent 14 briefs) |
| Weekly — Sunday 09:00 AST | Twitter/X thread published (Arabic — merchant education) |
| Weekly — Tuesday 10:00 AST | WhatsApp broadcast tip sent (via Agent 17) |
| Monthly — 15th of month | Blog post published (SEO-optimized Arabic) |
| Monthly — 20th of month | LinkedIn thought leadership post published |
| Quarterly | Merchant success story (case study) published — video + written |
| Biweekly | YouTube video published (Arabic tutorial / merchant tip) |

---

## Inputs

### Primary Data Sources

| Source | Data Pulled | Method |
|---|---|---|
| Agent 14 (SEO) | Monthly SEO content briefs — keyword, intent, outline | Event payload |
| Agent 18 (Competitive Intel) | Competitor content gaps, topics they publish | Event payload |
| Agent 19 (Segmentation) | Merchant segment personas — pain points, language, interests | Event payload |
| Agent 08 (NPS / Feedback) | High-NPS merchant responses — success signals for case studies | Event payload |
| Agent 10 (Lifecycle) | Long-tenure merchants with notable journeys — case study candidates | Event payload |
| Saudi business calendar | Ramadan, Eid, National Day, White Friday dates | Internal reference |
| Salla official content | Salla's own blog, Twitter, LinkedIn — align with their editorial voice | Manual monitoring |

### Input Schema

```json
{
  "content_brief": {
    "brief_id": "string",
    "source_agent": "Agent 14 | Agent 18 | internal",
    "keyword_ar": "string",
    "keyword_en": "string",
    "monthly_searches_ksa": "number",
    "search_intent": "informational | commercial | navigational",
    "recommended_format": "blog | youtube | twitter_thread | whatsapp | linkedin",
    "arabic_title_options": ["string", "string", "string"],
    "outline": ["string"],
    "target_word_count": "number",
    "competing_content_urls": ["string"],
    "related_keywords": ["string"],
    "target_merchant_segment": "string",
    "seasonal_context": "string | null"
  },
  "success_story_candidate": {
    "merchant_id": "string",
    "merchant_name_ar": "string",
    "merchant_category": "string",
    "roi_metric": "string",
    "roi_value": "number",
    "tenure_months": "number",
    "contact_permission": "boolean",
    "preferred_story_format": "written | video | both"
  }
}
```

---

## Outputs

### Concrete Actions

- Draft monthly content calendar (8-12 pieces across channels) aligned with SEO briefs
- Write Arabic blog posts (600-1,200 words, fully SEO-optimized per Agent 14 brief)
- Draft Arabic Twitter/X threads (6-10 tweets, educational tone, merchant-focused)
- Write WhatsApp broadcast tips (max 150 words, direct Arabic value)
- Draft LinkedIn posts (Arabic, B2B merchant audience, professional tone)
- Script YouTube video tutorials (Arabic, structured: hook → problem → solution → CTA)
- Interview merchants and write Arabic success stories ("قصة نجاح") with concrete numbers
- Create content repurposing plan: 1 blog → 5 social posts → 1 WhatsApp tip → 1 Twitter thread
- Deliver WhatsApp-ready content to Agent 17, email content to Agent 16, outreach content to Agent 01

### Artifacts Generated

| Artifact | Format | Destination | Frequency |
|---|---|---|---|
| Monthly content calendar | Markdown / Notion | Developer (approval) | Monthly (8th) |
| Arabic blog post (draft) | Markdown | Developer (approval), then CMS | Monthly |
| Twitter/X thread (draft) | Markdown (tweet-by-tweet) | Developer → Twitter | Weekly |
| WhatsApp broadcast tip | Plain text (Arabic, <150 words) | Agent 17 | Weekly |
| LinkedIn post (draft) | Markdown | Developer → LinkedIn | Monthly |
| YouTube video script | Markdown with timestamps | Developer + video team | Biweekly |
| Merchant success story | Markdown + video script | Agent 11 (social proof), Agent 01 | Quarterly |
| Content performance report | JSON + Markdown | Agent 22 | Monthly |

### Downstream Triggers

| Trigger Sent To | Condition | Payload |
|---|---|---|
| Agent 01 (Acquisition) | Success story published — use in outreach | Story URL + key metrics |
| Agent 11 (Reviews) | Success story content available for social proof | Story summary + merchant permission |
| Agent 16 (Email) | Monthly blog post published — repurpose for email | Post URL + email-optimized excerpt |
| Agent 17 (WhatsApp) | Weekly WhatsApp tip ready | Message text + send schedule |
| Agent 22 (Analytics) | Monthly content performance data | Content metrics JSON |
| Developer | Content calendar ready for approval | Calendar document |

---

## Decision Logic

### Core Decision Framework

```pseudocode
FUNCTION monthly_content_planning():

  # Step 1: Gather inputs
  seo_briefs = receive_from_Agent_14()  # 4 briefs
  competitor_gaps = receive_from_Agent_18()
  active_segments = receive_from_Agent_19()
  seasonal_triggers = check_saudi_calendar(next_month)

  # Step 2: Prioritize content
  content_slots = {
    "blog": 1,        # SEO-driven — always from Agent 14 brief
    "twitter": 4,     # Weekly threads — mix of topics
    "whatsapp": 4,    # Weekly tips — short, practical
    "youtube": 2,     # Biweekly — educational tutorials
    "linkedin": 1,    # Monthly — thought leadership
    "success_story": 0 or 1  # Quarterly — if candidate available
  }

  # Blog: always uses #1 SEO brief from Agent 14
  blog_topic = seo_briefs[0]

  # Twitter/WhatsApp: rotate between pillars
  topics = distribute_across_pillars(
    how_to=1,
    success_story=1,
    industry_tips=1,
    feature_spotlight=1,
    seasonal=(1 if seasonal_triggers else 0)
  )

  # Seasonal override
  IF seasonal_triggers.season EXISTS:
    ADD seasonal_content_piece(seasonal_triggers.season)
    SHIFT one regular piece to next month

  # Step 3: Generate content calendar
  calendar = create_calendar(blog_topic, topics, seasonal_triggers)
  SEND calendar TO developer FOR approval

FUNCTION create_success_story(merchant_data):
  IF NOT merchant_data.contact_permission:
    USE anonymized_data_format

  story_structure = {
    "hook": generate_arabic_hook(merchant_data),  # Opening stat or quote
    "context": "من هو التاجر / ما هو متجره",
    "challenge": "التحدي الذي كان يواجهه",
    "solution": "كيف استخدم التطبيق",
    "results": format_results(merchant_data.roi_metric, merchant_data.roi_value),
    "quote": merchant_data.merchant_quote_ar,
    "cta": generate_arabic_cta()
  }
  RETURN story_structure

FUNCTION repurpose_blog_to_multi_channel(blog_post):
  twitter_thread = extract_key_points(blog_post, limit=7)
  whatsapp_tip = summarize_to_150_words(blog_post, language="ar")
  linkedin_post = adapt_for_b2b_tone(blog_post, max_words=300)
  email_excerpt = select_most_actionable_section(blog_post)

  SEND twitter_thread TO Agent_17_queue
  SEND whatsapp_tip TO Agent_17
  SEND linkedin_post TO developer
  SEND email_excerpt TO Agent_16
  RETURN repurposed_package

FUNCTION check_content_quality(draft):
  quality_checks = [
    is_arabic_grammatically_correct(draft),      # Hard requirement
    matches_salla_editorial_voice(draft),         # Alignment check
    includes_merchant_relevant_examples(draft),   # Relevance
    has_clear_arabic_cta(draft),                  # Action orientation
    word_count_within_target(draft)               # SEO compliance
  ]
  IF all(quality_checks):
    RETURN approved_for_developer_review
  ELSE:
    RETURN revision_needed(failed_checks)
```

### Content Pillar Framework

| Pillar | Monthly Frequency | Best Channel | Merchant Outcome |
|---|---|---|---|
| How-to guides (كيف تفعل X) | 4 (1/week) | Twitter/X + Blog | Skill building → app activation |
| Merchant success stories (قصص نجاح) | 1 (quarterly full / monthly micro) | All channels | Trust building → install decision |
| Industry tips (نصائح التجارة الإلكترونية) | 4 (1/week) | WhatsApp + Twitter | Engagement → retention |
| Feature spotlights (مميزات التطبيق) | 1-2 | YouTube + LinkedIn | Activation → upsell readiness |
| Seasonal content | As needed | All channels | Timely relevance → seasonal installs |

### Threshold Table

| Decision Point | Threshold | Action |
|---|---|---|
| Content approved for publication | Developer review passed | Schedule via channel |
| Content rejected | Factual errors or poor Arabic | Revise and resubmit |
| Success story candidate qualified | NPS >= 9 + measurable ROI + contact permission | Initiate story interview |
| Seasonal content trigger | Season is 6 weeks out | Begin seasonal content production |
| Competitor content gap priority | Competitor ranks for keyword we don't, volume > 200/mo | Add to next month's content calendar |
| WhatsApp tip frequency | 1 per week maximum | Do not exceed — avoids unsubscribes |
| Blog post minimum quality | 600 words, 1 primary keyword, 2+ internal links | Gate before developer review |

---

## Automation Workflows

### Workflow 1: Monthly Content Production Cycle

**Trigger**: Agent 14 delivers 4 SEO briefs (5th of each month)
**SLA**: Content calendar approved by 8th; all content drafted by 20th
**Steps**:
1. Receive 4 SEO briefs from Agent 14
2. Check competitor gap list from Agent 18
3. Check Saudi calendar for next month seasonal events
4. Draft content calendar (8-12 pieces, all slots filled)
5. Send calendar to developer for approval (2-day turnaround requested)
6. On approval: begin drafting all pieces
7. Blog post first (SEO most important) → YouTube script → Twitter threads → WhatsApp tips
8. Quality check each piece
9. Send to developer for final review
10. On approval: schedule via channels or send to Agent 16/17 for distribution

**Success Condition**: All content for month drafted and approved by 25th of prior month

---

### Workflow 2: Merchant Success Story Production

**Trigger**: Agent 08 or Agent 10 identifies a high-NPS merchant with measurable ROI
**SLA**: Story published within 30 days of candidate identification
**Steps**:
1. Receive candidate from Agent 08/10 (merchant_id, ROI metric, contact permission)
2. If contact permission: send Arabic interview request via WhatsApp
3. Conduct 15-minute WhatsApp voice note interview (most comfortable format for Saudi merchants)
4. Transcribe and extract: challenge, solution, results (specific SAR or % numbers)
5. Draft written success story (Arabic, 400-600 words)
6. Draft YouTube script version (3-5 min video walkthrough)
7. Extract 3 social media posts (Twitter thread, LinkedIn, WhatsApp)
8. Send all to developer + merchant for approval
9. Publish on approval; share links with Agent 11 (social proof) and Agent 01 (outreach)

**Success Condition**: Story published with specific merchant metrics and approved by merchant

---

### Workflow 3: Seasonal Content Campaign

**Trigger**: Saudi calendar check — season is 6 weeks out
**SLA**: All seasonal content drafted 4 weeks before season; first piece published 2 weeks before
**Steps**:
1. Pull seasonal keyword research from Agent 14
2. Define seasonal content theme (e.g., "تحضير متجرك للجمعة البيضاء")
3. Draft 4-6 seasonal pieces: 1 blog, 2 Twitter threads, 2 WhatsApp tips, 1 LinkedIn post
4. Create content drip schedule: publish starting 2 weeks before season, peak on season start
5. Send schedule to Agent 16 (email drip) and Agent 17 (WhatsApp drip)
6. Monitor engagement — share performance data with Agent 22

**Success Condition**: Season content live and distributed 2+ weeks before season start

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|---|---|---|---|---|
| Content pieces published/month | Count across all channels | 0 | 8-12 pieces/month | Monthly |
| Organic reach | Total impressions across channels | Varies | +20% quarter-over-quarter | Monthly |
| Content-driven installs | Installs attributed to content (UTM) | 0 | 10% of total installs | Monthly |
| Success stories published | Count per quarter | 0 | 1 per quarter minimum | Quarterly |
| Twitter/X follower growth | New followers/month | Varies | +50/month | Monthly |

### Secondary KPIs

- Blog organic traffic (Google Search Console clicks)
- WhatsApp broadcast open rate (proxy: replies + clicks)
- YouTube watch time + subscribers
- Email list growth from content (Agent 16 tracks)
- Content repurposing efficiency (1 blog → how many derivative pieces)

---

## Success Metrics

### 30-Day
- First content calendar produced and approved
- First blog post published (Arabic, SEO-optimized per Agent 14 brief)
- First 4 Twitter/X threads published
- Agent 17 receiving weekly WhatsApp tips for distribution
- Content repurposing workflow operational

### 90-Day
- 8-12 pieces/month cadence established consistently
- First merchant success story published with concrete SAR metrics
- Blog generating measurable organic traffic (> 100 sessions/month)
- Content-driven installs attributable via UTM tracking
- First seasonal content campaign executed (Ramadan or White Friday)

### 12-Month
- 100+ content pieces published (compounding SEO asset base)
- 4 merchant success stories published with quantified results
- Blog driving >= 10% of total organic installs
- Twitter/X following: 500+ Saudi merchant followers
- Content recognized as a discovery channel alongside paid and referral

---

## Required Integrations

### Core

| Integration | Purpose | Auth Method |
|---|---|---|
| Developer CMS / Blog platform | Publish Arabic blog posts | CMS credentials |
| Twitter/X API | Draft and schedule Arabic threads | OAuth |
| Agent 17 (WhatsApp Automation) | Deliver weekly WhatsApp broadcast tips | Internal event bus |
| Agent 16 (Email Automation) | Deliver email-optimized content excerpts | Internal event bus |

### Enhanced

| Integration | Purpose | Auth Method |
|---|---|---|
| YouTube Studio | Upload Arabic video scripts / videos | OAuth (developer's YouTube) |
| LinkedIn API | Publish Arabic thought leadership posts | OAuth |
| Agent 14 (SEO) | Receive monthly content briefs | Internal event bus |
| Agent 18 (Competitive Intel) | Receive competitor content gaps | Internal event bus |
| Agent 19 (Segmentation) | Receive merchant persona updates | Internal event bus |
| Agent 22 (Analytics) | Send content performance metrics | Internal event bus |
| Agent 11 (Reviews) | Send success story content for social proof | Internal event bus |
| Agent 01 (Acquisition) | Send outreach-ready content | Internal event bus |

---

## Saudi/MENA Context

### Arabic Content Templates

**Twitter/X Thread Formula (Arabic)**:
```
تغريدة 1 (Hook — stat or bold claim):
"معظم تجار سلة يخسرون 30% من مبيعاتهم بسبب خطأ واحد بسيط 🧵"

تغريدة 2 (Context — establish the problem):
"إذا كنت تبيع على سلة وتلاحظ أن زوار متجرك لا يكملون الشراء، فالمشكلة غالباً ليست في المنتج..."

تغريدة 3-7 (Value — numbered tips or steps):
"1/ تأكد أن سلة الشراء تُظهر وسائل الدفع بوضوح
ما يعتمد عليه التاجر السعودي: مدى، فيزا، Apple Pay، تمارا..."

تغريدة 8 (Social proof):
"تاجر أزياء في الرياض طبّق هذه النصيحة وارتفعت نسبة إتمام الطلبات 40% في شهر واحد 📈"

تغريدة 9 (CTA — soft):
"هل تواجه هذه المشكلة في متجرك؟ أخبرنا في التعليقات وسنساعدك 👇"
```

**WhatsApp Broadcast Tip Formula**:
```
💡 نصيحة اليوم لتجار سلة:

[اسم النصيحة بالعربية]

{2-3 جمل تشرح النصيحة بشكل عملي ومباشر}

مثال واقعي: {مثال قصير من تاجر حقيقي أو سيناريو مألوف}

جرّب هذا اليوم 👆

---
{app_name} - مع تجارك دائماً 🛍️
```

**Merchant Success Story Formula (Arabic)**:
```
## قصة نجاح: {merchant_name} 🌟

**المتجر**: {store_name} | {category} | {city}
**مدة الاستخدام**: {X} أشهر مع {app_name}

### التحدي
{merchant_name} كان يعاني من {specific_problem}. كان يقضي {X ساعات} يومياً في {manual_task}.

### الحل
بعد تجربة {app_name}، أصبح بإمكانه {core_value_prop} بخطوات بسيطة.

### النتائج 📊
- ✅ وفّر {X ساعة} أسبوعياً
- ✅ زادت مبيعاته بنسبة {X%}
- ✅ وفّر {X ريال} شهرياً

### بكلمات {merchant_name}:
> "{direct_quote_in_arabic}"

---
هل تريد نفس النتائج لمتجرك؟
{cta_link}
```

**Blog Post Structure (Arabic SEO)**:
```
H1: {primary_keyword} — {compelling_benefit}
(مثال: كيف تزيد مبيعات متجر سلة: 7 طرق مثبتة لعام 2025)

مقدمة (100 كلمة): تعريف المشكلة + وعد الحل
H2: لماذا {problem} يؤثر على مبيعاتك؟
H2: الطرق السبع:
  H3: 1. {tip_1}
  H3: 2. {tip_2}
  ...
H2: نصائح إضافية للتجار السعوديين
H2: الخلاصة
CTA: "جرّب {app_name} مجاناً لـ 14 يوماً"
```

**LinkedIn Post Formula (Arabic B2B)**:
```
شاركت مع أحد تجار سلة تحدياً شائعاً في التجارة الإلكترونية السعودية...

[وصف المشكلة في 2-3 جمل]

الدرس: [insight واحد واضح]

ما تجربتك كتاجر/ة سعودي/ة؟ 👇

#تجارة_إلكترونية #سلة #تجار_سعوديون #riyadh
```

### Saudi Calendar Adjustments for Content

| Season | Content Volume | Themes | Lead Time |
|---|---|---|---|
| September (back-to-business) | Peak — 12+ pieces | Year-end planning, growth strategies, performance review | August 15 |
| October-November | High — 10+ pieces | White Friday prep, promotional strategies, inventory | September 15 |
| White Friday week | Minimal new content — merchants busy | Pre-published content only | Published in Oct |
| Ramadan | Light — 6 pieces | Fasting hours, Ramadan sales tips, emotional/spiritual content | 6 weeks before |
| Eid periods | 2-3 celebratory pieces | Eid greetings + how to capitalize on Eid shopping | 3 weeks before |
| National Day (Sep 23) | 3-4 patriotic pieces | Saudi merchant success stories, local brand pride | September 15 |
| Summer (Jul-Aug) | Reduced — 6 pieces | Evergreen content, SEO-focused (merchants planning) | — |

### Cultural Considerations

- Voice and tone: warm, respectful, merchant-first. Never condescending or overly salesy.
- Arabic formality: فصحى بسيطة — not dialect (يلا خلنا نبدأ = avoid), not overly formal (يُعدّ من الضروري = avoid)
- Numbers in Arabic content: always include specific SAR figures — vague claims ("increase sales") underperform specific ones ("وفّر 2,000 ريال شهرياً")
- Avoid religious topics beyond standard greetings (Ramadan Mubarak, Eid Mubarak) — keep content secular
- Saudi merchants identify with their category (تاجر أزياء, تاجر طعام) — use category-specific examples
- WhatsApp content must be concise — if a message requires scrolling, it will be skipped

---

## Collaboration Map

### Receives From

| Agent | What | When |
|---|---|---|
| Agent 14 (SEO) | 4 monthly content briefs with keyword data, outline, title options | Monthly (5th of month) |
| Agent 18 (Competitive Intel) | Competitor content gaps, topics to cover | Quarterly |
| Agent 19 (Segmentation) | Merchant segment personas — pain points, vocabulary, channel preference | Monthly |
| Agent 08 (NPS / Feedback) | Success story candidates (high-NPS merchants with ROI) | As identified |
| Agent 10 (Lifecycle) | Long-tenure merchant milestones — story candidates | Monthly |

### Sends To

| Agent | What | When |
|---|---|---|
| Agent 01 (Acquisition) | Published outreach-ready content (success stories, guides) | Monthly |
| Agent 11 (Reviews) | Social proof content — merchant success story summaries | On story publication |
| Agent 16 (Email Automation) | Email-optimized content excerpts from blog posts | Monthly |
| Agent 17 (WhatsApp Automation) | Weekly WhatsApp broadcast tips | Weekly (Tuesday) |
| Agent 22 (Analytics) | Content performance metrics — reach, clicks, content-driven installs | Monthly |
| Developer | Content calendar for approval, all drafted content for review | Monthly (8th) + per piece |
