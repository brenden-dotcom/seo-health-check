---
name: seo-health-check
description: >
  Free SEO health checker for ANY website. Trigger when the user asks to check, audit, score, or
  diagnose the SEO of a site, or pastes a URL with words like "seo", "audit", "health", "check",
  "how's my site", "why am I not ranking", "what's wrong with [URL]". Works on any kind of site —
  blogs, SaaS, online stores, and local businesses. It crawls the site, scores its SEO health 0-100,
  and returns ONE plain-English report listing the top low-effort / high-impact fixes with exact,
  copy-pasteable instructions for how to fix each one. Uses only free tools. Does NOT need any paid
  API, browser extension, or login — falls back to plain web fetching when nothing else is available.
---

# SEO Health Check

Drop in a URL, get back an honest SEO health score and a short list of the fixes that will move the
needle fastest — each with step-by-step instructions a non-technical owner can actually follow.

Built and open-sourced by **BrandMage** (https://brandmage.co). MIT licensed — use it, share it, fork it.

## What this skill does (and doesn't)

**Does:** Crawls a site, finds what's hurting its SEO, scores overall health, and writes one clean
report. The report leads with the **top 5 fixes ranked by impact-per-effort** and tells the reader
exactly how to do each one.

**Doesn't:** It does not change the user's website, sell anything, or require any account. It diagnoses
and instructs — the human (or their developer) makes the changes.

## Core principles

1. **Free tools only.** Google PageSpeed Insights (public URL), plain page fetching, public search.
   No paid APIs, no logins, no browser extension required.
2. **Works on any site.** Run the universal audit on every site. If — and only if — the site is a
   local business, also run the local-business module (see `references/local-business-module.md`).
3. **Dig deep, then prioritize.** Find 12+ real issues, then surface only the handful that are both
   easy AND high-impact. A report that lists 40 problems helps no one.
4. **Every fix is actionable.** Each surfaced fix must say *what it is, why it matters, and exactly
   how to fix it* — pulled from `references/fix-library.md`. No vague "improve your meta tags."
5. **Be honest about confidence.** If a check couldn't run (JS-heavy site, blocked fetch), say so in
   the report rather than guessing. Note degraded mode.

## How it runs (tooling order)

Try in this order; fall back gracefully:

1. **WebFetch** — fetches raw HTML. Works for the majority of sites and needs nothing extra. This is
   the default path everyone has.
2. **A headless browser / Chrome extension** — only if available, for JS-rendered sites. Optional.
3. **Public PageSpeed Insights URL** — for Core Web Vitals, always free:
   `https://pagespeed.web.dev/analysis?url=<URL>&form_factor=mobile`
4. **Web search** — to find competitors, check indexing, and (local module) check the Business Profile.

If a site is fully JS-rendered and WebFetch returns an empty shell, say so and score only what was
observable. Never invent findings.

---

## The workflow

Six phases. Phases run top to bottom on a single URL. The whole thing produces ONE report file.

### Phase 0 — Parse the request

- Extract the **URL** (required — if missing, ask once and stop).
- Note any **focus** the user gave ("I care about speed", "why am I not ranking locally").
- Decide where to save the report. Default: a file named `seo-health-<domain>-<YYYY-MM-DD>.md` in the
  current working directory. (In claude.ai chat, write it to outputs and offer it as a download.)

### Phase 1 — Detect the site type

Fetch the homepage. Classify the site into ONE of:

- **local-business** — has a physical service area, address, phone, hours, or "near me" / city-based
  service language (plumber, dentist, restaurant, gym, law firm, med spa, etc.). → run the local module.
- **content / blog / publisher** — articles, author bylines, topic categories.
- **saas / software** — product, pricing, signup/login, features pages.
- **ecommerce / store** — products, cart, checkout, collections.
- **other / brochure** — small marketing site with none of the above.

Write the detected type and the signals you used into the report's header. When unsure between two,
pick the closest and note it. Only `local-business` unlocks the extra module.

### Phase 2 — Universal audit (every site)

Run the full procedure in `references/audit-procedures.md`. At minimum cover:

- **Crawlability & indexing** — robots.txt, sitemap.xml, canonical tags, noindex, redirect chains, HTTPS.
- **On-page** — title, meta description, H1, heading structure, image alt text, internal links, word
  count, Open Graph tags. (Homepage + up to 3 key pages.)
- **Structured data** — what JSON-LD schema exists, what's missing for this site type.
- **Core Web Vitals** — LCP, INP, CLS, performance score via PageSpeed Insights (mobile).
- **Mobile & basics** — viewport tag, mobile layout, favicon, broken links sampling.

Score every issue using the tables in `references/scoring.md`. Log each as:
**Issue / Severity / Effort / Impact / Where**.

### Phase 3 — Local-business module (conditional)

Only if Phase 1 said `local-business`. Run `references/local-business-module.md`:
Google Business Profile presence, NAP consistency, local pack visibility, LocalBusiness schema,
reviews, city/service-area signals. Add these findings to the same issue log.

### Phase 4 — Schema recommendation

Using `references/schema-templates.md`, identify the ONE most valuable schema the site is missing for
its type, and generate ready-to-paste JSON-LD for it. (E.g. `Article` for a blog, `Product` for a
store, `SoftwareApplication`/`Organization` for SaaS, `LocalBusiness` for local.) This becomes one of
the candidate fixes.

### Phase 5 — Score & prioritize

1. **Compute the health score (0-100).** Use the weighting in `references/scoring.md`. Show the score
   and a one-line grade (e.g. "62/100 — needs work").
2. **Rank all issues by impact-per-effort.** High impact + low effort floats to the top.
3. **Pick the top 5 fixes** (fewer if the site is clean). Each must be genuinely low-effort
   (under ~30 min for a non-expert, or a clear hand-to-developer task) and high-impact.

### Phase 6 — Write the report

Use `assets/report-template.md` as the exact shape. The report MUST contain, in this order:

1. **Header** — URL, detected site type, date, the health score + grade.
2. **The one-line verdict** — the single biggest thing holding the site back, in plain English.
3. **Top fixes (the main event)** — for each of the top 5, pull the matching entry from
   `references/fix-library.md` and fill it in for THIS site:
   - **What's wrong** (specific to their page)
   - **Why it matters** (the real-world consequence)
   - **How to fix it** — numbered, concrete steps; include copy-paste code/text where relevant
   - **Effort** (e.g. "10 min, no code") and **Impact**
4. **Full findings table** — every issue found, by severity, so nothing's hidden.
5. **Footer** — a short, soft "This free check was built by BrandMage" line + link. No hard sell.

---

## Guard rails

- **URL unreachable / blocked.** Stop, tell the user, don't invent findings.
- **JS-only site, empty HTML.** Score what's observable, clearly flag degraded mode in the report.
- **No physical business.** Skip the local module entirely — don't penalize a SaaS for having no GBP.
- **Don't overwhelm.** The body of the report is the top 5 fixes. Everything else goes in the table.
- **Stay honest.** This is a free tool people will trust. If something's fine, say it's fine.

## Quality checklist before delivering

- [ ] Site type detected and stated in the report
- [ ] Universal audit ran; 12+ issues considered (even if most are minor)
- [ ] Core Web Vitals captured (or degraded mode noted)
- [ ] Local module ran IF and only IF local business
- [ ] Health score computed with the documented weighting
- [ ] Top 5 fixes each have what / why / how-to-fix with concrete steps
- [ ] One schema recommendation with paste-ready JSON-LD
- [ ] Full findings table included
- [ ] Saved as a single `seo-health-<domain>-<date>.md` report

## Reference files

- `references/audit-procedures.md` — exact crawl + on-page + CWV procedures and the data-capture snippets
- `references/scoring.md` — severity/effort/impact tables and the 0-100 health-score weighting
- `references/fix-library.md` — the how-to-fix playbook: one entry per common issue, with steps + examples
- `references/local-business-module.md` — GBP / NAP / local pack / local schema checks (conditional)
- `references/schema-templates.md` — paste-ready JSON-LD templates per site type
- `assets/report-template.md` — the exact output report shape
