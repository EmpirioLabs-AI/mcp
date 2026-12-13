# EmpirioLabs AI for Claude

Run document and PDF OCR to Markdown (LightOnOCR), transcribe meetings and podcasts with recording transcription and subtitles (Deepgram Nova 3, Whisper), visual screenshot and chart analysis, web search and cited research (Exa, Tavily, Perplexity, Linkup), semantic search, embeddings and reranking, calibrated decisions, AI detector and AI text detection (GPTZero) and live AI model catalog from Claude through the EmpirioLabs AI remote MCP server.

## Example prompts

Try any of these prompts right after connecting:

1. **Document OCR (PDF to Markdown):** "Use EmpirioLabs to read this quarterly report PDF and return clean Markdown preserving every table and heading."
2. **Recording transcription:** "Transcribe this team sync recording with EmpirioLabs and summarize the key decisions and action items."
3. **Web search with citations:** "Use EmpirioLabs web answer to summarize the latest Model Context Protocol specification updates and include every source URL."
4. **Semantic reranking:** "Use EmpirioLabs rerank to sort these five documentation excerpts by relevance to OAuth PKCE token refresh and explain the top match."
5. **Model catalog and pricing:** "List the EmpirioLabs models available for document OCR and compare their per-page pricing and context limits."

## Included skills

- **document-ocr**: Convert PDFs, scanned documents, receipts, invoices, and tables into structured Markdown with PDF OCR models like LightOnOCR through EmpirioLabs AI.
- **recording-transcription**: Transcribe recordings, meetings, interviews, lectures, and podcasts into clean text, speaker labels, and SRT or WebVTT subtitles using Deepgram Nova 3 and Whisper through EmpirioLabs AI.
- **visual-analysis**: Analyze pictures, screenshots, charts, receipts, and diagrams with vision models through EmpirioLabs AI to extract text, numbers, and structured answers.
- **web-research**: Search the live web, get fast grounded answers with source URLs, and run deep cited web research using Exa, Tavily, Perplexity, and Linkup through EmpirioLabs AI.
- **embeddings-and-rerank**: Run semantic search, RAG retrieval, dense vector embeddings, and passage reranking through EmpirioLabs AI to sort candidate documents by relevance.
- **calibrated-decisions**: Run calibrated probability decisions, yes/no classification, multiple-choice routing, and rubric scoring on text and documents with EmpirioLabs AI.
- **ai-text-detection**: Check whether text was written by AI with the GPTZero AI detector through EmpirioLabs AI to screen essays, articles, and submissions.
- **model-catalog**: Browse the live EmpirioLabs AI model catalog, compare per-token and per-page pricing, context windows, and endpoints, and check service status at no cost.

## Slash commands

- **`/empiriolabs-ai:ocr`**: Convert a PDF, scan, receipt, or invoice URL into clean Markdown with EmpirioLabs AI PDF OCR.
- **`/empiriolabs-ai:transcribe`**: Transcribe a recording, meeting, interview, or podcast URL into text, speaker labels, or SRT subtitles with EmpirioLabs AI.
- **`/empiriolabs-ai:analyze-visual`**: Analyze a picture, screenshot, chart, or diagram URL with EmpirioLabs AI vision models.
- **`/empiriolabs-ai:web-search`**: Search the live web and return a grounded answer with source URLs using EmpirioLabs AI (Exa, Tavily, Perplexity, Linkup).
- **`/empiriolabs-ai:rerank`**: Rerank candidate passages by semantic relevance or compute text embeddings with EmpirioLabs AI.
- **`/empiriolabs-ai:decide`**: Run a calibrated yes/no, multiple-choice, or rubric-scoring probability decision with EmpirioLabs AI.
- **`/empiriolabs-ai:detect-ai`**: Check whether a text passage was written by AI with the GPTZero AI detector through EmpirioLabs AI.
- **`/empiriolabs-ai:models`**: List live EmpirioLabs AI models, compare final pricing and context limits, or check platform status at no cost.

## Sign in

The plugin connects over HTTPS to the EmpirioLabs AI remote MCP server at `https://mcp.empiriolabs.ai/mcp/no-media` using OAuth 2.1, with no API key or local setup required.

- **Claude (web, desktop, mobile) and Cowork:** install the plugin from the directory, sign in to EmpirioLabs AI, review the requested scopes, and choose **Allow access**.
- **Claude Code:** after installing the plugin, run `/mcp`, choose `empiriolabs`, sign in to EmpirioLabs AI, and choose **Allow access**.

## Data and privacy

This plugin contains no local scripts, hooks, or shell commands. When you invoke a tool, Claude sends only that tool's inputs over HTTPS to `https://mcp.empiriolabs.ai/mcp/no-media` with your OAuth token. Read-only catalog, status, job, and usage tools use no credits; model and search tools use your EmpirioLabs AI allowance or prepaid credits. You can review or disconnect access at any time under **Settings > Connected applications** in your EmpirioLabs AI dashboard.

## Links

- Documentation: https://docs.empiriolabs.ai/mcp
- Privacy policy: https://empiriolabs.ai/privacy-policy
- Terms of service: https://empiriolabs.ai/terms-of-service
- Support: support@empiriolabs.ai
