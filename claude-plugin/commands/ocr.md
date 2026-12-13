---
description: Run PDF OCR, PDF to text, and PDF table extraction on a scan, receipt, or invoice URL into Markdown with EmpirioLabs AI.
---

Extract clean Markdown, tables, and headings from the document the user provides using EmpirioLabs AI `read_document`.
If `read_document` returns a `job_id`, poll `get_job` until complete instead of resubmitting.
Return the extracted Markdown clearly and preserve tables.
