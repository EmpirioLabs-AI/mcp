---
name: document-ocr
description: Extract structured Markdown, tables, and page layout from PDFs and scanned documents with EmpirioLabs AI OCR.
---

# Document OCR

Use the EmpirioLabs AI `read_document` tool to convert PDFs and scanned documents into clean Markdown while preserving headings, tables, and reading order.

## Workflow

1. Confirm the user provided a reachable document URL or file reference.
2. Call `list_models` if the user wants to compare available OCR models or pricing first.
3. Call `read_document` on the document. If it returns a `job_id`, poll `get_job` until complete instead of resubmitting.
4. Return the extracted Markdown cleanly, preserving tables and noting page boundaries when helpful.
