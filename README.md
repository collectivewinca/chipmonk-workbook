# ChipMonk.tech — Beachhead Workbook v2

A runnable HTML workbook that operationalizes the **Baylands + Voje + Solanki + Test Card** framework for ChipMonk.tech ("Silicon Intelligence Hub" — daily primary-source chip industry coverage).

Light theme. Substrate-agnostic. 6 sections, 4 candidates narrowed, 3 Test Cards, 3/6/12-month checkpoints. The framework is the same regardless of substrate; the substrate is what fills the cells.

This repo is a **product-specific deployment** of the generic template at `github.com/collectivewinca/beachhead-workbook-v2`. The structure is identical; only the substrate values are filled in for ChipMonk.

## Live site

- **here.now:** `https://blissful-medley-nsep.here.now` (password: `Diamonds@12345`)

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | Workbook home — explains the framework, lists contents, links to the 3 beachhead pages, substrate coverage matrix |
| `beachhead-workbook.html` | **The empty template.** Copy this for any new product; fill in the cells. (Identical to the template repo.) |
| `assets/style.css` | Light-theme CSS — form cells, score tables, test cards, layer badges, page nav. (Identical to the template repo.) |
| `beachheads/chipmonk-c2-equity-research.html` | **Chosen beachhead.** Sell-side + buy-side equity research analysts covering semis (Arete, KIS, Goldman, MS, independents). 1-3 month cycle, named substrate, primary-source positioning vs Bloomberg / FactSet / SemiAnalysis. |
| `beachheads/chipmonk-c1-hedge-fund-pms.html` | **Wedge (months 4-9).** Long/short hedge fund PMs with concentrated semis books. 6-12 month cycle, Aschenbrenner-tier positioning, 13F delta detection as the value prop. |
| `beachheads/chipmonk-c3-retail-traders.html` | **Wedge (months 6-12).** Retail traders / public-newsletter subscribers. Free dispatch + paid tracker tier, SemiAnalysis 200K+ subscriber precedent at $300/yr. |

## The 4-layer framework

| Layer | Source | What it tests |
|---|---|---|
| **L1 Baylands** | Schart, 2020 (Aulet 12-cell + Moore 3 conditions) | "Is the beachhead real?" — 30+ brainstorm → 5-10 candidates → 12-cell matrix → Moore's 3 conditions |
| **L2 Voje proximity** | GTM Strategist, 2024 | "Can we dominate in 18 months?" — per-candidate proximity assertion |
| **L3 Solanki defender-loyalty** | Marketing Weekly, 2022 (HUL-Nihar case) | "Will the defender's brand loyalty kill us?" — 5-defender × 5-metric probe |
| **L4 Test Card** | Strategyzer, 2023 (4-step form) | "Can we falsify?" — per-week hypothesis-test-action-criteria |

## Substrate coverage for ChipMonk

| Substrate | Source | Cells filled |
|---|---|---|
| **opencli X.com + LinkedIn** | cookie strategy, profile v9xxqvwd | Lead Customers (5+ named analysts via LinkedIn people-search; 3+ named operators; Aschenbrenner context via X search) |
| **chipmonk.tech site scrape** | webfetch on home + /about + /aschenbrenner + /blog | Section 0 (product, stage, runway), Positioning, ICP hints (the Aschenbrenner 13F page signals hedge fund PM interest) |
| **Market reports** | ChipMonk's own /about page cites $71.3B 2024 → $91.96B 2025 → $400B 5-yr ceiling | Market size (Cell 9), Competition context (Cell 10) |
| **Founder intuition** | the /briefs archive structure (daily dispatches, entity trackers, dashboard) suggests active monetization thinking | Stage, runway estimate, channel hypotheses |

## Chosen beachhead, in one sentence

> **Sell-side + buy-side equity research analysts covering semiconductors** is the beachhead: 1-3 month sales cycle (Layer 2 cleanest of 4 candidates), named substrate (5+ profiles via opencli LinkedIn — Blair Botha at Arete, Vivian Y., Seunghwan Moon at KIS, Yongwei LAI, Gilhyun Baik), primary-source positioning (the literal "what changed in 13F this week" pitch). C1 (hedge fund PMs) is wedge for months 4-9, C3 (retail traders) is wedge for months 6-12.

## The 3 Test Cards (C2, next 6 weeks)

- **TC1:** DM 10 named analysts with a 7-day free trial — target ≥ 50% DM response, ≥ 1 paid conversion
- **TC2:** Sponsor a sell-side conference track (Semicon / Citi / UBS) — target ≥ 30 signups, ≥ 5 paid
- **TC3:** LinkedIn thought-leadership sprint (6 posts in 2 weeks, 13F-delta observations) — target ≥ 500 profile visits, ≥ 50 signups, ≥ 5 paid

## 3-month checkpoint (C2)

5 success criteria: DM response ≥ 50%, conference conversions ≥ 5, LinkedIn conversions ≥ 5, defender probe depth maintained, ≥ 10 paying analyst seats in 90 days.

5 risks: thin analyst network (5 named via opencli), SemiAnalysis ships a paid tracker, Bloomberg ships 13F-delta, $5K-$50K/yr seat is too expensive to scale (build $500/yr personal tier), C1+C3 don't convert to design partners.

## How to reuse this for another product

1. Copy this repo (or use the template at `github.com/collectivewinca/beachhead-workbook-v2`).
2. Replace the 3 beachhead pages with `<product>-<candidate>.html` files for your product.
3. Update `index.html` to point at your new pages.
4. Re-run the substrate research for your product (opencli X + LinkedIn, site scrape, market reports).
5. Re-publish to here.now with a new slug.

## Hosting

The workbook is plain static HTML with one CSS file. It works in any static host (here.now, Vercel, GitHub Pages, S3, etc.). For password-gated distribution, set a password via the host's auth layer (here.now supports `PATCH /api/v1/publish/{slug}/metadata` with `{"password": "..."}`).

## License

MIT.
