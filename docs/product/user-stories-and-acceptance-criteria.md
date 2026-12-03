# User stories and acceptance criteria

## Prioritised user stories

| ID | User | Story | Priority |
|---|---|---|---|
| US-1 | Finance reviewer | Receive High alert by email and in-app within minutes, with amount at stake and reason | P0 |
| US-2 | Finance reviewer | Open one investigation screen with timeline, baseline chart, related transactions, receipts and past cases | P0 |
| US-3 | Finance reviewer | Close a case with one of three resolution codes and reason in ≤2 clicks | P0 |
| US-4 | Finance reviewer | Related events for the same employee arrive in one case | P0 |
| US-5 | Finance reviewer | Pause similar alerts for an employee until a date, with reason | P0 |
| US-6 | Finance reviewer | Send a neutral, pre-written context request from the case | P1 |
| US-7 | Finance reviewer | Place temporary hold on card/reimbursement, with reason recorded | P1 |
| US-8 | Finance controller | Receive automatic escalation when a High alert remains unacknowledged | P0 |
| US-9 | Finance controller | See weekly detector precision, volume and median time to resolve | P1 |
| US-10 | Finance controller | Preview 90-day impact of threshold changes before saving | P1 |
| US-11 | Internal auditor | Export full tamper-evident history of any case | P0 |
| US-12 | Flagged employee | Receive neutral request and reply with explanation and attachments | P1 |

## Acceptance criteria: actionable alert

An alert is delivered only when it passes all ten checks. Otherwise it is held back and logged for tuning.

| ID | Criterion | Verification |
|---|---|---|
| A1 | Who: employee, team, cost centre and approver | 100% populated in 200-alert test set |
| A2 | What/how much: involved transactions and total at stake | Total equals linked transaction sum |
| A3 | Why: top three factors with baseline comparisons | No score without at least one factor; reading-ease score ≥60 |
| A4 | Evidence: receipts, applicable policy limit, prior cases | Investigation screen loads linked items ≤2s at p95 |
| A5 | One owner, no conflict of interest | Routing test suite passes |
| A6 | One next step; closure ≤2 clicks | Median triage time <90 seconds in usability test |
| A7 | No duplicate cases | Burst of 10 split transactions produces one case |
| A8 | Correct channel for severity | Channel matrix passes end-to-end tests |
| A9 | Neutral wording | Copy linter blocks “fraud” and “suspicious” in titles/employee text |
| A10 | Reproducibility: model/rule version, inputs and thresholds stored | Replay yields same score within ±1 point |

## Key acceptance scenarios

1. **Unacknowledged High:** after four business hours, backup reviewer and original owner are notified; both events are audited.
2. **Active pause:** if an Expected case has a pause through 14 Nov, a matching event on 13 Nov is not sent as a new alert and is logged against the pause.
3. **Repeated Expected:** after three Expected closures for the same employee/detector in 30 days, suggest a standing pause that requires controller approval.
4. **Controller conflict:** if the finance controller is the flagged employee, route to designated alternate (CFO or internal audit), not the controller's team.

## Definition of noise

An alert is noise if it is closed as “Not unusual”, or if it is “Expected” but an existing pause/allow-list should already have covered it. Detector noise rate = noise alerts / all closed alerts.
