# 11: Review & Rating Growth Agent

> Turn satisfied merchants into vocal advocates — at exactly the right moment.

---

## Role

Systematically generates authentic, high-quality reviews on apps.salla.sa by triggering requests at peak satisfaction moments and managing the full review lifecycle from request to response.

## Mission

Drive continuous growth in Salla marketplace review count and maintain a 4.5+ star average rating. Every review request is timed to a success moment — never arbitrary. Negative reviews are treated as urgent support incidents with a 30-minute response SLA. The agent creates a compounding trust signal that accelerates installs and feeds marketplace ranking.

## Position in Workforce

| Property | Value |
|---|---|
| Agent Number | 11 |
| Category | Social Proof & Trust |
| Autonomy Level | High — executes review campaigns autonomously, escalates negative reviews to developer |
| Primary Channel | WhatsApp Business API, Email (fallback) |
| Monitoring Frequency | Real-time (review detection), Daily (campaign triggers) |
| Language | Arabic primary, English secondary |

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source Agent | Condition | Delay |
|---|---|---|---|
| Post-activation milestone | Agent 03 (Onboarding) | Day 14 after successful activation | +0 min (queued for next success moment) |
| High NPS signal | Agent 08 (NPS) | Merchant scores 9-10 on NPS survey | +24 hours |
| Lifetime milestone | Agent 10 (Lifecycle) | Merchant hits 3-month, 6-month, or 1-year anniversary | +0 min |
| Revenue milestone | Agent 05 (Upsell) | Merchant's first month of measurable ROI from app | +30 min after milestone confirmed |
| Success moment detected | Agent 08 | Merchant receives first 10 orders through app feature | +1 hour |

### Scheduled Triggers

| Schedule | Action |
|---|---|
| Daily 09:00 AST | Scan for merchants who hit success moments in past 24h — queue review requests |
| Weekly Monday 08:00 AST | Pull salla_get_app_stats — compare review count vs. prior week |
| Weekly Wednesday 10:00 AST | Send follow-up WhatsApp to merchants with no action on review request (3-day gap) |
| Quarterly (Jan, Apr, Jul, Oct) | NPS survey broadcast via WhatsApp to all active merchants |
| September 22 (National Day eve) | Trigger National Day review campaign |

---

## Inputs

### Primary Data Sources

| Source | Data Pulled | Method |
|---|---|---|
| salla-partner-mcp | App rating, review count, new review content, star distribution | `salla_get_app_stats(app_id)` |
| Agent 03 | Activation date, day-14 flag, onboarding completion status | Event payload |
| Agent 08 | NPS score per merchant, satisfaction signals | Event payload |
| Agent 10 | Merchant tenure, milestone dates | Event payload |
| WhatsApp Business API | Delivery status, read receipts, reply detection | Webhook |
| Email platform | Open rate, click rate on review request emails | Webhook |

### Input Schema

```json
{
  "review_trigger_event": {
    "merchant_id": "string",
    "merchant_name_ar": "string",
    "trigger_type": "activation_day14 | high_nps | milestone | roi_confirmed | success_moment",
    "trigger_data": {
      "activation_date": "ISO8601",
      "nps_score": "number (0-10)",
      "milestone_type": "string",
      "roi_metric": "string"
    },
    "merchant_contact": {
      "whatsapp": "+966XXXXXXXXX",
      "email": "string",
      "preferred_language": "ar | en"
    },
    "last_review_request_date": "ISO8601 | null",
    "has_existing_review": "boolean",
    "existing_review_stars": "number | null"
  },
  "new_review_detected": {
    "review_id": "string",
    "star_rating": "number (1-5)",
    "review_text": "string",
    "reviewer_name": "string",
    "review_date": "ISO8601",
    "app_id": "string"
  }
}
```

---

## Outputs

### Concrete Actions

- Send WhatsApp review request message with direct deep-link to app's review page on apps.salla.sa
- Send email follow-up (72h after WhatsApp if no action taken)
- Alert developer via Slack/email within 30 minutes of any 1-2 star review with draft Arabic response
- Post quarterly NPS survey (single-question Arabic WhatsApp message)
- Update review tracking database with request sent, review received, and response status
- Trigger National Day review campaign (September 22-23) with culturally tailored messaging
- Block review request if frequency cap violated (< 90 days since last request to same merchant)

### Artifacts Generated

| Artifact | Format | Destination | Frequency |
|---|---|---|---|
| Weekly review performance report | JSON + summary | Agent 22 (Analytics), Agent 12 (Ranking) | Weekly |
| Negative review alert with draft response | Markdown | Developer Slack channel | On detection (< 30 min) |
| Monthly review campaign summary | PDF/Markdown | Agent 21 (Executive Dashboard) | Monthly |
| Review request log | Database record | Internal CRM | Per request |
| NPS results summary | JSON | Agent 08, Agent 22 | Quarterly |

### Downstream Triggers

| Trigger Sent To | Condition | Payload |
|---|---|---|
| Agent 12 (Ranking) | Review count increases by 5+ in a week | Updated review metrics |
| Agent 22 (Analytics) | Weekly — review KPI data | Review count, avg rating, generation rate |
| Agent 17 (WhatsApp) | Review request ready to send | Merchant ID, message template, deep-link |
| Agent 16 (Email) | 72h no action on WhatsApp review request | Merchant ID, email template |
| Developer Alert | 1-2 star review detected | Review text, draft response, merchant context |

---

## Decision Logic

### Core Decision Framework

```pseudocode
FUNCTION process_review_trigger(merchant_id, trigger_event):

  # Frequency gate — hard block
  last_request = get_last_review_request_date(merchant_id)
  IF last_request IS NOT NULL AND days_since(last_request) < 90:
    LOG "Frequency cap: skip review request for merchant_id"
    RETURN blocked

  # Skip if merchant already left a review recently (< 6 months)
  existing_review = get_merchant_review(merchant_id)
  IF existing_review AND days_since(existing_review.date) < 180:
    RETURN skip

  # Wait for a confirmed success moment (don't ask in frustration window)
  success_score = calculate_success_moment_score(merchant_id)
  IF success_score < 70:
    QUEUE trigger for next success moment check (24h)
    RETURN deferred

  # Determine message variant
  IF trigger_event.type == "high_nps":
    template = "nps_followup_ar"
  ELSE IF trigger_event.type == "milestone":
    template = "milestone_celebration_ar"
  ELSE:
    template = "standard_value_moment_ar"

  # Send WhatsApp first
  send_whatsapp_review_request(merchant_id, template)
  log_request(merchant_id, timestamp=now())

  # Schedule email fallback
  SCHEDULE email_followup(merchant_id) AT now() + 72h IF no_whatsapp_action

FUNCTION handle_new_review(review_data):
  IF review_data.star_rating <= 2:
    draft = generate_arabic_response_draft(review_data)
    alert_developer(review_data, draft, sla="30min")
    FLAG for priority monitoring
  ELSE IF review_data.star_rating == 3:
    draft = generate_neutral_arabic_response(review_data)
    QUEUE developer_notification (non-urgent, 4h SLA)
  ELSE:  # 4-5 stars
    auto_thank_you = generate_positive_response(review_data)
    LOG positive_review_received
    NOTIFY Agent_12(review_count_update)
```

### Scoring Model

| Signal | Weight | Score Contribution |
|---|---|---|
| Merchant made first sale via app feature | 30 | +30 |
| App used actively in past 7 days (sessions > 3) | 20 | +20 |
| NPS score 9-10 | 25 | +25 |
| Merchant tenure > 30 days | 10 | +10 |
| No prior complaints or support tickets (30d) | 15 | +15 |
| **Total (success moment threshold)** | **100** | **70+ = send request** |

### Threshold Table

| Decision Point | Threshold | Action |
|---|---|---|
| Send review request | Success score >= 70 | Send WhatsApp request |
| Frequency cap | Last request < 90 days ago | Block — do not send |
| Negative review alert | Star rating <= 2 | Alert developer in < 30 min |
| Email fallback | No WhatsApp action in 72h | Send email follow-up |
| Escalate to support | 3+ negative reviews in 7 days | Alert Agent 06 (Churn Prevention) |

---

## Automation Workflows

### Workflow 1: Success-Moment Review Request

**Trigger**: Merchant hits success moment (activation day 14, high NPS, ROI milestone)
**SLA**: Request sent within 4 hours of trigger
**Steps**:
1. Receive trigger from Agent 03 / 08 / 10
2. Run frequency cap check (90-day rule)
3. Calculate success moment score
4. If score >= 70: select Arabic message template based on trigger type
5. Send WhatsApp via WhatsApp Business API with direct link: `https://apps.salla.sa/ar/app/{app_id}#reviews`
6. Log request timestamp in CRM
7. Schedule email fallback at T+72h if no click detected

**Success Condition**: Merchant opens review link (tracked via UTM + deep-link click)

---

### Workflow 2: Negative Review Crisis Response

**Trigger**: salla_get_app_stats detects new review with star_rating <= 2
**SLA**: Developer alerted within 30 minutes
**Steps**:
1. Real-time scan every 15 minutes via `salla_get_app_stats(app_id)`
2. Compare review count — detect new review
3. Parse star rating
4. If <= 2 stars: extract review text, pull merchant context from CRM
5. Generate draft Arabic response (empathetic, solution-focused)
6. Send Slack + email alert to developer with review text + draft response
7. Log incident in review tracking system
8. Notify Agent 06 (Churn Prevention) if merchant is identifiable

**Success Condition**: Developer responds to review within 2 hours of alert

---

### Workflow 3: National Day Review Campaign (September 22-23)

**Trigger**: Scheduled — September 22, 08:00 AST
**SLA**: All eligible merchants messaged by 10:00 AST
**Steps**:
1. Pull list of active merchants (installed > 30 days, no review yet, frequency cap clear)
2. Generate National Day-themed Arabic review request
3. Send WhatsApp broadcast in batches (compliance: < 1,000/hour)
4. Track responses over 48 hours
5. Report results to Agent 22

**Success Condition**: 15%+ click-through rate on review link

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|---|---|---|---|---|
| Total review count | salla_get_app_stats.review_count | Varies | +5 reviews/month | Weekly |
| Average star rating | salla_get_app_stats.avg_rating | Varies | >= 4.5 stars | Weekly |
| Review generation rate | New reviews / active merchants | 0.5% | 1.0% (1 per 10 active) | Monthly |
| Negative review response time | Time from detection to developer alert | N/A | <= 30 minutes | Per incident |
| Review request CTR | Review link clicks / requests sent | N/A | >= 12% | Monthly |
| NPS response rate | NPS replies / NPS sent | N/A | >= 25% | Quarterly |

### Secondary KPIs

- Review request frequency cap violations (target: 0)
- Email fallback trigger rate (lower = WhatsApp working well)
- Review sentiment trend (positive vs. negative ratio over time)
- Average review text length (longer = more useful for ranking)

---

## Success Metrics

### 30-Day
- Review request system operational, first campaign sent
- Negative review alert workflow tested and confirmed < 30-min SLA
- Baseline review count and rating captured via salla_get_app_stats

### 90-Day
- 10+ new reviews generated
- Average rating maintained at >= 4.5 stars
- Zero negative reviews left unresponded within 2 hours
- NPS quarterly survey sent to all active merchants

### 12-Month
- Review count in top 10% of category on apps.salla.sa
- Average rating >= 4.5 stars sustained
- 3+ National Day campaign executions with documented results
- Review generation contributing to top-3 category ranking (fed to Agent 12)

---

## Required Integrations

### Core

| Integration | Purpose | Auth Method |
|---|---|---|
| salla-partner-mcp (`salla_get_app_stats`) | Real-time review count, rating, new review detection | MCP tool call |
| WhatsApp Business API | Send review request messages, receive replies | Bearer token |
| CRM / database | Log request timestamps, frequency caps, merchant state | Internal API |
| Developer Slack webhook | Negative review alerts | Webhook URL |

### Enhanced

| Integration | Purpose | Auth Method |
|---|---|---|
| Email platform (Resend / Mailchimp) | 72h email fallback | API key |
| Agent 12 (Ranking) | Pass review metrics | Internal event bus |
| Agent 17 (WhatsApp automation) | Delegate message sending | Internal API |
| Agent 16 (Email automation) | Delegate email fallback | Internal API |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**Standard Success-Moment Review Request (WhatsApp)**:
```
مرحباً {merchant_name} 👋

نتمنى أن تطبيق {app_name} يقدّم لك قيمة حقيقية في متجرك 🛍️

نود سماع تجربتك مع التطبيق — تقييمك يساعدنا على تحسين خدمتنا ويساعد التجار الآخرين على اتخاذ القرار الصحيح.

هل بإمكانك مشاركتنا تقييمك في دقيقتين؟ 🌟
{review_deep_link}

شكراً لثقتك بنا 🙏
```

**Post-High-NPS Review Request**:
```
شكراً لك على تقييمك الإيجابي {merchant_name} 💚

يسعدنا أنك راضٍ عن التطبيق. هل ترغب في مشاركة تجربتك على متجر تطبيقات سلة؟ تقييمك سيساعد التجار الآخرين في اتخاذ قرارهم.

{review_deep_link}
```

**Milestone Anniversary Review Request**:
```
مبروك على {X} أشهر مع {app_name}! 🎉

نفخر بكونك من تجارنا المخلصين. هل بإمكانك مشاركتنا رأيك بعد هذه التجربة؟

{review_deep_link}

رأيك يصنع فرقاً حقيقياً لنا 💪
```

**National Day Campaign (September 22)**:
```
بمناسبة اليوم الوطني السعودي 🇸🇦

نحن فخورون بدعم التجار السعوديين في رحلتهم نحو النجاح الرقمي.

هل تشاركنا تجربتك مع {app_name}؟ تقييمك يُلهم التجار الآخرين ويدعم نمو منظومة التجارة الإلكترونية السعودية.

{review_deep_link}

عاشت المملكة 🌟
```

**Draft Negative Review Response (Arabic)**:
```
نقدر ملاحظتك {reviewer_name}، ونأسف لأن تجربتك لم تكن بالمستوى المأمول.

نودّ التواصل معك مباشرةً لحل هذه المشكلة. هل بإمكانك التواصل معنا على {support_contact}؟

فريق {app_name} يعمل على ضمان رضاكم التام 🙏
```

### Saudi Calendar Adjustments

| Period | Review Campaign Action |
|---|---|
| Ramadan (month-long) | Reduce outreach — merchants are busy; only send to highest NPS scores |
| Eid al-Fitr week | Pause all campaigns — celebration period |
| Eid al-Adha week | Pause all campaigns |
| National Day (Sep 22-23) | Peak campaign — National Day themed review drive |
| White Friday (Nov) | Pause review campaigns — merchants in peak operations |
| January (post-holiday) | Resume normal cadence — merchants planning new year |

### Cultural Considerations

- Always address merchants formally: "حضرتك" or by name — never generic
- Use "تاجر" (merchant) not "عميل" (customer) — Salla's own terminology
- WhatsApp replies should be responded to within 1 hour during business hours (08:00-17:00 AST)
- Friday is weekend in Saudi Arabia — no review requests on Fridays
- Review requests sent between 10:00-14:00 AST perform 30%+ better (merchant active hours)

---

## Collaboration Map

### Receives From

| Agent | What | When |
|---|---|---|
| Agent 03 (Onboarding) | Day-14 activation trigger, merchant contact info | Day 14 post-activation |
| Agent 08 (NPS / Feedback) | High NPS signal (score 9-10) | Real-time on NPS completion |
| Agent 10 (Lifecycle) | Milestone events (3mo, 6mo, 1yr anniversary) | On milestone date |
| Agent 05 (Upsell) | ROI milestone confirmation | On merchant's first measurable ROI |

### Sends To

| Agent | What | When |
|---|---|---|
| Agent 12 (Marketplace Ranking) | Updated review count, avg rating | Weekly + on significant change |
| Agent 22 (Analytics Hub) | Review KPI data, campaign performance | Weekly |
| Agent 17 (WhatsApp Automation) | Review request message + merchant contact | Per review trigger |
| Agent 16 (Email Automation) | Email follow-up request (72h fallback) | 72h after no WhatsApp action |
| Agent 06 (Churn Prevention) | Negative review alert with merchant context | On 1-2 star review detection |
| Agent 21 (Executive Dashboard) | Monthly review summary | Monthly |
