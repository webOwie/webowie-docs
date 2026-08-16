# docs.webowie.com Sitemap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish a valid canonical XML sitemap and matching `robots.txt` for `https://docs.webowie.com/`, covering all public documentation pages while excluding internal workflow material.

**Architecture:** The repository remains the source of truth. Implementation first resolves the actual public route for every source Markdown document, then writes a static root-level `sitemap.xml` containing only direct, canonical HTTPS URLs and a root-level `robots.txt` pointing crawlers at that sitemap. Validation is performed both structurally with XML parsing and behaviorally against the deployed URLs, with redirects and internal `docs/superpowers/` content treated as failures.

**Tech Stack:** GitHub repository `webOwie/webowie-docs`, static Markdown documentation deployment, XML Sitemap protocol, `robots.txt`, Python 3 standard library (`xml.etree.ElementTree`, `urllib.parse`), `curl`, Git.

## Global Constraints

- Canonical site origin is exactly `https://docs.webowie.com/`.
- Include only stable, public documentation intended for search-engine discovery.
- Exclude `docs/superpowers/`, implementation plans, design/specification workflow files, repository maintenance files, GitHub URLs, raw Markdown source URLs, redirects and aliases.
- Use absolute HTTPS URLs only.
- Do not add query-string URLs.
- Do not add duplicate URLs.
- Do not fabricate `lastmod`; omit it unless an accurate deployment-relevant modification date is available.
- Homepage priority is `1.0`; primary documentation sections use `0.8` to `0.9`; ADR detail pages use `0.7`.
- Homepage, projects and roadmap use `weekly`; architecture and ADR pages use `monthly`.
- `robots.txt` must preserve any existing crawler directives and add `Sitemap: https://docs.webowie.com/sitemap.xml` exactly once.
- Do not publish the feature branch to `main` until route checks, XML checks and exclusion checks pass.

---

## File Structure

- Create: `sitemap.xml` — canonical public URL inventory for `docs.webowie.com`.
- Create: `robots.txt` — allows normal crawling and advertises the sitemap.
- Existing source documents used to derive public routes:
  - `README.md`
  - `PROJECTS.md`
  - `ROADMAP.md`
  - `architecture/overview.md`
  - `architecture/trust-boundaries.md`
  - `adr/README.md`
  - `adr/ADR-0001-local-first.md`
  - `adr/ADR-0002-controlled-infrastructure.md`
- Do not modify: `docs/superpowers/**` except this already-approved implementation plan and design record.

---

### Task 1: Resolve the exact public canonical routes

**Files:**
- Inspect: `README.md`
- Inspect: `PROJECTS.md`
- Inspect: `ROADMAP.md`
- Inspect: `architecture/overview.md`
- Inspect: `architecture/trust-boundaries.md`
- Inspect: `adr/README.md`
- Inspect: `adr/ADR-0001-local-first.md`
- Inspect: `adr/ADR-0002-controlled-infrastructure.md`
- No production file changes in this task.

**Interfaces:**
- Consumes: repository source paths and deployed origin `https://docs.webowie.com/`.
- Produces: one verified canonical public URL for each source document, used verbatim in Task 2.

- [ ] **Step 1: Verify the homepage resolves directly**

Run:

```bash
curl -sS -o /dev/null -w '%{http_code} %{url_effective}\n' https://docs.webowie.com/
```

Expected: HTTP `200` and effective URL `https://docs.webowie.com/`.

- [ ] **Step 2: Probe candidate routes for the top-level documents**

Run:

```bash
for url in \
  https://docs.webowie.com/projects/ \
  https://docs.webowie.com/PROJECTS \
  https://docs.webowie.com/PROJECTS.html \
  https://docs.webowie.com/roadmap/ \
  https://docs.webowie.com/ROADMAP \
  https://docs.webowie.com/ROADMAP.html; do
  curl -sS -o /dev/null -w '%{http_code} %{redirect_url} %{url_effective}\n' "$url"
done
```

Expected: exactly one non-redirecting HTTP `200` route for `PROJECTS.md` and exactly one non-redirecting HTTP `200` route for `ROADMAP.md`. Do not select a URL returning `3xx`, `4xx`, `5xx`, or a raw `.md` URL.

- [ ] **Step 3: Probe candidate routes for architecture documents**

Run:

```bash
for url in \
  https://docs.webowie.com/architecture/ \
  https://docs.webowie.com/architecture/overview/ \
  https://docs.webowie.com/architecture/overview.html \
  https://docs.webowie.com/architecture/trust-boundaries/ \
  https://docs.webowie.com/architecture/trust-boundaries.html; do
  curl -sS -o /dev/null -w '%{http_code} %{redirect_url} %{url_effective}\n' "$url"
done
```

Expected: one direct HTTP `200` canonical route representing `architecture/overview.md` and one direct HTTP `200` canonical route representing `architecture/trust-boundaries.md`.

- [ ] **Step 4: Probe candidate routes for ADR documents**

Run:

```bash
for url in \
  https://docs.webowie.com/adr/ \
  https://docs.webowie.com/adr/ADR-0001-local-first/ \
  https://docs.webowie.com/adr/ADR-0001-local-first.html \
  https://docs.webowie.com/adr/ADR-0002-controlled-infrastructure/ \
  https://docs.webowie.com/adr/ADR-0002-controlled-infrastructure.html; do
  curl -sS -o /dev/null -w '%{http_code} %{redirect_url} %{url_effective}\n' "$url"
done
```

Expected: one direct HTTP `200` route for the ADR index and one direct HTTP `200` route for each ADR detail document.

- [ ] **Step 5: Stop rather than invent a route if any source page has no direct public URL**

If any source document has no direct HTTP `200` route, do not continue to Task 2. Record which source document lacks a public route and fix the documentation deployment/router first. A redirect target may be used only after it is independently verified as the direct canonical `200` page.

- [ ] **Step 6: Commit only if route-resolution documentation was added**

No commit is required when this task changes no repository files.

---

### Task 2: Create the canonical `sitemap.xml`

**Files:**
- Create: `sitemap.xml`

**Interfaces:**
- Consumes: the eight direct canonical URLs verified in Task 1.
- Produces: `https://docs.webowie.com/sitemap.xml` after deployment.

- [ ] **Step 1: Write a failing precondition check confirming the sitemap does not yet exist**

Run:

```bash
test ! -e sitemap.xml
```

Expected: exit code `0` on the feature branch before creation.

- [ ] **Step 2: Create `sitemap.xml` using only the verified direct routes**

Use this structure, replacing a candidate route only when Task 1 proved a different direct canonical route for the same source document:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://docs.webowie.com/</loc>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://docs.webowie.com/projects/</loc>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://docs.webowie.com/roadmap/</loc>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://docs.webowie.com/architecture/</loc>
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://docs.webowie.com/architecture/trust-boundaries/</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://docs.webowie.com/adr/</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://docs.webowie.com/adr/ADR-0001-local-first/</loc>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://docs.webowie.com/adr/ADR-0002-controlled-infrastructure/</loc>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
</urlset>
```

Do not add `lastmod` unless a deployment-relevant date can be proven accurately for each entry.

- [ ] **Step 3: Validate XML well-formedness, host, scheme, duplicates and exclusions**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
from urllib.parse import urlparse
import xml.etree.ElementTree as ET

path = Path('sitemap.xml')
root = ET.parse(path).getroot()
ns = {'sm': 'http://www.sitemaps.org/schemas/sitemap/0.9'}
locs = [el.text.strip() for el in root.findall('sm:url/sm:loc', ns)]

assert len(locs) == 8, f'expected 8 sitemap URLs, got {len(locs)}'
assert len(locs) == len(set(locs)), 'duplicate sitemap URLs found'
for loc in locs:
    parsed = urlparse(loc)
    assert parsed.scheme == 'https', loc
    assert parsed.netloc == 'docs.webowie.com', loc
    assert not parsed.query, loc
    assert not loc.endswith('.md'), loc
    assert '/docs/superpowers/' not in loc, loc
    assert 'github.com' not in loc, loc
print('sitemap.xml structural validation passed')
PY
```

Expected:

```text
sitemap.xml structural validation passed
```

- [ ] **Step 4: Validate every sitemap URL returns a direct HTTP 200**

Run:

```bash
python3 - <<'PY'
import xml.etree.ElementTree as ET
ns = {'sm': 'http://www.sitemaps.org/schemas/sitemap/0.9'}
root = ET.parse('sitemap.xml').getroot()
for el in root.findall('sm:url/sm:loc', ns):
    print(el.text.strip())
PY
```

Pipe each printed URL through:

```bash
while read -r url; do
  result=$(curl -sS -o /dev/null -w '%{http_code} %{redirect_url}' "$url")
  code=${result%% *}
  redirect=${result#* }
  test "$code" = "200" || { echo "FAIL $url -> $result"; exit 1; }
  test -z "$redirect" || { echo "FAIL redirect $url -> $redirect"; exit 1; }
  echo "PASS $url"
done
```

Expected: eight `PASS` lines and no redirects.

- [ ] **Step 5: Commit the sitemap**

```bash
git add sitemap.xml
git commit -m "seo: add docs sitemap"
```

---

### Task 3: Create `robots.txt` and advertise the sitemap

**Files:**
- Create: `robots.txt`

**Interfaces:**
- Consumes: canonical sitemap URL `https://docs.webowie.com/sitemap.xml`.
- Produces: crawler discovery entry for the sitemap.

- [ ] **Step 1: Confirm the repository has no existing `robots.txt`**

Run:

```bash
test ! -e robots.txt
```

Expected: exit code `0`. If the file exists by execution time, read it first and preserve all existing crawler directives instead of replacing them.

- [ ] **Step 2: Create `robots.txt`**

```text
User-agent: *
Allow: /

Sitemap: https://docs.webowie.com/sitemap.xml
```

- [ ] **Step 3: Validate the sitemap declaration appears exactly once**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
text = Path('robots.txt').read_text(encoding='utf-8')
line = 'Sitemap: https://docs.webowie.com/sitemap.xml'
assert text.count(line) == 1, 'sitemap declaration must appear exactly once'
assert 'Disallow: /' not in text, 'site-wide crawl block detected'
print('robots.txt validation passed')
PY
```

Expected:

```text
robots.txt validation passed
```

- [ ] **Step 4: Commit `robots.txt`**

```bash
git add robots.txt
git commit -m "seo: advertise docs sitemap"
```

---

### Task 4: Final verification and integration readiness

**Files:**
- Verify: `sitemap.xml`
- Verify: `robots.txt`
- Verify unchanged internal content: `docs/superpowers/**`

**Interfaces:**
- Consumes: completed Task 2 and Task 3 artifacts.
- Produces: a feature branch proven ready for fast-forward/PR integration into `main`.

- [ ] **Step 1: Re-run structural validation from repository state**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
from urllib.parse import urlparse
import xml.etree.ElementTree as ET

root = ET.parse('sitemap.xml').getroot()
ns = {'sm': 'http://www.sitemaps.org/schemas/sitemap/0.9'}
locs = [el.text.strip() for el in root.findall('sm:url/sm:loc', ns)]
assert len(locs) == 8
assert len(locs) == len(set(locs))
assert all(urlparse(x).scheme == 'https' for x in locs)
assert all(urlparse(x).netloc == 'docs.webowie.com' for x in locs)
assert all('/docs/superpowers/' not in x for x in locs)
robots = Path('robots.txt').read_text(encoding='utf-8')
assert robots.count('Sitemap: https://docs.webowie.com/sitemap.xml') == 1
print('final static validation passed')
PY
```

Expected:

```text
final static validation passed
```

- [ ] **Step 2: Review the branch diff**

Run:

```bash
git diff main...HEAD -- sitemap.xml robots.txt
```

Expected: only the intended sitemap and robots additions for production SEO behavior. The already-approved design and plan files may also exist on the feature branch, but no unrelated production files should change.

- [ ] **Step 3: Confirm the branch is based on current `main` before integration**

Run:

```bash
git fetch origin main
git merge-base --is-ancestor origin/main HEAD
```

Expected: exit code `0`. If `main` advanced, rebase or merge the current `main` into the feature branch and repeat all validations before integration.

- [ ] **Step 4: After integration and deployment, verify public artifacts**

Run:

```bash
curl -fsS https://docs.webowie.com/sitemap.xml | python3 -c 'import sys, xml.etree.ElementTree as ET; ET.parse(sys.stdin); print("public sitemap XML valid")'
curl -fsS https://docs.webowie.com/robots.txt | grep -Fx 'Sitemap: https://docs.webowie.com/sitemap.xml'
```

Expected:

```text
public sitemap XML valid
Sitemap: https://docs.webowie.com/sitemap.xml
```

- [ ] **Step 5: Confirm all public sitemap entries remain direct HTTP 200 after deployment**

Use the same URL enumeration and `curl` check from Task 2 Step 4 against the deployed sitemap. Expected: eight direct `200` responses with no `redirect_url`.

- [ ] **Step 6: Mark implementation ready for integration**

Do not claim completion until Tasks 1–4 pass. At that point the branch is ready to merge to `main` or open as a pull request.
