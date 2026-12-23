# Wigolo

> Sources: KnockOutEZ, Unknown date
> Raw: [Wigolo README](../../raw/ai-agent-harnesses/2026-12-14-wigolo.md)

## Overview

Wigolo is a local-first web-intelligence surface for AI agents. It exposes search, fetch, crawl, extract, cache, similarity search, research, and autonomous gathering through MCP, REST, SDKs, and framework integrations. Its README positions the core retrieval tools as keyless and local, with optional LLM synthesis rather than a mandatory hosted service.

## Agent-facing surface

The project packages ten web tools behind one interface. Search fans out across direct engines and returns explainable scores; fetch escalates from ordinary HTTP to a browser when observable page signals require it; crawl, extract, cache, and `find_similar` support broader retrieval workflows. Research and agent modes can synthesize cited answers when an LLM provider is configured, or return evidence for the host agent to assemble.

Wigolo can run beside a coding agent as an MCP server, as a REST/MCP service for self-hosted agents, or as an embedded TypeScript or Python client. It also supplies adapters for LangChain, CrewAI, LlamaIndex, and the Vercel AI SDK. The README lists setup paths for Claude Code, Cursor, Codex, Gemini CLI, OpenCode, VS Code, Windsurf, Zed, Antigravity, Docker, npm, PyPI, and the MCP registry.

## Local-first and evidence-oriented design

The default design keeps cache, embeddings, models, and configuration under `~/.wigolo/`. Search, fetching, crawling, extraction, caching, and similarity search are described as usable without API keys. Optional LLM synthesis can use cloud providers or a local OpenAI-compatible endpoint. The architecture reserves deterministic work such as canonicalization, rank fusion, deduplication, and schema matching for code, while using models for bounded judgment.

Results expose provenance and degradation instead of hiding them: excerpts can be pinned to byte offsets, scores are decomposed, stale cache and failed engines are labeled, and blocked pages are reported as failures. The REST server binds to loopback by default and requires a bearer token when exposed beyond loopback. The README also states that robots.txt and per-domain rate limits are respected.

## Operational boundaries

Wigolo is presented as public beta and requires Node 22 or newer plus roughly 1.5 GB of free disk for the browser and on-device models. Its claims about parity with paid search products come from a project-described benchmark and should be treated as repository evidence rather than an independent evaluation. The repository is AGPL-3.0 and describes commercial licensing for companies using it commercially.

## See Also

- [KnockOutEZ and Wigolo](knockoutez-profile.md)
- [Agentic Awesome Skills](../antigravity-ecosystem/agentic-awesome-skills.md)
- [Model Context Protocol](../browser-and-mcp-tooling/model-context-protocol-overview.md)
- [Agent Skills Platform](agent-skills-platform.md)
