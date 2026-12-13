---
name: web-research
description: Search the live web, get fast grounded answers with source URLs, and run deep cited web research using Exa, Tavily, Perplexity, and Linkup through EmpirioLabs AI.
---

# Web Search and Cited Research

Use EmpirioLabs AI search tools to ground answers in current public sources with explicit citations.

## Choosing the right tool

- `web_search`: start here for ranked live web results and snippets (`exa-search`, `tavily-search`, `perplexity-search`, or `linkup-standard` by default).
- `web_answer`: start here for a fast single-turn grounded answer with source URLs (`exa-answer`).
- `web_research`: use when the user explicitly requests a longer multi-step deep research report (`tavily-research`). Poll `get_job` if it returns a `job_id`.

## Output rules

- Include every source URL you relied on.
- Separate verified facts from anything that remains uncertain or dated.
