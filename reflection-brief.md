# Reflection Brief — Evaluation and Observability Capstone

**Name:** Charish
**Date:** 2026-12-02

> Ground every answer in your own run. When a question asks for a number, file name, or line, paste
> it from your artifacts — a reviewer should be able to find it. Answers that are correct in the
> abstract but cite nothing do not meet the bar. Keep it short and specific.

---

## 0. Environment

| Field | Value |
|---|---|
| OS & version | `Linux e47d038f29db56f440fafdfe9362a2f713a5c348-59dc9559d8-9m5xm 6.6.97+ #1 SMP Fri Aug 22 11:53:37 UTC 2025 x86_64 GNU/Linux` (`capstone-submission/environment.txt`) |
| Python version | `Python 3.13.0` (`capstone-submission/environment.txt`) |
| Date run | `2026-12-01` / `2026-12-02` |
| Ran any system live? (which) | Yes — System 1 (`policy-extractor` pipeline and perturbation `POL-2025-999.txt`) and System 2 (`mortgage-extract --mode record --model claude-haiku-4-5-20251001` on `income_sum_corrected.txt`) via `https://claude.vocareum.com` |

---

## 1. Validated, routed pipeline

| Evidence | Value |
|---|---|
| Passing test count | `45 passed, 3 failed` (`capstone-submission/01-policy-pipeline/tests.txt`; the 3 `@pytest.mark.live` tests failed with `anthropic.AuthenticationError: Error code: 401` when `ANTHROPIC_API_KEY` was exported) |
| Routing output file | `capstone-submission/01-policy-pipeline/routing_decisions.json` |
| auto_approve / human_review / spot_check counts | `0` / `9` / `0` (`9` records in `capstone-submission/01-policy-pipeline/routing_decisions.json`, all with `"decision": "human_review"`) |

**1a. Retry boundary.** From your perturbation run (a required field removed), paste the escalation
record. How many API calls did the system make, and why is retrying a futile case worse than
escalating it?

> From `capstone-submission/perturbation-system1-run.txt`:
> ```json
> {
>   "category": "missing_source",
>   "detected_pattern": "premium_amount_absent",
>   "field": "premium_amount",
>   "kind": "escalation",
>   "policy_id": "POL-2025-999",
>   "reason": "Field 'premium_amount' returned null — the source document does not contain this information. Retry is futile; escalate to human review."
> }
> ```
> The perturbation run log (`capstone-submission/perturbation-system1-run.txt`) shows one `POST https://claude.vocareum.com/v1/messages "HTTP/1.1 200 OK"` call followed by `validation_failed` and the escalation record. Retrying when the required source text was removed wastes API calls, latency, and tokens without recovering missing text—or increases the risk of hallucinating or forcing a non-existent value—whereas escalating immediately hands the missing field to human review.

**1b. Reading the router.** Pick one `human_review` record from your routing output. Which of the
three signals (confidence, reviewer, integration) sent it to a human? If you had trusted the model's
confidence alone, what would have happened?

> In `capstone-submission/01-policy-pipeline/routing_decisions.json`, record `POL-2025-001` has `"decision": "human_review"`, `"fields_below_threshold": []`, `"integration_failures": []`, `"reason": "reviewer_disagreement=['coverage_limit', 'deductible']"`, and `"reviewer_disagreements": ["coverage_limit", "deductible"]`. Independent reviewer disagreement (`reviewer`) sent it to `human_review` even though confidence scores were high (`0.95` on `coverage_limit` and `1.0` on `deductible`). Trusting model confidence alone would have missed the reviewer disagreement on `coverage_limit` and `deductible`.

**1c. Where the aggregate lies.** Run the calibration snippet. Quote the one cell whose accuracy lags
its confidence, plus the overall figure. What does slicing by `policy_type × field` catch that a
single number hides?

> From `capstone-submission/01-policy-pipeline/calibration-report.txt`:
> - Lagging cell: `umbrella  exclusions      n=2 conf=0.93 acc=0.00 brier=0.865`
> - Overall figure: `OVERALL brier=0.291`
> Slicing by `policy_type × field` exposes high-confidence blind spots on specific combinations—such as `umbrella` `exclusions` (`0.93` confidence vs. `0.00` accuracy)—that get masked when rolled up into a single aggregate score (`OVERALL brier=0.291`) alongside low-error cells like `auto`/`premium_amount` (`0.003` Brier) or `home`/`deductible` (`0.010` Brier).

---

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
|---|---|
| Passing test count | `23 passed` (`2 failed` in `pytest tests/ -v`: `test_ac_02_05_default_model_is_haiku_and_overridable` and `test_ac_03_03_missing_bonus_returns_none`) |
| Document run | `fixtures/documents/income_sum_mismatch.txt` (`capstone-submission/02-mortgage-extraction/discrepancy-run.txt`) and `fixtures/documents/income_sum_corrected.txt` (`capstone-submission/perturbation-system2-run.txt`) |
| Classified type | `income_verification` (`mortgage_extractor.pipeline: classify: model=claude-haiku-4-5-20251001 in=1612 out=93 type=income_verification`) |

**2a. Two guarantees.** Paste your discrepancy-run output. Tool use already forces valid JSON, yet the
validator still catches a bad sum. Why are these two different guarantees? Name one error each cannot
catch.

> From `capstone-submission/02-mortgage-extraction/discrepancy-run.txt`:
> ```json
>   "validation": {
>     "consistent": false,
>     "discrepancies": [
>       {
>         "field": "total_monthly_income",
>         "calculated": 9642.17,
>         "stated": 10892.17,
>         "delta": -1250.0
>       }
>     ]
>   }
> ```
> Schema/tool validation checks *structural shape and field types* (valid JSON and allowed types), whereas the mathematical validator checks *cross-field arithmetic consistency* (`calculated` `9642.17` vs. `stated` `10892.17`, `delta` `-1250.0`). Schema/type validation cannot catch arithmetic discrepancies between valid floats; a sum check cannot catch an incorrect `document_type` classification or a type violation such as a string where a number is required.

**2b. Refusing to fabricate.** Run on a document missing a field. Paste that field's output. Why null
instead of an invented value? Point to the schema choice that allows it.

> From `capstone-submission/02-mortgage-extraction/discrepancy-run.txt`: `"bonus_ytd": null` (and in `perturbation-system2-run.txt`: `"coborrower_name": null`, `"bonus_ytd": null`). In `mortgage_extractor/models.py`, optional/nullable fields use `| None = None` (such as `bonus_ytd: float | None = None` on `Income` and `amount: float | None = None` on `Loan`), allowing `null` when absent instead of inventing a number.

**2c. Normalization.** Quote one field where the source text and extracted value differ in format
("about 2,400 sq ft" → `2400`). Why normalize at extraction time rather than downstream?

> In `capstone-submission/perturbation-system2-run.txt` and `discrepancy-run.txt`, the paystub text contains comma-formatted currency (`10,892.17` / `9,642.17`) while the extracted JSON normalizes it to a numeric float (`"stated_monthly_total": 10892.17` / `9642.17`). Normalizing at extraction time provides clean, typed numbers in one place for downstream validators and consumers instead of duplicating ad-hoc string/comma parsing across every consumer.

---

## 3. Multi-source synthesis

| Evidence | Value |
|---|---|
| Passing test count | `34 passed in 54.26s` (`capstone-submission/03-supply-chain/tests.txt`) |
| Briefing file | `capstone-submission/03-supply-chain/investigation-run.txt` |
| Section the conflict landed in | `## Contested` (`on_time_delivery_rate  _[2 sources, conflicting]_  ⚠️ ESCALATE`) |

**3a. Annotate, don't arbitrate.** Quote one conflicting-metric pair from your briefing — both values,
sources, dates. Give one way a reader is better served by the preserved conflict than by a single
reconciled number.

> From `capstone-submission/03-supply-chain/investigation-run.txt` under `## Contested` (`on_time_delivery_rate`):
> - `95.0 percent — supplier_audit (as of 2026-04-10)`
> - `78.0 percent — logistics (as of 2026-04-05)`
> Preserving both values lets a reviewer see the 17-percentage-point disagreement and compare the two sources/dates directly instead of relying on a single reconciled number that hides the conflict.

**3b. Source goes dark.** Run with `--simulate-timeout`. Paste the part of the briefing showing the
failed source. How is "unreachable" handled differently from "nothing to report," and why does the run
still finish?

> From `capstone-submission/03-supply-chain/timeout-run.txt`:
> ```markdown
> > Sources unavailable: logistics unavailable (timeout)
> ...
> ## Incomplete
> ### late_shipment_count  _[missing source: timeout reading logistics]_
> - missing source: timeout reading logistics
> ```
> An unreachable/timed-out source is recorded as an unavailable/incomplete collection gap (`logistics unavailable (timeout)` / `timeout reading logistics`), whereas "nothing to report" means a reachable source returned no findings/data; handling source timeouts per source lets the run finish using the remaining sources.

**3c. Dates as a guardrail.** Quote two claims about the same supplier with different dates. How does
requiring a date stop a time difference from reading as a contradiction?

> From `capstone-submission/03-supply-chain/investigation-run.txt`:
> - `A company named 'Meridian' is facing supplier financial distress, having drawn down emergency credit, missed subcontractor payments, and retained restructuring advisers. (industry_news, 2026-03-09)`
> - `A 72-hour dockworker strike at the Port of Long Beach beginning March 16, 2026 stranded Meridian Components' inbound container shipments, delaying customer deliveries by an estimated five to nine days. (industry_news, 2026-03-17)`
> Requiring dates anchors each claim to its timestamp (`2026-03-09` vs. `2026-03-17`), showing when each event occurred so differences over time are not misread as a single-point-in-time contradiction.

---

## 4. Synthesis

**4a. One principle.** Name the single moment in your runs (system + artifact) where *evaluate the
output, don't trust the model's word* most clearly caught something a trusting design would have
shipped.

> System 1 perturbation run (`capstone-submission/perturbation-system1-run.txt` on `POL-2025-999.txt`): output validation caught that `premium_amount` was missing from the source document and emitted a `missing_source` escalation (`"detected_pattern": "premium_amount_absent"`) instead of letting an unverified extraction pass through.

**4b. Confidence ≠ correctness.** Pick the system where this mattered most, and explain why using
something you observed.

> System 1 (`capstone-submission/01-policy-pipeline/calibration-report.txt`): `umbrella  exclusions      n=2 conf=0.93 acc=0.00 brier=0.865` shows `0.93` confidence alongside `0.00` accuracy, demonstrating that high confidence does not guarantee correctness.

**4c. Apply it.** Describe a real workflow where an LLM pulls structured results from messy input.
Which pattern — validated retry with escalation, independent review with deterministic routing, or
provenance-preserving conflict annotation — would you reach for first, and what would you instrument
to know when it broke?

> For extracting structured fields from messy invoices/documents, I would reach first for **validated retry with escalation** (paired with schema and arithmetic consistency checks) and instrument per-field validation error rates, escalation counts by category (such as `missing_source`), and confidence vs. post-validation accuracy per field.