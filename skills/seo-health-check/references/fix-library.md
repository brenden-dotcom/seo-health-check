# Fix Library — How to Actually Fix Each Issue

This is the heart of the skill. When an issue makes the top-5 list, pull its entry from here and fill
it in for the specific site. Every entry has **What / Why / How to fix / Effort / Impact**. Keep the
language plain — the reader may not be technical. Always give copy-paste text or code where possible.

> When you write the report, adapt these — insert the user's real title, real page, real numbers.
> Don't paste the template verbatim.

---

## Missing or weak title tag

- **What's wrong:** The page's `<title>` is [missing / "Home" / 18 chars / 80 chars].
- **Why it matters:** The title is the clickable blue line in Google results and the #1 on-page
  ranking signal. A weak title means fewer clicks and worse rankings for the terms that matter.
- **How to fix it:**
  1. Decide the page's main keyword + the brand. Format: `Primary Keyword - Secondary | Brand`.
  2. Keep it 50–60 characters so it doesn't get cut off.
  3. In your CMS, edit the page's "SEO title" / "title tag" field (WordPress: Yoast/RankMath box;
     Shopify: Online Store → page → Edit SEO; Wix/Squarespace: page settings → SEO).
  4. Example: `Emergency Plumber in Tampa - 24/7 Repair | Acme Plumbing`
- **Effort:** trivial (5 min, no code). **Impact:** high.

## Missing or weak meta description

- **What's wrong:** The `<meta name="description">` is [missing / too short / duplicated across pages].
- **Why it matters:** It's the gray summary under the title in search results. It doesn't directly
  rank you, but a compelling one lifts click-through — and more clicks lift rankings.
- **How to fix it:**
  1. Write 140–160 characters that describe the page and include one action verb (Book, Get, Shop, Learn).
  2. Make each page's description unique.
  3. Paste it into the same SEO field as the title in your CMS.
  4. Example: `Fast, licensed emergency plumbing in Tampa. Upfront pricing, same-day service. Call now for a free estimate.`
- **Effort:** trivial. **Impact:** medium.

## No HTTPS / insecure site

- **What's wrong:** The site loads over `http://` (or has an invalid certificate).
- **Why it matters:** Google labels it "Not secure," browsers warn visitors, and HTTPS is a ranking
  signal. This scares away customers before they read a word.
- **How to fix it:**
  1. Most hosts offer free SSL (Let's Encrypt) in one click — check your host/CDN dashboard
     (Cloudflare, Netlify, Vercel, SiteGround, etc.).
  2. Turn it on, then force a redirect from http to https.
  3. Update any internal links or assets still pointing to `http://`.
- **Effort:** easy (host-dependent). **Impact:** high.

## Site or page is noindexed / blocked by robots.txt

- **What's wrong:** A `noindex` tag or a `Disallow: /` in robots.txt is telling Google not to list the page.
- **Why it matters:** This is the most severe SEO problem there is — the page literally cannot appear
  in search, no matter how good it is. Often left over from a site launch.
- **How to fix it:**
  1. Find the source: a `<meta name="robots" content="noindex">` in the page head, or a line in
     `/robots.txt`, or a CMS setting ("Discourage search engines" in WordPress → Settings → Reading).
  2. Remove the noindex / fix the Disallow so the important pages are crawlable.
  3. Re-submit the URL in Google Search Console to speed re-indexing.
- **Effort:** easy. **Impact:** high (critical).

## No XML sitemap / not submitted

- **What's wrong:** No `sitemap.xml`, or it exists but isn't declared/submitted.
- **Why it matters:** A sitemap helps Google find and prioritize all your pages, especially on newer
  or larger sites.
- **How to fix it:**
  1. Most SEO plugins generate one automatically (Yoast → `/sitemap_index.xml`). Confirm it loads.
  2. Add `Sitemap: https://yourdomain.com/sitemap.xml` to your robots.txt.
  3. Submit it in Google Search Console → Sitemaps.
- **Effort:** easy. **Impact:** medium.

## Missing structured data (schema)

- **What's wrong:** The page has no JSON-LD schema for what it is (no Article/Product/LocalBusiness/etc.).
- **Why it matters:** Schema is how you qualify for rich results — star ratings, FAQ drop-downs,
  product prices, business info panels. Without it you're invisible to those eye-catching features.
- **How to fix it:**
  1. Grab the matching template from `schema-templates.md` (the skill provides a filled-in version).
  2. Paste it as a `<script type="application/ld+json">` block in the page `<head>` (or use your SEO
     plugin's schema feature — Yoast/RankMath add it without code).
  3. Validate at https://validator.schema.org and Google's Rich Results Test.
- **Effort:** easy. **Impact:** high.

## Slow Core Web Vitals / poor performance

- **What's wrong:** [LCP 5.2s / performance score 38 / high CLS]. The page is slow on mobile.
- **Why it matters:** Speed is a ranking factor and a conversion killer — most visitors leave a page
  that takes over 3 seconds. Layout shift (CLS) makes people mis-tap and bounce.
- **How to fix it (cheapest wins first):**
  1. **Compress images** — run them through Squoosh or TinyPNG, serve WebP/AVIF. Usually the #1 cause.
  2. **Set width/height on images** to stop layout shift (fixes CLS).
  3. **Lazy-load below-the-fold images** (`loading="lazy"`).
  4. **Add a caching/CDN layer** (Cloudflare free tier, or a caching plugin).
  5. For deeper gains, defer unused JS — that's a developer task.
- **Effort:** easy→moderate. **Impact:** high.

## Images missing alt text

- **What's wrong:** [N] images have no `alt` attribute.
- **Why it matters:** Alt text helps you rank in image search and is required for accessibility
  (and ADA compliance). It also gives Google context about the page.
- **How to fix it:**
  1. In your CMS media library, add a short, descriptive alt to each meaningful image
     (e.g. `alt="technician repairing a water heater"`). Skip purely decorative images.
  2. Describe the image honestly — don't stuff keywords.
- **Effort:** easy. **Impact:** low→medium.

## Missing or multiple H1 tags

- **What's wrong:** The page has [no H1 / 3 H1s].
- **Why it matters:** The H1 is the page's main headline — it tells Google and readers what the page
  is about. Zero or several muddies the signal.
- **How to fix it:**
  1. Ensure exactly one H1 per page, containing the main topic/keyword.
  2. In most page builders the big page heading is the H1; demote extra ones to H2.
- **Effort:** trivial→easy. **Impact:** low→medium.

## Thin content on a key page

- **What's wrong:** A page meant to rank has only [80] words.
- **Why it matters:** Google can't rank a page for a topic it barely covers, and visitors don't trust
  a page that says almost nothing.
- **How to fix it:**
  1. Expand to genuinely useful depth (aim 500+ words for a service/landing page) — answer the real
     questions a buyer has.
  2. Add an FAQ section (pairs well with FAQ schema).
- **Effort:** moderate (writing). **Impact:** medium.

## Redirect chains / www inconsistency

- **What's wrong:** The homepage takes [3] hops to load, or both www and non-www return 200.
- **Why it matters:** Each redirect slows the page and dilutes link signals; duplicate hosts split
  your ranking strength.
- **How to fix it:**
  1. Pick one canonical version (e.g. `https://www.domain.com`).
  2. Set a single 301 redirect from every other version straight to it (host/CDN level).
  3. Update internal links to point at the final URL directly.
- **Effort:** moderate (developer). **Impact:** medium.

## No viewport / not mobile-friendly

- **What's wrong:** No `<meta name="viewport">` tag, or layout breaks on mobile.
- **Why it matters:** Google uses the mobile version of your site to rank you. A broken mobile
  experience tanks both rankings and conversions.
- **How to fix it:**
  1. Add `<meta name="viewport" content="width=device-width, initial-scale=1">` to the `<head>`
     (most modern themes already have it; old custom sites may not).
  2. Test on a phone; fix tap targets and overflowing text.
- **Effort:** easy. **Impact:** high.

## Weak internal linking

- **What's wrong:** Important pages have few or no internal links pointing to them.
- **Why it matters:** Internal links pass ranking strength and help Google discover pages. Orphaned
  pages (zero internal links) often don't rank at all.
- **How to fix it:**
  1. From your top pages (homepage, blog posts), add contextual links to the pages you want to rank,
     using descriptive anchor text.
  2. Give every key page at least 2–3 internal links.
- **Effort:** easy. **Impact:** medium.

---

## How to write a fix in the report

For each top fix, output this shape (filled in for the real site):

```
### [#]. <Plain-English fix name>   — Effort: <trivial/easy/…> · Impact: <high/medium>
**What's wrong:** <specific to their page, with the real value>
**Why it matters:** <the real consequence in one or two sentences>
**How to fix it:**
1. <step>
2. <step with copy-paste code/text if relevant>
```

Lead with the fix that has the best impact-per-effort. Be specific — "your homepage title is just
'Home'" beats "improve your titles."
