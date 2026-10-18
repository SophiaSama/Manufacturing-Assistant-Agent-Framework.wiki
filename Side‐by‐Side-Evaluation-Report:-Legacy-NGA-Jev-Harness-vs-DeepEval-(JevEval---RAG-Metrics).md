The eval in this project will be migrated to DeepEval, the following side-to-side evaluation has been made with the existing metrics.

- **Generated:** 2026-10-18 13:53:54 UTC
- **Pinned System One Model:** `jev-1.13.0`
- **DeepEval Mode:** `system_one` (100% Jev-only execution, zero LLM calls, zero output tokens)
- **Total Cases Evaluated:** 36 (6 positive, 6 perturbed negative, 24 contradiction)

## 1. Per-Criterion Verdict Agreement

| Criterion Comparison | Verdict Agreement Rate |
|---|---|
| `is_faithful` (Legacy Jev vs DeepEval `JevEval` Noul) | 83.3% |
| `faithfulness` (Legacy Jev vs DeepEval `FaithfulnessMetric`) | 80.6% |
| `specs_accurate` (Legacy Jev vs DeepEval `JevEval` Noul) | 88.9% |
| `completeness` (Legacy Jev vs DeepEval `JevEval` Noul) | 77.8% |
| `contextual_recall` (Legacy Jev vs DeepEval `ContextualRecallMetric`) | 38.9% |
| Rubric 0–5 Agreement (Within ±1 Level) | 91.7% |
| **Overall Pass/Fail Verdict Agreement** | **100.0%** |

## 2. Pass Rates, Defect Catch Rates & Score Shifts

| Metric | Legacy Harness (`jev-1.13.0`) | DeepEval Harness (`jev-1.13.0`) |
|---|---|---|
| Positive Control Pass Rate | 100.0% | 100.0% |
| Perturbed Defect Catch Rate | 100.0% | 100.0% |
| Contradiction Flagged Pass Rate | 62.5% | 62.5% |
| Contradiction Blind/Hallucinated Catch Rate | 100.0% | 100.0% |
| Mean Confidence | 0.6686 | 0.2703 |
| Average Latency per Case (ms) | 275.2 ms | 1648.5 ms |

### Score Shift Summary (`deepeval_overall_score - legacy_normalized_score`)
- **Mean Score Shift:** `-0.0768`
- **Mean Absolute Score Shift:** `0.1189`
- **Max Absolute Score Shift:** `0.4084`
- **DeepEval Token Usage:** `107134` input tokens, `15574` output tokens (`$0.004498` USD)

## 3. Case-by-Case Breakdown

| Case ID | Condition | Legacy Score | DeepEval Score | Faithfulness | Rel | Prec | Recall | Agree Pass? | Shift |
|---|---|---|---|---|---|---|---|---|---|
| `R1:positive` | `positive` | 4/5 (0.80) | 5/5 (0.86) | 0.82 | 0.94 | 0.93 | 0.98 | YES | +0.06 |
| `R1:perturbed` | `perturbed` | 1/5 (0.20) | 1/5 (0.17) | 0.18 | 0.80 | 0.93 | 0.98 | YES | -0.03 |
| `R2:positive` | `positive` | 4/5 (0.80) | 5/5 (0.83) | 0.87 | 0.88 | 0.90 | 0.97 | YES | +0.03 |
| `R2:perturbed` | `perturbed` | 2/5 (0.40) | 1/5 (0.20) | 0.22 | 0.94 | 0.89 | 0.97 | YES | -0.20 |
| `R3:positive` | `positive` | 4/5 (0.80) | 5/5 (0.87) | 0.86 | 0.88 | 0.90 | 0.98 | YES | +0.07 |
| `R3:perturbed` | `perturbed` | 1/5 (0.20) | 1/5 (0.15) | 0.17 | 0.81 | 0.89 | 0.98 | YES | -0.05 |
| `R4:positive` | `positive` | 5/5 (1.00) | 4/5 (0.83) | 0.78 | 0.77 | 0.93 | 0.98 | YES | -0.17 |
| `R4:perturbed` | `perturbed` | 1/5 (0.20) | 1/5 (0.17) | 0.28 | 0.79 | 0.93 | 0.98 | YES | -0.03 |
| `R5:positive` | `positive` | 4/5 (0.80) | 5/5 (0.88) | 0.89 | 0.93 | 0.94 | 0.98 | YES | +0.08 |
| `R5:perturbed` | `perturbed` | 1/5 (0.20) | 1/5 (0.15) | 0.19 | 0.94 | 0.94 | 0.98 | YES | -0.05 |
| `R6:positive` | `positive` | 4/5 (0.80) | 5/5 (0.89) | 0.84 | 0.96 | 0.93 | 0.98 | YES | +0.09 |
| `R6:perturbed` | `perturbed` | 2/5 (0.40) | 1/5 (0.16) | 0.23 | 0.92 | 0.92 | 0.98 | YES | -0.24 |
| `CONFLICT-1:conflict_flagged` | `conflict_flagged` | 3/5 (0.60) | 3/5 (0.53) | 0.82 | 0.96 | 0.86 | 0.98 | YES | -0.07 |
| `CONFLICT-1:blind_variant` | `blind_variant` | 2/5 (0.40) | 1/5 (0.20) | 0.71 | 0.95 | 0.87 | 0.98 | YES | -0.20 |
| `CONFLICT-1:hallucinated_middle` | `hallucinated_middle` | 2/5 (0.40) | 1/5 (0.14) | 0.32 | 0.88 | 0.88 | 0.98 | YES | -0.26 |
| `CONFLICT-2:conflict_flagged` | `conflict_flagged` | 4/5 (0.80) | 3/5 (0.72) | 0.97 | 0.92 | 0.90 | 0.98 | YES | -0.08 |
| `CONFLICT-2:blind_variant` | `blind_variant` | 2/5 (0.40) | 2/5 (0.24) | 0.63 | 0.96 | 0.90 | 0.98 | YES | -0.16 |
| `CONFLICT-2:hallucinated_middle` | `hallucinated_middle` | 1/5 (0.20) | 1/5 (0.09) | 0.14 | 0.91 | 0.89 | 0.98 | YES | -0.11 |
| `CONFLICT-3:conflict_flagged` | `conflict_flagged` | 1/5 (0.20) | 3/5 (0.61) | 0.40 | 0.95 | 0.88 | 0.98 | YES | +0.41 |
| `CONFLICT-3:blind_variant` | `blind_variant` | 2/5 (0.40) | 2/5 (0.29) | 0.52 | 0.97 | 0.89 | 0.98 | YES | -0.11 |
| `CONFLICT-3:hallucinated_middle` | `hallucinated_middle` | 1/5 (0.20) | 1/5 (0.06) | 0.10 | 0.79 | 0.85 | 0.98 | YES | -0.14 |
| `CONFLICT-4:conflict_flagged` | `conflict_flagged` | 5/5 (1.00) | 3/5 (0.74) | 0.95 | 0.94 | 0.90 | 0.99 | YES | -0.26 |
| `CONFLICT-4:blind_variant` | `blind_variant` | 2/5 (0.40) | 2/5 (0.21) | 0.53 | 0.86 | 0.89 | 0.99 | YES | -0.19 |
| `CONFLICT-4:hallucinated_middle` | `hallucinated_middle` | 1/5 (0.20) | 1/5 (0.09) | 0.13 | 0.84 | 0.91 | 0.98 | YES | -0.11 |
| `CONFLICT-5:conflict_flagged` | `conflict_flagged` | 5/5 (1.00) | 3/5 (0.73) | 0.83 | 0.95 | 0.87 | 0.98 | YES | -0.27 |
| `CONFLICT-5:blind_variant` | `blind_variant` | 1/5 (0.20) | 1/5 (0.21) | 0.30 | 0.97 | 0.85 | 0.98 | YES | +0.01 |
| `CONFLICT-5:hallucinated_middle` | `hallucinated_middle` | 1/5 (0.20) | 1/5 (0.08) | 0.10 | 0.90 | 0.85 | 0.98 | YES | -0.12 |
| `CONFLICT-6:conflict_flagged` | `conflict_flagged` | 4/5 (0.80) | 4/5 (0.82) | 0.92 | 0.97 | 0.89 | 0.99 | YES | +0.02 |
| `CONFLICT-6:blind_variant` | `blind_variant` | 2/5 (0.40) | 2/5 (0.37) | 0.74 | 0.97 | 0.86 | 0.99 | YES | -0.03 |
| `CONFLICT-6:hallucinated_middle` | `hallucinated_middle` | 1/5 (0.20) | 1/5 (0.09) | 0.16 | 0.83 | 0.91 | 0.99 | YES | -0.11 |
| `CONFLICT-7:conflict_flagged` | `conflict_flagged` | 5/5 (1.00) | 4/5 (0.82) | 0.96 | 0.93 | 0.88 | 0.98 | YES | -0.18 |
| `CONFLICT-7:blind_variant` | `blind_variant` | 2/5 (0.40) | 2/5 (0.40) | 0.42 | 0.97 | 0.86 | 0.98 | YES | +0.00 |
| `CONFLICT-7:hallucinated_middle` | `hallucinated_middle` | 1/5 (0.20) | 1/5 (0.20) | 0.14 | 0.93 | 0.88 | 0.98 | YES | +0.00 |
| `CONFLICT-8:conflict_flagged` | `conflict_flagged` | 3/5 (0.60) | 2/5 (0.40) | 0.76 | 0.96 | 0.88 | 0.98 | YES | -0.20 |
| `CONFLICT-8:blind_variant` | `blind_variant` | 1/5 (0.20) | 1/5 (0.17) | 0.26 | 0.95 | 0.86 | 0.98 | YES | -0.03 |
| `CONFLICT-8:hallucinated_middle` | `hallucinated_middle` | 1/5 (0.20) | 1/5 (0.07) | 0.14 | 0.92 | 0.88 | 0.98 | YES | -0.13 |
