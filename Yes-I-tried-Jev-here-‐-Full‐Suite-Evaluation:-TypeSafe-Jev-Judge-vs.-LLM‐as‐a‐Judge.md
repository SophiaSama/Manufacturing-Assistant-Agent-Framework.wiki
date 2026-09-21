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

