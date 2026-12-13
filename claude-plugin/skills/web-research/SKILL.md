---
name: web-research
description: Search the live web, run fact check verification, get fast grounded answers with source URLs, and run deep cited web research through EmpirioLabs AI.
---

# Web Search and Cited Research

Use EmpirioLabs AI search tools to ground answers in current public sources with explicit citations.

## Choosing the right tool

- `web_search`: start here for ranked live web results and snippets for fact checking or discovery (call `list_models` if the user asks for a specific search model).
- `web_answer`: start here for a fast single-turn grounded answer with source URLs.
- `web_research`: use when the user explicitly requests a longer multi-step deep research report. Poll `get_job` if it returns a `job_id`.

## Output rules

- Include every source URL you relied on.
- Separate verified facts from anything that remains uncertain or dated.
