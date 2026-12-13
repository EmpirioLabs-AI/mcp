---
name: embeddings-and-rerank
description: Compute dense text embeddings and rerank candidate passages by semantic relevance with EmpirioLabs AI.
---

# Embeddings and Semantic Reranking

Use EmpirioLabs AI `embeddings` and `rerank` tools for semantic retrieval, deduplication, clustering, and passage ranking.

## Workflow

- Call `rerank` with a query and candidate passages to sort documents by relevance score and explain the top matches.
- Call `embeddings` to compute dense vectors for text inputs when building or debugging semantic search.
- Call `list_models` if the user wants to compare available embedding or reranker models and pricing first.
