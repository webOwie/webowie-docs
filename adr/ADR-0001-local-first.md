# ADR-0001: Local-first as the default processing model

**Status:** Accepted

## Context

webOwie handles research context, infrastructure state, credentials-adjacent metadata and potentially sensitive operational information. A design centered on mandatory remote processing would increase dependency on third-party availability, data exposure and vendor lock-in.

## Decision

webOwie uses local-first processing as the default architecture principle.

This means:

- local execution is preferred for sensitive context and infrastructure state
- remote AI or hosted services are optional adapters rather than mandatory authorities
- external processing paths must be explicit and replaceable
- credentials remain outside model context wherever possible
- interfaces should continue functioning in reduced capability when remote providers are unavailable

## Consequences

### Positive

- stronger control over sensitive data
- reduced vendor lock-in
- better support for offline and self-hosted environments
- clearer trust boundaries

### Negative

- greater local operational complexity
- hardware capacity becomes an architectural concern
- some hosted capabilities may outperform local alternatives

## Follow-up

Components may use remote services when justified, but the dependency and data flow must be documented explicitly.
