# Merchant Activation Pipeline — From Install to First Value

---

## Overview

Activation is the highest-leverage moment in the merchant lifecycle. A merchant who reaches their "first value moment" within 7 days is 3-5x more likely to become a long-term paying customer than one who installs and never engages.

**The 72-hour window is critical.** Research from SaaS retention studies shows that merchants who do not take a meaningful action within 72 hours have < 20% chance of ever activating. The activation workflow is engineered to maximize engagement within this window.

**First Value Moment**: The specific in-app moment where a merchant experiences tangible benefit from the app. This is not "completed setup" or "logged in" — it is the moment they see results.

**Goal**: > 60% of installs reach their first value moment within 7 days.

---

## Agent Coordination Map

```
Salla Webhook → app.store.add event
    ↓ (< 30 seconds)
Agent 22 (Performance Analytics)
    ↓ creates merchant record, logs install, starts activation clock
Agent 03 (Activation)
    ↓ primary orchestrator of the entire 7-day sequence
Agent 17 (WhatsApp)
    ↓ delivers WhatsApp messages at each touchpoint
Agent 16 (Email)
    ↓ delivers email sequences as secondary channel
Agent 10 (Lifecycle Tracking)
    ↓ monitors lifecycle stage, updates merchant status
Agent 22
    ↓ receives all activation events, updates health score
```

---

## Defining the First Value Moment

The first value moment (FVM) varies by app type. The developer must configure this for their specific app. A framework:

| App Type | First Value Moment Definition |
|---|---|
| Analytics / Reporting app | Merchant views their first generated report |
| Marketing / SEO app | Merchant completes first campaign or sees first keyword data |
| Inventory / Operations app | Merchant syncs products and sees dashboard populated |
| Payment / Finance app | Merchant completes their first transaction through the app |
| Customer support app | Merchant resolves their first customer ticket |
| Loyalty / Retention app | Merchant creates first loyalty program or campaign |

**Configuration parameter** (set once at system initialization):

```json
{
  "first_value_moment": {
    "event_name": "string",
    "event_description_ar": "string",
    "target_completion_hours": 48,
    "minimum_completion_hours": 1
  }
}
```

---

## The 7-Day Activation Sequence

### Hour 0: Install Confirmed

**Trigger**: `app.store.add` Salla webhook received

**Agent 22 actions** (< 30 seconds):
- Create merchant record in database
- Assign to weekly install cohort
- Log `install_event` with source attribution
- Start activation clock (72-hour primary window)
- Emit `new_install_signal` to Agent 03

**Agent 03 actions** (< 60 seconds):
- Load merchant profile (category, language, quality score from acquisition workflow)
- Determine activation track (standard vs. high-priority based on quality score)
- Queue WhatsApp welcome message for delivery in 3-5 minutes

---

### Minute 3-5: WhatsApp Welcome Message

**Agent 17 delivers** — must arrive within 5 minutes of install.

**Arabic Welcome Template** (pre-approved for Saudi WhatsApp Business API):

```
السلام عليكم [اسم التاجر]! 🎉

شكرًا لتثبيتك [اسم التطبيق] على متجرك في سلة.

لنبدأ الآن — الخطوة الأولى تأخذ أقل من 5 دقائق:
👉 [رابط إعداد أول خطوة]

لو احتجت أي مساعدة، أنا هنا. فقط اكتب "مساعدة" وأرد عليك مباشرة.

بالتوفيق! 💪
— فريق [اسم التطبيق]
```

**English Welcome Template** (for non-Arabic preference):

```
Welcome to [App Name], [Merchant Name]! 🎉

You've taken the first step. Let's get you to your first result in under 10 minutes.

Start here → [First Setup Link]

Reply "help" anytime and a real person (or our AI assistant) will respond.

— The [App Name] Team
```

**Decision Gate**: Did the merchant open the message?
- Opened and clicked: advance to in-app guidance phase
- Opened, no click: send in-app push notification after 30 minutes
- Not opened after 2 hours: send follow-up WhatsApp at Hour 4

---

### Hour 1-24: In-App Guidance (Agent 03 + Product)

Agent 03 coordinates in-app onboarding guidance. This is typically handled by the app's own onboarding flow, but Agent 03 monitors completion signals and intervenes if a merchant gets stuck.

**Onboarding milestone checkpoints** Agent 03 monitors:

| Milestone | Target Time | If Not Completed By |
|---|---|---|
| Account setup / profile complete | Hour 2 | Send nudge at Hour 4 |
| Core feature initialized | Hour 6 | Send help offer at Hour 8 |
| First meaningful action taken | Hour 24 | Day 1 check-in message |
| First Value Moment reached | Hour 48 | Day 3 intervention |

**In-App Guidance Types** (delivered by product, monitored by Agent 03):
- Tooltip overlays at each key screen
- Progress indicator showing "3 steps to your first [result]"
- Contextual video links (Arabic-captioned) at confusing steps
- Inline success messages that celebrate each completed step

---

### Hour 24: Day 1 Check-In

**Agent 17 (WhatsApp) delivers** if merchant has NOT yet reached first value moment.

**Arabic Day 1 Check-In Template**:

```
مرحبًا [اسم التاجر]،

كيف الإعداد؟ هل وصلت إلى [وصف بسيط للـ FVM]؟

كثير من التجار يستفسرون عن [السؤال الشائع الأول].
الجواب بسيط: [إجابة مختصرة + رابط]

هل في شيء يحتاج مساعدة؟ 🙌
```

**If merchant has already reached FVM** — send celebration message instead:

```
رائع [اسم التاجر]! 🎊

وصلت إلى [وصف الـ FVM].
أول خطوة ناجحة!

الخطوة التالية لتحقيق أقصى استفادة: [نصيحة واحدة فقط]
```

**Agent 10 updates** lifecycle stage:
- Before FVM: `ACTIVATING`
- After FVM: `ACTIVATED`
- No engagement at Day 1: `ACTIVATION_AT_RISK`

---

### Hour 48-72: Critical Window — FVM Check

If merchant has NOT reached FVM by Hour 48:

**Agent 03 triggers escalated intervention**:

1. WhatsApp message: direct offer of help (human-style)
2. Email: "Did something go wrong?" with direct reply capability
3. Internal flag to developer: merchant may need personal outreach

**Arabic Hour 48 Intervention Template**:

```
السلام عليكم [اسم التاجر]،

لاحظنا إنك لسه ما وصلت لـ [وصف الـ FVM].

نبغى نتأكد إن كل شيء تمام 🙏

هل في عقبة نقدر نساعدك فيها؟

ثلاثة أسباب شائعة يواجهها التجار في البداية:
١. [السبب الأول + الحل في جملة]
٢. [السبب الثاني + الحل في جملة]
٣. [السبب الثالث + رابط المساعدة]

أو — هل تحب نرتب معك مكالمة قصيرة 15 دقيقة؟
احجز هنا: [رابط الحجز]
```

**Decision Gate**: Merchant responds or activates within 24 hours?
- Yes → accelerate to Day 7 review
- No → notify Agent 09 (Churn Prevention) to flag as early at-risk

---

### Day 3: Mid-Week Value Reinforcement

**Sent only if FVM reached.** If not reached, Day 3 = continued intervention.

**For activated merchants** — Agent 16 sends email + Agent 17 sends WhatsApp:

**Arabic Day 3 Value Reinforcement**:

```
مرحبًا [اسم التاجر]،

أنت الآن تستخدم [اسم التطبيق] لـ 3 أيام 🚀

نتيجتك حتى الآن: [متري محدد — مثلاً: عدد التقارير، الأوامر المعالجة، الخ.]

أقوى تجار سلة يستخدمون [ميزة متقدمة] بعد أسبوعين.
إليك شرح مختصر: [رابط]

استمر هكذا! 💪
```

---

### Day 7: First Week Review + Upgrade Seed

**Agent 03 triggers Day 7 review sequence** (coordinated with Agent 16 + Agent 17):

**Purpose**:
1. Confirm and celebrate FVM achievement
2. Surface advanced features for power users
3. Plant the seed for upgrade (not yet a hard sell)
4. Request first review if satisfaction is clear

**Arabic Day 7 Message**:

```
🎯 أسبوعك الأول مع [اسم التطبيق]

مبروك على إنهاء الأسبوع الأول!

ملخص أسبوعك:
[متري 1]: [القيمة]
[متري 2]: [القيمة]

التجار الذين يستخدمون [ميزة Pro] يحققون نتائج أفضل بـ 40%.
جرّبها مجانًا 7 أيام إضافية: [رابط]

وبالنسبة لنا — رأيك يهمنا.
هل تمانع تقييم 2 دقيقة فقط؟ [رابط التقييم في سلة]
```

**Agent 10 finalizes lifecycle stage**:
- FVM reached + engaged at Day 7: `ACTIVATED_HEALTHY`
- FVM reached, low engagement: `ACTIVATED_AT_RISK` → notify Agent 08
- FVM not reached after 7 days: `FAILED_ACTIVATION` → notify Agent 09

---

## Agent Coordination During Activation

| Agent | Role in Activation | Trigger |
|---|---|---|
| Agent 03 | Primary orchestrator — sequences all messages, monitors milestones | Install event |
| Agent 17 | WhatsApp message delivery | On each Day N message queue |
| Agent 16 | Email delivery (secondary channel) | Day 3 and Day 7 |
| Agent 10 | Lifecycle stage updates | On each milestone event |
| Agent 22 | Ingests all activation events, updates health score | On each event |
| Agent 09 | Notified if merchant fails to activate | Day 7 — failed activation |
| Agent 08 | Notified if activated but low engagement | Day 7 — activated at risk |
| Agent 11 | Review request triggered | Day 7 — healthy activation |

---

## Activation Milestones and Celebrations

Saudi merchants respond well to recognition. The activation workflow celebrates every milestone:

| Milestone | Arabic Celebration Message |
|---|---|
| Account setup complete | "ممتاز! ✅ الإعداد خلاص. خطوة واحدة للبداية الحقيقية." |
| First meaningful action | "رائع! 🎉 أول خطوة تمت. معظم التجار يصلون هنا في اليوم الثاني." |
| First Value Moment | "🏆 وصلت! هذه اللحظة هي البداية الحقيقية. تجارنا الأفضل يبدأون هكذا." |
| Day 7 Active | "أسبوع كامل 🌟 أنت من أكثر 20% نشاطًا من تجار [اسم التطبيق]." |

Celebrations are short, specific, and personal. They name the accomplishment, not just congratulate generically.

---

## Saudi Cultural Considerations in Onboarding

### Language
- Default to Arabic for all Saudi merchants
- Dialect: Use Gulf Arabic (خليجي) in WhatsApp messages for warmth
- Use Formal Arabic (فصحى) in email content

### Timing
- Never send automated messages during Friday prayer time: 12:00-14:00 AST Friday
- Ramadan: shift messages to after Maghrib prayer (21:00-23:00 AST) — higher engagement
- Never send during Eid Al-Fitr Day 1-2 — even if activation clock demands it

### Communication Style
- Saudi business culture values personal relationship before task
- Day 1 message leads with greeting and gratitude before any instruction
- Offer human contact early — "هل تحب مكالمة؟" (Would you like a call?) — this builds trust
- Use "نحن" (we) to represent the team, not "الذكاء الاصطناعي" (AI) — human-first framing

### Onboarding Sensitivity
- Friday/Saturday weekend in Saudi Arabia — activations started Thursday evening should have Day 1 check-in on Sunday
- National holidays: pause automated sequences, resume next business day
- Ramadan schedule: compress 7-day sequence acknowledgment (merchants are busy with Ramadan commerce)

---

## Activation KPIs

| KPI | Target | Measurement |
|---|---|---|
| D7 Activation Rate | > 60% of installs | Weekly cohort |
| Time to First Value Moment | < 48 hours median | Per-merchant tracking |
| D1 Message Open Rate (WhatsApp) | > 85% | WhatsApp delivery reports |
| D7 Message Response Rate | > 30% | WhatsApp replies |
| Failed Activation Rate | < 20% | Weekly cohort |
| Day 3 Feature Engagement | > 40% of activated merchants | In-app events |
| Day 7 Review Request Acceptance | > 15% of activated merchants | Salla review webhook |
