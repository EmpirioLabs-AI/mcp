---
name: ai-text-detection
description: Check whether text was written by AI with the GPTZero AI detector through EmpirioLabs AI to screen essays, articles, and submissions.
---

# AI Text Detection

Use the EmpirioLabs AI `detect_ai_text` tool (GPTZero) when a user wants to assess whether an essay, draft, article, or submission was written by an AI model.

## Workflow

1. Pass the full text passage to `detect_ai_text` without rewriting or trimming it.
2. Report the overall classification, confidence scores, and any sentence-level highlights clearly.
3. Note that automated AI detection scores are probabilistic signals rather than definitive proof.
