# System plan

As of 2026-11-27.

The system finds niche products that already sell through ads in the US, builds a clearly better one with Claude, and tests it with US Instagram Reels ads under fixed kill rules. Every idea gets one written spec before anything is built.

We only build products that deliver what their ad promises. An idea that makes money only by overpromising, or through fake discounts, persona pages or subscription traps, is dropped even if the source sells well.

The spec format is in [specs/TEMPLATE.md](specs/TEMPLATE.md).

The first run is a pilot of 2 ideas, each taken through the full pipeline.

## Fixed rules

These hold for every idea. An idea that needs an exception is dropped, not accommodated.

| Decision | Rule |
| --- | --- |
| Source market | United States |
| Target market | United States |
| Idea source | Meta Ad Library for demand; the source's own pages and public reviews to judge whether we can beat it; public revenue estimates from Sensor Tower or AppMagic, viewed signed out, to size the money |
| Distribution | Paid Instagram Reels video ads only |
| Builder | Claude |
| Product form | English-language web app, mobile first, no social login |
| Purchase path | Ad → landing page → Stripe checkout with card, Apple Pay and Google Pay |
| Offer | One-time payment for a 1-year pass, default price $29 (a spec may set $19–29), no free trial, no subscription |
| Verification | Screenshots and video recorded by Claude, then a human sign-off |
| Exit | Staged kill rules; budget is raised only at break-even |

We build our own product in the same category as the source, and it must be better in a way a buyer would notice. We never copy its name, branding, design, copy or ad creatives.

## Pipeline

Every idea moves through the same seven stages in order. It cannot enter a stage until it has passed the gate of the one before.

| # | Stage | Done by | Output | Gate to pass |
| --- | --- | --- | --- | --- |
| 1 | Find ideas | Claude | Ranked shortlist with Ad Library links | Passes every idea filter |
| 2 | Write spec | Claude drafts, human approves | Approved idea spec | Human approves the spec |
| 3 | Build | Claude | Live web app with landing page and checkout | Every acceptance check in the spec passes |
| 4 | Verify | Claude records, human reviews | Evidence pack of screenshots and video | Human sign-off |
| 5 | Make ads | Claude, from the verification footage | Reels video creatives | Creatives match the spec's creative brief |
| 6 | Test | Human launches the ads | Spend, purchases and revenue at each checkpoint | Exit rules |
| 7 | Decide | Exit rules, no judgment call | Kill or scale, recorded in the spec | None |

A human acts at three points: approving the spec, signing off verification, and launching the ads. Claude does everything else.

A killed idea keeps its spec and result. The record stops the same idea from being shortlisted again.

## Idea filters

An idea enters the pipeline only if it passes all seven. Each answer is recorded in the spec with its evidence.

| # | Filter | Passes when |
| --- | --- | --- |
| 1 | Proven in the US | A digital product's ad has run 30+ days in the US Ad Library with several creative variants |
| 2 | Beatable | We can name a specific, checkable way our product is clearly better than the source: it does something the source cannot, or it removes a problem the source's buyers complain about. "Better design", "cheaper" or "no subscription" alone do not count |
| 3 | Niche | It serves one specific audience, not a broad category |
| 4 | Demo-able | The first 3 seconds of a video show the product itself doing the work on a phone screen, not a person describing a problem |
| 5 | Small | Claude can build it in days, with no marketplace, network effects or heavy data |
| 6 | Delivers what it promises | The ad's claim is something the product itself does, not an outcome that depends on the buyer's discipline or luck, and the buyer can see it worked on first use |
| 7 | Fits the offer | A consumer would buy it on impulse as a $29 one-year pass |

Filter 1 is checked only in the Meta Ad Library. Filter 2 is checked against the source's own landing page and free flow, and its public reviews on the App Store, Google Play and Trustpilot. Never enter personal data, sign up or pay in a source's funnel to see more of it.

## Money evidence

Passing the filters shows an idea is buildable and honest. It does not show the idea will make money. Every spec must also make the money case from evidence, each item with its source and date:

1. **The source pays to acquire buyers and keeps doing it:** ad persistence and ad count from the Ad Library.
2. **The money is real:** the source's revenue and download estimates from Sensor Tower or AppMagic, and its chart rank where shown.
3. **Buyers pay this price or more:** the source's price, and reviews that mention paying.
4. **Our break-even maths:** the cost per purchase we can afford at our price, and the click-to-purchase rate that needs. Any assumption, such as cost per click, is labelled as an assumption and named as what the test checks.
5. **The biggest money risk:** the one reason this could lose money even if the product is good.

An idea whose money case rests on a claim with no source is not ready for approval.

## Verification standard

A build is verified when the evidence pack is complete and a human has signed it off. Claude's own statement that something works does not count as evidence.

The evidence pack, recorded by Claude on the live site at phone screen size:

1. One screenshot per screen in the core flow, in order.
2. One continuous video from landing page through checkout to the first use of the product.
3. A completed test payment by card, with the Stripe record.
4. One screenshot or video clip for each acceptance check in the spec.
5. The failure cases named in the spec, such as a declined payment.

The human review:

- [ ] Every acceptance check has matching evidence
- [ ] The copy reads naturally and makes no false claim
- [ ] The product is better than the source in the way the spec names
- [ ] The reviewer completes one purchase and one use of the product on their own phone
- [ ] The product delivers what the landing page promises

## Exit rules

A test is measured in ad spend, not days. An idea is killed at the first checkpoint it fails and scaled only if it clears the last one.

| Checkpoint | Spend at a $29 price | Kill if |
| --- | --- | --- |
| 1× price | $29 | Nobody has clicked the ad |
| 3× price | $87 | Zero purchases |
| 10× price | $290 | Revenue is under half of spend |
| 20× price, after at least 3 days | $580 | Revenue is below spend |

- **Revenue** is cash collected through Stripe during the test, net of refunds.
- **Pass** means revenue is equal to or above ad spend at the last checkpoint. The budget is then raised.
- **No early pass.** A winner is never declared before the last checkpoint, because the first days of ad delivery are unstable.
- **A kill is final.** The idea is not retested with new creatives, a new price or a new angle.

## Open decisions

These are not yet agreed.

1. **Full test budget.** Decided 2026-11-27: 20× the price ($580 at $29), with a minimum run of 3 days.
2. **Scaling.** Undecided. It is set when the first idea passes: how much the budget is raised, how often, and when a scaled product is stopped.
3. **Ad production.** Undecided. It is set once the 2 pilot ideas are chosen: whether Claude makes the final Reels videos from screen recordings alone, or a person edits, narrates or appears in them.
4. **Throughput.** The pilot runs 2 ideas. How many run at once after the pilot is undecided.
5. **Human touchpoints.** Spec approval and verification sign-off are human steps. Ad launch is assumed to be one as well, not yet confirmed.
6. **Tax and fees.** Not a concern for now. Break-even is measured before sales tax and Stripe fees.
7. **Product code.** Undecided. It is set before the first build: whether each product's code lives in this repo or in a repo of its own.
