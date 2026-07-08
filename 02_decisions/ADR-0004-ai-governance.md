# ADR-0004: AI Governance

## Status

Accepted

## Context

Actutrade uses AI assistants in multiple roles: architecture discussion, implementation, review, documentation, and future user-facing learning features.

Without clear governance, AI may accidentally become the hidden owner of architecture, ontology, or business logic.

## Decision

AI may assist, propose, implement, review, and analyze.

AI must not own final architecture decisions.

Architecture decisions must be made by humans and documented through the Constitution, ADRs, or approved specifications.

Codex acts as implementation engineer.

ChatGPT acts as knowledge and system architect assistant.

Eugene acts as founder, domain knowledge owner, and final decision maker.

## Consequences

- AI-generated changes must follow approved specifications.
- Codex must not invent ontology or business logic.
- ChatGPT may propose architecture, but final acceptance belongs to Eugene.
- Important AI-related decisions must be documented.
- The repository remains the source of truth.

## Notes

AI is a tool for strengthening the project, not a replacement for ownership, judgment, or responsibility.
