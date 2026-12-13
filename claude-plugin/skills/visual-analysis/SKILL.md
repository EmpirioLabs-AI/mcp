---
name: visual-analysis
description: Run image analysis and visual analysis on screenshots, charts, receipts, and diagrams for chart data extraction, text reading, and structured answers through EmpirioLabs AI.
---

# Visual Analysis

Use the EmpirioLabs AI `analyze_image` tool to inspect images, screenshots, charts, receipts, and diagrams and extract structured answers or chart data.

## Workflow

1. Pass the user's image URL and focused question to `analyze_image` (omit `model` to use the fast default vision model unless the user names another).
2. When extracting data from charts, tables, or UI screenshots, format the answer as structured Markdown or JSON.
3. State clearly if any detail in the image is too blurry or cropped to read reliably.
