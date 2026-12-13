# EmpirioLabs AI for Claude

Run PDF OCR, PDF to text and Markdown with PDF table extraction for scans and invoices, transcribe audio, speech to text and audio to text with speaker diarization and subtitles, image analysis, visual screenshot and chart data extraction, live web search, fact check, grounded answers and cited web research, semantic search, RAG, embeddings and reranking, calibrated probability decisions, AI detector and AI model catalog from Claude through the EmpirioLabs AI remote MCP server.

## Example prompts

Try any of these prompts right after connecting:

1. **Document OCR (PDF to Markdown):** "Use EmpirioLabs to read this quarterly report PDF and return clean Markdown preserving every table and heading."
2. **Recording transcription:** "Transcribe this team sync recording with EmpirioLabs and summarize the key decisions and action items."
3. **Web search with citations:** "Use EmpirioLabs web answer to summarize the latest Model Context Protocol specification updates and include every source URL."
4. **Semantic reranking:** "Use EmpirioLabs rerank to sort these five documentation excerpts by relevance to OAuth PKCE token refresh and explain the top match."
5. **Model catalog and pricing:** "List the EmpirioLabs models available for document OCR and compare their per-page pricing and context limits."

## Included skills

- **document-ocr**: Convert PDFs, scanned documents, receipts, and invoices with PDF OCR, PDF to text, PDF to Markdown, and PDF table extraction using open-weight LightOnOCR models through EmpirioLabs AI.
- **recording-transcription**: Transcribe audio, meetings, interviews, and podcasts with audio to text, speech to text, speaker diarization, and SRT or WebVTT subtitles using open-weight Whisper through EmpirioLabs AI.
- **visual-analysis**: Run image analysis and visual analysis on screenshots, charts, receipts, and diagrams for chart data extraction, text reading, and structured answers through EmpirioLabs AI.
- **web-research**: Search the live web, run fact check verification, get fast grounded answers with source URLs, and run deep cited web research through EmpirioLabs AI.
- **embeddings-and-rerank**: Run semantic search, RAG retrieval, dense vector embeddings, semantic rerank, and passage reranking through EmpirioLabs AI to sort candidate documents by relevance.
- **calibrated-decisions**: Run calibrated probability decisions, yes/no classification, multiple-choice routing, and rubric scoring on text and documents with EmpirioLabs AI.
- **ai-text-detection**: Use the EmpirioLabs AI detector and AI text detection tool to check whether essays, articles, and text submissions were written by AI.
- **model-catalog**: Browse the live EmpirioLabs AI model catalog, compare per-token and per-page pricing, context windows, and endpoints, and check service status at no cost.

## Slash commands

- **`/empiriolabs-ai:ocr`**: Run PDF OCR, PDF to text, and PDF table extraction on a scan, receipt, or invoice URL into Markdown with EmpirioLabs AI.
- **`/empiriolabs-ai:transcribe`**: Transcribe audio, meetings, or podcasts with speech to text, speaker diarization, and SRT subtitles using EmpirioLabs AI.
- **`/empiriolabs-ai:analyze-visual`**: Run image analysis and chart data extraction on a screenshot, chart, or diagram URL with EmpirioLabs AI vision models.
- **`/empiriolabs-ai:web-search`**: Run live web search and fact check with grounded answers and source URLs using EmpirioLabs AI.
- **`/empiriolabs-ai:rerank`**: Rerank candidate passages by semantic relevance or compute text embeddings with EmpirioLabs AI.
- **`/empiriolabs-ai:decide`**: Run a calibrated yes/no, multiple-choice, or rubric-scoring probability decision with EmpirioLabs AI.
- **`/empiriolabs-ai:detect-ai`**: Check whether a text passage was written by AI with EmpirioLabs AI text detection.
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
