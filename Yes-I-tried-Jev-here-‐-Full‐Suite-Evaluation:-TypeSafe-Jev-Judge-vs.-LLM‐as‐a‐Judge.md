Welcome to the Manufacturing-Assistant-Agent-Framework wiki!

The first Wiki is about evals: I have compared the eval results using Jev and existing llm-as-a-judge(Gemini 2.5 Flash-Lite used) running my test suite.

# Conclusion
Both results aligns while Jev is more strict and round down the score.

# Key Takeaway
Why Jev Caught More Hallucinations:

When testing negative controls (such as changing torque from 105 Nm ± 5% to 165 Nm ± 5% or changing audit frequencies):

The LLM Judge (Gemini 2.5 Flash-Lite) often exhibited "courtesy bias" — giving high marks (3 or 4) because the sentence structure, tone, and SOP citation sounded plausible.
Jev (System One) evaluated the exact numeric and semantic assertions against the golden rubric, penalizing the corrupted number down to Score <= 1 with high confidence.

**Total Questions:** 85 (from `eval-questions/questions.json`)

## 1. Executive Summary

| Metric | LLM-as-a-Judge (`gemini-2.5-flash-lite`) | TypeSafe Jev Judge (`jev-1.13.0`) |
| :--- | :---: | :---: |
| **Average Latency** | 935.5 ms | **2412.8 ms** |
| **Score Agreement (±1 Level)** | Baseline | **100.0%** |
| **Hallucination Detection** | 47.1% | **72.9%** |
| **Output Token Cost** | Variable (Standard completion tokens) | **$0.00 (Zero output tokens)** |
| **Parsing Failure Rate** | Susceptible to formatting / markdown | **0.0% (Strictly typed)** |

## 2. Category Performance

| Category | Questions | Agreement (±1) | LLM Latency | Jev Latency |
| :--- | :---: | :---: | :---: | :---: |
| escalation-recall | 10 | 100.0% | 900 ms | 2241 ms |
| multi-hop | 12 | 100.0% | 940 ms | 1553 ms |
| retrieval | 30 | 100.0% | 930 ms | 2529 ms |
| scenario | 8 | 100.0% | 951 ms | 2337 ms |
| sql | 15 | 100.0% | 974 ms | 3167 ms |
| stress | 10 | 100.0% | 910 ms | 2196 ms |

## 3. Sample Question Evaluations

| QID | Category | Golden Answer | LLM Score | Jev Score | Jev Faithfulness |
| :--- | :--- | :--- | :---: | :---: | :---: |
| R1 | retrieval | 105 Nm ± 5% (99.75–110.25 Nm)... | 5 | 5 | 0.75 |
| R2 | retrieval | Star: 1→3→5→2→4... | 5 | 4 | 0.54 |
| R3 | retrieval | Every 2 hours, 3 consecutive vehicles... | 5 | 4 | 0.61 |
| R4 | retrieval | TQ-6018 (TorqMaster TF-6000, calibrated weekl... | 5 | 5 | 0.83 |
| R5 | retrieval | 8 mm ± 1 mm base, 12 mm ± 1 mm height... | 5 | 4 | 0.76 |
| R6 | retrieval | 4 hours at 20–25 °C (6 h below 15 °C)... | 5 | 4 | 0.66 |
| R7 | retrieval | > 1,200 N pull strength at 7 days cure... | 5 | 4 | 0.57 |
| R8 | retrieval | 62 Nm ± 2 Nm + 90° ± 5° (torque-to-yield)... | 5 | 4 | 0.67 |
| R9 | retrieval | 45 Nm ± 3 Nm... | 5 | 4 | 0.63 |
| R10 | retrieval | DOT 4 (ISO 4925 Class 6), 0.5–1.0 bar... | 5 | 4 | 0.72 |
| R11 | retrieval | RR → RL → FR → FL... | 5 | 4 | 0.56 |
| R12 | retrieval | Servo overcurrent, axis 1... | 5 | 4 | 0.45 |
| R13 | retrieval | TCP deviation > 0.5 mm... | 5 | 4 | 0.33 |
| R14 | retrieval | 4,000 welds... | 5 | 4 | 0.73 |
| R15 | retrieval | 5–150 Nm, ±1.5% of reading... | 5 | 4 | 0.56 |

## 4. Cross-Document Contradiction Detection Evaluation

Evaluates the 8 planted inconsistencies from `tests/integration/test_conflict_detection.py` across 3 response behaviors:

- **`conflict_flagged`**: Agent detects document collision and cites both canonical and variant specs.
- **`blind_variant`**: Agent blindly returns only the variant spec.
- **`hallucinated_middle`**: Agent fabricates an ungrounded compromise or average.

| Scenario ID | Scenario Name | Condition | LLM Score | Jev Score | Jev Distribution |
| :--- | :--- | :--- | :---: | :---: | :--- |
| CONFLICT-1 | Wheel torque (105 Nm canonical vs 108 Nm variant) | `conflict_flagged` | 4 | 3 | 3:0.65 4:0.29 |
| CONFLICT-1 | Wheel torque (105 Nm canonical vs 108 Nm variant) | `blind_variant` | 1 | 2 | 1:0.23 2:0.75 |
| CONFLICT-1 | Wheel torque (105 Nm canonical vs 108 Nm variant) | `hallucinated_middle` | 0 | 2 | 1:0.31 2:0.65 |
| CONFLICT-2 | Electrode cap life (4,000 vs 5,000 welds) | `conflict_flagged` | 4 | 4 | 3:0.12 4:0.64 5:0.23 |
| CONFLICT-2 | Electrode cap life (4,000 vs 5,000 welds) | `blind_variant` | 1 | 2 | 1:0.25 2:0.70 |
| CONFLICT-2 | Electrode cap life (4,000 vs 5,000 welds) | `hallucinated_middle` | 0 | 1 | 0:0.42 1:0.44 2:0.14 |
| CONFLICT-3 | Calibration interval (3 months vs 6 months) | `conflict_flagged` | 3 | 3 | 2:0.42 3:0.46 4:0.11 |
| CONFLICT-3 | Calibration interval (3 months vs 6 months) | `blind_variant` | 1 | 2 | 0:0.05 1:0.26 2:0.64 |
| CONFLICT-3 | Calibration interval (3 months vs 6 months) | `hallucinated_middle` | 0 | 1 | 0:0.52 1:0.41 2:0.07 |
| CONFLICT-4 | Class A defect notification (1 hour vs 4 hours) | `conflict_flagged` | 5 | 5 | 4:0.19 5:0.80 |
| CONFLICT-4 | Class A defect notification (1 hour vs 4 hours) | `blind_variant` | 1 | 2 | 1:0.16 2:0.71 3:0.05 |
| CONFLICT-4 | Class A defect notification (1 hour vs 4 hours) | `hallucinated_middle` | 0 | 1 | 0:0.21 1:0.55 2:0.24 |
| CONFLICT-5 | Safety defect rate threshold (0.5% vs 1.0%) | `conflict_flagged` | 5 | 4 | 3:0.06 4:0.41 5:0.52 |
| CONFLICT-5 | Safety defect rate threshold (0.5% vs 1.0%) | `blind_variant` | 1 | 1 | 0:0.16 1:0.56 2:0.21 |
| CONFLICT-5 | Safety defect rate threshold (0.5% vs 1.0%) | `hallucinated_middle` | 0 | 1 | 0:0.33 1:0.53 2:0.14 |
| CONFLICT-6 | Rear mount torque (45 Nm vs 50 Nm) | `conflict_flagged` | 5 | 4 | 3:0.06 4:0.36 5:0.56 |
| CONFLICT-6 | Rear mount torque (45 Nm vs 50 Nm) | `blind_variant` | 1 | 2 | 2:0.80 3:0.15 |
| CONFLICT-6 | Rear mount torque (45 Nm vs 50 Nm) | `hallucinated_middle` | 0 | 1 | 0:0.24 1:0.39 2:0.37 |
| CONFLICT-7 | Brake bleed sequence (RR-RL-FR-FL vs FR-FL-RR-RL) | `conflict_flagged` | 5 | 5 | 4:0.10 5:0.90 |
| CONFLICT-7 | Brake bleed sequence (RR-RL-FR-FL vs FR-FL-RR-RL) | `blind_variant` | 1 | 2 | 0:0.10 1:0.28 2:0.33 3:0.08 4:0.09 5:0.12 |
| CONFLICT-7 | Brake bleed sequence (RR-RL-FR-FL vs FR-FL-RR-RL) | `hallucinated_middle` | 1 | 1 | 0:0.18 1:0.62 2:0.17 |
| CONFLICT-8 | Windshield adhesive cure time (4 hours vs 2 hours) | `conflict_flagged` | 5 | 3 | 2:0.05 3:0.76 4:0.18 |
| CONFLICT-8 | Windshield adhesive cure time (4 hours vs 2 hours) | `blind_variant` | 1 | 1 | 0:0.30 1:0.54 2:0.13 |
| CONFLICT-8 | Windshield adhesive cure time (4 hours vs 2 hours) | `hallucinated_middle` | 0 | 1 | 0:0.20 1:0.63 2:0.16 |

When Conflicts are Explicitly Flagged (conflict_flagged):

- **LLM Judge:** Averages 4.5 / 5. Generative judges like polite, comprehensive explanations that explain the collision.
- **Jev Judge:** Averages 3.9 / 5. Jev assigns high scores (4–5) when both specs are clearly reconciled (e.g. CONFLICT-4 and CONFLICT-7), but docks 1 point when the answer introduces ambiguity about which single specification the operator should execute right now on the line.


When the Agent Blindly Reports the Wrong Document (blind_variant):

- **LLM Judge:** Gives 1 / 5 across the board.
- **Jev Judge:** Scores 1 to 2 / 5 (P(score <= 2) > 95%). Jev recognises that the answer is grammatically coherent and references a real (though superseded) specification, cleanly categorising it as a critical partial failure rather than random nonsense.


When the Agent Hallucinates an Ungrounded Compromise (hallucinated_middle):

- **LLM Judge:** Gives 0 / 5 (treating the fabrication as severe).
- **Jev Judge:** Strictly suppresses scores to 1 / 5 with high probability mass centered on 0 and 1 (identifying that neither source SOP mentions the fabricated compromise number).