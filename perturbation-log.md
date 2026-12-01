# Perturbation Log

For each system, make one deliberate change to an input or configuration, predict the outcome, run
it, and record what actually happened. See the starters in the Instructions, or design your own (your
own experiment earns more credit).

---

### System 1 — validated, routed pipeline

- **Change I made (file + what I changed):** Created `data/policies/POL-2025-999.txt` from `data/policies/POL-2025-001.txt` and stripped the `PREMIUM SUMMARY` through `Payment Plan` block using `sed` so `premium_amount` has no supporting text in the source document.
- **Command I ran:** `.venv/bin/policy-extractor extract data/policies/POL-2025-999.txt --policy-id POL-2025-999`
- **What I predicted:** Extraction will fail to populate `premium_amount` from the truncated document and emit a human-review escalation instead of repeating futile retries.
- **What actually happened (paste the key output line):** `{"category": "missing_source", "detected_pattern": "premium_amount_absent", "field": "premium_amount", "kind": "escalation", "policy_id": "POL-2025-999", "reason": "Field 'premium_amount' returned null \u2014 the source document does not contain this information. Retry is futile; escalate to human review."}`
- **How this differs from the unperturbed run:** Unlike the full `POL-2025-001.txt` input where the premium summary section is present, removing that block triggers `validation_failed` and escalates `premium_amount` under `missing_source`.

---

### System 2 — schema-enforced two-pass extraction

- **Change I made (file + what I changed):** Created `fixtures/documents/income_sum_corrected.txt` from `fixtures/documents/income_sum_mismatch.txt` and changed `TOTAL MONTHLY EARNINGS` and `Gross Earnings (Monthly)` from `10,892.17` to `9,642.17` so the stated total matches the monthly earnings components (`5416.67 + 1250.0 + 2140.0 + 385.5 + 450.0 = 9642.17`).
- **Command I ran:** `.venv/bin/mortgage-extract fixtures/documents/income_sum_corrected.txt --mode record --model claude-haiku-4-5-20251001 -v`
- **What I predicted:** The pipeline will classify the document as `income_verification`, extract the monthly income breakdown with `stated_monthly_total` set to `9642.17`, and pass validation with zero discrepancies.
- **What actually happened (paste the key output line):** `"consistent": true, "discrepancies": []`
- **How this differs from the unperturbed run:** On `income_sum_mismatch.txt` (`discrepancy-run.txt`), `stated_monthly_total` (`10892.17`) disagreed with the sum (`9642.17`), returning `"consistent": false` with `delta: -1250.0` on `total_monthly_income`; on `income_sum_corrected.txt`, validation passes with `"consistent": true` and `"discrepancies": []`.

---

### System 3 — multi-source synthesis

- **Change I made (file + what I changed):** Passed `--simulate-timeout` to the offline investigation CLI for `meridian` to simulate a timeout from `logistics`.
- **Command I ran:** `.venv/bin/supply-chain-investigate meridian --offline --simulate-timeout`
- **What I predicted:** The coordinator will handle the simulated timeout without crashing and return a partial/degraded briefing rather than failing the run.
- **What actually happened (paste the key output line):** `> Sources unavailable: logistics unavailable (timeout)` (with `late_shipment_count` moved to `## Incomplete` under `_[missing source: timeout reading logistics]_` and `## Contested` becoming `_none_`).
- **How this differs from the unperturbed run:** In `investigation-run.txt` (without `--simulate-timeout`), `logistics` responds with `average_lead_time_days` (`12.0 days`, `2026-04-05`), `late_shipment_count` (`11.0 shipments`, `2026-04-05`), and `on_time_delivery_rate` (`78.0 percent`, `2026-04-05`), which creates the `on_time_delivery_rate` conflict (`95.0 percent` vs. `78.0 percent`) in `## Contested`; under `--simulate-timeout`, `logistics` is marked unavailable and `on_time_delivery_rate` drops to single-source (`95.0 percent` — `supplier_audit`) in `## Well-Established`.