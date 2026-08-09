# Architecture Decision Records

Architecture Decision Records capture long-lived decisions that affect system structure, trust boundaries, public interfaces, deployment models or repository boundaries.

## Format

Each ADR uses:

- **Status** — Proposed, Accepted, Superseded or Rejected
- **Context** — the forces and constraints behind the decision
- **Decision** — the chosen approach
- **Consequences** — benefits, costs and follow-up constraints

## Naming

Use sequential filenames:

```text
ADR-0001-short-title.md
ADR-0002-next-decision.md
```

Do not rewrite accepted ADRs to hide history. If a decision changes, add a new ADR and mark the old one Superseded.
