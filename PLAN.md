# System plan

As of 2026-11-28.

The system finds niche software that already sells through ads in the US, rebuilds it for Korea with Claude, and tests each product with Instagram Reels ads under fixed kill rules. Every idea gets one written spec before anything is built.

The spec format is in [specs/TEMPLATE.md](specs/TEMPLATE.md).

The first run is a pilot of 2 ideas, each taken through the full pipeline.

## Fixed rules

These hold for every idea. An idea that needs an exception is dropped, not accommodated.

| Decision | Rule |
| --- | --- |
| Source market | United States |
| Target market | South Korea |
| Idea source | Meta Ad Library only |
| Distribution | Paid Instagram Reels video ads only |
| Builder | Claude |
| Product form | Korean-language web app, mobile first, no social login |
| Purchase path | Ad → landing page → Stripe checkout with Korean payment methods |
| Offer | One-time payment for a 1-year pass, default price ₩29,000, no free trial |
| Verification | Screenshots and video recorded by Claude, then a human sign-off |
| Exit | Staged kill rules; budget is raised only at break-even |

We build our own product in the same category as the source. We never copy its name, branding, design, copy or ad creatives.

## Pipeline

Every idea moves through the same seven stages in order. It cannot enter a stage until it has passed the gate of the one before.

| # | Stage | Done by | Output | Gate to pass |
| --- | --- | --- | --- | --- |
| 1 | Find ideas | Claude | Ranked shortlist with Ad Library links | Passes every idea filter |
| 2 | Write spec | Claude drafts, human approves | Approved idea spec | Human approves the spec |
| 3 | Build | Claude | Live web app with landing page and checkout | Every acceptance check in the spec passes |
| 4 | Verify | Claude records, human reviews | Evidence pack of screenshots and video | Human sign-off |
| 5 | Make ads | Claude, from the verification footage | Korean Reels video creatives | Creatives match the spec's creative brief |
| 6 | Test | Human launches the ads | Spend, purchases and revenue at each checkpoint | Exit rules |
| 7 | Decide | Exit rules, no judgment call | Kill or scale, recorded in the spec | None |

A human acts at three points: approving the spec, signing off verification, and launching the ads. Claude does everything else.

A killed idea keeps its spec and result. The record stops the same idea from being shortlisted again.

## Idea filters

An idea enters the pipeline only if it passes all seven. Each answer is recorded in the spec with its evidence.

| # | Filter | Passes when |
| --- | --- | --- |
| 1 | Proven in the US | A software ad has run 30+ days in the US Ad Library with several creative variants |
| 2 | Absent in Korea | No equivalent advertiser appears in the Korean Ad Library |
| 3 | Niche | It serves one specific audience, not a broad category |
| 4 | Demo-able | The value shows on a phone screen within the first 3 seconds of a video |
| 5 | Small | Claude can build it in days, with no marketplace, network effects or heavy data |
| 6 | Portable | It does not depend on US-only data, services or habits |
| 7 | Fits the offer | A consumer would buy it on impulse as a ₩29,000 one-year pass |

The Ad Library is the only check for filter 2. We do not search Naver, app stores or other channels.

## Verification standard

A build is verified when the evidence pack is complete and a human has signed it off. Claude's own statement that something works does not count as evidence.

The evidence pack, recorded by Claude on the live site at phone screen size:

1. One screenshot per screen in the core flow, in order.
2. One continuous video from landing page through checkout to the first use of the product.
3. A completed test payment using a Korean payment method, with the Stripe record.
4. One screenshot or video clip for each acceptance check in the spec.
5. The failure cases named in the spec, such as a declined payment.

The human review:

- [ ] Every acceptance check has matching evidence
- [ ] The Korean copy reads naturally and makes no false claim
- [ ] The reviewer completes one purchase and one use of the product on their own phone
- [ ] The product delivers what the landing page promises

## Exit rules

A test is measured in ad spend, not days. An idea is killed at the first checkpoint it fails and scaled only if it clears the last one.

| Checkpoint | Spend at a ₩29,000 price | Kill if |
| --- | --- | --- |
| 1× price | ₩29,000 | Nobody has clicked the ad |
| 3× price | ₩87,000 | Zero purchases |
| 10× price | ₩290,000 | Revenue is under half of spend |
| 20–30× price, after at least 3–4 days | ₩580,000–870,000 | Revenue is below spend |

- **Revenue** is cash collected through Stripe during the test, net of refunds.
- **Pass** means revenue is equal to or above ad spend at the last checkpoint. The budget is then raised.
- **No early pass.** A winner is never declared before the last checkpoint, because the first days of ad delivery are unstable.
- **A kill is final.** The idea is not retested with new creatives, a new price or a new angle.

## Open decisions

These are not yet agreed.

1. **Full test budget.** Undecided. It must be set before the pilot's ads launch: 20× or 30× the price, and a minimum run of 3 or 4 days.
2. **Scaling.** Undecided. It is set when the first idea passes: how much the budget is raised, how often, and when a scaled product is stopped.
3. **Ad production.** Undecided. It is set once the 2 pilot ideas are chosen: whether Claude makes the final Reels videos from screen recordings alone, or a person edits, narrates or appears in them.
4. **Throughput.** The pilot runs 2 ideas. How many run at once after the pilot is undecided.
5. **Human touchpoints.** Spec approval and verification sign-off are human steps. Ad launch is assumed to be one as well, not yet confirmed.
6. **Tax and fees.** Not a concern for now. Break-even is measured before VAT and Stripe fees.
7. **Product code.** Undecided. It is set before the first build: whether each product's code lives in this repo or in a repo of its own.
