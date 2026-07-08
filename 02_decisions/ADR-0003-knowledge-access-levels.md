# ADR-0003: Knowledge Access Levels

## Status

Accepted

## Context

Actutrade will contain different categories of knowledge.

Some knowledge may be public.
Some may be available only to registered users, students, advanced users, or paid members.
Some may remain internal or confidential and should never be exposed to the public.

This must be planned before the knowledge base grows.

## Decision

Every future knowledge atom must include explicit access metadata.

GitHub repository access and future user access are separate concerns.

The repository may remain private while knowledge atoms still declare future publication rules.

## Access tiers

Initial tiers:

- `public` — may be published openly.
- `free` — may be shown to registered free users.
- `student` — may be shown to students or subscribers.
- `advanced` — may be shown only at advanced learning levels.
- `premium` — may be shown to paid premium users.
- `internal` — internal project knowledge.
- `confidential` — must not be published.

## Required metadata

A knowledge atom should include:

```yaml
access:
  tier: internal
  audience:
    - core_team
  publishable: false
  reason: "Foundation default: not reviewed for publication"
```

## Consequences

- Publication pipelines must filter knowledge by metadata.
- Access control must not rely only on folder names.
- Confidential knowledge must never be accidentally included in public builds.
- Future tooling should validate access metadata.

## Alternatives considered

### Separate repositories for public and private knowledge

Not accepted as the foundation decision.

Separate repositories may be useful later, but they may also fragment the source of truth too early.

### Folder-based access only

Rejected because folders alone are too implicit and easy to misuse.

## Notes

The default for new knowledge should be restrictive until reviewed.
