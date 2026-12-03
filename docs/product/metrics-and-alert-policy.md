# Metrics and alert policy

## North Star

**Amount at risk resolved within seven days of the first anomalous transaction.** This combines early detection with timely human action and cannot be inflated simply by sending more alerts.

## Product outcomes (first two quarters after GA)

| Key result | Target |
|---|---:|
| Median time from first anomalous transaction to reviewer decision | ≤1 business day |
| Useful-alert rate across detectors | ≥60% |
| High alerts acknowledged within four business hours | ≥90% |
| Confirmed amount recovered/prevented vs annual feature cost per tenant | ≥5× |
| Reviewer response to “these alerts are worth my time” | ≥4/5 |

## Alert quality and workload

| Metric | Target / policy |
|---|---|
| Useful-alert rate | ≥40% at launch; ≥60% by month 6 |
| False-positive rate (“Not unusual”) | ≤60% at launch; ≤40% by month 6 |
| Detector floor | <25% useful for 2 consecutive weeks → digest-only; notify controller |
| Population alert rate | ≤1% of active employees with any alert in a week |
| Reviewer volume | Median ≤8 per business day; hard cap 15; overflow to digest |
| Detection coverage | ≥90% of planted scenarios; at least 50 scenarios per detector |
| Card High delivery | ≤5 min p95 |
| Card Medium delivery | ≤15 min p95 |
| Reimbursement alert | ≤5 min p95 from claim submission, before approver opens report |
| Window-based detector refresh | Hourly |
| Low-alert digest | 09:00 in reviewer timezone |

**Useful alert** = “Confirmed issue” plus “Expected” cases that should not have been caught by an existing pause rule. “Not unusual” is a false positive.

## Escalation policy

- High: if unacknowledged after four business hours, notify backup and re-notify original owner; continue the configured escalation ladder to controller.
- Medium: backup after one business day; controller after three business days without acknowledgement.
- Low: no escalation; expire after 14 days and log expiry.
- Acknowledged but not closed: re-notify owner after two business days.
- Out-of-office: route directly to Level 1.
- Use reviewer timezone and tenant holiday calendar.

## Guardrails that pause a detector

- Median exceeds eight alerts per reviewer/day.
- More than 10% of alerts expire unreviewed.
- Any upheld formal complaint from a flagged employee.
- Unexplained alert-rate disparity >2× between comparable groups.

## Business metrics

- Share of eligible tenants enabling at least two detectors.
- Attachment to premium tier.
- 12-month net revenue retention for adopters versus non-adopters.
- Share of sales calls citing spend controls as a reason to buy.
