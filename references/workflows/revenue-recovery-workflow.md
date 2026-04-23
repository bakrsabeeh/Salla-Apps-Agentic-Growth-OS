# Revenue Recovery Playbook — Failed Invoices and Subscription Win-Backs

---

## Overview

Revenue recovery operates on two tracks:

**Track 1 — Invoice Recovery (Agent 06)**: A merchant's payment fails. The subscription is at risk. If not recovered within the grace period, the merchant loses access and is likely to churn permanently. Every SAR of failed invoice recovered is pure margin — no CAC required.

**Track 2 — Win-Back (Agent 07)**: A merchant has already cancelled. They are gone. Win-back campaigns re-engage them with a compelling reason to return. Typically 10-20% of churned merchants can be re-activated with the right timing and offer.

**Revenue at stake**: For a 300-merchant base at SAR 150 ARPU, a 5% failed invoice rate = SAR 2,250 MRR at risk monthly. A 75% recovery rate = SAR 1,687 MRR saved. Compounded over 12 months, this is SAR 20,000+ in recovered revenue.

---

## Track 1: Failed Invoice Recovery (Agent 06)

### Agent Coordination

```
Salla Webhook → app.store.payment.failed event
    ↓ (< 30 seconds)
Agent 22 (Performance Analytics)
    ↓ logs payment failure, updates health score (payment component → 0)
Agent 06 (Revenue Recovery)
    ↓ primary orchestrator of dunning sequence
Agent 17 (WhatsApp)
    ↓ delivers dunning messages (primary channel)
Agent 16 (Email)
    ↓ delivers dunning emails (secondary channel)
Agent 10 (Lifecycle)
    ↓ updates merchant status to PAYMENT_AT_RISK, then SUSPENDED if not recovered
Agent 22
    ↓ receives all recovery events, updates payment recovery rate metric
```

### Payment Failure Event Schema

```json
{
  "event": "app.store.payment.failed",
  "merchant_id": "string",
  "merchant_name": "string",
  "subscription_plan": "string",
  "amount_sar": "number",
  "payment_method": "mada | sadad | stcpay | visa | mastercard | tamara | tabby",
  "failure_reason": "insufficient_funds | card_expired | bank_decline | 3ds_failed | timeout",
  "attempt_number": "number",
  "next_retry_scheduled": "ISO8601 | null",
  "grace_period_ends": "ISO8601"
}
```

### Dunning Sequence (14-Day Grace Period)

**Philosophy**: The tone must shift gradually — starting warm and helpful, only becoming urgent near the deadline. Saudi merchants respond very poorly to aggressive or threatening dunning messages. Every message should feel like it is trying to help them keep their account, not pressure them to pay.

```
Day 0 (Hour 0): Payment fails
  Agent 22: logs event, health_score payment_component → 0
  Agent 06: queues Day 0 WhatsApp message for immediate delivery
  Agent 10: merchant_status → PAYMENT_AT_RISK

Day 0 (Hour 1): WhatsApp Message 1 — Informational
  Tone: Helpful and low-pressure
  Message: Notification that payment did not go through + easy update link

Day 2: WhatsApp Message 2 — Gentle Reminder
  Tone: Friendly reminder, still no pressure
  Include: Alternative payment methods listed

Day 4: Email — Account Update Reminder
  Tone: Clear but professional
  Include: Direct link to payment portal, support contact

Day 7: WhatsApp Message 3 — Urgency Building
  Tone: Honest about upcoming service impact
  Message: "7 days remain before service is paused"

Day 10: WhatsApp Message 4 — Final Warning
  Tone: Clear, empathetic, direct
  Message: "4 days before account pauses — we want to help you avoid that"

Day 12: Email + WhatsApp — Last Chance
  Tone: Direct, last opportunity framing
  Offer: Payment plan option if applicable

Day 14: Grace period ends
  IF payment still failed:
    → Suspend merchant access
    → Agent 10: merchant_status → SUSPENDED
    → Agent 22: log as involuntary churn
    → Agent 07: begin win-back sequence (delayed 3 days post-suspension)
  IF payment recovered at any point:
    → Agent 10: merchant_status → ACTIVE
    → Agent 22: log as recovered, update payment_recovery_rate
    → Send celebration / relief message: "Payment confirmed — your account is fully active ✅"
```

### Arabic Dunning Message Templates

**Day 0 — Informational (WhatsApp)**:

```
مرحبًا [اسم التاجر]،

نودّ إعلامك بأن دفعة اشتراكك لـ [اسم التطبيق] بمبلغ [X] ريال لم تتم بنجاح.

لا قلق — لديك وقت لتحديث طريقة الدفع.
يمكنك تحديثها مباشرة من هنا: [رابط]

هل تحتاج مساعدة؟ رسالة واحدة وأحلّها معك 🙏
```

**Day 2 — Gentle Reminder (WhatsApp)**:

```
مرحبًا [اسم التاجر]،

تذكير بسيط — دفعة اشتراكك لا تزال معلّقة.

طرق الدفع المتاحة:
💳 مدى
📱 STC Pay
🏦 SADAD
💳 فيزا / ماستركارد

تحديث بسيط وحساباتك مستمرة بلا انقطاع:
👉 [رابط بوابة الدفع]
```

**Day 7 — Urgency Building (WhatsApp)**:

```
[اسم التاجر]،

تبقّى 7 أيام لتجديد اشتراكك في [اسم التطبيق].

بعد ذلك سيتوقف الوصول مؤقتًا حتى يتم تحديث الدفعة.

ما نبغى يحصل ذلك — إليك الرابط المباشر:
👉 [رابط]

أو هل في مشكلة خاصة نقدر نساعد فيها؟ تواصل معنا الآن.
```

**Day 10 — Final Warning (WhatsApp)**:

```
[اسم التاجر]،

4 أيام فقط قبل توقف الخدمة مؤقتًا.

نعرف قد تكون هناك ظروف — إذا أردت نناقش خيار تقسيط أو تأجيل، نحن منفتحون.

أرسل "مساعدة" الآن وأتواصل معك خلال ساعة.

أو جدّد مباشرة: 👉 [رابط]
```

**Day 12 — Last Chance (WhatsApp)**:

```
[اسم التاجر]،

غدًا بعد غد ينتهي وقت التجديد.

إذا انقطع الوصول، ستفقد [وصف موجز للخسارة — مثلاً: بيانات تقاريرك، تكاملاتك الجارية].

هذا آخر تذكير منا — نتمنى الاستمرار معك.

رابط التجديد: 👉 [رابط]
```

---

### Smart Retry Logic for Saudi Payment Methods

Different Saudi payment methods have different failure patterns and optimal retry strategies:

| Payment Method | Common Failure Reason | Retry Strategy |
|---|---|---|
| Mada (Saudi debit) | Insufficient funds | Retry Day 1, Day 3, Day 5 (end of month — payday) |
| SADAD (bill payment) | Merchant forgot to pay | Send SADAD bill number; high conversion when reminded |
| STC Pay | 3DS timeout | Retry once after 4 hours; different timing |
| Visa/Mastercard | Card expired, bank decline | Request card update; do not auto-retry expired cards |
| Tamara (BNPL) | Credit limit | Offer alternative payment method immediately |
| Tabby (BNPL) | Credit limit | Offer alternative payment method immediately |

**Mada-Specific Note**: Saudi government employees receive salaries on the 1st-5th of the Hijri month. Timing a final retry around this window significantly improves recovery for Mada-based payments.

**SADAD Note**: SADAD allows merchants to pay at any bank or ATM. If a merchant has not updated payment details after Day 4, offer them their SADAD bill reference number via WhatsApp — many merchants prefer paying this way and simply did not realize it was an option.

---

### Recovery Rate Benchmarks

| Recovery Stage | Target Recovery % | Industry Benchmark |
|---|---|---|
| Recovered before Day 3 | 45-55% | 40-50% |
| Recovered Day 3-7 | 20-25% | 15-25% |
| Recovered Day 7-14 | 10-15% | 5-15% |
| Not recovered (involuntary churn) | < 20% | 20-30% |
| **Total Recovery Target** | **> 75%** | 60-75% |

---

## Track 2: Subscription Win-Back (Agent 07)

### When Win-Back Begins

Win-back activates 3 days after a merchant's account is suspended or subscription is formally cancelled. The 3-day buffer allows the merchant to reconsider independently (some will resubscribe without any campaign).

### Agent Coordination

```
Agent 10: merchant_status → CHURNED (confirmed)
    ↓ (3-day delay)
Agent 07 (Win-Back) → begins win-back sequence
Agent 16 (Email) → delivers win-back emails
Agent 17 (WhatsApp) → delivers win-back WhatsApp messages
Agent 22 → logs all win-back events, tracks re-activation rate
Agent 19 → provides churn segment classification for offer personalization
```

### Exit Survey (Day 0 of Cancellation)

Before win-back campaigns begin, Agent 07 sends an exit survey. The primary purpose is to understand WHY they churned — this data feeds back into the product and into personalizing the win-back offer.

**Arabic Exit Survey Message**:

```
[اسم التاجر]،

نأسف لرؤيتك تغادر [اسم التطبيق].

سؤال واحد فقط — سيساعدنا كثيرًا:
ما السبب الرئيسي لإلغاء اشتراكك؟

1️⃣ السعر مرتفع
2️⃣ لم أجد القيمة التي توقعتها
3️⃣ وجدت بديلًا أفضل
4️⃣ لم أكن بحاجة للخدمة بعد الآن
5️⃣ مشكلة تقنية
6️⃣ سبب آخر

رسالة واحدة برقم الإجابة ونفهم أحسن 🙏
```

### Win-Back Sequence (45 Days)

**Segmented by churn reason** (from exit survey + Agent 19 classification):

```
Day 3 (post-cancellation): Exit survey sent

Day 14: Win-Back Message 1
  Segment: "Price" churners → offer price reduction
  Segment: "No value" churners → share new feature or case study
  Segment: "Found alternative" churners → highlight 1 differentiator they may have missed
  Segment: "No longer needed" churners → time-based seasonal re-engagement

Day 21: Win-Back Message 2
  All segments: low-pressure "we've improved" message
  Include: list of updates since they left (shows momentum)

Day 30: Win-Back Offer
  Personalized offer: 30-50% discount for 3 months
  OR: Free 14-day re-trial (no credit card)
  Offer expires in 7 days

Day 37: Offer Expiry Reminder
  Brief: "Your win-back offer expires in 3 days"

Day 45: Final message
  Tone: Sincere goodbye + leave door open
  "If things change, we'll be here. Your data is preserved for [X] days."

Day 45+: Move to dormant list
  Revisit in 90 days with seasonal campaign
```

### Arabic Win-Back Templates

**Day 14 — "Price" Segment**:

```
مرحبًا [اسم التاجر]،

علمنا إن السعر كان عاملًا في قرارك.

نريد إيجاد حل يناسبك — هل سيكون اشتراكك بـ [X]% أقل مناسبًا؟

عرض خاص لك: [السعر المخفض] / شهريًا لمدة 3 أشهر.

الرابط: [رابط إعادة الاشتراك]
صالح لـ 7 أيام فقط 🙏
```

**Day 14 — "No Value" Segment**:

```
مرحبًا [اسم التاجر]،

منذ مغادرتك، طوّرنا [ميزة جديدة محددة] — وهي بالضبط ما يحتاجه تجار في [مجالك].

تاجر مثلك في [نفس المجال] حقّق [نتيجة ملموسة] خلال أسبوعين.

هل تعطينا فرصة ثانية؟
تجربة مجانية 14 يومًا — بلا بطاقة ائتمانية:
👉 [رابط]
```

**Day 30 — Universal Win-Back Offer**:

```
[اسم التاجر]،

نمتد إليك بعرض أخير:

✅ عودة بـ 40% خصم لمدة 3 أشهر كاملة
✅ بياناتك محفوظة — تعود من حيث توقفت
✅ أولوية دعم شخصي في الشهر الأول

العرض ينتهي بعد 7 أيام.
👉 [رابط إعادة الاشتراك]

نحن نؤمن بأن [اسم التطبيق] يستحق أن يكون في أدوات متجرك. 🤝
```

**Day 45 — Farewell**:

```
[اسم التاجر]،

نحترم قرارك.

بياناتك محفوظة لمدة 90 يومًا — متى تريد العودة، حسابك في انتظارك.

إذا كان هناك أي شيء يمكننا تحسينه، رسالتك دائمًا مرحّب بها.

بالتوفيق في رحلتك مع متجرك 🌟
— فريق [اسم التطبيق]
```

---

## Saudi Cultural Considerations for Recovery Communications

### Tone
- Never use threatening or transactional language ("your account will be deleted")
- Always offer a human contact option ("تواصل مع فريقنا مباشرة")
- Acknowledge that business pressures are real and seasonal in Saudi Arabia

### Timing
- Avoid dunning messages during the first 2 days of Eid — cultural sensitivity
- Avoid messages during Friday prayer hours (12:00-14:00 AST)
- Ramadan: reduce dunning to minimum necessary; prefer SADAD options during Ramadan (no direct card pressure)
- Do not send win-back offers in the first week of Ramadan — merchants are in festive mode, not business-evaluation mode

### Payment Plans
Saudi merchants often prefer to pay in installments. If a merchant fails to pay full subscription fee, offering monthly installments or splitting a quarterly plan can recover revenue that would otherwise be lost.

---

## Revenue Recovery KPIs

| KPI | Target | Measurement |
|---|---|---|
| Failed Invoice Recovery Rate | > 75% within grace period | Monthly |
| Recovery by Day 3 | > 50% | Monthly |
| Win-Back Campaign Open Rate (WhatsApp) | > 70% | Per campaign |
| Win-Back Conversion Rate | > 15% of churned merchants reactivated | Monthly |
| Revenue Recovered (SAR) | Track monthly vs. at-risk amount | Monthly |
| Involuntary Churn Rate | < 1.5% monthly (of total base) | Monthly |
| Exit Survey Response Rate | > 40% | Monthly |
| Average Time to Recovery | < 5 days for recovered invoices | Monthly |

### Monthly Revenue Recovery Report (to Agent 21)

```json
{
  "period": "YYYY-MM",
  "failed_invoices": {
    "count": "number",
    "total_sar": "number"
  },
  "recovered": {
    "count": "number",
    "total_sar": "number",
    "recovery_rate_pct": "number",
    "avg_days_to_recovery": "number"
  },
  "win_back": {
    "campaigns_sent": "number",
    "reactivated": "number",
    "reactivation_rate_pct": "number",
    "revenue_recovered_sar": "number"
  },
  "involuntary_churn_prevented_sar": "number",
  "top_payment_failure_reasons": ["string"]
}
```
