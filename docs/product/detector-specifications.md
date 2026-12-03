# Detector specifications

All monetary thresholds below are configurable defaults in Indian rupees. Each detector can use employee history, peer cohort (same role, department and location), and applicable policy limits. New employees with insufficient history use peer comparisons until an employee baseline is available.

## 1. Sudden spend spike

**Purpose:** catch an employee's category spend jumping above both their own normal behaviour and peers.

- Compare 7-day and 30-day spend by category with trailing 90-day baseline.
- Use robust z-score based on median and median absolute deviation (MAD), reducing distortion from a single large legitimate purchase.
- Fire only when all conditions hold:
  - robust z-score ≥3.5;
  - absolute increase ≥₹25,000;
  - spend exceeds peer-group 95th percentile.
- Employees with under 60 days of history use peer-only comparison.
- High if excess exceeds 3× employee approval limit or z-score ≥6; Medium otherwise.
- Suppress/adjust for pre-approved travel/events and quarter-end conferences; role change triggers baseline relearning.

**Illustrative example:** usual weekly spend ₹18,000; ₹92,000 in five days, 70% at electronics merchants. Explanation: “5.1× usual weekly spend; peer 95th percentile is ₹31,000.”

## 2. Approval / receipt threshold gaming

**Purpose:** detect repeated near-limit claims or purchases split to stay below an approval threshold.

**Repetition path**
- At least 3 transactions in 30 days at 90–99.9% of an applicable approval, receipt-required or per-diem limit.
- Employee's rate in that band is at least 3× peer-group rate.

**Splitting path**
- At least 2 transactions at same merchant/merchant group within 48 hours.
- Each is below the limit, but combined amount exceeds it.

A single near-limit transaction never alerts by itself. High for a split that exceeds an approval limit; Medium for repetition.

**Safeguards:** use merchant-wide pricing only as context, never as a standalone suppressor. Compare prices with independent market benchmarks where possible; examine repeated employee–merchant patterns, procurement requirement, pre-purchase approval authority and supporting evidence. Merchant pricing must not override split signals, unexplained inflation, collusion indicators or other independent risk.

**Illustrative example:** two ₹48,500 laptop purchases on the same day at one retailer against a ₹50,000 approval limit.

## 3. Duplicate or reused claims

**Purpose:** detect the same spend claimed twice across channels or by multiple employees.

- Exact duplicate: same amount, date and merchant on card feed and reimbursement claim.
- Near duplicate: amount within ±1%, date within ±3 days and fuzzy merchant-name match.
- Reused receipt: compare perceptual image fingerprints across reports and employees.
- High for cross-channel exact duplicate or one receipt claimed by two employees.
- Medium for near duplicates.

**Safeguards:** detect legitimate split bills when claimed amounts sum to receipt total; allow-list recurring subscriptions where appropriate.

**Illustrative example:** ₹6,200 client dinner paid by corporate card, followed by reimbursement of the same receipt nine days later.

## 4. Out-of-pattern merchant or context

**Purpose:** combine weak signals that are not reliable in isolation.

Signals:
- First use of a merchant category used by fewer than 2% of the employee's peers.
- High-risk category (examples in the brief: gift cards, electronics, jewellery, liquor or cash-like merchants).
- Weekend/holiday timing unusual for this employee.
- Location inconsistent with approved travel or employee's home city (“impossible travel” style check).

Low by default. Medium/High only when a high-risk category combines with a material amount or another open case.

**Illustrative example:** ₹40,000 gift-card purchase at 23:40 on Sunday by a back-office employee with no travel booked.

**Safeguard:** role-level allow-list for legitimate activity such as event teams buying client gifts.

## Shared scoring and explanation

Each detector contributes to a combined 0–100 risk score. Severity follows the score bands in [Metrics and alert policy](metrics-and-alert-policy.md). Every alert shows its top three contributing factors and the model/rule version. The language model may phrase structured evidence for readability, but must not originate risk factors or numbers; an automated check rejects summaries whose numbers do not match source values.

## V1 boundary

Receipt similarity/reuse is in scope; detecting whether a receipt is synthetically AI-generated is explicitly a later capability. The system does not autonomously accuse, block, freeze, or claw back.
