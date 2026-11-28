# Idea spec template

One spec per idea, written before any build. A spec is complete when Claude can build from it without asking a question and a reviewer can check the build against it.

Copy this file to `specs/NNN-name.md`, then replace the right-hand column of each table.

## 1. Summary

| Field | What to write |
| --- | --- |
| Idea ID | A running number, such as 001 |
| Working name | In Korean and English |
| Promise | What the buyer gets, in one Korean sentence |
| Buyer | One specific audience, and the problem in their own words |
| Status | Draft, Approved, Built, Verified, Testing, Killed or Scaling |
| Approved by and date | Who approved the spec, and when |

## 2. Evidence and filter check

| Field | What to write |
| --- | --- |
| Source product | Name and link |
| US Ad Library | Link to the advertiser's ads, days running, number of creative variants |
| What the source ads show | The hook, the promise and the demo, one line each |
| Korean Ad Library | Search terms used, date searched, and what was found |

| # | Filter | Pass | Evidence |
| --- | --- | --- | --- |
| 1 | Proven in the US | Yes or no | Days running and variant count |
| 2 | Absent in Korea | Yes or no | Korean search result |
| 3 | Niche | Yes or no | The audience named |
| 4 | Demo-able | Yes or no | What appears on screen in the first 3 seconds |
| 5 | Small | Yes or no | Estimated build days |
| 6 | Portable | Yes or no | Any US dependency and how it is removed |
| 7 | Fits the offer | Yes or no | Why a buyer pays ₩29,000 on impulse |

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
| Price and term | ₩29,000 for a 1-year pass unless stated otherwise |
| What the pass includes | Any limits on use |
| Refund policy | In one sentence |
| Headline | In Korean |
| Subheadline | In Korean |
| Demo | What the main visual shows |
| Call to action | Button text in Korean |
| Page sections | In order, one line each |

## 5. Ad creative brief

| Field | What to write |
| --- | --- |
| Hooks | Three openings for the first 3 seconds, in Korean |
| Script | Scene by scene for each creative |
| Footage needed | Which clips come from the verification video |
| Call to action | Closing line in Korean |
| Targeting | Korea, plus age range and interests |
| Number of creatives | How many videos run in the test |

## 6. Acceptance checks

Each check is a statement a reviewer can mark true or false from one screenshot or video clip. The first four apply to every idea. Add the checks specific to this product below them.

| # | Check | Evidence |
| --- | --- | --- |
| 1 | A buyer can pay with a Korean payment method and reach the product | Video |
| 2 | A returning buyer can get back into the product | Video |
| 3 | A declined payment shows a clear message in Korean | Screenshot |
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
