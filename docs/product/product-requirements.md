# Product requirements document

## 1. Product summary

Spend Anomaly Detection & Alerting helps finance teams identify unusual employee spend patterns across corporate-card and reimbursement activity, then investigate and resolve those patterns through a single accountable case.

**Product outcome:** reduce the time between the first anomalous transaction and a human decision to under one business day without increasing net finance workload.

## 2. Problem statement

Transaction-by-transaction review misses patterns that become visible only across time, merchants, people, channels and policy limits. A system that simply emits more flags creates alert fatigue. Reviewers need a small number of contextual, explainable cases—not a stream of unprioritised transactions.

## 3. Goals

1. Detect four defined anomaly patterns within minutes for card spend and at reimbursement submission.
2. Give every delivered alert one owner, one evidence-backed reason and one recommended next step.
3. Keep alert volume within a reviewer budget and improve precision through feedback.
4. Produce an audit trail suitable for internal/statutory review without manual reconstruction.

## 4. Non-goals for V1

- Automatic card freezes or reimbursement clawbacks.
- Vendor/AP invoice fraud and payroll fraud.
- Synthetic/AI-generated receipt detection (receipt similarity/reuse is in scope; synthetic detection is a later roadmap item).
- Contacting an employee before a reviewer decides to request context.

## 5. Users and access

| Role | Need | Access / routing |
|---|---|---|
| Finance reviewer | Triage and investigate cases | Primary owner, assigned by cost centre; full case |
| Backup reviewer | Cover absence or escalation | Full case on escalation |
| Finance controller | Own escalation and detector tuning | Full case, configurations and weekly quality view |
| Line manager | Provide context when asked | Only information shared by reviewer |
| Internal audit / compliance | Verify decisions and controls | Read-only access and export |
| Flagged employee | Explain context and attach evidence | Own request thread only |

**Conflict-of-interest rule:** never route an alert to the flagged employee, someone reporting to them, or someone whose spend they approve. If the flagged person is in finance or is an approver, route to the controller; if the controller is flagged, route to a designated alternate (CFO or internal audit).

## 6. V1 detector set

1. Sudden spend spike.
2. Approval / receipt threshold gaming.
3. Duplicate or reused claims.
4. Out-of-pattern merchant or context.

Detailed definitions and safeguards live in [Detector specifications](detector-specifications.md).

## 7. Alert experience

Every case should contain:
- Employee, team, cost centre and approver.
- Transactions involved and total amount at stake.
- Risk score (0–100), severity and top three contributing factors with baseline comparisons.
- Supporting receipts, applicable policy limit and links to prior cases.
- Exactly one accountable reviewer.
- One recommended next step.
- Detector/rule version and reproducible input/threshold snapshot.

Use neutral wording such as “unusual activity”; do not label a person or transaction “fraud”. A case is evidence for review, not a verdict.

## 8. Severity and channels

| Score | Severity | Channel | Escalation |
|---:|---|---|---|
| 80–100 | High | Email + in-app; Slack/Teams if connected | Full escalation ladder |
| 60–79 | Medium | In-app inbox | Backup after 1 business day; controller after 3 |
| 40–59 | Low | Daily digest at 09:00 reviewer local time | Never; expires after 14 days |
| <40 | Logged only | None | None |

High: if unacknowledged after four business hours, notify backup and re-notify original owner; further escalation follows the configured ladder. An acknowledged but unresolved case is re-notified after two business days. Out-of-office owners route directly to Level 1. Business hours use reviewer timezone and tenant holiday calendar.

## 9. Reviewer actions

- Acknowledge and take ownership.
- Review timeline, related events, baseline, receipt and prior cases.
- Request neutral context from employee.
- Record employee reply and attachments.
- Place/release temporary hold with reason (human click required).
- Resolve with one of three codes and a required reason.
- Pause similar alerts until a specified expiry date.
- Reopen case where necessary.

## 10. Product constraints

- One open case per employee per pattern; matching events within 14 days join the case.
- Alert volume median ≤8 per reviewer/day, hard cap 15; overflow moves lowest-scoring Medium alerts to digest.
- Four-week shadow mode before any detector is customer-visible.
- Every threshold change has a 90-day backtest preview.
- Every consequential action and sensitive evidence access is audited.
- No protected attributes in model features.

## 11. Dependencies

Card and expense event feeds; reimbursement platform; employee/role/cost-centre directory; merchant normalisation; policy/approval-limit configuration; receipt storage; identity/SSO; email and optional Slack/Teams; audit export and tenant holiday calendars.

## 12. Open product decisions

- Mid-market (200–2,000 employees) or enterprise-first launch segment.
- Whether temporary card hold can be supported in beta depends on issuer APIs.
- Availability and quality of 12 months of design-partner history.
- Whether any tenant can expose alerts to line managers by default.
- Premium add-on versus inclusion in highest plan.
