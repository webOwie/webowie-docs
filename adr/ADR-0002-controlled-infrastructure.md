# ADR-0002: Separate AI planning from privileged infrastructure execution

**Status:** Accepted

## Context

webOwie is intended to use AI for analysis, code generation, architecture work and infrastructure planning. Direct model access to unrestricted production credentials would collapse trust boundaries and make generated mistakes operationally dangerous.

## Decision

AI planning and privileged execution are separated by policy and validation gates.

The default mutation path is:

```text
Intent
  -> Desired State
  -> Static Validation
  -> Simulation / Dry-run
  -> Approval when required
  -> Apply
  -> Verification
  -> Commit or Rollback
```

Protected operations include DNS, nameservers, identity policy, secrets and destructive infrastructure changes.

## Consequences

### Positive

- model mistakes do not automatically become production mutations
- credentials can remain scoped to dedicated adapters
- changes become auditable and easier to review
- rollback planning is part of the operation model

### Negative

- more implementation work than direct API execution
- some workflows require explicit operator confirmation
- adapters and policy rules must be maintained

## Follow-up

Future agent and MCP components must preserve this boundary rather than exposing raw administrative credentials to model context.
