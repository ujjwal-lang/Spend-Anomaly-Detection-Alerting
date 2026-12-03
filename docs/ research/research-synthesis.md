# Research synthesis

## Research question

How might an expense-management product detect costly spend anomalies earlier while preserving reviewer trust and keeping finance workload manageable?

The source research reviews adjacent domains that have already developed patterns for risk scoring, case management, feedback and alert routing.

## Transferable patterns

| Adjacent domain | Pattern observed in source research | Product application |
|---|---|---|
| Payments fraud / Stripe Radar | Per-event risk score, risk insights, allow/review/block, historical rule testing | 0–100 score, explainability panel, severity tiers and 90-day backtest |
| Account takeover / Microsoft Entra ID Protection | Separate user and event risk; feedback distinguishes compromised, safe and harmless | Employee-level plus transaction-level risk; three resolution codes; relearn baseline after legitimate role changes |
| AML transaction monitoring | Case management; structuring patterns; threshold proximity alone is not enough | Near-limit detector requires repetition or splitting; one near-limit transaction never alerts |
| Security operations / on-call | Escalation timeouts, acknowledgement and incident grouping; low urgency does not page | Escalation ladder only for High; one open case per employee/pattern; reviewer alert budget |
| Expense-audit incumbents | Monitor transactions, identify repeat offenders and inspect receipt authenticity | Person-centric risk history and receipt image matching in V1 |

## Product principles derived from research

1. Score and explain: bare flags are ignored.
2. Track the person, not just the event: repeat behaviour and case grouping reduce fragments.
3. Graduate response: most anomalies belong in a digest, not an interruptive page.
4. Feedback is product data: reviewer outcomes should tune or suppress detectors.
5. Prove thresholds before shipping: shadow mode and backtests are release controls.
6. Escalation is a policy: owner, backup, timeout and final escalation are defined in advance.

## Important interpretation notes

- The source research states that most flagged spend may be honest error or policy drift, not fraud. Copy therefore uses “unusual activity” and avoids accusatory language.
- Figures in the source include secondary summaries and directional findings. The source document itself recommends checking primary reports before quoting externally.
- Historical Oversight findings (2014–2017) are directional, not current universal benchmarks.
- The research's central product risk is alert noise. A system can detect more anomalies and still fail if reviewers stop trusting it.

## Evidence and provenance

The original 26-page research, PRD and NFR document is included at [`../source-research-prd-nfrs.pdf`](../source-research-prd-nfrs.pdf). This synthesis intentionally summarises the supplied research rather than presenting its secondary statistics as independently re-verified facts.
