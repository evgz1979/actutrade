# ADR-0002: Single Source of Truth

## Status

Accepted

## Context

Actutrade will need to serve the same knowledge in many forms:

- internal research notes;
- public articles;
- paid lessons;
- exercises;
- AI mentor context;
- graph data;
- flashcards;
- simulations;
- future product interfaces.

Duplicating knowledge across formats would create inconsistency.

## Decision

The repository is the single source of truth.

Canonical knowledge must live in structured source files.
Generated outputs must not become canonical.

## Consequences

- Markdown with YAML front matter will be used for knowledge atoms.
- Generated content may exist later, but must be reproducible from source knowledge.
- The project must distinguish source from generated artifacts.
- Any future database should be treated as a projection, not the source.

## Alternatives considered

### Database as source of truth

Rejected for the foundation stage because it makes knowledge less transparent, less reviewable, and less natural for Git-based evolution.

### Documents without metadata

Rejected because the system must be machine-readable.

## Notes

The single source of truth may later feed databases, search indexes, vector stores, public sites, private apps, and AI systems.
