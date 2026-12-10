# NEXUS

**A temporal, provenance-aware knowledge assistant with MCP-based tool integrations and hybrid retrieval.**

NEXUS is a research-oriented project exploring how a personal knowledge assistant can answer questions across connected sources while preserving where information came from and when it was true. Its design emphasizes traceable evidence, explicit uncertainty, and human approval before changes are made through connected tools.

> This public repository is a sanitized project overview. It intentionally does not contain the private prototype implementation, prompts, datasets, evaluation outputs, or connector configuration. The software is under active development and is not presented as production-ready.

## Motivation

Conventional retrieval-augmented assistants can return outdated information, blur conflicting records, or make unsupported claims sound certain. NEXUS investigates whether temporal context and source provenance can make answers easier to verify, and whether explicit approval gates can make connected actions safer. These are research hypotheses; the project does not claim measured improvement from this overview.

## Project goals

- Track source history while distinguishing source modification time from real-world validity time.
- Retrieve relevant evidence across connected knowledge sources and preserve citation context.
- Surface uncertainty when evidence is missing, conflicting, or unclear in time.
- Keep external actions narrowly scoped, permission-aware, and subject to human approval.
- Evaluate retrieval, temporal reasoning, citation support, and action safety against reproducible baselines.

## High-level architecture

```mermaid
flowchart LR
    U[User / Workbench] --> O[Bounded Orchestration]
    O --> I[Source Ingestion]
    I --> S[(Versioned Knowledge Store)]
    O --> R[Retrieval and Temporal Selection]
    S --> R
    R --> E[Evidence with Provenance]
    E --> A[Answer, Clarify, or Abstain]
    A --> U
    O --> G[Approval Gate]
    G --> M[MCP Tool Boundary]
    M --> C[Connected Services]
    S --> V[Evaluation]
    R --> V
    A --> V
    G --> V
```

The diagram describes intended system boundaries, not a guarantee that every capability is complete or validated. Provider adapters keep model, storage, and connector concerns separate from the core question and policy flow.

## Features under development

The private prototype includes work toward source version history, temporal filtering, lexical and dense retrieval with hybrid ranking, evidence packets, Notion connectivity, MCP-shaped tools, approval-gated writes, and an optional graph retrieval experiment. A browser workbench and synthetic evaluation scripts also exist in the private project. Their presence does not establish production readiness or research effectiveness; see **Development status** below.

## Technology direction

The prototype is built around Python. Its current design uses SQLite for local persistence, FastAPI for an optional HTTP layer, OpenAI API adapters for optional model capabilities, Notion as an initial connected source, and the Model Context Protocol (MCP) for scoped tool integrations. The intended user interface is a browser-based workbench. This public overview includes no executable application or dependency manifest.

## Development status

NEXUS is an experimental prototype. Recent local validation covered unit-level data, policy, temporal, and mocked connector behavior. In that environment, the HTTP route tests and MCP SDK protocol tests could not run because their dependencies were unavailable; no live OpenAI or Notion credentials were configured. Existing synthetic evaluation sets are small and self-authored. Results are diagnostic only and do not demonstrate general performance improvements.

This repository is an informational public project page, not an installable release. There are no setup commands because the implementation and its operational configuration are intentionally excluded.

## Security and privacy

The public repository is intentionally limited to this overview and repository hygiene rules. Do not add credentials, private workspace identifiers, personal source content, internal prompts, evaluation fixtures, logs, or unpublished implementation without a separate review. NEXUS's design requires authorization checks for connected actions; this document alone does not implement or guarantee those controls.

## Contributing

The public overview is not currently accepting implementation contributions. For project inquiries, use the repository's GitHub Issues only after they are enabled and reviewed for sensitive information.
