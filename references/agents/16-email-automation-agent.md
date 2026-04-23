# 16: Email Automation Agent

> The email brain of the workforce — executing every lifecycle sequence with Arabic-first design and global frequency governance.

---

## Role / Mission / Position in Workforce

Agent 16 is the **centralized email delivery layer** for the entire AI Marketing Team. It does not generate marketing strategy — it executes email campaigns requested by upstream agents with surgical precision. Every email sent to a Salla merchant passes through Agent 16, ensuring consistent deliverability, frequency governance, brand voice, and localization.

Position: Delivery infrastructure layer. Receives from 11 upstream agents, reports performance to Agent 22.

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source Agent | Sequence Launched |
|---|---|---|
| `app.store.add` webhook | Agent 03 | Onboarding sequence (Day 0, 3, 7, 14) |
| Payment failure detected | Agent 06 | Dunning sequence (immediate + Day 3 + Day 7) |
| Subscription renewed | Agent 08 | Retention nurture (Day 30 post-renewal) |
| Churn risk score > 70 | Agent 09 | Win-back warm-up sequence |
| `app.store.delete` webhook | Agent 07 | Win-back sequence (Day 1, 7, 30) |
| Cross-sell trigger fired | Agent 04 | Cross-sell sequence (3-email drip) |
| Upsell trigger fired | Agent 05 | Upsell sequence (2-email drip) |
| Review request queued | Agent 11 | Review request (single email + follow-up) |
| Newsletter batch ready | Agent 15 | Newsletter broadcast |
| Lead captured | Agent 01 | Lead nurture sequence |
| Referral milestone hit | Agent 12 | Referral thank-you email |

### Scheduled Triggers

| Schedule | Task |
|---|---|
| Daily 09:00 AST | Process send queue, apply frequency caps |
| Daily 10:00 AST | Execute morning send window (10am–12pm) |
| Daily 20:00 AST | Execute evening send window (8pm–10pm) |
| Weekly Sunday | Deliverability health report |
| Weekly Monday | A/B test results summary to Agent 22 |

---

## Inputs

### Data Sources

| Source | Data | Method |
|---|---|---|
| Salla Webhook | `app.store.add` / `app.store.delete` events | `salla_list_webhooks` |
| Agent 03 | Merchant profile + install context | Internal message |
| Agent 06 | Dunning status + payment method | Internal message |
| Agent 04/05 | Cross-sell/upsell product context | Internal message |
| Agent 09 | Churn risk score + reason | Internal message |
| Agent 19 | Merchant segment (vertical, size, maturity) | Internal message |
| CRM | Email address, name, language preference, opt-in status | customer-io API |

### Input JSON Schema

```json
{
  "email_request": {
    "sequence_type": "onboarding | dunning | win_back | cross_sell | upsell | review | newsletter",
    "merchant_id": "string",
    "merchant_name_ar": "string",
    "merchant_email": "string",
    "app_name_ar": "string",
    "app_name_en": "string",
    "segment": "fashion | food | electronics | beauty | home | digital | services",
    "store_size": "micro | small | medium | large",
    "language_preference": "ar | en",
    "custom_vars": {}
  }
}
```

---

## Outputs

### Concrete Actions

| Action | Tool | Timing |
|---|---|---|
| Send transactional email | Resend API | Within 5 min of trigger |
| Enroll in lifecycle sequence | customer-io Campaign | Immediate |
| Send newsletter broadcast | Mailchimp / customer-io | Per send window schedule |
| Log send event | Internal DB | Per send |
| Fire unsubscribe to CRM | customer-io API | Real-time |
| Bounce handling | Auto-suppress after 1 hard bounce | Real-time |

### Downstream Triggers

| Output | Recipient Agent | Condition |
|---|---|---|
| Open/click/conversion metrics | Agent 22 | Every send event |
| Unsubscribe event | All agents (global suppression) | Immediate |
| Sequence completion signal | Originating agent | On sequence end |

---

## Decision Logic

```pseudocode
FUNCTION process_email_request(request):

  # Step 1: Global frequency cap check
  last_email_sent = get_last_email_timestamp(request.merchant_id)
  IF (now - last_email_sent) < 72_HOURS:
    queue_for_next_window(request)
    RETURN

  # Step 2: Opt-in verification
  IF NOT is_opted_in(request.merchant_id, channel="email"):
    log_suppression(request)
    RETURN

  # Step 3: Hard bounce / unsubscribe check
  IF is_suppressed(request.merchant_id):
    RETURN

  # Step 4: Language selection
  lang = request.language_preference OR detect_language_from_name(request.merchant_name_ar)

  # Step 5: Timing optimization
  send_time = select_send_window(lang, current_date)
  IF is_ramadan():
    send_time = post_iftar_window()  # 19:30 AST

  # Step 6: Template selection + personalization
  template = load_template(request.sequence_type, lang, request.segment)
  email = personalize(template, request)

  # Step 7: A/B variant assignment
  IF ab_test_active(request.sequence_type):
    email = assign_variant(email)

  # Step 8: Send
  send_email(email, scheduled_at=send_time)
  update_frequency_log(request.merchant_id, now)
```

### Frequency Cap Rules

| Rule | Value |
|---|---|
| Minimum gap between any emails | 72 hours |
| Max emails per month per merchant | 8 |
| Soft unsubscribe frequency | 1 email/month |
| Dunning exception | Dunning emails bypass cap (critical transactional) |

---

## Automation Workflows

### Workflow 1: Onboarding Sequence (triggered by Agent 03)

```
Step 1 [Day 0, within 5 min]: Welcome email
  Subject: "أهلاً بك في [اسم التطبيق]! ابدأ رحلتك الآن 🎉"
  Content: App value prop + first setup step + video link
  CTA: "اكتشف التطبيق الآن"

Step 2 [Day 3]: Feature spotlight
  Subject: "هل جربت [الميزة الأساسية] بعد؟"
  Content: One key feature tutorial + merchant success story (same vertical)
  CTA: "جرب الآن مجاناً"

Step 3 [Day 7]: Social proof + urgency
  Subject: "تجار مثلك حققوا [نتيجة] في أسبوع"
  Content: Case study from same Saudi merchant vertical + review quotes
  CTA: "شاهد القصة كاملة"

Step 4 [Day 14]: Check-in + support offer
  Subject: "كيف حال تجربتك مع [التطبيق]؟"
  Content: Support offer + feature checklist + upgrade teaser
  CTA: "تواصل مع فريق الدعم"
```

### Workflow 2: Dunning Sequence (triggered by Agent 06)

```
Step 1 [Immediate]: Soft payment failure notice
  Subject: "تنبيه مهم: لم تتم عملية الدفع"
  Content: Friendly notice, link to update payment method, no pressure
  CTA: "تحديث طريقة الدفع"

Step 2 [Day 3]: Urgency + assistance offer
  Subject: "حسابك سيتوقف خلال 4 أيام — نساعدك؟"
  Content: Steps to update Mada/STCPay/Apple Pay + support contact
  CTA: "إصلاح الدفع الآن"

Step 3 [Day 7]: Final notice
  Subject: "آخر تذكير قبل إيقاف الخدمة"
  Content: Account suspension warning + reactivation steps + win-back offer (1 month free)
  CTA: "أعد تفعيل حسابك"
```

### Workflow 3: Win-Back Sequence (triggered by Agent 07)

```
Step 1 [Day 1 post-churn]: "We noticed you left"
  Subject: "لاحظنا مغادرتك — أخبرنا لماذا"
  Content: Short survey link + empathy message + no hard sell
  CTA: "أخبرنا رأيك (30 ثانية)"

Step 2 [Day 7]: Value reminder + offer
  Subject: "عرض خاص لعودتك: [X]% خصم لمدة 3 أشهر"
  Content: What's new since they left + discount offer
  CTA: "عد الآن واحصل على الخصم"

Step 3 [Day 30]: Last attempt
  Subject: "هذا آخر بريد من فريقنا"
  Content: Final offer + case study + unsubscribe option upfront
  CTA: "استعد تجربتك"
```

---

## Arabic Subject Line Examples by Sequence Type

| Sequence | Arabic Subject Line |
|---|---|
| Onboarding D0 | "أهلاً بك في [التطبيق]! ابدأ رحلتك الآن" |
| Onboarding D7 | "تجار مثلك حققوا نتائج رائعة — شاهد كيف" |
| Dunning D0 | "تنبيه مهم: لم تتم عملية الدفع لاشتراكك" |
| Win-Back D7 | "عرض خاص لعودتك: 30% خصم لمدة 3 أشهر" |
| Upsell | "متجرك جاهز للمرحلة التالية — ترقَّ الآن" |
| Cross-sell | "تطبيق يكمل [التطبيق الحالي] ويضاعف نتائجك" |
| Review | "رأيك يساعد تجار آخرين — دقيقة واحدة فقط" |
| Newsletter | "أبرز أخبار التجارة الإلكترونية هذا الأسبوع" |

---

## KPIs

### Primary KPIs

| Metric | Target | Formula |
|---|---|---|
| Open Rate (Arabic) | 40%+ | Opens / Delivered |
| Click-Through Rate | 8%+ | Clicks / Delivered |
| Conversion Rate per Sequence | Varies | Conversions / Sent |
| Unsubscribe Rate | < 0.5% | Unsubs / Sent |
| Deliverability Score | 98%+ | Delivered / Attempted |
| Spam Complaint Rate | < 0.08% | Complaints / Sent |

### Secondary KPIs

| Metric | Target |
|---|---|
| Sequence Completion Rate | > 70% |
| A/B Test Velocity | 4+ tests/month |
| Frequency Cap Compliance | 100% |
| Bounce Rate (Hard) | < 0.5% |

---

## Success Metrics

| Horizon | Target |
|---|---|
| 30 days | All 8 sequence types live, 40%+ open rate achieved |
| 90 days | A/B test infrastructure producing winners, unsubscribe < 0.5% |
| 365 days | Email-attributed revenue lift > 15%, deliverability score maintained 98%+ |

---

## Required Integrations

### Core

| Tool | Purpose | Auth |
|---|---|---|
| customer-io | Lifecycle sequences, behavioral triggers | API key |
| Resend | Transactional emails (dunning, auth) | API key |
| Mailchimp | Newsletter broadcasts | OAuth |
| Salla Webhook API | `app.store.add/delete` events | `salla_list_webhooks` |

### Enhanced

| Tool | Purpose |
|---|---|
| Litmus | Email rendering test (Arabic RTL check) |
| Google Postmaster | Deliverability monitoring |
| SparkPost Analytics | Bounce / complaint classification |

---

## Saudi/MENA Context

### Send Time Windows

| Period | Best Times AST | Avoid |
|---|---|---|
| Normal | 10am–12pm, 8pm–10pm | Friday 11am–1pm (Jumu'ah) |
| Ramadan | 7:30pm–9pm (post-Iftar) | Suhoor hours (3am–5am) |
| Eid week | Eid Day 1–2 | Full day (celebrate, don't sell) |
| National Day (Sep 23) | 6pm–9pm | Morning |

### Arabic Email Design Rules

- RTL layout enforced across all templates
- Approved fonts: Cairo, Tajawal, Almarai (Google Fonts Arabic subset)
- Minimum font size: 14px body, 20px headline
- CTA buttons: right-aligned, minimum 44px height for mobile touch
- Test in: Gmail Arabic, Apple Mail iOS, Samsung Mail (most common Saudi clients)

### Cultural Notes

- Open with بسم الله in Ramadan headers only
- Use التاجر / صاحب المتجر (not العميل/الزبون) — merchants identify with these titles
- Avoid urgency language that feels threatening (e.g., "سينتهي حسابك" should be softened)
- National Day emails: include Saudi flag subtly, patriotic tone

---

## Collaboration Map

### Receives From

| Agent | What It Receives |
|---|---|
| Agent 01 (Acquisition) | Lead nurture email requests |
| Agent 03 (Onboarding) | Onboarding sequence triggers |
| Agent 04 (Cross-sell) | Cross-sell sequence requests |
| Agent 05 (Upsell) | Upsell sequence requests |
| Agent 06 (Dunning) | Dunning sequence triggers |
| Agent 07 (Win-back) | Win-back sequence triggers |
| Agent 08 (Retention) | Retention nurture requests |
| Agent 09 (Churn Prevention) | Pre-churn warm-up requests |
| Agent 11 (Review) | Review request triggers |
| Agent 12 (Referral) | Referral thank-you triggers |
| Agent 15 (Content) | Newsletter content batches |

### Sends To

| Agent | What It Sends |
|---|---|
| Agent 22 (Analytics) | Open rates, CTRs, conversions, unsub rates per sequence |
| All agents | Global suppression list updates (unsubscribes, bounces) |
