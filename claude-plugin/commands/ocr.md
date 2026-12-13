---
description: Convert a PDF, scan, receipt, or invoice URL into clean Markdown with EmpirioLabs AI PDF OCR.
---

Extract clean Markdown, tables, and headings from the document the user provides using EmpirioLabs AI `read_document`.
If `read_document` returns a `job_id`, poll `get_job` until complete instead of resubmitting.
Return the extracted Markdown clearly and preserve tables.
