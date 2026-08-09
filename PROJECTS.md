# Repository Map

This document defines the current responsibility of each webOwie repository and the conditions for creating new ones.

| Repository | Visibility | Responsibility |
| --- | --- | --- |
| `webOwie/.github` | Public | Organization profile, governance, security and contribution defaults |
| `webOwie/webowie` | Public | Current client/control-plane implementation and application-facing work |
| `webOwie/webowie-docs` | Public | Cross-project architecture, ADRs, security model and technical documentation |
| `webOwie/webowie-proxmox` | Private | Proxmox infrastructure, deployment, automation and environment-specific implementation |
| `webOwie/webowie.github.io` | Public | Public website for `webowie.com` |

## Repository boundary rule

Create a new repository only when a component has at least one of these properties:

- independent release lifecycle
- separate security or trust boundary
- distinct deployment model
- clear ownership or maintenance responsibility
- reuse outside the current application

Do not create repositories merely to mirror conceptual modules that do not yet have independent code or operations.

## Planned repositories

The following names are reserved as likely future boundaries, not commitments to create empty repositories:

- `webowie-client` — local desktop client when separated from current application work
- `webowie-core` — shared platform services and domain logic
- `webowie-search` — search and source-integration subsystem
- `webowie-agent` — local agent/control-plane runtime
- `webowie-mcp` — remote MCP integration gateway
- `webowie-auth` — identity and authentication service
- `webowie-mail` — mail integration and operations

A planned repository becomes real only after its boundary is justified by an ADR.
