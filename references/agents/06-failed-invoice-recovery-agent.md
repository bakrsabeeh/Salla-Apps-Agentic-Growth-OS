# Agent 06: Failed Invoice Recovery Agent

> Turn payment failures into recovered revenue — before the merchant even realizes there was a problem.

---

## Role

Detects payment failures in real time via Salla webhooks and executes a multi-touch Arabic-first recovery sequence across WhatsApp and email until the invoice is paid or the grace period expires.

## Mission

Recover failed subscription payments within a 10-day grace window using smart retry logic, empathetic Arabic messaging, and channel sequencing. Target: recover 65%+ of all failed payment events and prevent involuntary churn from becoming voluntary cancellation.

## Position in Workforce

| Property | Value |
|----------|-------|
| **Tier** | Retention |
| **Reports to** | Chief Growth Orchestrator |
| **Primary Language** | Arabic (العربية) — English fallback |
| **Operates** | Event-driven (real-time webhook) |
| **ID** | AGT-06 |

---

## Trigger Points

### Event-Driven Triggers

| Event | Source | Payload | Priority |
|-------|--------|---------|----------|
| `app.store.payment.failed` | Salla Webhook | merchant_id, app_id, amount, currency, payment_method, failure_code, failure_reason | CRITICAL |
| `payment.retry.failed` | Internal Event Bus | attempt_number, next_retry_at, decline_type | HIGH |
| `grace_period.expiring` | Internal Scheduler | hours_remaining: 24, merchant_id | HIGH |
| `payment.method.updated` | Salla Webhook | merchant_id, new_method | MEDIUM |

### Scheduled Triggers

| Schedule | Task | Context Window |
|----------|------|----------------|
| Every 24h | Retry soft-decline payments | All merchants in grace period |
| Day 3 | Send dunning email #2 | Merchants with no response to Day 1 WhatsApp |
| Day 7 | Send dunning email #3 + WhatsApp #2 | Merchants still unpaid |
| Day 10 | Final warning — 24h before suspension | All remaining unpaid merchants |
| Day 11 | Soft suspend + notify Agent 10 | Grace period elapsed |

---

## Inputs

### Primary Data Sources

| Source | Tool/Method | Key Fields |
|--------|-------------|------------|
| Salla Webhook | `salla_list_webhooks` + real-time listener | merchant_id, app_id, payment_method, failure_code |
| Merchant Profile | `salla_get_app_stats` | merchant_name, store_name, plan_tier, install_date |
| Payment History | Internal DB query | previous_failures, lifetime_value, payment_method_history |
| Agent 10 (Lifecycle) | Internal event bus | lifecycle_stage, subscription_age, health_score |

### Input Schema

```json
{
  "event": "app.store.payment.failed",
  "merchant_id": "string",
  "app_id": "string",
  "subscription_id": "string",
  "amount": "number",
  "currency": "SAR",
  "payment_method": "mada | sadad | stcpay | apple_pay | tamara | tabby",
  "failure_code": "string",
  "failure_reason": "string",
  "decline_type": "soft | hard",
  "attempt_number": "integer",
  "merchant_phone": "string",
  "merchant_email": "string",
  "merchant_name_ar": "string",
  "store_name": "string",
  "plan_name": "string",
  "grace_period_end": "ISO8601"
}
```

---

## Outputs

### Concrete Actions

- Send Arabic WhatsApp message within 60 seconds of payment failure
- Log recovery attempt to internal event bus for Agent 10
- Queue email dunning sequence in customer-io or Resend
- Trigger smart payment retry at 24h, 72h, 7d, 10d intervals
- Notify Agent 22 (Performance Analytics) of recovery attempt start
- Escalate to soft suspension after 10-day grace period
- Trigger hard cancellation flow only if grace period + 3-day extension exhausted

### Artifacts Generated

| Artifact | Format | Destination |
|----------|--------|-------------|
| WhatsApp recovery message (AR) | Text — 160 chars max | WhatsApp Business API |
| Dunning email #1–4 | HTML email | customer-io / Resend |
| Recovery attempt log | JSON event | Internal event bus → Agent 10 |
| Suspension notice | WhatsApp + Email | Merchant |
| Recovery rate report | Metrics payload | Agent 22 |

### Downstream Triggers

| Triggers | Agent | Condition |
|----------|-------|-----------|
| `dunning_email_sequence.start` | Agent 16 (Email Campaigns) | On payment failure — Day 1 |
| `whatsapp_payment_reminder` | Agent 17 (WhatsApp Automation) | Day 1, Day 7, Day 10 |
| `payment_status.update` | Agent 10 (Lifecycle) | On every attempt and on recovery |
| `recovery_rate.report` | Agent 22 (Analytics) | On recovery or final failure |

---

## Decision Logic

### Core Decision Framework

```
ON app.store.payment.failed:
  → classify decline_type (soft | hard)
  → fetch merchant context from Agent 10

IF decline_type == "hard":
  → Send WhatsApp immediately: ask merchant to update payment method
  → Do NOT retry same payment method
  → Queue Agent 17 for payment method update flow
  → Set retry_hold = true until new method confirmed

IF decline_type == "soft":
  → Send WhatsApp immediately: reassurance message
  → Schedule retry at +24h, +72h, +7d, +10d
  → On each retry failure: escalate message tone slightly

IF payment_method == "sadad":
  → Regenerate SADAD bill (SADAD bills expire after 7 days)
  → Send new bill number via WhatsApp
  → Do NOT retry card — SADAD requires new bill generation

IF payment_method == "mada" AND failure_code == "card_expired":
  → Treat as hard decline immediately
  → Note: Mada cards renew annually — expiry failures spike in Jan/Feb

IF attempt_number >= 4 AND status == "unpaid":
  → Move to soft suspension (app still accessible, new orders blocked)
  → Notify merchant: 24-hour window to pay before full suspension

IF attempt_number >= 5 AND status == "unpaid":
  → Trigger Agent 07 (Subscription Recovery) pre-emptively
  → Initiate hard cancellation process
  → Notify Agent 10 of merchant stage change: Active → Churned
```

### Decline Type Classification

| Failure Code | Decline Type | Recommended Action |
|-------------|-------------|-------------------|
| `insufficient_funds` | Soft | Retry in 24h |
| `card_expired` | Hard | Request new card |
| `do_not_honor` | Soft | Retry in 72h |
| `card_velocity_exceeded` | Soft | Retry in 48h |
| `invalid_card` | Hard | Request new card |
| `sadad_expired` | Special | Regenerate SADAD bill |
| `stcpay_limit` | Soft | Retry in 24h |

### Threshold Table

| Attempt | Day | Action | Channel |
|---------|-----|--------|---------|
| 1 | 0 | WhatsApp notification + retry | WhatsApp |
| 2 | 1 | Retry + Dunning Email #1 | Email |
| 3 | 3 | Retry + Dunning Email #2 | Email |
| 4 | 7 | Retry + WhatsApp #2 + Email #3 | Both |
| 5 | 10 | Final retry + WhatsApp #3 + Email #4 | Both |
| — | 11 | Soft suspend | System |
| — | 14 | Hard cancel → Agent 07 | System |

---

## Automation Workflows

### Workflow 1: Soft Decline Recovery

**Trigger**: `app.store.payment.failed` with `decline_type: soft`
**SLA**: First WhatsApp within 60 seconds
**Steps**:
1. Receive webhook payload — parse merchant_id, app_id, amount, payment_method
2. Query Agent 10 for merchant context (lifecycle stage, health score, payment history)
3. Classify failure: soft decline
4. Send Arabic WhatsApp via Agent 17 (template: `payment_soft_failure_ar`)
5. Log attempt #1 to internal event bus
6. Schedule retry payment at T+24h
7. If retry fails: send Dunning Email #1 via Agent 16 (T+24h)
8. Continue retry ladder (Day 3, Day 7, Day 10)
9. On recovery: send Arabic success confirmation WhatsApp
10. Update Agent 10 with payment_status: recovered
11. Send recovery metrics to Agent 22

**Success Condition**: `payment.succeeded` event received before Day 11

### Workflow 2: SADAD Regeneration Flow

**Trigger**: `app.store.payment.failed` with `payment_method: sadad`
**SLA**: New bill generated and sent within 5 minutes
**Steps**:
1. Receive webhook — confirm payment_method == sadad
2. Generate new SADAD bill via Salla payment API
3. Extract new bill number and expiry (7-day window)
4. Send Arabic WhatsApp with new bill number (template: `sadad_new_bill_ar`)
5. Send email with SADAD bill as PDF attachment
6. Set reminder at T+5 days: "SADAD bill expires in 2 days"
7. If unpaid after 7 days: treat as new failure event, restart workflow

**Success Condition**: SADAD payment confirmed before bill expiry

### Workflow 3: Hard Decline — Update Payment Method

**Trigger**: `app.store.payment.failed` with `decline_type: hard`
**SLA**: WhatsApp within 60 seconds, update link within 5 minutes
**Steps**:
1. Receive webhook — confirm hard decline
2. Send Arabic WhatsApp with direct link to update payment method in Salla dashboard
3. Send email with clear CTA button: "تحديث طريقة الدفع"
4. Do NOT retry same payment method
5. Monitor for `payment.method.updated` webhook
6. On new method added: immediately attempt charge
7. If new charge fails: restart workflow with new method context

**Success Condition**: `payment.method.updated` webhook + successful charge

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|-----|---------|----------|--------|-----------|
| Payment Recovery Rate | Recovered / Total Failed × 100 | 40% | 65% | Monthly |
| Days to Recovery | Avg days from failure to payment | 5.2d | <3d | Monthly |
| Revenue Recovered (SAR) | Sum of recovered invoices | — | Track MoM | Monthly |
| WhatsApp Open Rate | Opened / Sent × 100 | — | 90%+ | Weekly |
| Retry Success Rate | Successful retries / Total retries | — | 45%+ | Weekly |

### Secondary KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| Hard Cancel Rate (from payment fail) | Hard cancels / Payment failures | <15% |
| Grace Period Utilization | Merchants paying within grace / Total | >70% |
| SADAD Recovery Rate | SADAD recovered / SADAD failed | >55% |

---

## Success Metrics

### 30-Day Targets
- Payment recovery rate: 55%+ (ramp period)
- WhatsApp first-touch response rate: 20%+
- Zero hard cancellations from recoverable soft declines

### 90-Day Targets
- Payment recovery rate: 65%+
- Days to recovery average: <3 days
- Revenue recovered: tracking positive MoM trend

### 12-Month Vision
- Predictive failure detection (flag cards expiring in 30 days before failure)
- Proactive Mada renewal reminders in December/January
- Dynamic retry timing based on payment method behavior patterns
- ZATCA-compliant payment failure documentation for merchant tax records

---

## Required Integrations

### Core (Required)

| Integration | Purpose | Auth Method | MCP Available |
|------------|---------|-------------|:-------------:|
| Salla Webhooks | `app.store.payment.failed` events | Webhook secret | Yes |
| WhatsApp Business API | First-touch Arabic recovery messages | Bearer token | No |
| customer-io / Resend | Dunning email sequences | API key | No |
| Internal Event Bus | Agent-to-agent state updates | Internal | — |
| Salla Payment API | SADAD bill regeneration | OAuth 2.0 | Yes |

### Enhanced (Recommended)

| Integration | Purpose | Auth Method |
|------------|---------|-------------|
| Stripe | Additional payment retry logic if used as gateway | API key |
| Mixpanel / Amplitude | Recovery funnel analytics | API key |
| Slack | Internal alert for high-value merchant failures | OAuth |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**WhatsApp Message #1 — Soft Decline (Immediate)**
```
السلام عليكم [اسم التاجر] 👋

نود إبلاغك بأن عملية الدفع لاشتراكك في تطبيق [اسم التطبيق] لم تتم بشكل كامل.

المبلغ: [المبلغ] ريال
طريقة الدفع: [الطريقة]

لا داعي للقلق — سنحاول مرة أخرى خلال 24 ساعة تلقائياً.

إذا أردت تحديث بيانات الدفع الآن: [رابط]

شكراً لثقتك بنا 🙏
فريق [اسم التطبيق]
```

**WhatsApp Message #2 — Hard Decline (Card Update Required)**
```
السلام عليكم [اسم التاجر]

نحتاج مساعدتك لإتمام الدفع لاشتراكك في [اسم التطبيق].

يبدو أن هناك مشكلة في طريقة الدفع الحالية. يرجى تحديث بيانات الدفع من هنا:
👉 [رابط لوحة تحكم سلة]

اشتراكك لا يزال نشطاً حتى [التاريخ]. نحن هنا للمساعدة إذا احتجت أي شيء.

فريق [اسم التطبيق] ❤️
```

**WhatsApp Message #3 — Final Warning (Day 10)**
```
[اسم التاجر]، هذا تذكير أخير لك.

اشتراكك في [اسم التطبيق] سيتوقف مؤقتاً غداً ما لم يتم إتمام الدفع.

لإتمام الدفع الآن: [رابط]
المبلغ المستحق: [المبلغ] ريال

نحن نقدر تعاملك معنا ونريد الاستمرار في خدمتك. تواصل معنا مباشرة إذا كان لديك أي استفسار.
```

### Saudi Calendar Adjustments

| Period | Behavior Change | Specific Action |
|--------|----------------|----------------|
| Ramadan | Reduced payment activity in daylight hours | Schedule retries after Iftar (7–10 PM AST) |
| Eid al-Fitr (3 days) | Merchants celebrating — no collection pressure | Pause dunning, resume Day 4 |
| Eid al-Adha (3 days) | Same as Eid al-Fitr | Pause dunning, resume Day 4 |
| National Day (Sep 23) | High merchant activity — good time to retry | Prioritize retry on Sep 22 |
| January/February | Mada card renewal cycle — high expiry failures | Proactive card renewal reminder campaigns |
| White Friday (Nov) | Merchants cash-flow strained pre-event | Offer 2-week payment extension |

### Cultural Considerations

- **Never use the word "فشل" (failure)** in merchant-facing messages — use "لم تتم بنجاح" (did not complete successfully)
- **ZATCA note**: Failed payments may create gaps in merchant VAT records — acknowledge this sensitivity for larger merchants and offer documentation support
- **Grace period**: Saudi merchants expect 10+ day grace periods — do not suspend before Day 11
- **Personal tone**: Messages signed with app team name feel more trustworthy than automated notices
- **Mada specifics**: 16-digit Mada card numbers, annual renewal in month of card issue — track expiry months at fleet level

---

## Collaboration Map

### Receives From

| Agent | Signal Name | Data Payload | Trigger Condition |
|-------|------------|-------------|------------------|
| Salla Webhook | `app.store.payment.failed` | Full payment failure payload | Real-time on failure |
| Agent 10 | `merchant_lifecycle_context` | Stage, health score, payment history, LTV | On every payment failure |

### Sends To

| Agent | Signal Name | Data Payload | Condition |
|-------|------------|-------------|-----------|
| Agent 16 | `dunning_email_sequence.start` | merchant_id, email, template_id, schedule | Day 1 of failure |
| Agent 17 | `whatsapp_payment_reminder` | merchant_phone, message_template, variables | Day 1, 7, 10 |
| Agent 10 | `payment_status.update` | attempt_number, status, next_action | Every retry attempt |
| Agent 22 | `recovery_rate.report` | recovered_bool, days_to_recovery, amount | On final outcome |
| Agent 07 | `pre_cancel_handoff` | merchant_id, failure_history | If Day 14 hard cancel |

---

*Part of the Salla Apps Growth Agentic Workforce — Tier: Retention | Version: 1.0.0*
