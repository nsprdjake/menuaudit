# MenuAudit — Free Restaurant Menu Audit Tool

A 60-second self-audit that scores a restaurant's menu against 12 design + pricing-psychology principles, then funnels qualified leads to Inspired Design for a real menu redesign.

## What it is

Walk through 12 quick yes/no/scale questions about your current menu (or upload an image for visual reference). Get:
- An overall **Menu Health Score** (0-100)
- Letter grade + diagnostic ("Hidden Profit Killer," "Solid but Tired," etc.)
- Per-category breakdown (Hierarchy, Pricing Psychology, Readability, Item Density, Brand Cohesion)
- Top 3 specific fixes ranked by revenue impact
- One-click "Get a redesign quote" CTA pre-filled to Inspired Design

All in one self-contained `index.html`. No backend, no signup, no upload required (image upload is optional and processed entirely client-side).

## Who it's for

- **Primary:** Independent restaurants, cafes, bars, food trucks — owners and operators who suspect their menu is leaving money on the table but don't know where to start.
- **Secondary:** Restaurant consultants and marketing agencies who need a credibility-building handout for prospect meetings.
- **Distribution buyer:** Anyone searching `"restaurant menu audit"`, `"menu design checklist"`, `"is my menu costing me sales"`, `"menu engineering tool"`.

## Why it's not a novelty

Menu engineering is a $200M+ consulting niche (Restaurant Engineering, Aaron Allen, Gregg Rapp). Every restaurant owner has *wondered* whether their menu hurts sales, but they don't pay $5K for a formal audit. A free self-audit gets them to a number — and a number creates urgency. Inspired Design picks up the redesign work.

## Scoring (70/100 filter)

| Dimension | Score | Notes |
|---|---|---|
| Pain real and obvious | **17 / 20** | Restaurant margins are brutal; menus are the highest-leverage marketing asset they own. |
| Clear buyer or user | **17 / 20** | Independent restaurants/cafes/bars — perfect Inspired Design ICP. |
| Fast to ship in one night | **13 / 15** | Pure JS, rule-based scoring engine. No AI calls, no uploads to process. |
| Easy distribution path | **13 / 15** | Strong commercial-intent keywords. Linkable asset for `nsprd.com`. Easy to share into restaurant FB groups. |
| Retention / repeat use | **9 / 15** | Menus refresh seasonally (2–4x/year), plus shareable to peers. |
| Monetization path believable | **14 / 15** | Average menu redesign job: $400–$2,500. Even 1% conversion at $800 AOV = strong unit economics. |
| **Total** | **83 / 100** | ✅ Well above the 70 threshold |

## Monetization path

1. **Now (free tool, lead gen):** Audit → "Get quote" → Inspired Design menu redesign service.
2. **Phase 2 (paid tier):** Save audits, track scores over time, A/B compare two menu versions, downloadable PDF report. $9/mo for owners, $29/mo for consultants.
3. **Phase 3 (white-label):** License to restaurant consultants under their brand. $99/mo.

## Distribution plan

- Deploy to `menuaudit.nsprd.com`
- Target keywords: "restaurant menu audit", "menu design checklist", "menu engineering tool", "is my menu costing me sales"
- Cross-link from `nsprd.com` services pages
- Share into r/restaurantowners, r/KitchenConfidential, restaurant FB groups
- Outreach: 20 local Palm Springs restaurants with personalized audit links

## Tech notes

- Single `index.html` — HTML + CSS + JS inline
- Dark mode, mobile responsive, keyboard navigable
- 12-question scoring rubric weights principles by revenue impact
- Per-category scoring with named diagnostics
- State encoded into URL hash → shareable results
- Optional image upload is local-only (FileReader API, never sent anywhere)
- No external CDN dependencies — fully self-hostable
- Lead form pre-fills `mailto:hello@nsprd.com` with full audit data

## Scoring rubric (the audit logic)

12 questions across 5 categories:

**Hierarchy (3 questions, weight 25%)**
- Does each section have a clear visual leader (high-margin "anchor" item)?
- Are sections ordered by profit, not by course?
- Do "decoy" items exist to make target items look like a bargain?

**Pricing Psychology (3 questions, weight 25%)**
- Are prices stripped of `$` signs and trailing `.00`?
- Are prices broken off from the item name (no dotted leaders)?
- Are there at least 2 price ranges per section (low/mid/high)?

**Readability (2 questions, weight 15%)**
- Is body copy ≥10pt at typical viewing distance?
- Is the menu scannable in 30 seconds (max 7±2 items per section)?

**Item Density (2 questions, weight 15%)**
- Total items: under 30 = ✅, 30–60 = ⚠️, 60+ = ❌
- Is there meaningful whitespace between sections?

**Brand Cohesion (2 questions, weight 20%)**
- Does the menu look like the rest of the brand (signage, logo, social)?
- Is there a memorable visual signature (illustration, custom typography, color)?

Each answer feeds into a 0-100 score. Diagnostic copy ranges:
- 85–100: "Menu Engineer's Dream" 🟢
- 70–84: "Solid Foundation" 🟢
- 55–69: "Leaking Money" 🟡
- 40–54: "Hidden Profit Killer" 🟠
- 0–39: "Costing You Customers" 🔴

## Files

- `index.html` — everything inline
- `README.md` — this file

## Next steps after ship

- Wire lead form to Supabase or Vercel serverless function
- Add Plausible/PostHog for visit→lead conversion tracking
- Write a launch blog post on `nsprd.com` walking through a real menu teardown
- Build the PDF-report exporter (one of the strongest paid features)
- Outreach campaign: send personalized audit results to 20 Palm Springs restaurants
