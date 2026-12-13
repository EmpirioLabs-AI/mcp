---
name: document-ocr
description: Convert PDFs, scanned documents, receipts, and invoices with PDF OCR, PDF to text, PDF to Markdown, and PDF table extraction using open-weight LightOnOCR models through EmpirioLabs AI.
---

# Document OCR

Use the EmpirioLabs AI `read_document` tool to convert PDFs, scanned documents, receipts, and invoices into clean Markdown while preserving headings, tables, and reading order.

## Workflow

1. Confirm the user provided a reachable document URL or file reference.
2. Call `list_models` if the user wants to compare available OCR models or pricing first.
3. Call `read_document` on the document. If it returns a `job_id`, poll `get_job` until complete instead of resubmitting.
4. Return the extracted Markdown cleanly, preserving tables and noting page boundaries when helpful.
