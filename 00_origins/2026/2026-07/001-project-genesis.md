---
type: dialogue-summary
status: historical
importance: high
participants:
  - Eugene
  - ChatGPT
related:
  - 01_constitution/00_manifest.md
  - 02_decisions/ADR-0001-knowledge-first.md
  - 02_decisions/ADR-0002-single-source-of-truth.md
  - 02_decisions/ADR-0003-knowledge-access-levels.md
---

# Project Genesis

This document records the birth of Actutrade as an engineering and research project.

Actutrade did not begin as a course, a website, or a trading application.
It began as the intention to systematize accumulated trading knowledge, understand its value, and build a durable model capable of supporting education, research, AI mentoring, and practical training.

## Foundational ideas

The early dialogue established several core ideas:

- Actutrade must be knowledge-first.
- The repository must remember the thinking of the project.
- Knowledge must be separated from application code.
- Lessons must be derived from knowledge, not used as the primary knowledge format.
- The system must support access levels from the beginning.
- Intuition may start an investigation, but it does not replace validation.
- The goal is not to reduce all unknowns, but to improve the quality of the model while unknowns inevitably grow.

## Roles

Eugene is the author of domain knowledge, observations, intuition, and product direction.

ChatGPT acts as knowledge architect, critic, editor, and system designer.

Codex may act as implementation engineer, executing specifications and modifying the repository.

## Important principles born here

### The Repository Remembers

If an important thought exists only in a conversation or in someone's head, it is not yet part of the project.

It becomes part of Actutrade only when it is captured in the repository.

### Intuition starts research

Human intuition is allowed and valued.
It may identify hidden patterns before they can be formally explained.

But every intuitive insight must eventually be clarified, structured, challenged, and, when possible, validated.

### Architecture before acceleration

Actutrade must not sacrifice structural quality for quick visible progress.

The project should grow through deliberate decisions, not through random accumulation.

## Decisions born in this dialogue

- Create a private source-of-truth repository.
- Store project origins in `00_origins/`.
- Store constitutional principles in `01_constitution/`.
- Store ADRs in `02_decisions/`.
- Store knowledge as structured Markdown atoms in `04_knowledge/`.
- Use access metadata on every future knowledge atom.
- Treat GitHub access and future user access as separate layers.
- Avoid publishing confidential or proprietary knowledge accidentally.

## Open questions

- What is the smallest valid knowledge atom?
- What is the first true trading concept in the Actutrade ontology?
- What is the exact boundary between observation, hypothesis, fact, and model?
- How should private knowledge be separated during future publication builds?
- What is the first executable specification for Codex?

## Next step

Create the Foundation commit.
