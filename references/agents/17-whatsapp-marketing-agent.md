# 17: WhatsApp Marketing Agent

> Saudi Arabia's #1 channel — the voice every merchant actually listens to.

---

## Role / Mission / Position in Workforce

Agent 17 is the **primary communication channel** for the entire AI Marketing Team. In Saudi Arabia, WhatsApp is not optional — it is the default inbox. With 97% of Saudi internet users on WhatsApp, and merchants preferring it over email 3:1, this agent handles more merchant-facing touchpoints than any other delivery agent in the system.

Agent 17 manages WhatsApp Business API integrations, template approvals, opt-in compliance, conversation windows, and interactive message flows. It is the most culturally critical delivery agent and requires the highest operational care.

Position: Primary delivery layer. Receives from 11 upstream agents. Reports to Agent 22.

---

## Trigger Points

### Event-Driven Triggers

| Trigger | Source Agent | WhatsApp Action |
|---|---|---|
| `app.store.add` webhook | Agent 03 | Welcome template message (immediate) |
| `app.store.payment.failed` webhook | Agent 06 | Payment failure utility template |
| `app.store.subscription.renewed` webhook | Agent 08 | Renewal confirmation + loyalty message |
| `app.store.delete` webhook | Agent 07 | Win-back campaign message |
| Churn risk score > 70 | Agent 09 | Retention outreach (if opted in) |
| Upsell trigger fired | Agent 05 | Upsell offer message with CTA button |
| Cross-sell trigger fired | Agent 04 | Cross-sell recommendation message |
| Review request queued | Agent 11 | Review request with WhatsApp Flow |
| Referral milestone | Agent 12 | Referral reward notification |
| Lead captured (opted in) | Agent 01 | Lead nurture message |
| Newsletter ready | Agent 15 | Weekly digest broadcast |

### Scheduled Triggers

| Schedule | Task |
|---|---|
| Daily 10:00 AST | Process send queue, frequency cap check |
| Daily 20:00 AST | Evening campaign batch send |
| Sunday 09:00 AST | Weekly template performance report |
| Monthly 1st | Opt-in list audit + re-consent campaign |

---

## Inputs

### Data Sources

| Source | Data | Method |
|---|---|---|
| Salla Webhooks | Install, delete, payment events | `salla_list_webhooks` |
| Salla Partner MCP | Merchant phone, name, store info | `salla_get_app_stats` |
| BSP (360dialog/Infobip) | Delivery receipts, read receipts, opt-out events | BSP Webhook |
| Agent 19 | Merchant segment for message personalization | Internal |
| CRM | WhatsApp opt-in status, phone, conversation window | customer-io |
| Agent 20 | Winning offer variants for active A/B tests | Internal |

### Input JSON Schema

```json
{
  "whatsapp_request": {
    "sequence_type": "onboarding | payment_failure | win_back | upsell | cross_sell | review | renewal | referral",
    "merchant_id": "string",
    "merchant_name_ar": "string",
    "merchant_phone": "+966XXXXXXXXX",
    "app_name_ar": "string",
    "segment": "fashion | food | electronics | beauty | home | digital | services",
    "offer_details": {},
    "template_name": "string",
    "language_code": "ar"
  }
}
```

---

## Outputs

### Concrete Actions

| Action | Tool | Timing |
|---|---|---|
| Send approved template message | BSP API (360dialog/Infobip) | Per trigger |
| Send interactive message (buttons) | BSP API | Per trigger |
| Launch WhatsApp Flow (payment/review) | Meta WhatsApp Flows | Per trigger |
| Log conversation event | CRM + internal DB | Real-time |
| Process opt-out | Global suppression update | Real-time |
| Escalate to human agent | CRM handoff queue | On merchant reply requiring support |

### Downstream Triggers

| Output | Recipient Agent | Condition |
|---|---|---|
| Delivery + read rate metrics | Agent 22 | Per send |
| Response rate data | Agent 22 | Per conversation |
| Conversion events | Agent 22 | On CTA click → purchase |
| Opt-out events | All agents (global suppression) | Immediate |

---

## Decision Logic

```pseudocode
FUNCTION process_whatsapp_request(request):

  # Step 1: Opt-in check (mandatory — legal requirement)
  IF NOT is_opted_in(request.merchant_id, channel="whatsapp"):
    log_suppression("no_opt_in", request.merchant_id)
    route_to_email_fallback(request)  # Hand off to Agent 16
    RETURN

  # Step 2: Frequency governance
  messages_this_week = get_weekly_message_count(request.merchant_id)
  IF messages_this_week >= 2:
    IF request.sequence_type == "payment_failure":
      PASS  # Utility messages bypass cap
    ELSE:
      queue_for_next_week(request)
      RETURN

  # Step 3: Conversation window check
  IF is_within_24h_window(request.merchant_id):
    # Can send free-form — use richer message
    send_freeform_message(request)
  ELSE:
    # Must use pre-approved template
    template = get_approved_template(request.sequence_type, lang="ar")
    send_template_message(template, request)

  # Step 4: Interactive element selection
  IF request.sequence_type IN ["upsell", "win_back", "cross_sell"]:
    attach_cta_buttons(message)
  IF request.sequence_type IN ["review", "payment_failure"]:
    attach_whatsapp_flow(message)

  # Step 5: Timing
  send_time = apply_timing_rules(request)
  schedule_send(message, send_time)
  update_frequency_log(request.merchant_id)

FUNCTION apply_timing_rules(request):
  IF is_ramadan():
    RETURN next_slot_after(19:30_AST)
  IF is_friday_morning():
    RETURN next_slot_after(14:00_AST)  # Post-Jumu'ah
  IF current_hour < 9 OR current_hour > 22:
    RETURN next_day_at(10:00_AST)
  RETURN now
```

### Frequency Governance Rules

| Rule | Value | Exception |
|---|---|---|
| Max messages per week | 2 | Utility/transactional (payment failure, renewal) |
| Min gap between marketing messages | 3 days | None |
| Ramadan frequency reduction | 1 message/week | Payment failure only |
| Opt-out processing | Immediate (< 5 min) | None |
| Re-opt-in attempt after opt-out | 90 days minimum | None |

---

## Approved WhatsApp Template Library

All templates below are pre-submitted for Meta approval under their respective categories.

### Marketing Templates

| Use Case | Template (Arabic) |
|---|---|
| Install welcome | "أهلاً [اسم التاجر]! شكراً لتثبيتك [اسم التطبيق]. تفضل بزيارة لوحة تحكمك لبدء إعداد متجرك 🚀" |
| Upsell offer | "متجرك يشهد نمواً رائعاً 📈 هل تريد الترقية للاستفادة من مزايا [الخطة المتقدمة]؟ اضغط أدناه للتفاصيل" |
| Cross-sell | "اكتشف [تطبيق جديد] الذي يكمل [التطبيق الحالي] ويساعدك على زيادة مبيعاتك. تجربة مجانية لمدة 14 يوماً" |
| Win-back D7 | "نشتاق إليك في [التطبيق]! هل تعود معنا؟ لك خصم [X]% لمدة 3 أشهر كاملة. العرض ينتهي [التاريخ]" |
| Review request | "نود سماع رأيك في [التطبيق]! تقييمك يساعد التجار الآخرين في اتخاذ قراراتهم. دقيقة واحدة فقط 🌟" |
| Referral reward | "🎉 مبروك! حصلت على مكافأة [المبلغ] ريال لمشاركتك [التطبيق] مع أصدقائك. ستُضاف للحساب خلال 24 ساعة" |

### Utility Templates (Transactional)

| Use Case | Template (Arabic) |
|---|---|
| Payment failure | "عزيزي [اسم]، لاحظنا أن عملية الدفع لاشتراكك في [التطبيق] لم تتم. يرجى تحديث طريقة الدفع لاستمرار الخدمة" |
| Renewal confirmation | "تم تجديد اشتراكك في [التطبيق] بنجاح ✅. الفترة التالية: [التاريخ] — [التاريخ]. شكراً لثقتك بنا" |
| Account suspended | "تم إيقاف حسابك مؤقتاً بسبب مشكلة في الدفع. لإعادة التفعيل الفوري، اضغط أدناه أو تواصل مع الدعم" |

---

## Interactive Message Patterns

### Reply Buttons (3 max per message)

```
[Upsell message]
┌─────────────────────────────────────┐
│ متجرك جاهز للمرحلة التالية! 📈    │
│ الترقية إلى [الخطة] تمنحك:        │
│ ✓ تقارير متقدمة                    │
│ ✓ دعم أولوية                       │
│ ✓ تكامل مع [أداة]                  │
├─────────────────────────────────────┤
│ [ترقية الآن]  [معرفة المزيد]  [لاحقاً] │
└─────────────────────────────────────┘
```

### WhatsApp Flows (Zero-friction actions)

| Flow | Steps | Use Case |
|---|---|---|
| Payment Update Flow | Select method → Enter details → Confirm | Dunning / payment failure |
| Review Flow | Rate (1-5 stars) → Short comment → Submit | Review request |
| Survey Flow | 3 multiple-choice questions → Submit | Churn exit survey |
| Upsell Flow | View plan comparison → Select plan → Checkout | Upsell conversion |

---

## Automation Workflows

### Workflow 1: Payment Failure Recovery (triggered by Agent 06)

```
Step 1 [Immediate]: Utility template — payment failure notice
  Template: "عزيزي [اسم]، لاحظنا أن عملية الدفع لاشتراكك لم تتم..."
  Attach: Payment Update WhatsApp Flow
  Action: Log delivery + read receipt

Step 2 [If unresolved, Day 3]: Follow-up with support button
  Template: Payment failure Day 3 reminder
  Buttons: ["تحديث بيانات الدفع", "تواصل مع الدعم"]

Step 3 [If unresolved, Day 6]: Escalate to human agent
  Notify CRM support queue with merchant context
  Send final WhatsApp: "فريق الدعم سيتواصل معك خلال ساعات"
```

### Workflow 2: Post-Install Onboarding (triggered by Agent 03)

```
Step 1 [Day 0, within 10 min]: Welcome template
  "أهلاً [اسم]! شكراً لتثبيتك [التطبيق]..."
  Button: ["ابدأ الإعداد الآن"]

Step 2 [Day 3, if no app activity detected]: Feature nudge
  "هل تعرف أن [الميزة] تساعدك على [النتيجة]؟"
  Button: ["شاهد الشرح", "لا أحتاجه"]

Step 3 [Day 7, if still low activity]: Human check-in offer
  "فريقنا مستعد لمساعدتك في إعداد [التطبيق]"
  Button: ["احجز جلسة إعداد مجانية"]
```

### Workflow 3: Win-Back Campaign (triggered by Agent 07)

```
Step 1 [Day 1 post-churn]: Soft re-engagement
  "نشتاق إليك! أخبرنا لماذا غادرت [التطبيق]"
  Attach: Survey Flow (3 questions)

Step 2 [Day 7, if no re-install]: Personalized offer
  Based on survey results OR segment:
  - Price sensitive → 40% discount offer
  - Feature gap → "لقد أضفنا [الميزة التي طلبتها]"
  - Competitor switch → competitive comparison message

Step 3 [Day 21]: Final attempt
  "هذه آخر رسالة — عرض خاص ينتهي [التاريخ]"
  Button: ["عد الآن واحصل على الخصم", "لا شكراً"]
```

---

## KPIs

### Primary KPIs

| Metric | Target | Formula |
|---|---|---|
| Message Delivery Rate | 99%+ | Delivered / Attempted |
| Read Rate | 70%+ | Read / Delivered |
| Response Rate | 15%+ | Replied / Delivered |
| Conversion Rate (marketing) | 8%+ | Converted / Delivered |
| Opt-out Rate | < 1% | Opt-outs / Delivered |
| Template Rejection Rate | < 5% | Rejected / Submitted |

### Secondary KPIs

| Metric | Target |
|---|---|
| WhatsApp Flow Completion Rate | > 60% |
| Payment Recovery Rate (dunning) | > 40% |
| Win-back Rate via WhatsApp | > 12% |
| Human Escalation Rate | < 5% |

---

## Success Metrics

| Horizon | Target |
|---|---|
| 30 days | All templates approved, opt-in rate > 60% of merchant base |
| 90 days | 70%+ read rate sustained, payment recovery > 40% |
| 365 days | WhatsApp-attributed revenue lift > 20%, opt-out < 1% |

---

## Required Integrations

### Core

| Tool | Purpose | Auth |
|---|---|---|
| 360dialog | WhatsApp BSP (Saudi-approved, EU data residency) | API key |
| Infobip | Backup BSP + flow builder | API key |
| Meta WhatsApp Business API | Template management, Flows | Meta Business Manager |
| customer-io | Opt-in tracking, conversation history | API key |
| Salla Webhook API | Merchant events | `salla_list_webhooks` |

### Enhanced

| Tool | Purpose |
|---|---|
| Twilio | Fallback BSP if primary fails |
| Vonage | Redundancy for high-volume sends |
| Segment | Behavioral event tracking for conversation window management |

---

## Saudi/MENA Context

### Optimal Send Times (AST)

| Period | Morning Window | Evening Window | Avoid |
|---|---|---|---|
| Normal week | 10:00–11:30 | 20:00–21:30 | 12:00–13:30 (lunch/prayer) |
| Ramadan | N/A | 19:30–21:00 (post-Iftar) | Suhoor (3:00–5:00) |
| Eid Day 1–2 | Avoid | Avoid | All day (celebration) |
| Eid Day 3+ | 10:00–11:00 | 20:00–21:00 | Normal |
| Friday | 10:00–11:00 | 14:00–21:30 | 11:30–13:30 (Jumu'ah) |

### Ramadan Message Adjustments

- Reduce to 1 marketing message/week per merchant
- Add Ramadan greeting header: "رمضان مبارك — نتمنى لك وقتاً مباركاً"
- Adjust CTA tone: less urgent, more warm ("نسعد بخدمتك" vs "اشتري الآن")
- Eid countdown campaigns: "استعد لمبيعات العيد مع [التطبيق]"

### Cultural Notes

- Always address as "التاجر [الاسم]" or "أخي [الاسم]" — respectful, not transactional
- Use "إن شاء الله" naturally in timing references ("سنتواصل معك إن شاء الله خلال...")
- National Day (Sep 23): patriotic template variant with Saudi green theme
- White Friday (November): high-urgency campaigns acceptable — merchants expect it
- Avoid: excessive emojis (max 2 per message), Western idioms that don't translate

---

## Collaboration Map

### Receives From

| Agent | What It Receives |
|---|---|
| Agent 01 (Acquisition) | Lead nurture WhatsApp sequences (opted-in leads) |
| Agent 02 (Positioning) | Brand message guidelines for templates |
| Agent 03 (Onboarding) | Install welcome + onboarding nudge requests |
| Agent 04 (Cross-sell) | Cross-sell recommendation messages |
| Agent 05 (Upsell) | Upsell offer messages with pricing |
| Agent 06 (Dunning) | Payment failure utility messages |
| Agent 07 (Win-back) | Win-back campaign messages |
| Agent 08 (Retention) | Retention / loyalty messages |
| Agent 09 (Churn Prevention) | Pre-churn intervention messages |
| Agent 11 (Review) | Review request via WhatsApp Flow |
| Agent 12 (Referral) | Referral reward notifications |
| Agent 15 (Content) | Weekly digest / newsletter messages |
| Agent 19 (Segmentation) | Merchant segment for message personalization |
| Agent 20 (Offer Optimization) | Winning offer variants for A/B active tests |

### Sends To

| Agent | What It Sends |
|---|---|
| Agent 22 (Analytics) | Delivery rate, read rate, response rate, conversion rate per message type |
| All agents | Opt-out events (global suppression, immediate) |
| CRM / human support team | Escalated conversations requiring human response |
