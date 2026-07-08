# ADR-0001: Knowledge First

## Status

Accepted

## Context

Actutrade may eventually include web applications, mobile applications, AI tools, simulations, backtesting, journals, and training interfaces.

If knowledge is embedded directly into application code, lessons, UI screens, or prompts, the system will become fragmented and difficult to evolve.

## Decision

Actutrade adopts a knowledge-first architecture.

Knowledge must be represented independently from any application interface.

The core knowledge base must be structured, versioned, machine-readable, and human-readable.

## Consequences

- Knowledge will be stored as Markdown files with metadata.
- Application code must consume knowledge, not own it.
- Lessons, exercises, tests, and AI prompts must be derived from knowledge.
- The knowledge model must be designed before major application features.

## Alternatives considered

### Application-first

Build the UI first and add content later.

Rejected because it makes the interface the hidden architecture of the knowledge.

### Course-first

Write lessons first and derive structure later.

Rejected because lessons are sequences, not canonical knowledge objects.

## Notes

This decision may slow early visible progress, but it protects the long-term integrity of the project.
