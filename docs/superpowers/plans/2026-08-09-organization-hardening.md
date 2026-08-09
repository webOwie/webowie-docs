# webOwie Organization Hardening Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Establish organization-wide governance, contribution defaults, canonical architecture documentation, ADRs and a repository roadmap for webOwie.

**Architecture:** Use `webOwie/.github` as the organization-wide governance layer and `webOwie/webowie-docs` as the canonical cross-project architecture layer. Preserve implementation-specific documentation in the repositories that own the code.

**Tech Stack:** GitHub organization defaults, Markdown, GitHub issue forms, pull request templates.

## Global Constraints

- Keep `webOwie/webowie` implementation content intact.
- Do not create empty repositories merely for conceptual modules.
- Treat AI-generated changes as untrusted until reviewed and validated.
- Protected infrastructure operations require explicit validation and approval.

---

### Task 1: Organization governance

**Files:**
- Modify: `.github/profile/README.md`
- Modify: `.github/CONTRIBUTING.md`
- Modify: `.github/SECURITY.md`
- Create: `.github/GOVERNANCE.md`
- Create: `.github/SUPPORT.md`
- Create: `.github/PULL_REQUEST_TEMPLATE.md`
- Create: `.github/ISSUE_TEMPLATE/bug.yml`
- Create: `.github/ISSUE_TEMPLATE/feature.yml`
- Create: `.github/ISSUE_TEMPLATE/architecture.yml`
- Create: `.github/ISSUE_TEMPLATE/config.yml`

- [x] Define organization profile and repository map.
- [x] Define governance and protected-operation policy.
- [x] Define contribution and security rules.
- [x] Add standard pull request and issue intake templates.

### Task 2: Architecture foundation

**Files:**
- Modify: `webowie-docs/README.md`
- Create: `webowie-docs/PROJECTS.md`
- Create: `webowie-docs/ROADMAP.md`
- Create: `webowie-docs/architecture/overview.md`
- Create: `webowie-docs/architecture/trust-boundaries.md`

- [x] Establish canonical documentation index.
- [x] Document repository boundaries and roadmap.
- [x] Document system layers and trust boundaries.

### Task 3: ADR foundation

**Files:**
- Create: `webowie-docs/adr/README.md`
- Create: `webowie-docs/adr/ADR-0001-local-first.md`
- Create: `webowie-docs/adr/ADR-0002-controlled-infrastructure.md`

- [x] Define ADR process.
- [x] Record local-first architecture decision.
- [x] Record separation of AI planning and privileged execution.

### Task 4: Review and merge

- [ ] Review branch diffs for accidental implementation changes.
- [ ] Open pull requests against `main`.
- [ ] Verify PR content and merge after review.
