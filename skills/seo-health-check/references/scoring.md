# Scoring — Severity, Effort, Impact & the Health Score

How to turn raw findings into a ranked fix list and a single 0-100 number.

## Step 1 — Tag every finding

Each issue gets three tags.

### Severity (how broken it is)
- **CRITICAL** — actively blocking SEO (site noindexed, robots blocking all, no HTTPS, no title).
- **HIGH** — meaningfully hurting rankings/clicks (no schema, slow LCP, missing meta, weak local presence).
- **MEDIUM** — real but smaller (short content, some missing alt text, CLS slightly high).
- **LOW** — polish (no favicon, minor heading hierarchy).

### Effort (how hard the FIX is, for a non-expert)
- **trivial** — one text edit in a CMS, < 5 min, no code. (Rewrite a title, add a meta description.)
- **easy** — < 30 min, copy-paste or simple setting. (Paste a JSON-LD block, compress images, claim GBP.)
- **moderate** — needs a developer or an hour+. (Fix redirect chains, restructure headings sitewide.)
- **hard** — project-level. (Rebuild for performance, migrate platform.)

### Impact (how much fixing it helps)
- **high** — visible movement in rankings, clicks, or conversions.
- **medium** — helps, compounds over time.
- **low** — marginal / hygiene.

## Step 2 — Rank by impact-per-effort

Sort so that **high impact + trivial/easy effort** rises to the top. That's the whole point of the
tool: the cheapest wins first.

Priority score (use to sort): `impact_weight ÷ effort_weight`
- impact_weight: high = 3, medium = 2, low = 1
- effort_weight: trivial = 1, easy = 2, moderate = 4, hard = 8

So a **high-impact / trivial** fix scores 3.0 (top of the list); a **low-impact / hard** fix scores
0.125 (bottom). Surface the **top 5** by this score, but only include a fix if its impact is medium or
high — never put a low-impact item in the headline list just because it's easy.

## Step 3 — The health score (0-100)

Start at 100 and subtract penalties by severity, capped so one category can't sink the whole score.

| Severity | Penalty each | Category cap |
|----------|-------------:|-------------:|
| CRITICAL | −15 | −45 |
| HIGH | −7 | −35 |
| MEDIUM | −3 | −18 |
| LOW | −1 | −7 |

Floor the score at 0. Round to a whole number.

**Grades:**
- 90–100 — **Excellent.** Minor polish only.
- 75–89 — **Good.** A few worthwhile wins.
- 60–74 — **Needs work.** Clear opportunities.
- 40–59 — **Weak.** Several important gaps.
- 0–39 — **Critical.** Fundamental SEO problems.

## Step 4 — Sanity check

- If the site is fully noindexed or robots-blocked, the score should reflect that it effectively can't
  rank — don't show a 70 with a CRITICAL indexing block. Let the CRITICAL penalties do their job.
- For non-local sites, **do not** apply local-business penalties (no GBP, no NAP). Those checks simply
  don't run, so they can't subtract points.
- State the score honestly. This is a trust tool — a flattering number that's wrong helps no one.
