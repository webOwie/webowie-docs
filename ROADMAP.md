# webOwie Roadmap

The roadmap is organized by capability maturity rather than calendar promises.

## Phase 1 — Foundation

- organization governance and contribution defaults
- canonical architecture documentation and ADR process
- public website on `webowie.com`
- Proxmox control-plane prototype with read/analyze-first behavior
- GitHub and DNS bootstrap automation
- baseline security model and trust boundaries

## Phase 2 — Controlled infrastructure

- desired-state model for infrastructure changes
- validation, simulation and rollback gates
- Proxmox certificate automation using DNS-01/ACME
- VLAN and network-management module
- backup, monitoring and storage management
- reusable deployment modules for self-hosted services

## Phase 3 — Local intelligence platform

- local AI model routing and agent orchestration
- search/source integration layer
- reproducible OSINT research workflows
- structured evidence and provenance model
- controlled connectors for external services

## Phase 4 — Product boundaries

Split components into independent repositories only when release or trust boundaries justify it. Likely candidates include client, core, search, agent, MCP, auth and mail.

## Phase 5 — Distribution and ecosystem

- signed desktop releases
- SBOM and provenance for release artifacts
- stable APIs and SDKs where justified
- integration catalog
- operator documentation and reference deployments

## Non-goals

- unrestricted AI-to-production mutation
- credential sharing between unrelated components
- creating empty repositories for conceptual completeness
- hard dependency on a single hosted AI or infrastructure vendor
