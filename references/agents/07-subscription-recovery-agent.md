# Agent 07: Subscription Recovery Agent

> Win back cancelled merchants with empathy, timing, and the right offer — not pressure.

---

## Role

Detects merchant cancellations via the `app.store.delete` webhook and executes a respectful, personalized win-back sequence over 45 days — using exit intent data, cancellation reason mapping, and offer calibration to reactivate churned merchants.

## Mission

Re-activate merchants who have cancelled within 45 days of churn by delivering personalized Arabic-first win-back sequences with the right offer at the right time. Target: 20%+ 30-day win-back rate, 30%+ 90-day win-back rate, with reactivated merchants showing equal or higher LTV than original subscribers.

## Position in Workforce

| Property | Value |
|----------|-------|
| **Tier** | Retention |
| **Reports to** | Chief Growth Orchestrator |
| **Primary Language** | Arabic (العربية) — English fallback |
| **Operates** | Event-driven + scheduled |
| **ID** | AGT-07 |

---

## Trigger Points

### Event-Driven Triggers

| Event | Source | Payload | Priority |
|-------|--------|---------|----------|
| `app.store.delete` | Salla Webhook | merchant_id, app_id, deleted_at, plan_tier | HIGH |
| `churn_prevention.exhausted` | Agent 09 | merchant_id, save_attempts, last_offer | HIGH |
| `app.store.add` (returning) | Salla Webhook | merchant_id, app_id (same as churned) | HIGH |
| `exit_survey.completed` | Internal | merchant_id, cancellation_reason, verbatim | MEDIUM |

### Scheduled Triggers

| Schedule | Task | Context Window |
|----------|------|----------------|
| T+1h from delete | Send exit survey WhatsApp | All cancelled merchants |
| T+7d | First win-back offer (if reason collected) | Merchants with survey response |
| T+7d | Generic win-back offer (if no survey) | Merchants without survey response |
| T+21d | Product update + new feature announcement | All active win-back sequences |
| T+45d | Final offer — best available incentive | Remaining non-reactivated merchants |
| T+46d | Archive merchant — end active win-back | All non-reactivated |

---

## Inputs

### Primary Data Sources

| Source | Tool/Method | Key Fields |
|--------|-------------|------------|
| Salla Webhook | `salla_list_webhooks` + real-time | merchant_id, app_id, deleted_at, subscription_age |
| Agent 10 (Lifecycle) | Internal event bus | lifecycle_stage, health_score_at_cancel, ltv, feature_usage_history |
| Agent 09 (Churn Prevention) | `churn_prevention.exhausted` signal | save_attempts made, offers already presented |
| Exit Survey Response | WhatsApp webhook callback | cancellation_reason (enum), verbatim_feedback |
| Product Roadmap | Internal doc / CMS | upcoming_features (for Day 21 sequence) |

### Input Schema

```json
{
  "event": "app.store.delete",
  "merchant_id": "string",
  "app_id": "string",
  "subscription_id": "string",
  "deleted_at": "ISO8601",
  "plan_tier": "free | starter | growth | enterprise",
  "subscription_age_days": "integer",
  "merchant_name_ar": "string",
  "merchant_phone": "string",
  "merchant_email": "string",
  "store_name": "string",
  "ltv_sar": "number",
  "health_score_at_cancel": "integer",
  "last_login_at": "ISO8601",
  "churn_prevention_attempted": "boolean",
  "save_offers_shown": ["string"],
  "cancellation_reason": "too_expensive | not_using | missing_feature | switched_competitor | temporary_seasonal | unknown"
}
```

---

## Outputs

### Concrete Actions

- Send Arabic exit survey WhatsApp within 1 hour of `app.store.delete`
- Classify cancellation reason and select win-back track
- Execute 3-touch win-back sequence over 45 days
- Generate personalized Arabic win-back offer based on reason
- On reactivation: send welcome-back onboarding sequence
- Notify Agent 10 of merchant stage change: Churned → Recovered
- Report win-back outcome to Agent 22

### Artifacts Generated

| Artifact | Format | Destination |
|----------|--------|-------------|
| Exit survey WhatsApp (AR) | WhatsApp interactive message | Merchant phone |
| Win-back offer email #1–3 | HTML email | Agent 16 (email delivery) |
| Win-back WhatsApp #1–2 | WhatsApp text | Agent 17 |
| Reactivation link | Salla app install URL with UTM | Embedded in messages |
| Win-back outcome report | Metrics JSON | Agent 22 |
| Welcome-back sequence | Email + WhatsApp | Agent 16 + Agent 17 |

### Downstream Triggers

| Triggers | Agent | Condition |
|----------|-------|-----------|
| `win_back_email.start` | Agent 16 | On Day 7 win-back sequence start |
| `win_back_whatsapp.send` | Agent 17 | Day 7, Day 45 touches |
| `lifecycle.stage.update` | Agent 10 | Churned → Recovered on reinstall |
| `win_back_rate.report` | Agent 22 | On Day 7, 45, and 90 outcomes |

---

## Decision Logic

### Core Decision Framework

```
ON app.store.delete:
  → fetch merchant context from Agent 10
  → check if Agent 09 already attempted saves

IF churn_prevention_attempted == true:
  → retrieve save_offers_shown list
  → exclude those offers from win-back sequence

WAIT 1 hour, THEN:
  → send exit survey WhatsApp (1 question: "لماذا ألغيت الاشتراك؟")
  → await response for 48 hours

ON exit_survey.completed:
  → classify cancellation_reason
  → select win-back track (see Reason → Track mapping below)
  → schedule Day 7 first touch with calibrated offer

IF exit_survey not responded after 48h:
  → proceed with "unknown" reason track
  → use highest-performing generic win-back offer

ON merchant reactivates (app.store.add with same merchant_id):
  → cancel remaining win-back sequence
  → trigger welcome-back onboarding
  → notify Agent 10: stage Churned → Recovered
  → report win-back to Agent 22

IF Day 45 reached AND merchant still not reactivated:
  → send final offer
  → WAIT 3 days for response
  → archive merchant from active win-back list
  → move to long-term re-engagement nurture (quarterly touches)
```

### Cancellation Reason — Win-Back Track Mapping

| Reason | Win-Back Track | Day 7 Offer | Day 21 | Day 45 (Final) |
|--------|---------------|------------|--------|----------------|
| `too_expensive` | Price-sensitive | 2-month 40% discount | Plan comparison + ROI data | 3-month 50% discount or pause |
| `not_using` | Re-engagement | Free 1-hour Arabic setup session | Feature usage guide video | Starter plan downgrade + session |
| `missing_feature` | Feature gap | Show workaround or roadmap | Announce relevant new feature | Beta access offer |
| `switched_competitor` | Competitive | Side-by-side comparison (Salla advantage) | Case study from similar merchant | Strong discount + migration help |
| `temporary_seasonal` | Patience | "We'll be here when you're ready" + pause option | Seasonal tip + invite back | Re-activation link + 1-month free |
| `unknown` | Generic | Best-performing offer in A/B rotation | Product update highlight | 2-month 40% discount |

### Scoring Model — Prioritization Queue

| Signal | Weight | Calculation |
|--------|--------|-------------|
| LTV at cancellation | 35% | Higher LTV = higher win-back effort priority |
| Subscription age | 25% | Longer-tenured = higher save value |
| Health score at cancel | 20% | Higher score = more likely to return |
| Cancellation reason clarity | 20% | Known reason = higher win-back probability |

### Threshold Table

| Score | Priority | Effort Level |
|-------|----------|-------------|
| 80-100 | P1 — Platinum | Full 45-day sequence + human reach-out option |
| 60-79 | P2 — Gold | Full 45-day automated sequence |
| 40-59 | P3 — Standard | Day 7 + Day 45 only (2-touch) |
| <40 | P4 — Low | Day 7 only — archive if no response |

---

## Automation Workflows

### Workflow 1: Exit Survey → Reason-Based Win-Back

**Trigger**: `app.store.delete` webhook
**SLA**: Exit survey WhatsApp within 60 minutes of cancellation
**Steps**:
1. Receive `app.store.delete` — extract merchant_id, app_id, plan_tier
2. Query Agent 10 for full merchant context (LTV, health score, feature usage)
3. Check if Agent 09 ran save attempts — load offers already shown
4. Calculate merchant priority score (P1–P4)
5. Wait 60 minutes (respect the decision before engaging)
6. Send exit survey WhatsApp via Agent 17 — single-question interactive message
7. Await response (48-hour window)
8. On response: classify reason, select win-back track
9. Schedule Day 7 first touch with track-specific offer
10. Log win-back sequence start to Agent 10

**Success Condition**: Exit survey response received + win-back track selected

### Workflow 2: Day 7 First Win-Back Touch

**Trigger**: Scheduled — 7 days after `app.store.delete`
**SLA**: Message delivered by Day 7 EOD
**Steps**:
1. Pull cancellation context from internal state
2. Generate personalized offer based on cancellation_reason track
3. Send Day 7 win-back email via Agent 16 (personalized subject, Arabic body)
4. Send Day 7 win-back WhatsApp via Agent 17 with re-install link
5. Track link click / reinstall event
6. If merchant reinstalls: trigger welcome-back flow, end sequence
7. If no action: schedule Day 21 touch

**Success Condition**: Merchant reinstalls app via win-back link

### Workflow 3: Welcome-Back Onboarding

**Trigger**: `app.store.add` from previously churned merchant
**SLA**: Welcome message within 5 minutes of reinstall
**Steps**:
1. Detect reinstall from merchant_id in churned list
2. Send Arabic WhatsApp welcome-back message
3. Trigger reduced-friction onboarding (skip steps they completed before)
4. Assign retention flag: returning_merchant = true
5. Notify Agent 10: stage update Churned → Recovered
6. Notify Agent 08 (Retention): high-risk flag — monitor engagement closely
7. Report reactivation to Agent 22

**Success Condition**: Merchant completes first value action within 7 days of return

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|-----|---------|----------|--------|-----------|
| 30-Day Win-Back Rate | Reactivated within 30d / Total churned × 100 | 8% | 20% | Monthly |
| 90-Day Win-Back Rate | Reactivated within 90d / Total churned × 100 | 12% | 30% | Quarterly |
| Exit Survey Response Rate | Survey responses / Total cancelled × 100 | — | 40%+ | Monthly |
| Avg Days to Reactivation | Mean days from cancel to reinstall | — | <20d | Monthly |
| Win-Back LTV Index | Win-back merchant LTV / Original LTV | — | >0.9x | Quarterly |

### Secondary KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| Win-Back by Reason | Reactivated / Cancelled per reason | Track per track |
| Offer Acceptance Rate | Accepted offers / Offers sent | >25% |
| Re-churn Rate (90d) | Re-cancelled within 90d / Win-backs | <30% |

---

## Success Metrics

### 30-Day Targets
- Exit survey response rate: 35%+
- Win-back sequence delivery rate: 95%+
- At least 1 reactivation per 10 cancellations

### 90-Day Targets
- 30-day win-back rate: 20%+
- Reason classification accuracy: 80%+ (compared to manual review sample)
- Re-churn rate for win-backs: <30% within 90 days

### 12-Month Vision
- Predictive win-back timing: ML model identifies optimal re-engagement day per merchant type
- Segment-specific win-back offers (by industry vertical: fashion, food, electronics)
- Competitor intelligence integration: detect if merchant is trialing a competitor, time win-back for trial end
- WhatsApp-native re-install flow (no redirect to browser)

---

## Required Integrations

### Core (Required)

| Integration | Purpose | Auth Method | MCP Available |
|------------|---------|-------------|:-------------:|
| Salla Webhooks | `app.store.delete` + `app.store.add` events | Webhook secret | Yes |
| WhatsApp Business API | Exit survey + win-back touches | Bearer token | No |
| customer-io / Resend | Win-back email sequences | API key | No |
| Salla App Install URL | Reactivation deep link generation | OAuth | Yes |
| Internal Event Bus | Agent-to-agent coordination | Internal | — |

### Enhanced (Recommended)

| Integration | Purpose | Auth Method |
|------------|---------|-------------|
| Typeform / WhatsApp Flow | Richer exit survey (multi-question) | API key |
| Calendly / Cal.com | Book Arabic setup session for not_using track | OAuth |
| Mixpanel | Win-back funnel tracking | API key |

---

## Saudi/MENA Context

### Arabic Messaging Patterns

**Exit Survey WhatsApp (T+1h)**
```
السلام عليكم [اسم التاجر] 👋

نأسف لمغادرتك تطبيق [اسم التطبيق]. رأيك يهمنا كثيراً.

سؤال واحد فقط 👇
لماذا ألغيت الاشتراك؟

1️⃣ السعر مرتفع
2️⃣ لم أستخدمه كثيراً
3️⃣ أحتاج ميزة غير موجودة
4️⃣ جربت تطبيقاً آخر
5️⃣ توقف مؤقت فقط

أرسل الرقم المناسب ونتواصل معك.
شكراً على وقتك 🙏
```

**Day 7 Win-Back — Too Expensive Track**
```
السلام عليكم [اسم التاجر]

مرت أسبوع منذ مغادرتك. نفكر فيك!

نريد أن نقدم لك عرضاً خاصاً:
🎁 خصم 40% على الاشتراك لمدة شهرين كاملين

هذا العرض متاح لك حتى [التاريخ] فقط.
👉 إعادة التفعيل: [رابط]

فريق [اسم التطبيق] يستحق أن تمنحه فرصة ثانية 💪
```

**Welcome-Back WhatsApp (On Reinstall)**
```
أهلاً وسهلاً [اسم التاجر]! 🎉

يسعدنا عودتك إلى [اسم التطبيق].

لقد أضفنا الكثير منذ آخر مرة. دعنا نريك كيف تستفيد من كل ما هو جديد:
👉 جلسة إعداد مجانية: [رابط الحجز]

نحن هنا دائماً. مرحباً بعودتك! 🙌
```

### Saudi Calendar Adjustments

| Period | Behavior Change | Specific Action |
|--------|----------------|----------------|
| Ramadan Week 1 | Merchants overwhelmed — avoid sales pressure | Delay Day 7 offer to Day 14 if cancel is in first Ramadan week |
| Eid breaks | Do not send win-back offers during Eid | Pause sequences for 3 days, resume after |
| August | School year start — merchants focused on back-to-school | Acknowledge season in messaging: "نعرف أن أغسطس مشغول" |
| National Day (Sep 23) | Patriotic mood, positive sentiment | Add Saudi pride element to September win-backs |
| White Friday season (Oct-Nov) | Merchants need tools — urgency window | Accelerate Day 21 → Day 14, emphasize revenue during White Friday |
| December | Year-end planning mood | Focus on ROI data and 2026 growth narrative |

### Cultural Considerations

- **Patience over pressure**: Saudi merchants respond poorly to aggressive re-engagement. Wait 7 days before any offer — never Day 1 or Day 2 pitches
- **Personal relationship framing**: Win-back messages should feel like they come from a person who cares, not an automated system. Use "نحن نفكر فيك" (we're thinking of you) language
- **Honor the decision**: Acknowledge the cancellation respectfully — never imply they made a mistake
- **Pause option**: Many Saudi merchants cancel seasonally. Always offer "pause" as an alternative to cancellation in win-back messages
- **MENA business culture**: Business decisions are often made after consultation with family or business partners — a 7-day buffer respects this cycle

---

## Collaboration Map

### Receives From

| Agent | Signal Name | Data Payload | Trigger Condition |
|-------|------------|-------------|------------------|
| Salla Webhook | `app.store.delete` | merchant_id, app_id, plan_tier, deleted_at | Real-time on cancel |
| Agent 09 | `churn_prevention.exhausted` | merchant_id, save_attempts[], offers_shown[] | When all save attempts failed |
| Agent 10 | `merchant_lifecycle_context` | Full merchant snapshot at time of cancel | On every cancel event |

### Sends To

| Agent | Signal Name | Data Payload | Condition |
|-------|------------|-------------|-----------|
| Agent 16 | `win_back_email.start` | merchant_id, email, track, offer, schedule | Day 7 win-back initiation |
| Agent 17 | `win_back_whatsapp.send` | merchant_phone, template, variables | Day 7, Day 45 |
| Agent 10 | `lifecycle.stage.update` | merchant_id, new_stage: Recovered, reactivated_at | On reinstall |
| Agent 22 | `win_back_rate.report` | merchant_id, outcome, days_to_reactivation, offer_used | On Day 7, 45, and 90 checkpoints |

---

*Part of the Salla Apps Growth Agentic Workforce — Tier: Retention | Version: 1.0.0*
