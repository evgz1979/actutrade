# Spec 0001: Repository Foundation

## Goal

Create the initial repository structure for Actutrade.

## Scope

This spec creates only foundation documents and directories.

It must not introduce production code.

## Required directories

- `00_origins/`
- `01_constitution/`
- `02_decisions/`
- `03_glossary/`
- `04_knowledge/`
- `05_specs/`
- `06_graph/`
- `07_docs/`
- `08_tools/`
- `workspace/`

## Required files

- `README.md`
- `.gitignore`
- `.editorconfig`
- `00_origins/README.md`
- `00_origins/2026/2026-07/001-project-genesis.md`
- `01_constitution/00_manifest.md`
- `01_constitution/01_principles.md`
- `02_decisions/README.md`
- `02_decisions/ADR-0001-knowledge-first.md`
- `02_decisions/ADR-0002-single-source-of-truth.md`
- `02_decisions/ADR-0003-knowledge-access-levels.md`
- `03_glossary/README.md`
- `04_knowledge/README.md`
- `04_knowledge/_templates/knowledge_atom.md`
- `05_specs/README.md`
- `05_specs/0001-repository-foundation.md`
- `06_graph/README.md`
- `07_docs/README.md`
- `08_tools/README.md`
- `workspace/README.md`

## Acceptance criteria

- Repository contains no application code.
- Repository explains its purpose.
- ADRs define core architecture.
- Knowledge atom template includes access metadata.
- Origins section preserves project genesis.
- Commit message should be `feat: foundation`.
