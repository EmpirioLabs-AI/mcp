---
name: web-research
description: Search the live web, get grounded answers, and run multi-step research with source citations through EmpirioLabs AI.
---

# Web Search and Cited Research

Use EmpirioLabs AI search tools to ground answers in current public sources with explicit citations.

## Choosing the right tool

- `web_search`: fetch ranked live web results and snippets for fact checking or discovery.
- `web_answer`: get a single fast grounded answer with source URLs.
- `web_research`: run deeper multi-step research for comparisons, timelines, or technical briefs. Poll `get_job` if it returns a `job_id`.

## Output rules

- Include every source URL you relied on.
- Separate verified facts from anything that remains uncertain or dated.
