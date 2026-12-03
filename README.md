# Spend Anomaly Detection & Alerting

> An AI-assisted spend-control concept that helps finance teams detect unusual employee spending early, investigate it with context, and resolve cases without overwhelming reviewers with noisy alerts.

**Status:** Product concept + interactive front-end prototype  
**Product domain:** B2B FinTech · Expense Management · Risk Operations  
**Primary user:** Finance reviewer  
**Decision principle:** The system surfaces evidence; a human makes every consequential decision.

<p align="center">
  <a href="[prototype/index.html](https://ujjwal-lang.github.io/Spend_Anomaly_Detection/)"><strong>▶ Open the Interactive Prototype</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/source-research-prd-nfrs.pdf">PRD</a>
  &nbsp;·&nbsp;
  <a href="https://www.figma.com/design/DL1JfeZq3S0crJ0jrwW5OT/Spend-Anomaly-Detection?node-id=4-2&p=f&t=DpSlInsdz0KKChrM-0">Figma Designs</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ujjwal-lang/Spend_Anomaly_Detection/tree/main/docs/architecture">Architecture</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ujjwal-lang/Spend_Anomaly_Detection/tree/main/docs/operations">Rollout & Model Lifecycle</a>
</p>

---

## 1. The Problem

Expense misuse is difficult to catch by reviewing transactions one at a time. Patterns often emerge across an employee's spending history, peer behaviour, merchant context, policy limits, and reimbursement/card channels.

A naive alerting system can make the problem worse: too many low-quality alerts train finance teams to ignore the signal.

This product concept focuses on **early, explainable, person-centric detection**. It groups related events into a case, assigns one accountable reviewer, routes alerts by severity, and uses reviewer outcomes to improve detection quality.

## 2. Product Thesis

A spend alert is valuable only when a reviewer can understand **who, what, how much, why, and what to do next** — and can trust that it is not one more noisy notification.

### Design Principles

1. **Score and explain.** Each case has a 0–100 risk score and up to three evidence-backed contributing factors.
2. **Track the person, not only the transaction.** Related events are grouped into one employee-level case per pattern.
3. **Graduate the response.** Low-severity signals go to a digest; only high-severity alerts interrupt.
4. **Keep a human in control.** The product never independently accuses an employee, freezes a card, or claws back money.
5. **Make feedback operational.** Resolution codes feed detector tuning, pause suggestions, and labelled examples.
6. **Prove thresholds before release.** Four-week shadow mode and 90-day backtest previews precede live changes.
7. **Audit by default.** Decisions, evidence access, notifications, and configuration changes are recorded in an append-only, tamper-evident trail.

## 3. Explore the Project

| Resource | Description |
|---|---|
| [Interactive Prototype](https://ujjwal-lang.github.io/Spend_Anomaly_Detection/) | Multi-channel front-end simulation |
| [Figma Designs](https://www.figma.com/design/DL1JfeZq3S0crJ0jrwW5OT/Spend-Anomaly-Detection?node-id=4-2&p=f&t=DpSlInsdz0KKChrM-0) | Product screens, user journeys and interaction designs |
| [Product Requirements (PRD)](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/source-research-prd-nfrs.pdf) | Problem definition, scope, requirements and product decisions |
| [Detector Specifications](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/product/detector-specifications.md) | Detection logic, signals and safeguards |
| [User Stories & Acceptance Criteria](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/product/user-stories-and-acceptance-criteria.md) | Functional requirements and expected behaviour |
| [Metrics & Alert Policy](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/product/metrics-and-alert-policy.md) | Success metrics, severity thresholds and alert policies |
| [System Architecture](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/architecture/system-architecture.md) | Proposed architecture and system flow |
| [Domain Model](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/architecture/domain-model) | Core entities and relationships |
| [Research Synthesis](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/%20research/research-synthesis.md) | Research findings and product implications |
| [Rollout & Model Lifecycle](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/operations/rollout-and-model-lifecycle) | Rollout gates, monitoring and model lifecycle |
| [Risks & Open Questions](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/operations/risks-and-open-questions) | Product, operational and implementation risks |
| [Original Research, PRD & NFRs](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/source-research-prd-nfrs.pdf) | Source document for this project |

## 4. What Is in This Repository?

| Area | Contents |
|---|---|
| Interactive prototype | A single-page, multi-channel simulation covering email, Slack/Teams and in-app experiences |
| Product definition | Problem, goals/non-goals, users, four detector concepts, user stories and acceptance criteria |
| Research | Transferable patterns from payments risk, identity protection, AML, security operations and expense-audit products |
| Architecture | Proposed logical architecture, event flow, domain entities and AI/ML boundaries |
| Operations | Alert-quality targets, escalation, feedback loop, model lifecycle, rollout gates and risks |
| Source material | Original research/PRD/NFR PDF supplied with this project |

## 5. Interactive Prototype

The prototype is a **front-end interaction simulation**, not a production application or a connected expense platform.

### What You Can Explore

1. Switch between **Email**, **Slack / Teams**, and **In-app** experiences.
2. Explore how the same sample case synchronises across channels.
3. Test acknowledgement, escalation, employee context requests and replies.
4. Explore temporary holds, case resolution, and detector-quality/backtest concepts where surfaced in the UI.
5. Use the prototype's reset control to restore the demo state.

**Prototype access:** [Open the interactive prototype](https://ujjwal-lang.github.io/Spend_Anomaly_Detection/).

The prototype uses illustrative/sample data and browser-side state. Some AI-assisted actions may depend on an available runtime capability; the core experience should be evaluated as a UX simulation.

It does not connect to a real card issuer, HRIS, expense platform, messaging workspace, or notification service.

## 6. Product Design & UX

The Figma file contains the product screens, user journeys and interaction designs for the Spend Anomaly Detection experience.

**[Open the complete Figma design →](https://www.figma.com/design/DL1JfeZq3S0crJ0jrwW5OT/Spend-Anomaly-Detection?node-id=4-2&p=f&t=DpSlInsdz0KKChrM-0)**

### Key Design Areas

- **Alert Management:** Identifying, prioritising and reviewing spend anomalies.
- **Investigation:** Understanding the transaction, anomaly signals and contributing factors.
- **Employee Context:** Requesting explanations and supporting evidence.
- **Resolution:** Recording investigation outcomes and taking appropriate actions.
- **Notifications:** Delivering consistent experiences across email, Slack/Teams and the web application.

### Design Principles

- Explainability over black-box risk scores.
- Actionable alerts over excessive notifications.
- Human-led decisions rather than automated accusations.
- Consistent investigation state across communication channels.
- Auditability throughout the investigation lifecycle.

## 7. V1 Scope

### Four Detection Patterns

| Detector | Core Signal | Important Safeguard |
|---|---|---|
| Sudden spend spike | Employee's 7-/30-day category spend versus trailing 90-day baseline and peer percentile | Robust median/MAD baseline; pre-approved events and role changes handled explicitly |
| Approval / receipt threshold gaming | Repeated near-limit transactions or related purchases split below a limit | A single near-limit purchase never alerts by itself |
| Duplicate or reused claims | Exact/near-duplicate card and reimbursement records, or reused receipt images | Split bills and legitimate recurring subscriptions are accounted for |
| Out-of-pattern merchant or context | Combination of unusual category, risk category, timing and location signals | Weak signals are combined; low severity by default |

See [Detector Specifications](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/product/detector-specifications.md) for detailed logic and examples from the product brief.

### Severity and Routing

| Risk Score | Severity | Default Channel | Escalation |
|---:|---|---|---|
| 80–100 | High | Email + in-app (+ connected Slack/Teams) | Yes |
| 60–79 | Medium | In-app inbox | If not acknowledged within 1 business day |
| 40–59 | Low | Daily digest | No; expires after 14 days |
| Below 40 | Logged only | None | No |

High alerts are delivered within five minutes at the 95th percentile.

The reviewer alert budget is a median of no more than eight alerts per business day, with a hard cap of 15 and overflow moved to the digest.

## 8. Success Measures

**North Star:** Amount at risk resolved within seven days of the first anomalous transaction.

| Measure | Target |
|---|---:|
| Useful-alert rate | ≥40% at launch; ≥60% by month 6 |
| High-alert acknowledgement | ≥90% within four business hours |
| Median time to reviewer decision | ≤1 business day |
| Reviewer alert volume | Median ≤8 per business day; hard cap 15 |
| Detection coverage | ≥90% on planted test scenarios |
| Reviewer trust | ≥4/5 for “these alerts are worth my time” |
| Amount recovered or prevented vs. annual feature cost | ≥5× |

A detector below 25% useful-alert rate for two consecutive weeks is moved to digest-only and flagged for controller review.

Guardrails also cover unreviewed expiry, upheld employee complaints, and unexplained alert-rate disparities.

## 9. Proposed System Architecture

```mermaid
flowchart LR
    A[Card + expense + reimbursement events] --> B[Ingestion & normalisation]
    B --> C[Feature / baseline service]
    C --> D[Four detector families]
    D --> E[Risk scoring & evidence]
    E --> F[Case grouping + owner routing]
    F --> G[Notification orchestration]
    G --> H[Email / Slack-Teams / In-app]
    H --> I[Finance investigation + human decision]
    I --> J[Resolution feedback + audit log]
    J --> C
    J --> K[Model monitoring & backtesting]
    K --> D
```

This is a **proposed logical architecture**, not an implementation claim.

The repository currently contains the product definition and front-end prototype; production services, integrations, datasets and model training are not included.

## 10. AI: Where It Helps — and Where It Does Not

### Potential AI/ML Applications

- **Behavioural baselines and anomaly scoring:** Identify deviations from employee and peer patterns.
- **Receipt similarity:** Compare visual fingerprints to identify reused receipt images.
- **Reviewer-facing explanation:** A language model converts structured detector evidence into concise plain language.

### Human Oversight and AI Guardrails

The LLM is not the risk authority. It must not invent evidence, change scores, or make employment/financial decisions.

Its output is grounded in structured factors and checked against source values.

Protected attributes are excluded from model features; fairness is monitored across comparable groups.

## 11. Repository Structure

```text
.
├── README.md
├── prototype/
│   └── index.html
├── docs/
│   ├── source-research-prd-nfrs.pdf
│   ├── product/
│   │   ├── product-requirements.md
│   │   ├── detector-specifications.md
│   │   ├── user-stories-and-acceptance-criteria.md
│   │   └── metrics-and-alert-policy.md
│   ├── research/
│   │   └── research-synthesis.md
│   ├── architecture/
│   │   ├── system-architecture.md
│   │   └── domain-model.md
│   └── operations/
│       ├── rollout-and-model-lifecycle.md
│       └── risks-and-open-questions.md
└── .gitignore
```

## 12. Roadmap

- [x] Research synthesis and product framing
- [x] PRD, detector logic, NFRs and acceptance criteria
- [x] Interactive multi-channel prototype
- [ ] Validate workflows with finance reviewers and controllers
- [ ] Build a labelled historical transaction evaluation set
- [ ] Implement ingestion, case management, audit and notification services
- [ ] Run four-week shadow mode with design partners
- [ ] Release detectors independently after quality gates pass

## 13. Important Limitations

- This is a portfolio/product-design project, not a fraud-detection product ready for customer use.
- The statistics in the source research are secondary research and should be checked against primary reports before external publication.
- Detector thresholds and ₹ examples are configurable product defaults, not universal policy recommendations.
- Legal interpretation of DPDP Act/GDPR, employee notice, retention, and audit obligations requires jurisdiction-specific counsel.
- No real employee, transaction, receipt, or financial data should be added to this public repository.

## 14. Source of Truth

The detailed source document is [**Original Research, PRD & NFRs**](https://github.com/ujjwal-lang/Spend_Anomaly_Detection/blob/main/docs/source-research-prd-nfrs.pdf).

This repository reorganises and summarises that work for discoverability; it does not replace the source document.

The prototype is preserved in [prototype/index.html](https://ujjwal-lang.github.io/Spend_Anomaly_Detection/).

---

<p align="center">
  <em>Built as a product-management portfolio project. Product scope and targets reflect the accompanying research/PRD document; architecture diagrams are proposed design artefacts.</em>
</p>
