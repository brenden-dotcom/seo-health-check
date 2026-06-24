# SEO Health Check 🔍

A free, open-source [Claude Code](https://claude.com/claude-code) **plugin** that checks the SEO health of **any
website** and tells you the **top low-effort, high-impact fixes** — with exact, copy-paste instructions
for how to fix each one.

Point it at a URL. Get back an honest **0–100 health score** and a short, prioritized fix list you can
actually act on today. No paid tools, no logins, no browser extensions required.

> Built and open-sourced by **[BrandMage](https://brandmage.co)**. MIT licensed — use it, share it, fork it.

---

## What you get

- **A health score (0–100)** with a plain-English grade.
- **The top 5 fixes**, ranked by impact-per-effort — the cheapest wins first.
- **For each fix: what's wrong, why it matters, and how to fix it** in numbered steps, with copy-paste
  code/text where it helps. Written so a non-technical owner can follow along.
- **One paste-ready schema block** tailored to your site type.
- **A full findings table** so nothing's hidden.

Works on **any** site — blogs, SaaS, online stores, brochure sites — and runs an extra
**local-business module** (Google Business Profile, reviews, NAP, local pack, LocalBusiness schema)
when it detects a local business.

## Example

```
You:  check the SEO health of https://example-plumber.com

Claude:  SEO Health Check — Example Plumbing
         Health Score: 58/100 — Weak

         Verdict: You're invisible in the local pack because your Google
         Business Profile isn't fully set up and the homepage has no schema.

         Top Fixes:
         1. Complete your Google Business Profile  (easy · high impact)
         2. Add LocalBusiness schema               (easy · high impact)
         3. Rewrite the homepage title             (trivial · high impact)
         4. Compress hero images (LCP 5.1s → ~2s)  (easy · high impact)
         5. Add meta descriptions to 6 pages       (trivial · medium impact)
         ...full findings table + paste-ready schema below.
```

---

## Install

### Option A — Claude Code plugin (recommended)

Two commands. Make sure you have [Claude Code](https://claude.com/claude-code) installed first (`npm install -g @anthropic-ai/claude-code`, needs Node 18+).

```
/plugin marketplace add brenden-dotcom/seo-health-check
/plugin install seo-health-check@brandmage
```

Then just say: **`check the SEO health of https://yoursite.com`**

Updates later with `/plugin marketplace update brandmage`.

### Option B — manual skill install

Prefer not to use the plugin system? Copy the skill straight into your Claude skills folder:

**macOS / Linux**
```bash
mkdir -p ~/.claude/skills
cp -r skills/seo-health-check ~/.claude/skills/
```
**Windows (PowerShell)**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills"
Copy-Item -Recurse skills\seo-health-check "$env:USERPROFILE\.claude\skills\"
```
Then say: **`check the SEO health of https://yoursite.com`**

### Option C — claude.ai (no install)

1. In a Claude.ai project, upload the contents of the `skills/seo-health-check/` folder.
2. Ask: **`check the SEO health of https://yoursite.com`**
3. Claude will produce the report as a downloadable file.

> The skill works with just Claude's built-in web fetching — you don't need any browser extension or
> API key. (If a site is fully JavaScript-rendered, the report will note that some data was limited.)

---

## How it works

1. **Detects the site type** (local business / blog / SaaS / store / brochure).
2. **Runs a universal audit** — crawlability, indexing, on-page tags, headings, images, schema, Core
   Web Vitals (via free Google PageSpeed Insights), and mobile basics.
3. **Runs the local module** if it's a local business — Google Business Profile, reviews, NAP, local pack.
4. **Scores and ranks** every issue by impact-per-effort and computes the 0–100 health score.
5. **Writes one report** leading with the top fixes and how to do them.

All the logic lives in plain-English reference files you can read and tweak:

```
skills/seo-health-check/
├── SKILL.md                          # the skill: workflow + principles
├── references/
│   ├── audit-procedures.md           # universal crawl + on-page + CWV procedures
│   ├── scoring.md                    # severity/effort/impact + health-score math
│   ├── fix-library.md                # how-to-fix playbook (the heart of it)
│   ├── local-business-module.md      # GBP / NAP / local pack / local schema
│   └── schema-templates.md           # paste-ready JSON-LD per site type
└── assets/
    └── report-template.md            # the report shape
```

## FAQ

**Does it change my website?** No. It only diagnoses and gives instructions. You (or your developer)
make the changes.

**Is it really free?** Yes. It uses only free, public tools. MIT licensed.

**Do I need to be technical?** No. The fixes are written in plain language with step-by-step
instructions. A few may say "hand this to your developer" — and tell them exactly what to do.

---

## Credits & license

Built by **[BrandMage](https://brandmage.co)** — we help local service businesses turn their website
and systems into something that actually makes them money.

Released under the [MIT License](LICENSE). Free to use, modify, and share. Attribution appreciated but
not required.
