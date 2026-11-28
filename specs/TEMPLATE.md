# Idea spec template

One spec per idea, written before any build. A spec is complete when Claude can build from it without asking a question and a reviewer can check the build against it.

Copy this file to `specs/NNN-name.md`, then replace the right-hand column of each table.

## 1. Summary

| Field | What to write |
| --- | --- |
| Idea ID | A running number, such as 001 |
| Working name | Our own name, unlike the source's |
| Promise | What the buyer gets, in one sentence the product can keep on first use |
| Buyer | One specific audience, and the problem in their own words |
| Status | Draft, Approved, Built, Verified, Testing, Killed or Scaling |
| Approved by and date | Who approved the spec, and when |

## 2. Evidence and filter check

| Field | What to write |
| --- | --- |
| Source product | Name and link |
| US Ad Library | Link to the advertiser's ads, days running, number of creative variants |
| What the source ads show | The hook, the promise and the demo, one line each |
| Where the source falls short | The reviews and screens that show the gap, with links and dates |
| How we are better | The specific, checkable difference a buyer would notice |

| # | Filter | Pass | Evidence |
| --- | --- | --- | --- |
| 1 | Proven in the US | Yes or no | Days running and variant count |
| 2 | Beatable | Yes or no | The gap and how we close it |
| 3 | Niche | Yes or no | The audience named |
| 4 | Demo-able | Yes or no | What the product shows doing on screen in the first 3 seconds |
| 5 | Small | Yes or no | Estimated build days |
| 6 | Delivers what it promises | Yes or no | What the buyer sees on first use that proves the claim |
| 7 | Fits the offer | Yes or no | Why a buyer pays $29 on impulse |

### Why it will make money

Every item cites its source and date. See "Money evidence" in PLAN.md.

| Field | What to write |
| --- | --- |
| Paid acquisition that lasts | Days the source has advertised, and active ad count |
| Revenue and scale | The source's monthly revenue and download estimates (Sensor Tower or AppMagic) and chart rank, with the date |
| Buyers pay this price | The source's price, and reviews that mention paying |
| Break-even maths | Our price, the cost per purchase we can afford, and the click-to-purchase rate needed at an assumed cost per click (labelled as an assumption) |
| Biggest money risk | The one reason this could lose money even if the product is good, and which checkpoint would reveal it |

## 3. Product scope

| Field | What to write |
| --- | --- |
| Core flow | Numbered steps from landing page to the first moment of value, at most 7 |
| Screens | Every screen, one line each |
| In version 1 | At most 5 features |
| Out of scope | Features deliberately left out, named one by one |
| Access | How a buyer gets back into the product after paying, without social login |
| External services and data | Each one, and what it is used for |
| Running cost | Cost per buyer per year, which must stay well below the price |
| What differs from the source | The name, design and angle that make this our own product |

## 4. Offer and landing page

| Field | What to write |
| --- | --- |
| Price and term | $29 for a 1-year pass unless stated otherwise ($19–29 allowed), one-time payment |
| What the pass includes | Any limits on use |
| Refund policy | In one sentence |
| Headline | |
| Subheadline | |
| Demo | What the main visual shows |
| Call to action | Button text |
| Page sections | In order, one line each |

## 5. Ad creative brief

| Field | What to write |
| --- | --- |
| Hooks | Three openings for the first 3 seconds, each showing the product working |
| Script | Scene by scene for each creative |
| Footage needed | Which clips come from the verification video |
| Call to action | Closing line |
| Targeting | United States, plus age range and interests |
| Number of creatives | How many videos run in the test |

## 6. Acceptance checks

Each check is a statement a reviewer can mark true or false from one screenshot or video clip. The first four apply to every idea. Add the checks specific to this product below them, including one that shows the difference named in "How we are better".

| # | Check | Evidence |
| --- | --- | --- |
| 1 | A buyer can pay by card and reach the product | Video |
| 2 | A returning buyer can get back into the product | Video |
| 3 | A declined payment shows a clear message | Screenshot |
| 4 | Every screen fits a phone screen without sideways scrolling | Screenshots |
| 5 | Product-specific check | Screenshot or video |

## 7. Test plan

| Field | What to write |
| --- | --- |
| Price | The price being tested |
| Checkpoints | The four spend amounts from the exit rules, calculated from the price |
| Full budget and minimum days | The last checkpoint |
| Start date | When the ads go live |
| Purchase tracking | How each purchase is reported back to Meta |

## 8. Result

Filled in when the test ends. The spec is then closed.

| Field | What to write |
| --- | --- |
| Spend | Total ad spend |
| Purchases and revenue | Count, and cash collected net of refunds |
| Cost per purchase | Spend divided by purchases |
| Decision | Killed at checkpoint 1, 2, 3 or 4, or scaled |
| Lesson | One sentence the idea finder can use |
