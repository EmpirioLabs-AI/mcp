# EmpirioLabs AI for Claude

Run document OCR and PDF to Markdown, recording transcription, web search and cited research, embeddings and reranking, calibrated decisions, AI text detection and live model catalog discovery from Claude through the EmpirioLabs AI remote MCP server.

## Example prompts

Try any of these prompts right after connecting:

1. **Document OCR (PDF to Markdown):** "Use EmpirioLabs to read https://example.com/quarterly-report.pdf and return clean Markdown preserving every table and heading."
2. **Recording transcription:** "Transcribe https://example.com/team-sync.mp3 with EmpirioLabs and summarize the key decisions and action items."
3. **Web research with citations:** "Use EmpirioLabs web research to summarize the latest Model Context Protocol specification updates and include every source URL."
4. **Semantic reranking:** "Use EmpirioLabs rerank to sort these five documentation excerpts by relevance to OAuth PKCE token refresh and explain the top match."
5. **Model catalog and pricing:** "List the EmpirioLabs models available for document OCR and compare their per-page pricing and context limits."

## Included skills

- **document-ocr**: Extract structured Markdown, tables, and page layout from PDFs and scanned documents with EmpirioLabs AI OCR.
- **recording-transcription**: Transcribe recordings, meetings, interviews, and podcasts into clean text with EmpirioLabs AI.
- **visual-analysis**: Analyze pictures, screenshots, charts, and diagrams to extract text, numbers, and structured answers with EmpirioLabs AI.
- **web-research**: Search the live web, get grounded answers, and run multi-step research with source citations through EmpirioLabs AI.
- **embeddings-and-rerank**: Compute dense text embeddings and rerank candidate passages by semantic relevance with EmpirioLabs AI.
- **calibrated-decisions**: Run calibrated yes/no, multiple-choice, and score probability decisions on text and documents with EmpirioLabs AI.
- **model-catalog**: Browse live EmpirioLabs AI models, compare pricing, context windows, and capabilities, and check service status at no cost.

## Sign in

The plugin connects over HTTPS to the EmpirioLabs AI remote MCP server at `https://mcp.empiriolabs.ai/mcp/no-media` using OAuth 2.1, with no API key or local setup required.

- **Claude (web, desktop, mobile) and Cowork:** install the plugin from the directory, sign in to EmpirioLabs AI, review the requested scopes, and choose **Allow access**.
- **Claude Code:** after installing the plugin, run `/mcp`, choose `empiriolabs`, sign in to EmpirioLabs AI, and choose **Allow access**.

## Data and privacy

This plugin contains no local scripts, hooks, or shell commands. When you invoke a tool, Claude sends only that tool's inputs over HTTPS to `https://mcp.empiriolabs.ai/mcp/no-media` with your OAuth token. Read-only catalog, status, job, and usage tools use no credits; model and search tools use your EmpirioLabs AI allowance or prepaid credits. You can review or disconnect access at any time under **Settings > Connected applications** in the dashboard at https://platform.empiriolabs.ai.

## Links

- Documentation: https://docs.empiriolabs.ai/mcp
- Privacy policy: https://empiriolabs.ai/privacy-policy
- Terms of service: https://empiriolabs.ai/terms-of-service
- Support: support@empiriolabs.ai
