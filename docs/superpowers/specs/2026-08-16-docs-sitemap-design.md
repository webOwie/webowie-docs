# docs.webowie.com Sitemap Design

## Goal

Create a canonical XML sitemap for `https://docs.webowie.com/` from the public documentation currently stored in `webOwie/webowie-docs`.

## Scope

The sitemap will include only stable, public documentation pages that are intended to be discoverable by search engines. Internal planning material under `docs/superpowers/` will not be indexed.

## Source repository

- Repository: `webOwie/webowie-docs`
- Default branch: `main`
- Public documentation files currently in scope:
  - `README.md`
  - `PROJECTS.md`
  - `ROADMAP.md`
  - `architecture/overview.md`
  - `architecture/trust-boundaries.md`
  - `adr/README.md`
  - `adr/ADR-0001-local-first.md`
  - `adr/ADR-0002-controlled-infrastructure.md`

## Canonical URL model

The deployment is assumed to expose repository Markdown as human-readable documentation pages under `https://docs.webowie.com/`.

Canonical sitemap targets:

- `https://docs.webowie.com/`
- `https://docs.webowie.com/projects/`
- `https://docs.webowie.com/roadmap/`
- `https://docs.webowie.com/architecture/`
- `https://docs.webowie.com/architecture/trust-boundaries/`
- `https://docs.webowie.com/adr/`
- `https://docs.webowie.com/adr/ADR-0001-local-first/`
- `https://docs.webowie.com/adr/ADR-0002-controlled-infrastructure/`

If the existing deployment maps Markdown files to different public routes, implementation must use the actual rendered routes rather than these proposed paths.

## Sitemap structure

Create a root-level `sitemap.xml` using the standard XML Sitemap protocol:

- UTF-8 XML
- `<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`
- one `<url>` per canonical public page
- absolute HTTPS URLs only
- no redirect URLs
- no duplicate URLs
- no query-string URLs
- no internal development documentation

The homepage receives priority `1.0`. Primary documentation sections receive `0.8` to `0.9`. ADR detail pages receive `0.7`.

`changefreq` is advisory only and will be conservative:

- homepage, projects and roadmap: `weekly`
- architecture and ADR indexes: `monthly`
- individual ADRs and trust-boundary documents: `monthly`

`lastmod` will only be used where an accurate source-controlled modification date can be represented. It must not be fabricated merely to make the sitemap appear current.

## robots.txt integration

If `docs.webowie.com` does not already expose a `robots.txt`, implementation should create one containing:

```text
User-agent: *
Allow: /

Sitemap: https://docs.webowie.com/sitemap.xml
```

If a robots file already exists, implementation should preserve its existing crawler directives and add only the sitemap declaration when necessary.

## Exclusions

The following content must not be included in the public sitemap:

- `docs/superpowers/`
- implementation plans
- design/specification workflow files
- repository-only maintenance files
- GitHub URLs
- raw Markdown source URLs
- redirects or aliases whose canonical target is another URL

## Validation

Before publication, implementation must verify:

1. `sitemap.xml` is well-formed XML.
2. Every `<loc>` uses `https://docs.webowie.com/`.
3. Every listed URL corresponds to a public documentation route.
4. No `docs/superpowers/` content is present.
5. There are no duplicate `<loc>` values.
6. No sitemap entry intentionally resolves through a redirect.
7. `robots.txt` points to the canonical sitemap when applicable.

## Deployment

The sitemap will live at repository root so that the deployed documentation site can expose it as:

`https://docs.webowie.com/sitemap.xml`

The change should be implemented on the feature branch first and only merged to `main` after route and XML verification.

## Success criteria

The work is complete when `https://docs.webowie.com/sitemap.xml` resolves publicly as valid XML and contains every intended public documentation page, while excluding internal workflow material and redirect-only URLs.
