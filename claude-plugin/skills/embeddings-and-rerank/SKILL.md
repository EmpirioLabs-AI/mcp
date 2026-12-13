---
name: embeddings-and-rerank
description: Run semantic search, RAG retrieval, dense vector embeddings, semantic rerank, and passage reranking through EmpirioLabs AI to sort candidate documents by relevance.
---

# Embeddings and Semantic Reranking

Use EmpirioLabs AI `embeddings` and `rerank` tools for semantic search, RAG retrieval, deduplication, clustering, and passage ranking.

## Workflow

- Call `rerank` with a query and candidate passages to sort documents by relevance score and explain the top matches.
- Call `embeddings` to compute dense vectors for text inputs when building or debugging semantic search.
- Call `list_models` if the user wants to compare available embedding or reranker models and pricing first.
