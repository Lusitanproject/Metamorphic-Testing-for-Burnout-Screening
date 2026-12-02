# Metamorphic Testing Applied to Burnout Screening

## About the Project

This repository contains the experimental results of the paper **Semantic Robustness Evaluation of an LLM-Based System for Healthcare Diagnostic Support: Metamorphic Testing Applied to Burnout Screening**.

**Author:** Fabiana Fernandes Borges  
**Institution:** Fluminense Federal University (UFF), Brazil  
**System Under Test (SUT):** Zumira.ai  
**LLM:** GPT-5.4

## Objective

To evaluate the semantic robustness of an LLM-based classification agent whose ontology and interpretation criteria are defined by a psychology expert.

## Methodology

The study considered 144 occupational narratives and two metamorphic relations:

- **MR-P:** Semantic Preservation.
- **MR-I:** Semantic Inversion.

The classification considers three burnout-related dimensions:

- **EE:** Emotional Exhaustion.
- **CI:** Cynicism.
- **PA:** Reduced Professional Accomplishment.

## Results

| Metamorphic Relation | Comparisons | Violations | MVR |
|---|---:|---:|---:|
| MR-P | 144 | 1 | 0.69% |
| MR-I | 61 | 0 | 0% |

MVR: Metamorphic Violation Rate.

The results provide preliminary evidence of the system's semantic robustness under the evaluated conditions, without establishing clinical accuracy or diagnostic safety.

## Artifact Availability

This repository provides the experimental output files, containing experimental identifiers and associations with the evaluated dimensions.

The narratives used as input remain under restricted access due to ethical, privacy, and confidentiality considerations.

## About Zumira.ai

https://www.zumira.ai
