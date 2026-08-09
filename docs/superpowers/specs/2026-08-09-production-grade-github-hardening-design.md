# webOwie Production-Grade GitHub Hardening Design

## Status

Approved design for implementation.

## Goal

Harden the webOwie GitHub organization for production-grade development while preserving owner recovery access and avoiding review bureaucracy that would block a primarily single-maintainer project.

## Scope

This design applies to the current repositories:

- `webOwie/.github`
- `webOwie/webowie`
- `webOwie/webowie-docs`
- `webOwie/webowie-proxmox`
- `webOwie/webowie.github.io`

It covers repository protection, CI/security baselines, repository-specific validation, workflow permissions, and merge policy. It does not create new product repositories or change production infrastructure.

## Repository tiers

### Tier 1: Critical

Repositories:

- `webOwie/webowie`
- `webOwie/webowie-proxmox`

Requirements:

- pull requests are the normal integration path to `main`
- force pushes to `main` are prohibited
- deletion of `main` is prohibited
- required status checks must pass before merge
- branches should be up to date with `main` before merge when GitHub supports this without excessive friction
- infrastructure-impacting changes must document validation and rollback/recovery behavior
- security-sensitive changes must document trust-boundary impact
- owner/admin retains emergency recovery authority

### Tier 2: Governance

Repositories:

- `webOwie/.github`
- `webOwie/webowie-docs`

Requirements:

- pull requests are the normal integration path to `main`
- force pushes and branch deletion are prohibited
- Markdown/YAML/policy validation is required
- link validation is required where practical
- owner/admin retains recovery authority

### Tier 3: Publishing

Repository:

- `webOwie/webowie.github.io`

Requirements:

- pull requests are the normal integration path to `main`
- force pushes and branch deletion are prohibited
- site/build validation and link checks are required
- GitHub Pages deployment must remain compatible with the custom domain `webowie.com`
- owner/admin retains recovery authority

## Merge policy

Squash merge is preferred for feature and maintenance pull requests to keep `main` history concise. Merge commits may remain available only where preserving branch topology is useful. Rebase merge is optional and should not be required.

The hardening phase does not require two independent reviewers. Required approvals should remain zero or one depending on what GitHub can enforce without blocking the owner. Automated checks are the primary mandatory gate during the current single-maintainer phase.

When additional maintainers join, the organization may increase approval requirements without changing the architecture described here.

## Owner recovery model

Production-grade protection must not make the organization unrecoverable by its owner. Admin/owner bypass remains available for emergency recovery, broken CI, compromised automation, or repository repair.

Bypass is not the normal development path and must not be used to avoid failing checks for ordinary changes.

## CI baseline

Each repository receives only the checks appropriate to its content. Shared intent is centralized in organization documentation, while workflow files remain repository-local unless GitHub reusable workflows provide a clear maintenance advantage.

Baseline checks:

- syntax and formatting validation relevant to repository content
- Markdown linting where Markdown is substantial
- YAML validation for workflow and configuration files
- link checking for documentation and publishing repositories
- secret detection for committed content
- dependency review when dependency manifests exist
- test/build execution when the repository has executable software

The system must avoid adding checks that cannot produce meaningful signal for a repository.

## Security automation

### Minimal workflow permissions

Every GitHub Actions workflow must declare the smallest practical `permissions` set. `write-all` and broad implicit write permissions are prohibited.

Default expectation:

```yaml
permissions:
  contents: read
```

Additional permissions are granted only to jobs that require them.

### Action pinning

Third-party GitHub Actions should be pinned to immutable commit SHAs where practical. Version tags may be used temporarily during initial setup only when a SHA pin is not yet known, and should be converted before the workflow becomes a protected required check.

### Dependency automation

Dependabot should be enabled where supported for GitHub Actions and package ecosystems actually present in a repository. Empty ecosystems must not be invented merely for uniformity.

### Secret handling

Workflows must not print secrets or tokens. Credentials must use GitHub secrets or environment-scoped secret stores. Pull requests from untrusted forks must not receive privileged credentials.

### CodeQL

CodeQL should be enabled only for repositories containing supported executable languages where it provides useful coverage. It is not required for documentation-only repositories.

### SBOM and provenance

Release-producing repositories should generate an SBOM and artifact provenance as their release process matures. The first hardening implementation may establish the structure and policy without making release generation a blocking dependency for repositories that do not yet publish artifacts.

## Protected infrastructure change gate

Tier 1 infrastructure-impacting repositories follow the existing webOwie controlled-execution model:

```text
Change
  -> Static validation
  -> Dry-run / simulation where technically available
  -> Security / trust-boundary classification
  -> Approval for protected operations
  -> Merge
```

Protected categories include:

- DNS and nameserver changes
- authentication and authorization policy
- secret-management changes
- destructive infrastructure operations
- irreversible data migrations
- repository deletion or visibility reduction

GitHub CI validates code and configuration but does not itself authorize production mutation merely because a pull request merged.

## Pull request policy

Pull requests to protected repositories must use the organization template and state:

- change summary
- validation performed
- security impact
- architecture impact
- infrastructure impact
- rollback or recovery path when applicable
- whether AI-generated material was used and reviewed

## Branch naming

Recommended branch prefixes remain:

- `feat/`
- `fix/`
- `docs/`
- `chore/`
- `refactor/`
- `test/`

No automation should reject a valid branch solely because it does not use one of these prefixes unless a later ADR explicitly makes branch naming mandatory.

## Error handling and failure behavior

A failing required check blocks normal merge.

For Tier 1 repositories, an inconclusive protected-operation validation fails closed. The workflow must report why the operation could not be validated and must not silently downgrade a protected operation to an ordinary change.

Transient external failures such as temporary link-check or registry outages should be distinguishable from deterministic repository failures so the owner can rerun the affected job rather than bypass protection blindly.

## Testing strategy

### Governance and documentation repositories

Validate:

- Markdown syntax/style
- YAML syntax
- links where practical
- GitHub issue form validity
- workflow syntax through GitHub execution

### Application repository

Preserve and run the repository's existing JavaScript, Rust, build, or packaging tests rather than replacing them with a generic organization workflow.

### Proxmox infrastructure repository

Add validation incrementally as executable modules appear. Infrastructure changes should prefer deterministic static checks and dry-runs over live production tests.

### Publishing repository

Validate the site source/build, internal links, and custom-domain files without changing DNS or Pages settings from pull-request validation jobs.

## Implementation boundaries

The first hardening implementation should:

1. add or refine organization policy and CODEOWNERS where useful
2. add repository-local CI/security baseline workflows
3. add Dependabot configuration only for ecosystems that exist
4. apply branch/ruleset protection where the available GitHub API/tooling supports it
5. document any protection that cannot be applied automatically and provide exact manual or `gh api` commands
6. verify each workflow before making it a required status check

The first implementation must not:

- enable rules that permanently lock the owner out
- require two reviewers during the current single-maintainer phase
- grant broad GitHub Actions write permissions
- expose production credentials to pull-request workflows
- execute production DNS, Proxmox, identity, or secret mutations as CI side effects
- create empty repositories simply to match future architecture names

## Success criteria

The hardening phase is complete when:

- each current repository is assigned to a documented protection tier
- `main` is protected against force push and deletion where supported
- meaningful required checks exist for each repository before they are enforced
- Tier 1 repositories run their existing tests/build validation through PR checks
- documentation/governance repositories validate Markdown/YAML and links where practical
- workflow permissions are explicitly minimal
- secret and dependency automation is configured where supported and relevant
- owner recovery remains possible
- no CI workflow mutates production infrastructure merely because a pull request is opened or merged

## Future tightening trigger

When webOwie gains additional trusted maintainers, revisit this policy to consider:

- one or two mandatory independent approvals
- CODEOWNERS-based approval requirements
- stricter admin bypass controls
- mandatory signed commits or tags
- release environment approvals

Those changes require a new ADR or an update that explicitly supersedes this single-maintainer production-grade policy.