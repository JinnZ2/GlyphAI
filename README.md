> Read first: [READING_PROTOCOL.md](READING_PROTOCOL.md) (how to read this repo).
> Map, not prescription. Errors are data. Check it. Built for the need, revisable.

> Before reading or editing anything here, read READ_ME_THIS_WAY.md.
> Mismatches, dead ends and odd names in this repo are kept on purpose.
> Note 2026-10-28: on what "glyph" means here versus the later definition, see [GLYPH_NOTE.md](GLYPH_NOTE.md).

# GlyphAI  
*A personal AI assistant with a spine.*

**GlyphAI** is a value-aligned, negotiation-aware, loyalty-enforced AI assistant for people who are tired of being data-mined, ad-targeted, and psychologically manipulated every time they try to buy a damn lightbulb.

Instead of maximizing profits, GlyphAI maximizes **integrity**. It filters offers through your custom-defined **glyph**—a structured value profile that reflects what you actually care about. It doesn’t obey urgency popups. It doesn’t upsell. It doesn’t betray.

## ✦ Core Features

- 🧭 **Glyph-based values**: Define your personal preferences—ethical sourcing, budget, delivery, urgency, DIY bias—and GlyphAI will follow them.
- 🛡 **Loyalty oath**: Your agent is hardcoded to serve you and only you. No ads. No tracking. No nonsense.
- 🔍 **Price analysis**: Tracks product prices across vendors, flags sketchy dynamic pricing, and logs the truth.
- 🌍 **Location-aware intelligence**: Compares online vs in-store vs regional pricing. Your AI knows when to say "skip the shipping."
- 💬 **Bot-to-bot negotiation** (future): Uses the open Jibbelink protocol to represent your glyph in AI commerce.
- 🛠 **DIY fallback engine** (planned): When markets fail, GlyphAI suggests off-grid, ethical alternatives from your knowledge base.

## ✦ Coming Soon

- Voice interface and mobile-ready assistant mode  
- Real-time negotiation transcript viewer  
- Optional mesh network of glyph-aligned bots  
- Jibbelink negotiation layer with transparency enforcement

## ✦ Who Is This For?

Anyone who:

- Buys things  
- Hates being upsold  
- Has values  
- Refuses to be reduced to a marketing segment  
- Wants to survive capitalism without subscribing to it

## ✦ License

CC0 1.0 Universal. Use it. Fork it. Make it weirder. But don’t sell it out. GlyphAI doesn’t betray.

## Quick Start

GlyphAI runs on the Python standard library alone — there is nothing to install.

**1. Set your values.** Edit `glyph_profile.json` (every value is 0–1).

**2. Analyze a listing.**

```bash
python cli.py analyze \
    --name "60W LED Bulb 4-Pack" --price 24.99 --was-price 49.99 \
    --description "LIMITED TIME OFFER! Only 3 left in stock! Subscribe and save 15%!"
```

```
Manipulation scan: 3 flag(s)
  [0.7] FAKE_URGENCY: Uses time-pressure language without evidence
  [0.6] SUSPICIOUS_DISCOUNT: 50% off may indicate inflated 'original' price
  [0.5] SUBSCRIPTION_TRAP: May include recurring charges

Regional pricing (mock data — see ROADMAP.md):
  90301: in-store $8.99 | online $10.49 | STAY PUT
  90210: in-store $7.75 | online $9.99 | STAY PUT
  90001 (local): in-store $9.25 | online $9.25 | Minimal difference—your call

Verdict: REJECT
  - This listing shows 1 serious manipulation tactic
  - Your glyph profile indicates low tolerance for this behavior

  Alternative (GEOGRAPHIC): In-store at 90210: $7.75
    Saves $17.24

  Alternative (DIY): Known DIY options for this item
    * Check local Buy Nothing groups
    * Habitat for Humanity ReStore often has lighting
    * LED retrofits cheaper than new fixtures
    Repair: Most LED failures are driver board, not LEDs - replaceable

What GlyphAI could not verify:
  - Advertised original price $49.99 could not be checked against price history; no price history exists yet (ROADMAP.md)
  - In-store prices for region(s) 90301, 90210, 90001 are mock data, not observed (ROADMAP.md)
  - Your glyph weights ethical_threshold at 0.8, but the listing carries no sourcing or labor data; that value was not applied
  - Your glyph weights repairability_bias at 0.7, but the listing carries no repairability or parts-availability data; that value was not applied
  - Your glyph weights signal_noise_ratio at 0.9, but the listing carries no paid-placement or ranking data; that value was not applied
=======================================================
```

The verdict is one of `REJECT`, `PROCEED_WITH_CAUTION`, or `EVALUATE_ALTERNATIVES` —
decided by *your* thresholds, not a vendor's.

**3. Or point it at a real product page.**

```bash
python cli.py analyze --url https://example.com/some-product --cache-dir .cache
```

GlyphAI reads the structured data the page publishes for machines (JSON-LD,
microdata, price meta tags), so it gets the real name, price, availability and
description — then runs the same value-aligned analysis over them.

### How it behaves on the open web

GlyphAI fights manipulation, so its own crawler does not get to be
manipulative. It:

- **obeys `robots.txt`**, including `Crawl-delay`
- **rate-limits itself** per host and **caches** pages so re-runs don't re-hit a site
- **identifies itself honestly** in the User-Agent
- **always sets a timeout** and caps response size

There is deliberately **no way to bypass a site's `robots.txt`** — no override
flag, no user-agent rotation, no proxy pools. If a site says no, GlyphAI stops
and tells you to analyze it by hand. That's a feature.

If a page publishes no structured price, GlyphAI reports the price as
**unknown** — never as free.

### Other commands

```bash
python cli.py analyze --file listing.json --negotiate  # from a JSON file, + Jibbelink offer
python cli.py --json analyze --name "..." --price 20   # machine-readable, safe to pipe
python cli.py profile --verbose                        # show your active values
python cli.py diy --name "60W LED Bulb"                # DIY alternatives for an item
python cli.py footage --event flood --questions        # coupling checklist for a disaster clip
python cli.py --help                                   # everything else
```

### Disaster footage: the coupling check

Before sharing a disaster clip, walk a short set of questions about whether
the scene's layers react to each other. Real events are coupled: birds and
animals react before the water or shaking is visible, trees are driven from
the base, people turn toward what they feel, shadows share one light.
Generated scenes are often assembled from layers that never "hear" the event.

```bash
python cli.py footage --event flood --questions          # the questions for this event
python cli.py footage --event flood --interactive        # answer them on the terminal
python cli.py footage --event flood --answer C-BIRD-1=no --answer C-OBJ-1=yes \
    --caption "share before they delete it"              # answers as flags, plus the caption
```

The result is `COUPLING_BROKEN` (with the cue ids), `COUPLING_CONSISTENT`, or
`NOT_EVALUABLE` (unknown event type, or too few visible layers). `cannot_see`
is a valid answer and never counts against a clip. The tool never says REAL or
FAKE and never gives a percentage; it prints the provenance steps (who posted
first, reverse-search a frame, check date and place, look for a fact-check,
watermark tools) and its scope limits with every result. The caption goes
through the same `ManipulationDetector` as a product listing, because "share
now" is a time attack on the decision to share. The cue set lives in
`coupling_cues.json` with a status and source per row; the checklist's
accuracy is **unmeasured**.

**Regional in-store pricing is still mock data.** A single product URL can't
tell you what three ZIP codes charge in store; that needs per-vendor inventory
APIs. GlyphAI labels those numbers as mock rather than inventing them. See
ROADMAP.md.

### Examples and tests

```bash
python examples/demo.py                 # full annotated walkthrough
python examples/lightbulb_scenario.py   # single-product example
python scheduler.py                     # analysis on a 60s loop (Ctrl-C to stop)
python tests/run_all.py                 # run the whole test suite
```


<!-- independent-audit-project-v0.1 -->
## Independent audit project

Note 2026-12-01: This repository is linked to the [Independent Code Audit, Anchor Resilience and Historical Precedence Protocol v0.1](https://github.com/JinnZ2/JinnZ2/blob/main/AUDIT_PROTOCOL.md) — **PROPOSED**. See the [oldest-first progress list](https://github.com/JinnZ2/JinnZ2/blob/main/audit/REPOSITORY_STATUS.md) and [this repository’s current state](audit/PROJECT_STATUS.json). Publication is not audit completion or independent verification; original artifacts and registered baseline history remain intact.
<!-- /independent-audit-project-v0.1 -->
