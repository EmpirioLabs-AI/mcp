---
name: visual-analysis
description: Analyze pictures, screenshots, charts, receipts, and diagrams with vision models through EmpirioLabs AI to extract text, numbers, and structured answers.
---

# Visual Analysis

Use the EmpirioLabs AI `analyze_image` tool to inspect pictures, screenshots, charts, receipts, and diagrams and answer questions about them.

## Workflow

1. Pass the user's picture URL and focused question to `analyze_image` (omit `model` to use the fast `qwen3-7-flash` default unless the user names another vision model).
2. When extracting data from charts, tables, or UI screenshots, format the answer as structured Markdown or JSON.
3. State clearly if any detail in the picture is too blurry or cropped to read reliably.
