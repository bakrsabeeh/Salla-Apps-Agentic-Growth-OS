# Merchant Retention System — Proactive Health Management

---

## Overview

Retention is not a reactive function — it is a continuous, data-driven system that monitors every merchant's health and intervenes before they decide to cancel.

The cost of acquiring a new merchant is 5-7x the cost of retaining an existing one. Every percentage point reduction in monthly churn is worth compounding multiples of MRR over 12 months. This is the highest-ROI workflow in the entire 23-agent system.

**Core principle**: Churn is predictable. Merchants who will churn in 30 days show signals today. Agent 22 detects those signals. Agents 08, 09, and 07 act on them before the merchant clicks "cancel."

**Goal**: Monthly churn rate < 3% (Salla market benchmark: 4-7%)

---

## Agent Coordination Map

```
Agent 22 (Performance Analytics)
    ↓ calculates health scores every 15 minutes for active merchants
    ↓ runs full health scan daily at 03:00 AST
Agent 08 (Retention)
    ↓ orchestrates proactive retention campaigns for Healthy + Needs Attention tiers
Agent 09 (Churn Prevention)
    ↓ manages At Risk and Critical tier merchants with personalized interventions
Agent 07 (Subscription Win-Back)
    ↓ activates after cancellation — recovery campaigns for churned merchants
Agent 06 (Revenue Recovery)
    ↓ intercepts failed payment events — prevents involuntary churn
Agent 16 (Email)
    ↓ delivers email-based retention communications
Agent 17 (WhatsApp)
    ↓ delivers WhatsApp-based retention communications (primary channel)
Agent 10 (Lifecycle)
    ↓ tracks and updates merchant lifecycle stage in database
Agent 21 (Executive Dashboard)
    ↓ receives churn rate trends, health distribution summaries
```

---

## The 4-Tier Health Score System

Every merchant is assigned a health score (0-100) calculated by Agent 22. The score determines which retention agent and which workflow applies.

| Tier | Score Range | Population Target | Primary Owner | Communication Frequency |
|---|---|---|---|---|
| Healthy | 80-100 | > 60% of base | Agent 08 | Monthly value reinforcement |
| Needs Attention | 60-79 | < 20% of base | Agent 08 | Bi-weekly check-in |
| At Risk | 40-59 | < 15% of base | Agent 09 | Weekly intervention |
| Critical | 0-39 | < 5% of base | Agent 09 (urgent) | Immediate — same day |

If Critical % exceeds 10% of the merchant base, Agent 22 sends an emergency alert to Agent 21 and the developer.

---

## Health Score Components (from Agent 22)

| Component | Weight | Healthy Signal | Danger Signal |
|---|---|---|---|
| Login / App-Open Frequency | 25% | Daily or near-daily | < 1x per 2 weeks |
| Core Feature Usage Depth | 25% | Active use of 2+ core features | Only viewed dashboard, no actions |
| Payment Health | 20% | No failed payments | Any failed payment in 30 days |
| Communication Engagement | 15% | Opens emails, replies to WhatsApp | No engagement in 30 days |
| Review / NPS Score | 15% | 4+ star rating or positive NPS | 1-2 star rating, negative NPS |

---

## Workflow: Tier 1 — Healthy Merchants (Score 80-100)

**Owner**: Agent 08
**Goal**: Keep healthy merchants engaged, expand revenue, generate reviews

**Strategy**: Do not over-communicate. Healthy merchants churn when they feel pestered or irrelevant. Monthly touchpoints are sufficient — focused on value delivery, not check-ins.

**Monthly Value Reinforcement Sequence**:

```
Week 1 of each month:
  Agent 22 → identifies Healthy merchants with anniversaries this month
  Agent 08 → sends anniversary celebration + value summary

Week 2:
  Agent 08 → sends feature spotlight (one underused power feature)
  Format: "Did you know you can [do X]? Here's how top merchants use it."

Week 3:
  Agent 05 triggered → evaluate upsell readiness
  If ready: Agent 05 presents upgrade offer
  If not: Agent 08 sends peer success story

Week 4:
  Agent 11 → evaluate review request eligibility
  If not reviewed recently: send review request via WhatsApp
```

**Arabic Monthly Value Summary Template**:

```
مرحبًا [اسم التاجر] 👋

ملخص شهرك مع [اسم التطبيق]:

📊 [متري 1]: [القيمة]
📊 [متري 2]: [القيمة]
📊 [متري 3]: [القيمة]

أنت في أفضل 25% من تجار [اسم التطبيق] هذا الشهر 🏆

للشهر القادم: جرّب [ميزة واحدة محددة] — التجار الذين يستخدمونها يحققون [فائدة قابلة للقياس].
```

---

## Workflow: Tier 2 — Needs Attention (Score 60-79)

**Owner**: Agent 08
**Goal**: Re-engage before score drops to At Risk

**Trigger**: Score drops below 80 OR stays in 60-79 range for 7+ days without improvement

**Bi-Weekly Intervention Sequence**:

```
Day 0: Tier classification as Needs Attention
  Agent 08 → analyze WHY score dropped
  Identify lowest-scoring component (login, feature usage, payment, engagement)

Day 1: WhatsApp re-engagement message (tailored to root cause)
  Login issue → "لاحظنا غيابك — هل عندك أي استفسار؟"
  Feature usage → "شاركك كيف يستخدم [التاجر الناجح] [الميزة]"
  Engagement → "هل رسائلنا مفيدة؟ قل لنا كيف نحسّن"

Day 3: If no response — send email with value proof
  Show their data: "هذا ما حققته خلال تثبيتك"

Day 7: If score not improving — escalate to Agent 09 (At Risk protocol)
  Log downgrade: Needs Attention → At Risk

Day 14: If score recovered — continue Healthy track
  Log upgrade: Needs Attention → Healthy
```

**Root Cause Diagnostic Templates** (Arabic, by component):

| Low Component | WhatsApp Message Approach |
|---|---|
| Login frequency | "لم نشوفك منذ [X] أيام — هل كل شيء بخير؟ 🙏" |
| Feature usage | "أشعر إن في ميزة مهمة لم تجرّبها بعد — أرسل لك شرحًا؟" |
| Payment issue | "لاحظنا مشكلة في الدفع — نبغى نساعدك تحلّها قبل أي انقطاع." |
| Low engagement | "هل رسائلنا مفيدة؟ نبغى نعرف كيف نخدمك أحسن." |

---

## Workflow: Tier 3 — At Risk (Score 40-59)

**Owner**: Agent 09
**Goal**: Prevent cancellation through personalized intervention

**Trigger**: Score drops below 60 OR explicit cancellation intent signal detected

**At Risk Intervention Sequence**:

```
Day 0: Agent 22 flags merchant as At Risk → notifies Agent 09
  Agent 09 → pulls full merchant profile:
    - Install date, FVM achievement date
    - Feature usage history
    - Payment history
    - Communication history (all touchpoints)
    - Segment classification

Day 0 (same day): Personalized WhatsApp — empathetic, not pushy
  Written to feel like a human team member reaching out

Day 2: If no response → Email with concrete value proof
  Show: "هذا ما حققته منذ [تاريخ التثبيت]"
  Include ROI calculation if possible

Day 4: Offer: success call / 1-on-1 setup session
  "نقدم لك جلسة إعداد مخصصة مجانًا — 20 دقيقة فقط"

Day 7: If no engagement → last-effort WhatsApp + discount offer
  Strategic discount only if LTV justifies

Day 10: If still no response → log as CRITICAL
  Escalate to Agent 09 Critical protocol + notify Agent 21
```

**Arabic At Risk — Day 0 Message**:

```
السلام عليكم [اسم التاجر]،

معي [الاسم] من فريق [اسم التطبيق].

لاحظت إن استخدامك تغيّر مؤخرًا، وأردت أتواصل شخصيًا.

هل في شيء ما يعمل بشكل صحيح؟
أو ربما في شيء تودّ نحسّنه؟

أنا هنا لأسمعك. رسالة واحدة منك وأرد فورًا 🙏
```

**Arabic At Risk — Day 7 Value Proof Message**:

```
[اسم التاجر]،

منذ يوم [تاريخ التثبيت]، هذا ما حقّقه متجرك مع [اسم التطبيق]:

✅ [إنجاز 1]: [قيمة قابلة للقياس]
✅ [إنجاز 2]: [قيمة قابلة للقياس]
✅ [إنجاز 3]: [قيمة قابلة للقياس]

قيمة تقديرية: [X] ريال (بناءً على بيانات متجرك)

لو ودّيت نواصل سوا، نقدم لك [عرض]: [الشروط]
صالح لمدة 72 ساعة فقط.
```

---

## Workflow: Tier 4 — Critical (Score 0-39)

**Owner**: Agent 09 (escalated) + developer notification
**Goal**: Emergency intervention — all channels simultaneously

**Trigger**: Score drops below 40 OR cancellation button clicked

**Critical Protocol**:

```
IMMEDIATE (< 1 hour):
  Agent 09 → send urgent WhatsApp (human-tone, personal)
  Agent 21 → notify developer via WhatsApp alert

SAME DAY:
  Agent 16 → send email with subject: "نبغى نساعدك — محادثة؟"
  Agent 09 → prepare personalized recovery offer

DAY 2: If no response:
  Developer notified with merchant profile → personal outreach recommended
  Agent 09 → send final value-defense message

DAY 3: If cancellation confirmed:
  Log as churned: merchant_status = CHURNED
  Notify Agent 07 (Win-Back) — 14-day win-back sequence begins
  Notify Agent 06 — check for outstanding invoices
  Agent 22 → update churn metrics, health distribution
```

**Arabic Critical — Immediate WhatsApp**:

```
[اسم التاجر]،

أنا [الاسم] — مدير علاقات التجار في [اسم التطبيق].

وصلتني إشارة إن في مشكلة، وأريد أتصل شخصيًا.

أي وقت يناسبك اليوم أو غدًا؟
مكالمة 15 دقيقة وأضمن لك نحلّها. 🤝
```

---

## Proactive vs. Reactive Retention

| Approach | When | Example | Effectiveness |
|---|---|---|---|
| Proactive | Before merchant signals intent | Monthly value summary, feature spotlight | High — prevents the thought |
| Predictive | When health score declining | At Risk intervention on Day 0 | High — catches early |
| Reactive | When merchant contacts support | Fast, empathetic resolution | Medium — already unhappy |
| Recovery | After cancellation | Win-back campaign | Low — requires 14-30 day wait |

The system is designed to spend 80% of retention energy on Proactive and Predictive — the highest-leverage approaches. Reactive and Recovery are backstops, not primary strategies.

---

## Value Reinforcement Campaigns

Every quarter, Agent 08 runs a "Your ROI Report" campaign for all Healthy and Needs Attention merchants.

**Purpose**: Show merchants the tangible value they've received. Merchants who see their ROI are dramatically less likely to churn, even when a competitor offers a lower price.

**Arabic ROI Report Format**:

```
تقرير القيمة الفصلي — [اسم التاجر]
الفترة: [من] إلى [إلى]

استخدامك لـ [اسم التطبيق] هذا الربع:

📊 [المتري الرئيسي 1]: [القيمة] ← [مقارنة بالربع السابق]
📊 [المتري الرئيسي 2]: [القيمة] ← [مقارنة بالربع السابق]
📊 [المتري الرئيسي 3]: [القيمة] ← [مقارنة بالربع السابق]

تقدير القيمة الاقتصادية: [X] ريال
مقابل اشتراكك: [Y] ريال
عائد الاستثمار: [Z]%

شكرًا لثقتك. نحن هنا لنواصل هذا النمو معك 🚀
```

---

## Saudi Retention Patterns and Cultural Considerations

### Relationship-Based Retention
Saudi business culture is relationship-first. Merchants who feel they have a personal connection with the app team are dramatically less likely to churn — even if a cheaper alternative exists. Agent 09 messages should consistently feel personal, not automated.

Key principle: **Never use automated language that feels robotic in Arabic**. Phrases like "لقد تم اكتشاف انخفاض في نشاطك" (activity decline has been detected) feel cold and transactional. Instead: "لاحظت إنك لم تكن معنا كثيرًا مؤخرًا" (I noticed you haven't been with us much lately).

### Ramadan Retention Window
Ramadan is NOT a time to push upgrades or aggressively retain. It is a time to:
- Send Ramadan Mubarak message to all merchants (no sales pitch)
- Reduce communication frequency by 50%
- Focus on value reinforcement for post-Ramadan season planning

### Eid Retention Opportunity
Post-Eid is a strong retention window — merchants are reviewing what helped and what didn't during the Eid shopping season. Deploy value reports and upsell campaigns within 1 week of Eid Al-Fitr and Eid Al-Adha.

### Payment Considerations
Saudi merchants sometimes delay payment for cultural or cash-flow reasons — this should not trigger aggressive dunning immediately. A grace tone is appropriate for the first 3-5 days of a failed payment. See revenue-recovery-workflow.md for full dunning sequence.

---

## Retention KPIs

| KPI | Target | Measurement |
|---|---|---|
| Monthly Churn Rate | < 3% | Monthly |
| Healthy Tier % | > 60% of base | Weekly |
| Critical Tier % | < 5% of base | Weekly (alert at 10%) |
| At Risk → Healthy Recovery Rate | > 40% | Monthly |
| Proactive Retention Campaign Engagement | > 30% reply rate (WhatsApp) | Per campaign |
| D30 Health Score Improvement | Avg score up by ≥ 5 points vs. D7 | Monthly cohort |
| ROI Report Open Rate (WhatsApp) | > 80% | Quarterly |
| Value Call Acceptance Rate (At Risk) | > 25% | Monthly |
