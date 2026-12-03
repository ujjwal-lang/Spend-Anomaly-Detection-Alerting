# Proposed system architecture

> Design proposal only. This repository does not include production services or integrations.

## Logical components

```mermaid
flowchart TB
  subgraph Sources
    CARD[Corporate card feed]
    EXP[Expense / reimbursement platform]
    HR[Employee, role, cost-centre directory]
    POLICY[Policy and approval limits]
    RECEIPT[Receipt store]
  end

  CARD --> ING[Ingestion adapters]
  EXP --> ING
  HR --> REF[Reference data normaliser]
  POLICY --> REF
  RECEIPT --> EVID[Evidence service]
  ING --> NORM[Canonical spend event]
  REF --> FEAT[Feature and baseline service]
  NORM --> FEAT
  FEAT --> DET[Detector services]
  DET --> SCORE[Risk scoring and evidence assembly]
  SCORE --> CASE[Case grouping and routing]
  CASE --> NOTIFY[Notification orchestration]
  NOTIFY --> CHANNELS[Email / Slack-Teams / In-app]
  CASE --> UI[Finance investigation workspace]
  EVID --> UI
  UI --> DECISION[Reviewer decision and employee context]
  DECISION --> FEEDBACK[Resolution feedback]
  FEEDBACK --> AUDIT[Append-only audit trail]
  FEEDBACK --> TRAIN[Training labels and tuning queue]
  TRAIN --> FEAT
  CFG[Detector configuration] --> BACKTEST[Backtest service]
  BACKTEST --> AUDIT
  CFG --> DET
```

## Event-to-decision flow

1. **Ingest:** receive card authorisation/settlement or reimbursement submission events.
2. **Normalise:** standardise employee, merchant, currency, date, category, channel and transaction identifiers; preserve raw-source references.
3. **Enrich:** join employee role/cost centre, policy thresholds, peer cohort, approved travel/events and prior case context.
4. **Feature:** update employee and peer aggregates; compute rolling windows and receipt fingerprints.
5. **Detect:** evaluate the four detector families; persist detector version, features, thresholds and evidence.
6. **Score:** combine detector contributions into 0–100 score; map score to severity.
7. **Group:** enforce one open case per employee/pattern; attach matching events within 14 days.
8. **Route:** select exactly one conflict-free owner and backup.
9. **Notify:** deliver via channel matrix and record delivery/open status.
10. **Review:** reviewer acknowledges, investigates, requests context, optionally places a human-approved hold, and resolves.
11. **Learn and audit:** store outcome labels, pause rules, actions and immutable event history; feed tuning and model monitoring.

## Reliability and delivery semantics

- At-least-once alert delivery with idempotency/deduplication.
- If processing lag exceeds 30 minutes, show an operational banner and process backlog in order.
- Detection and notification availability target: 99.9% monthly.
- High alert delivery target: ≤5 minutes p95.
- Transaction scoring target: ≤300 ms.
- Investigation screen target: ≤2 seconds p95.

## Proposed service boundaries

| Service | Responsibility |
|---|---|
| Ingestion adapters | Connectors, schema validation, retries and idempotency |
| Spend normaliser | Canonical transaction and merchant representation |
| Reference data | Employee, role, cost centre, policy and peer cohort |
| Feature/baseline | Rolling spend aggregates and robust baselines |
| Detector runtime | Versioned detector evaluation |
| Risk/explanation | Score aggregation and structured reason payload |
| Case management | Grouping, ownership, state and reviewer actions |
| Notification orchestration | Channel delivery, acknowledgement and escalation timers |
| Evidence service | Secure receipt access and similarity fingerprints |
| Audit service | Append-only, tamper-evident event chain and export |
| Tuning/model ops | Label pipeline, backtests, drift, champion/challenger |

## AI/ML boundaries

- Behavioural baselines/anomaly scoring can use statistical and ML methods.
- Receipt similarity uses image fingerprints/perceptual matching.
- LLM is restricted to verbalising structured factors for a reviewer.
- LLM output must be checked against structured source values; it cannot change score, invent evidence, or trigger holds.
- Synthetic receipt detection is not part of V1.

## Security and privacy requirements

- SSO and role-based access.
- Encryption in transit and at rest.
- Only finance reviewers, controller and audit can see alert cases.
- Every receipt-image access is logged.
- Protected attributes are excluded from features.
- Compare alert rates across departments/locations quarterly for bias.
- Employee monitoring notice, DPIA and jurisdiction-specific legal review before beta.
