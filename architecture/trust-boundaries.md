# Trust Boundaries

## Goal

webOwie separates user intent, AI reasoning, privileged execution and external systems so that no single model or connector implicitly receives authority over the entire platform.

## Boundaries

### Operator boundary

The operator provides intent, approvals and credentials through controlled interfaces. Credentials must not be copied into documentation, prompts or issue content.

### AI boundary

Models may receive the context required to plan or analyze a task. They should not receive unrestricted infrastructure credentials. Model output is treated as a proposal until it passes validation.

### Policy boundary

A policy/validation layer classifies operations into normal, review-required and protected actions. Protected actions require explicit approval and should expose a dry-run or rollback path where possible.

### Credential boundary

Each adapter gets only the credential needed for its system. GitHub, DNS, Proxmox and other credentials remain separate and independently revocable.

### Network boundary

Services should default to the smallest reachable surface. A listening service is not automatically considered safe to expose publicly. Firewall, reverse proxy, authentication and certificate policy remain explicit decisions.

### Data boundary

Sensitive project data should remain local or in explicitly approved stores where practical. External processing paths must be visible and replaceable.

## Operation classes

| Class | Examples | Default behavior |
| --- | --- | --- |
| Automatic | documentation, formatting, tests, read-only inventory | may execute after validation |
| Review | repository creation, release preparation, non-destructive configuration | produce diff/plan and require review where appropriate |
| Protected | DNS, secrets, identity policy, destructive infrastructure | explicit operator approval required |

## Failure behavior

When validation is inconclusive, webOwie should fail closed for protected operations and preserve enough state to diagnose the failure without exposing secrets.
