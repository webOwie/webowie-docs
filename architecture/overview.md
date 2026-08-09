# Architecture Overview

## System intent

webOwie is a modular, local-first platform for intelligence workflows, automation and controlled infrastructure. The system is designed so that AI components can plan, analyze and generate changes without becoming an unrestricted authority over production systems.

## High-level model

```text
User / Operator
      |
      v
Client / Control Plane
      |
      +-------------------+
      |                   |
      v                   v
Local AI / Agents     Search / Research
      |                   |
      +---------+---------+
                |
                v
         Policy / Validation
                |
                v
        Desired State / Plan
                |
        +-------+-------+
        |               |
        v               v
 Infrastructure      External APIs
 Proxmox/Linux       GitHub/GoDaddy/...
```

## Architectural layers

### Experience layer

Desktop and web interfaces present system state, analysis and planned operations. Interfaces should not embed production credentials or implement privileged mutations directly.

### Intelligence layer

Local or remote models may classify, summarize, plan, generate code and propose infrastructure changes. Their output is treated as untrusted input until validated.

### Policy and orchestration layer

This layer converts intent into explicit desired state, applies static policy, determines whether human approval is required and produces an auditable plan.

### Execution layer

Adapters execute approved changes against Proxmox, Linux, GitHub, DNS providers and other systems. Each adapter receives only the credentials and permissions required for its responsibility.

### Evidence and observability layer

Operations should produce logs, state snapshots, validation results and provenance sufficient to explain what changed, why it changed and how to roll it back.

## Design rules

1. Prefer local processing for sensitive context.
2. Keep credentials outside model context.
3. Separate planning from execution.
4. Require explicit approval for protected operations.
5. Make infrastructure changes reproducible and reversible where possible.
6. Use open interfaces so individual vendors and models remain replaceable.
7. Record long-lived architecture decisions as ADRs.

## Protected operations

The following are never considered ordinary autonomous agent actions:

- DNS and nameserver changes
- identity and authorization policy changes
- secret creation, rotation or disclosure
- destructive infrastructure changes
- repository deletion or visibility reduction
- irreversible data migration

They require explicit validation and approval gates.
