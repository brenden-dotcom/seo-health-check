# Audit Procedures — Universal

The working manual for the universal audit (Phase 2). Runs on every site regardless of type. When the
skill says "dig deep," this is what deep means.

## Tooling order

1. **WebFetch** — get the raw HTML of the page. Default for everyone.
2. **Headless browser / Chrome extension** — only if available, for JS-rendered sites.
3. **PageSpeed Insights public URL** — for Core Web Vitals.
4. **Web search** — indexing checks, competitor discovery.

If WebFetch returns near-empty HTML (a JS shell with no real content), note degraded mode and score
only what's observable.

---

## 2.1 Crawlability & indexing

```
GET https://<domain>/robots.txt
GET https://<domain>/sitemap.xml
```

Capture and flag:
- **robots.txt** — any `Disallow: /` that blocks the whole site (CRITICAL). Is a `Sitemap:` line present?
- **sitemap.xml** — does it exist? URL count? Are dates stale (no updates in 12+ months)?
- **HTTPS** — is the site served over https with a valid cert? http-only = HIGH.
- **Canonical tags** — present on key pages? Pointing to the right URL (not a dev/staging domain)?
- **noindex** — scan for `<meta name="robots" content="noindex">` on pages that should rank (CRITICAL if on homepage).
- **Redirect chains** — does the homepage resolve in one hop, or chain http→https→www→trailing-slash?
- **www vs non-www** — pick one canonical host; both resolving 200 without redirect = duplicate-content risk.

## 2.2 On-page audit (homepage + up to 3 key pages)

**Preferred (if a browser/JS tool is available)** — run this in the page to capture a full snapshot:

```javascript
JSON.stringify({
  url: location.href,
  title: document.title,
  titleLength: document.title.length,
  metaDescription: document.querySelector('meta[name="description"]')?.content || null,
  metaDescLength: (document.querySelector('meta[name="description"]')?.content || '').length,
  metaRobots: document.querySelector('meta[name="robots"]')?.content || null,
  canonical: document.querySelector('link[rel="canonical"]')?.href || null,
  viewport: document.querySelector('meta[name="viewport"]')?.content || null,
  ogTitle: document.querySelector('meta[property="og:title"]')?.content || null,
  ogDesc: document.querySelector('meta[property="og:description"]')?.content || null,
  ogImage: document.querySelector('meta[property="og:image"]')?.content || null,
  h1Count: document.querySelectorAll('h1').length,
  h1Texts: [...document.querySelectorAll('h1')].map(e => e.innerText.trim()),
  h2Count: document.querySelectorAll('h2').length,
  imgCount: document.querySelectorAll('img').length,
  imgWithoutAlt: [...document.querySelectorAll('img')].filter(i => !i.alt).length,
  totalLinks: document.querySelectorAll('a[href]').length,
  wordCount: document.body.innerText.split(/\s+/).filter(Boolean).length,
  hasForm: !!document.querySelector('form'),
  telLinks: document.querySelectorAll('a[href^="tel:"]').length,
  schemaScripts: document.querySelectorAll('script[type="application/ld+json"]').length,
  schemaTypes: [...document.querySelectorAll('script[type="application/ld+json"]')]
    .map(s => { try { return JSON.parse(s.innerText)['@type']; } catch { return 'invalid-json'; } })
})
```

**Fallback (WebFetch only — the path everyone has):** From the raw HTML, read the same things by hand:
- `<title>` text and length
- `<meta name="description">` content and length
- `<meta name="viewport">` present?
- `<link rel="canonical">` href
- count of `<h1>` tags and their text; count of `<h2>`
- count of `<img>` tags and how many are missing an `alt` attribute
- count of `<a href>` links
- approximate visible word count
- every `<script type="application/ld+json">` block — parse it, note the `@type`

## 2.3 Title tag scoring

| Length (chars) | Verdict |
|----------------|---------|
| 0 | CRITICAL — missing title |
| 1–29 | HIGH — too short, wasting space |
| 30–60 | OK |
| 61–70 | OK (at the truncation limit) |
| 71+ | MEDIUM — will truncate in results |

Also flag: generic "Home" / "Untitled" (CRITICAL), no brand name (MEDIUM), duplicate title across
multiple pages (HIGH), missing the page's primary keyword (HIGH).

## 2.4 Meta description scoring

| Length (chars) | Verdict |
|----------------|---------|
| 0 | HIGH — missing; Google auto-generates an unreliable one |
| 1–69 | MEDIUM — too short |
| 70–160 | OK |
| 161+ | MEDIUM — truncates |

Also flag: duplicate across pages (HIGH), no call-to-action verb (LOW), doesn't match page content (MEDIUM).

## 2.5 Headings & content

- **No H1** or **multiple H1s** on a page → MEDIUM (one clear H1 per page).
- **H1 identical to title with no keyword** → LOW.
- **Thin content** — a key landing page under ~200 words → MEDIUM (under 100 → HIGH).
- **Heading hierarchy skips levels** (H1 → H3 with no H2) → LOW.

## 2.6 Images

- **Images missing alt text** — count them. >50% missing → MEDIUM; a few → LOW. (Accessibility + image search.)
- **Huge images** — any single image over ~1 MB, or hero images not in a modern format (WebP/AVIF) → MEDIUM (ties to CWV).

## 2.7 Structured data (schema)

Parse every JSON-LD block found. Score:
- **No schema at all** → HIGH (MEDIUM for a tiny brochure site).
- **Only `Organization`/`WebSite`, nothing for the site type** → MEDIUM.
- **Schema present but invalid JSON** → HIGH (it's doing nothing).
- **Missing the type that matters for this site** (see `schema-templates.md`): Article for blogs,
  Product for stores, LocalBusiness for local, etc. → MEDIUM–HIGH.

## 2.8 Core Web Vitals

Open the public PageSpeed report:
`https://pagespeed.web.dev/analysis?url=<URL>&form_factor=mobile`

If a browser tool is available, capture:

```javascript
JSON.stringify({
  performance: document.querySelector('.lh-gauge__percentage')?.innerText,
  metrics: [...document.querySelectorAll('.lh-metric')].map(m => ({
    name: m.querySelector('.lh-metric__title')?.innerText,
    value: m.querySelector('.lh-metric__value')?.innerText
  }))
})
```

Otherwise read the scores off the page. Score:

| Metric | MEDIUM | HIGH |
|--------|--------|------|
| LCP (Largest Contentful Paint) | > 2.5s | > 4s |
| INP (Interaction to Next Paint) | > 200ms | > 500ms |
| CLS (Cumulative Layout Shift) | > 0.1 | > 0.25 |
| Performance score | < 70 | < 50 |

## 2.9 Mobile & basics

- **No `<meta name="viewport">`** → HIGH (site won't render right on phones).
- **No favicon** → LOW.
- **Broken links** — sample the main nav links; any 404s → MEDIUM.
- **Mixed content** — https page loading http assets → MEDIUM.

---

## Minimum bar

A real audit considers **12+ issues** before prioritizing — even if most end up LOW and don't make the
report. If you have fewer than 12 things checked, you haven't dug hard enough. Log everything; the
report surfaces only the top 5, but the full table shows the rest.
