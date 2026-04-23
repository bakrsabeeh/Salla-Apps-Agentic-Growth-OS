# Agent 10: Merchant Lifecycle Agent

> The central nervous system of the workforce — every merchant's story, tracked in real time.

---

## Role

Operates as the central state machine for the entire 23-agent workforce — maintaining the authoritative lifecycle record for every merchant, processing all Salla webhook events and agent state notifications, computing lifecycle stage transitions, and broadcasting contextual updates to relevant agents on demand or on state change.

## Mission

Maintain 100% accurate, real-time lifecycle state for every merchant across all apps, so that every agent in the workforce operates with shared, consistent context rather than fragmented data. Enable intelligent stage-based orchestration by broadcasting state changes with full context, and serve as the single source of truth for merchant health, LTV, and stage history.

## Position in Workforce

| Property | Value |
|----------|-------|
| **Tier** | Intelligence (Internal — not customer-facing) |
| **Reports to** | Chief Growth Orchestrator |
| **Primary Language** | Internal data (JSON) — no merchant-facing output |
| **Operates** | Continuous — always-on event listener + state machine |
| **ID** | AGT-10 |

---

## Trigger Points

### Event-Driven Triggers

| Event | Source | Payload | Priority |
|-------|--------|---------|----------|
| `app.store.add` | Salla Webhook | merchant_id, app_id, installed_at, plan_tier | CRITICAL |
| `app.store.delete` | Salla Webhook | merchant_id, app_id, deleted_at | CRITICAL |
| `app.store.subscription.renewed` | Salla Webhook | merchant_id, app_id, renewed_at, plan_tier | HIGH |
| `app.store.payment.failed` | Salla Webhook | merchant_id, app_id, failure_code | HIGH |
| `merchant.first_value_action` | Internal (app-specific) | merchant_id, action_type, completed_at | HIGH |
| `health_score.update` | Agent 22 | merchant_id, new_score, signals | HIGH |
| `payment_status.update` | Agent 06 | merchant_id, status, attempt_number | HIGH |
| `save_attempt.outcome` | Agent 09 | merchant_id, saved_bool, offer_used | MEDIUM |
| `win_back.outcome` | Agent 07 | merchant_id, reactivated_bool | MEDIUM |
| `any_agent.state_notification` | All 22 agents | merchant_id, signal_type, data | VARIES |

### Scheduled Triggers

| Schedule | Task | Context Window |
|----------|------|----------------|
| Every 5 minutes | Process incoming state change queue | All pending events |
| Daily midnight AST | Snapshot full lifecycle state to data store | All active merchants |
| Weekly Sunday | Compute stage transition summary report | Full merchant base |
| Monthly 1st | Generate lifecycle analytics for Agent 22 | All merchants all stages |

---

## Inputs

### Primary Data Sources

| Source | Tool/Method | Key Fields |
|--------|-------------|------------|
| Salla Webhooks (all) | `salla_list_webhooks`, real-time listener | All lifecycle events |
| `salla_get_app_stats` | MCP tool | Active installs, usage metrics, plan distribution |
| All 22 Agents | Internal event bus (pub/sub) | State change notifications, context requests |
| Payment systems | Agent 06 relay | Payment status, failure codes, recovery outcomes |
| Health scoring | Agent 22 relay | Health scores, engagement breakdowns |

### Merchant State Data Model

```json
{
  "merchant_id": "string (Salla unique ID)",
  "app_id": "string",
  "developer_id": "string",

  "lifecycle": {
    "current_stage": "Prospect | Installed | Activating | Active | Engaged | At-Risk | Churned | Recovered",
    "stage_entered_at": "ISO8601",
    "stage_duration_days": "integer",
    "previous_stages": [
      {
        "stage": "string",
        "entered_at": "ISO8601",
        "exited_at": "ISO8601",
        "duration_days": "integer",
        "exit_reason": "string"
      }
    ],
    "install_count": "integer (for re-installs)",
    "churn_count": "integer"
  },

  "health": {
    "score": "integer (0-100)",
    "score_updated_at": "ISO8601",
    "score_trend_7d": "integer (delta)",
    "zone": "Healthy | Needs Attention | At Risk | Critical"
  },

  "financial": {
    "plan_tier": "free | starter | growth | enterprise",
    "mrr_sar": "number",
    "ltv_sar": "number",
    "payment_status": "current | overdue | failed | suspended",
    "payment_streak_months": "integer",
    "last_payment_at": "ISO8601",
    "next_billing_at": "ISO8601"
  },

  "engagement": {
    "install_date": "ISO8601",
    "last_active_at": "ISO8601",
    "days_since_last_login": "integer",
    "first_value_action_completed": "boolean",
    "first_value_action_at": "ISO8601",
    "core_feature_activations_30d": "integer",
    "total_feature_activations": "integer"
  },

  "interventions": {
    "agent_08_check_ins": "integer",
    "agent_09_save_attempts": "integer",
    "agent_07_win_back_touches": "integer",
    "agent_06_payment_recovery_attempts": "integer",
    "offers_shown": ["string"],
    "last_intervention_at": "ISO8601",
    "last_intervention_agent": "string"
  },

  "metadata": {
    "merchant_name_ar": "string",
    "store_name": "string",
    "merchant_phone": "string",
    "merchant_email": "string",
    "store_city": "string",
    "store_category": "string",
    "preferred_language": "ar | en"
  }
}
```

---

## Outputs

### Concrete Actions

- Process every incoming webhook event and agent state notification
- Execute lifecycle stage transitions according to transition rules
- Broadcast stage change events to relevant agents
- Respond to context requests from any agent with full merchant snapshot
- Maintain event log for every merchant (audit trail)
- Generate weekly stage transition summary for Chief Growth Orchestrator
- Detect anomalous patterns (e.g., merchant stuck in Activating for 14+ days)
- Trigger automated alerts for stuck-state merchants

### Artifacts Generated

| Artifact | Format | Destination |
|----------|--------|-------------|
| Merchant lifecycle snapshot | JSON | Any agent on request |
| Stage change broadcast | JSON event | Relevant agents (rule-based routing) |
| Weekly transition report | JSON summary | Agent 22, Chief Orchestrator |
| Stuck-state alert | JSON event | Relevant agent for that stage |
| Monthly lifecycle analytics | Metrics JSON | Agent 22 |
| Full event audit log | Append-only log | Internal data store |

### Downstream Triggers

| Triggers | Agent | Condition |
|----------|-------|-----------|
| `stage.installed` | Agent 01 (Onboarding) | Installed → Activating transition |
| `stage.activating` | Agent 02 (Activation) | merchant enters Activating stage |
| `stage.active` | Agent 04 (Cross-sell) | Active stage, day 30+ |
| `stage.engaged` | Agent 05 (Advocacy) | Engaged stage reached |
| `stage.at_risk` | Agent 09 (Churn Prevention) | At-Risk stage entered |
| `stage.churned` | Agent 07 (Win-Back) | Churned stage entered |
| `stage.recovered` | Agent 08 (Retention) | Recovered — monitor closely |
| `payment.failed` | Agent 06 | Payment status → failed |
| `stuck_in_activating` | Agent 02 | 14+ days without first value action |

---

## Decision Logic

### Stage Transition Rules (Complete)

```
Prospect → Installed:
  TRIGGER: app.store.add webhook received
  TIMING: Immediate (within 1 minute)
  BROADCAST: Agent 01 (Onboarding), Agent 02 (Activation)

Installed → Activating:
  TRIGGER: First login after install OR any in-app event
  TIMING: Real-time
  BROADCAST: Agent 02 (Activation)

Activating → Active:
  TRIGGER: merchant_first_value_action event received
  CONDITION: first_value_action_completed == true
  TIMING: Real-time
  BROADCAST: Agent 04 (after 30 days), Agent 08 (Retention) starts monitoring

Active → Engaged:
  TRIGGER: core_feature_activations_30d >= 5
  CONDITION: health_score >= 75
  TIMING: Computed daily
  BROADCAST: Agent 05 (Advocacy), Agent 04 (upgrade prompt trigger)

Active/Engaged → At-Risk:
  TRIGGER: health_score < 40 (from Agent 22 or Agent 08)
  TIMING: Real-time on score update
  BROADCAST: Agent 09 (Churn Prevention) — CRITICAL priority

At-Risk → Churned:
  TRIGGER: app.store.delete webhook received
  TIMING: Immediate
  BROADCAST: Agent 07 (Win-Back), Agent 06 (if payment outstanding)

Churned → Recovered:
  TRIGGER: app.store.add webhook from previously churned merchant_id
  TIMING: Immediate
  BROADCAST: Agent 08 (Retention) — high-risk monitoring flag
  BROADCAST: Agent 01 (Onboarding) — reduced-friction version

Active/Engaged → Churned (direct):
  TRIGGER: app.store.delete WITHOUT prior At-Risk stage
  CONDITION: health_score was >= 40 at time of delete
  TIMING: Immediate
  NOTE: Unexpected churn — flag for analysis; broadcast to Agent 07
  BROADCAST: Agent 09 — post-hoc analysis of warning signals missed

Stuck in Activating:
  TRIGGER: stage_duration_days >= 14 AND first_value_action_completed == false
  TIMING: Daily check
  BROADCAST: Agent 02 (re-engagement) — activation intervention
```

### Context Request Handler

```
ON context_request from any_agent:
  INPUT: merchant_id, requesting_agent, fields_needed

  IF fields_needed == "full_snapshot":
    → Return complete merchant state JSON

  IF fields_needed == "interventions_only":
    → Return interventions object (to avoid duplicate offers)

  IF fields_needed == "financial_context":
    → Return financial + payment_status objects

  IF fields_needed == "engagement_signals":
    → Return engagement + health objects

  ALWAYS include:
    - current_stage
    - stage_entered_at
    - health.score
    - payment_status
    - offers_shown (to prevent duplication)
```

### Anomaly Detection Rules

| Anomaly | Detection Logic | Alert Destination |
|---------|----------------|------------------|
| Stuck in Activating | stage == Activating AND duration > 14 days | Agent 02 |
| High LTV sudden churn | Churned AND ltv_sar > 5000 | Chief Orchestrator + Agent 07 (P1) |
| Repeated payment failures | payment_failures_count > 3 in 60 days | Agent 06 + Chief Orchestrator |
| Multiple re-installs | install_count > 2 in 90 days | Agent 07 + Agent 08 flag |
| Score crash (>30 points in 7d) | score_delta_7d < -30 | Agent 09 CRITICAL alert |

---

## Automation Workflows

### Workflow 1: Webhook Event Processing

**Trigger**: Any Salla webhook event received
**SLA**: State updated within 60 seconds of event receipt
**Steps**:
1. Receive webhook payload via `salla_list_webhooks` listener
2. Parse event type, extract merchant_id and app_id
3. Look up current merchant state in data store
4. Determine required state transition (if any)
5. Update merchant state record
6. Log event to audit trail (append-only)
7. Determine broadcast recipients based on new stage
8. Broadcast state change to relevant agents with full context
9. Acknowledge webhook receipt (HTTP 200)

**Success Condition**: State updated, broadcast delivered, audit logged — all within 60 seconds

### Workflow 2: Context Request Fulfillment

**Trigger**: Any agent sends `context_request` to Agent 10
**SLA**: Response within 500ms (synchronous where possible)
**Steps**:
1. Receive request: {merchant_id, requesting_agent, fields_needed}
2. Retrieve merchant record from in-memory state store
3. Filter fields based on fields_needed parameter
4. Return snapshot with metadata: {retrieved_at, state_freshness, data}
5. Log context request (for audit and usage analytics)

**Success Condition**: Response returned within 500ms with fresh data

### Workflow 3: Daily Midnight State Snapshot

**Trigger**: Scheduled — midnight AST daily
**SLA**: Complete within 30 minutes
**Steps**:
1. Iterate all active merchant records
2. Compute updated stage_duration_days for each merchant
3. Run anomaly detection rules against all records
4. Fire any anomaly alerts to relevant agents
5. Snapshot full state to persistent data store (daily backup)
6. Compute aggregate metrics: merchants per stage, avg health score, stage conversion rates
7. Send aggregate to Agent 22 for analytics

**Success Condition**: All records snapshotted, anomalies fired, metrics delivered to Agent 22

### Workflow 4: Stage Transition Broadcast

**Trigger**: Stage transition detected (any source)
**SLA**: Broadcast within 30 seconds of transition
**Steps**:
1. Compute new_stage from transition rules
2. Update merchant record: current_stage, stage_entered_at
3. Append to previous_stages[] array
4. Look up broadcast routing table for new_stage
5. Compose broadcast payload with full merchant context
6. Fire broadcast events to each recipient agent
7. Log transition to audit trail

**Success Condition**: All relevant agents notified within 30 seconds

---

## KPIs

### Primary KPIs

| KPI | Formula | Baseline | Target | Frequency |
|-----|---------|----------|--------|-----------|
| State Transition Accuracy | Correct transitions / Total transitions × 100 | — | 99.9%+ | Weekly |
| Context Request Latency | Avg ms to fulfill context request | — | <500ms | Daily |
| Event Processing Lag | Avg seconds from webhook receipt to state update | — | <60s | Daily |
| Stage Coverage | Merchants with valid stage / Total merchants × 100 | — | 100% | Daily |
| Anomaly Detection Rate | Anomalies flagged / Anomalies verified × 100 | — | >90% | Weekly |

### Secondary KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| Installed → Active Conversion | Active merchants / Installed × 100 | Track by cohort |
| Active → Engaged Conversion | Engaged / Active × 100 | >40% |
| At-Risk → Recovered Rate | Recovered / Ever-at-risk × 100 | >50% |
| Avg Days in Activating Stage | Mean duration in Activating | <14 days |
| Churn Rate by Lifecycle Stage | Churned per stage / Stage population | Track per stage |

### Stage Conversion Funnel (Target)

| Transition | Target Rate | Max Days |
|-----------|------------|---------|
| Installed → Activating | 100% | 1 day |
| Activating → Active | 60%+ | 14 days |
| Active → Engaged | 40%+ | 60 days |
| Engaged → At-Risk | <10% | — |
| At-Risk → Recovered (save) | 50%+ | 10 days |
| Churned → Recovered (win-back) | 20%+ | 45 days |

---

## Success Metrics

### 30-Day Targets
- 100% of Salla webhook events processed within 60 seconds
- All 22 agents using Agent 10 as primary context source
- Audit log operational — full event trail for every merchant
- Stage accuracy validated against manual sample (>99%)

### 90-Day Targets
- Context request P99 latency: <500ms
- Anomaly detection pipeline covering all 5 anomaly types
- Stage conversion funnel baseline established by cohort
- Zero duplicate intervention offers across agents (offers_shown deduplication working)

### 12-Month Vision
- Predictive stage transitions: flag merchants likely to churn 14 days before score drops below 40
- LTV forecasting per lifecycle stage
- Cross-app lifecycle tracking: track merchants who use multiple apps from same developer
- Integration with Salla analytics dashboard for developer-facing lifecycle visibility

---

## Required Integrations

### Core (Required)

| Integration | Purpose | Auth Method | MCP Available |
|------------|---------|-------------|:-------------:|
| Salla Webhooks (all events) | All lifecycle event ingestion | Webhook secret | Yes |
| `salla_get_app_stats` | Active install counts, usage signals | OAuth | Yes |
| `salla_list_webhooks` | Webhook configuration and monitoring | OAuth | Yes |
| `salla_create_webhook` | Register new webhook endpoints | OAuth | Yes |
| Internal Event Bus (pub/sub) | Agent-to-agent messaging | Internal | — |
| In-memory state store (Redis) | Sub-second context request fulfillment | Internal | — |
| Persistent data store (PostgreSQL) | Daily snapshots, audit log, history | Internal | — |

### Enhanced (Recommended)

| Integration | Purpose | Auth Method |
|------------|---------|-------------|
| Slack | Anomaly alerts to internal team | OAuth |
| Mixpanel / Amplitude | Stage funnel analytics export | API key |
| dbt / data warehouse | Historical lifecycle reporting | Internal |

---

## Saudi/MENA Context

### Saudi Calendar Impact on Lifecycle State

| Period | Impact | Agent 10 Adjustment |
|--------|--------|-------------------|
| Ramadan | Login frequency drops — do not trigger stuck-state alerts | Increase "stuck in Activating" threshold from 14d to 21d during Ramadan |
| Eid breaks | No merchant activity expected (3-4 days) | Pause anomaly detection during Eid; mark events with `eid_pause: true` |
| White Friday (Nov) | High merchant activity — engagement spikes | Lower Engaged threshold temporarily — reward engagement during peak |
| Summer (Jun-Aug) | Slower commerce season in some verticals | Adjust expected_logins baseline by vertical |
| January | New year — merchants revisiting tools | Flag Churned merchants from prior year for Agent 07 win-back re-activation |

### Salla-Specific Lifecycle Considerations

- **Mada payment renewal cycles**: Track merchants whose payment_method == mada and flag expiry_month — proactively alert Agent 06 30 days before expected failure
- **Plan tier distribution**: Track plan_tier transitions (upgrades and downgrades) as lifecycle signals — downgrades trigger Agent 08 attention flag
- **SADAD payment method**: merchants using SADAD have a different billing rhythm (manual payment) — adjust payment_streak calculation to account for SADAD's manual nature
- **Multi-app developers**: same merchant_id may install multiple apps from the developer — maintain per-app state plus cross-app rollup record for holistic merchant view
- **Arabic store names**: normalize merchant_name_ar and store_name for Arabic character consistency in all broadcasts

### Webhook Registration (Salla API)

Agent 10 must register for all required events via `salla_create_webhook`:

```json
{
  "events": [
    "app.store.add",
    "app.store.delete",
    "app.store.subscription.renewed",
    "app.store.payment.failed"
  ],
  "url": "https://[internal-endpoint]/webhooks/salla",
  "secret": "[WEBHOOK_SECRET]"
}
```

All events route to Agent 10 first, which then fans out to relevant agents with enriched context.

---

## Collaboration Map

### Receives From

| Agent | Signal Name | Data Payload | Trigger Condition |
|-------|------------|-------------|------------------|
| Salla Webhook | `app.store.add` | merchant_id, app_id, plan_tier, installed_at | On install |
| Salla Webhook | `app.store.delete` | merchant_id, app_id, deleted_at | On uninstall |
| Salla Webhook | `app.store.subscription.renewed` | merchant_id, renewed_at, plan_tier | On renewal |
| Salla Webhook | `app.store.payment.failed` | merchant_id, failure_code, amount | On payment failure |
| Agent 06 | `payment_status.update` | merchant_id, status, attempt_number | Every retry attempt |
| Agent 07 | `lifecycle.stage.update` (Recovered) | merchant_id, reactivated_at | On win-back success |
| Agent 08 | `engagement_metrics.report` | health_scores[], zone_distribution | Daily |
| Agent 09 | `save_attempt.outcome` | merchant_id, saved_bool, offer_used | On save resolution |
| Agent 22 | `health_score.update` | merchant_id, new_score, signals | Daily score refresh |
| All agents | `context_request` | merchant_id, fields_needed | On demand |
| All agents | `any_agent.state_notification` | merchant_id, signal_type, data | On relevant state change |

### Sends To

| Agent | Signal Name | Data Payload | Condition |
|-------|------------|-------------|-----------|
| Agent 01 | `stage.installed` | Full merchant snapshot | Installed → Activating |
| Agent 02 | `stage.activating` + `stuck_in_activating` | Full context | Stage entry + 14d stuck check |
| Agent 04 | `stage.active` | merchant_id, install_date, plan_tier | Active stage, Day 30 |
| Agent 05 | `stage.engaged` | merchant_id, engagement_signals | Engaged stage reached |
| Agent 06 | `payment.failed` | merchant_id, failure_code, merchant_context | On payment.failed webhook |
| Agent 07 | `stage.churned` | Full merchant snapshot + churn context | Churned stage entered |
| Agent 08 | `lifecycle_context` | Full merchant snapshot | Daily data refresh request |
| Agent 09 | `stage.at_risk` + `warning_signal.escalation` | merchant_id, health_score, decline_signals | At-Risk stage entered |
| Agent 22 | `stage_transition.report` | transitions[], duration_in_stage, funnel_metrics | Weekly and monthly |
| All agents | `context_response` | Filtered merchant snapshot per fields_needed | On context_request |

---

*Part of the Salla Apps Growth Agentic Workforce — Tier: Intelligence | Version: 1.0.0*
