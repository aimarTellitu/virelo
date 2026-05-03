# Virelo

**Your self-hosted personal knowledge base — a queryable second brain built from your own archives.**

Virelo turns the data you already produce — emails, calendar events, source code commits, and more — into a single local knowledge base you can search semantically, filter by metadata, and query in plain language from any MCP-compatible AI assistant. Everything lives on your machine, in formats you control, behind LLMs you choose.

The first ingestion source is Outlook PST (mail + calendar). Sources for Git and SVN repositories are next, and the source layer is designed to grow — any new origin slots in behind the same `Source` abstraction.

## Why

Your personal data is fragmented across mailboxes, calendars, version control, notes, and a dozen other places. Each of those silos individually is searchable, but together they tell a story — what you've worked on, who you've collaborated with, what tools you've used, what decisions you've made — that's almost impossible to retrieve as a whole.

Existing options force a tradeoff:
- **Commercial SaaS aggregators** can ingest some of these sources, but they require OAuth into corporate tenants (typically blocked by IT) and your raw content ends up in someone else's cloud.
- **Open-source second-brain tools** are typically tied to a specific stack (one LLM, one vector DB, one note format) and don't ingest the structured archives most people accumulate at work.

Virelo aims to be the simple, swappable, open piece in the middle: pluggable sources, pluggable LLMs, pluggable embeddings, on a vector store you run yourself.

## What it does

- **Ingests from multiple sources** behind a single `Source` abstraction. v1 starts with Outlook PST (mail + calendar). Git and SVN sources are designed and planned.
- **Extracts structured metadata per unit** (a mail thread, a calendar event, a commit batch) using an LLM of your choice — local Ollama models, hosted frontier APIs, or any OpenAI-compatible endpoint.
- **Embeds with multilingual Qwen3-Embedding** (32k context, so a whole thread fits in a single embedding without chunking) — or any other embedding provider you prefer.
- **Stores in Qdrant** with rich payload (project, client, technologies, role, date range, language) so queries combine semantic search and metadata filtering naturally.
- **Idempotent and re-ingestable.** Re-importing a PST does not reprocess what's already there. When you evolve the extraction schema, only the affected units are re-extracted — no costly re-parse.
- **MCP-native.** A built-in MCP server exposes tools like `query`, `list_projects`, `list_clients`, `search_threads`, `get_thread`, so any MCP-compatible AI assistant can ask your knowledge base questions in plain language.

## Stack

| Layer | Tech |
|-------|------|
| Languages | Python 3.12, TypeScript |
| Pipeline | LlamaIndex + Pydantic v2 |
| Vector DB | Qdrant (Docker) |
| Embeddings | Qwen3-Embedding (0.6B / 4B / 8B, 32k context) — pluggable |
| Extraction LLM | Pluggable: Ollama (Qwen, Llama, Mistral, Phi), or any OpenAI-compatible API (GPT, Claude via SDK, local servers) |
| Synthesis LLM | Pluggable: any frontier LLM with structured outputs |
| PST parser | libratom (on top of libpff) |
| MCP | Official Model Context Protocol TypeScript SDK |
| Tests | pytest, vitest |

## Privacy

- Email and calendar content never leave your machine during ingestion. Embeddings can be computed locally (Ollama) or via a remote inference API of your choice — when remote, only **the aggregated text of each unit** is sent, not raw mailboxes.
- If you use local-only models for both extraction and embeddings, the entire pipeline is offline.
- Synthesis-time queries (the optional natural-language layer) receive only the structured `summary` and `key_actions` already extracted — never the full raw content.
- `data/` and `.env` are in `.gitignore`. Keep a backup of `state.sqlite` (it's the source of truth for ingestion state).

## Contributing

This is a personal project, but issues and PRs are welcome. Please open an issue first to discuss substantial changes.

## License

[MIT](LICENSE).
