---
name: model-catalog
description: Browse the live EmpirioLabs AI model catalog, compare per-token and per-page pricing, context windows, and endpoints, and check service status at no cost.
---

# Live Model Catalog and Pricing

Use EmpirioLabs AI read-only catalog tools (`list_models`, `get_model`, and `get_platform_status`) to inspect live models, final customer prices, context windows, and availability.

## Workflow

1. Call `list_models` to shortlist candidates for the user's task (read-only, uses no credits).
2. Call `get_model` on shortlisted models to inspect exact final pricing, context limits, and supported capabilities.
3. Recommend one primary option and one lower-cost option with exact model IDs and final prices.
