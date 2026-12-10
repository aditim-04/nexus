# NEXUS

**A temporal, provenance-aware knowledge assistant with MCP-based tool integrations and hybrid retrieval.**

NEXUS is a research-oriented project exploring how a personal knowledge assistant can answer questions across connected sources while preserving where information came from and when it was true. A key design distinction is between when a source was modified and the period when the information it contains was valid in the real world. Its design emphasizes traceable evidence, explicit uncertainty, and human approval before changes are made through connected tools.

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

The diagram presents the intended high-level flow: information from connected sources is retrieved with temporal context, answers are grounded in evidence, and external actions pass through an approval boundary.

## Features under development

The project explores source history, temporal retrieval, provenance-preserving evidence, evidence-grounded answers, uncertainty handling, and approval-gated actions through connected tools. These are areas of ongoing research and development, not claims of complete or production-ready capabilities.

## Technology direction

The project uses Python and explores integrations with the OpenAI API, Notion, and the Model Context Protocol (MCP) for connected knowledge sources and tool interactions. This public overview includes no executable application or dependency manifest.

## Development status

NEXUS is an experimental research prototype under active development. Implementation and evaluation details are not publicly released.

## Security and privacy

The public repository is intentionally limited to this overview and repository hygiene rules. Do not add credentials, private workspace identifiers, personal source content, internal prompts, evaluation materials, logs, or unpublished implementation without a separate review. Approval and authorization are core design requirements for connected actions; this document alone does not implement or guarantee those controls.

## Contributing

The public overview is not currently accepting implementation contributions. For project inquiries, use the repository's GitHub Issues only after they are enabled and reviewed for sensitive information.
