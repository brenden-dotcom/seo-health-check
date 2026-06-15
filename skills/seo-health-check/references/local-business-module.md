# Local-Business Module (conditional)

Run this **only** when Phase 1 detected a local business — a company with a physical location or
defined service area (plumber, dentist, restaurant, gym, law firm, salon, auto shop, etc.). For
blogs, SaaS, and stores, skip this entirely; those sites can't be penalized for having no Google
Business Profile.

Findings here go into the same issue log and are scored with the same tables in `scoring.md`.

## L1 — Google Business Profile (GBP)

The single biggest local ranking factor. Check it first.

1. Search Google for the exact business name + city.
2. Does a Business Profile / knowledge panel appear on the right (desktop) or top (mobile)?
   - **No profile at all** → CRITICAL. They're missing from Google Maps and the local pack.
   - **Profile exists but looks unclaimed/sparse** → HIGH.
3. If it appears, eyeball completeness: categories, hours, photos, description, services.

**Fix (claim/complete GBP):** Go to google.com/business, claim or create the profile, verify it,
then fill in every field — primary + secondary categories, hours, services, 10+ photos, a keyword-rich
description, and turn on messaging. Effort: easy. Impact: high.

## L2 — NAP consistency (Name, Address, Phone)

1. Capture the Name / Address / Phone from: the site footer, the contact page, and the Google
   Business Profile.
2. Compare them character-for-character. Mismatches (different phone, "St" vs "Street", old suite #)
   → HIGH.

**Fix:** Pick one exact format and make it identical everywhere — website, GBP, and major directories.
Add the same NAP to the site footer on every page. Effort: easy. Impact: medium.

## L3 — Local pack & "near me" visibility

For the top 1–2 services, search `<service> <city>`, `<service> near me`, and `best <service> <city>`.

- **Not in the 3-result local pack in their main city** → HIGH.
- **In positions 4–10** → MEDIUM (close — worth pushing).
- **Top 3 in main city but absent in nearby cities they serve** → MEDIUM.

Note: ranking depends heavily on GBP completeness + reviews, so L1/L4 usually drive this.

## L4 — Reviews

1. Note the Google review count and average rating on the profile.
2. Compare to the top 2 local competitors (a quick search shows their counts).

- **Far fewer reviews than competitors** (e.g. 8 vs 120) → HIGH. Review volume/recency is a major
  local ranking and trust factor.
- **No recent reviews (none in 3+ months)** → MEDIUM.

**Fix:** Set up a simple review-request flow — a short link (from the GBP "Get more reviews" tool)
texted/emailed to customers after a job. Respond to every existing review. Effort: easy. Impact: high.

## L5 — LocalBusiness schema

Check whether the site has `LocalBusiness` (or a subtype like `Plumber`, `Dentist`, `Restaurant`)
JSON-LD with address, geo, phone, hours, and `sameAs` links.

- **No LocalBusiness schema** → HIGH.
- **Present but missing geo / hours / sameAs** → MEDIUM.

**Fix:** Use the LocalBusiness template in `schema-templates.md`, fill in their real NAP, hours, and
profile links, and paste it into the homepage head. Effort: easy. Impact: high.

## L6 — On-page local signals

- **City/service-area named in titles, H1s, and content?** If the site never names where it operates,
  it won't rank for "[service] [city]". → MEDIUM.
- **Embedded Google Map on the contact page?** Helps confirm location. Missing → LOW.
- **Click-to-call phone link** (`<a href="tel:...">`) on mobile? Missing → LOW (conversion).
- **Dedicated service pages** (one per main service) vs everything crammed on the homepage? Missing → MEDIUM.

## Local report note

When the local module runs, the report header should say the site was treated as a local business,
and at least one of the top-5 fixes will usually be GBP, reviews, or LocalBusiness schema — those are
almost always the highest impact-per-effort wins for a local site.
