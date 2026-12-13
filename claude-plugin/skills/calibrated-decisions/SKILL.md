---
name: calibrated-decisions
description: Run calibrated yes/no, multiple-choice, and score probability decisions on text and documents with EmpirioLabs AI.
---

# Calibrated Decisions

Use the EmpirioLabs AI `decide` tool whenever a user needs calibrated probabilities, structured classification, rubric scoring, or routing decisions.

## Workflow

1. Frame the user's question clearly as a yes/no, multiple-choice, or numeric score decision.
2. Call `decide` with the input text and decision schema.
3. Report both the selected outcome and its calibrated probability or score distribution so the user can set thresholds with confidence.
