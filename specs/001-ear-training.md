# Spec 001: Earloop, ear training with a real piano

## 1. Summary

| Field | What to write |
| --- | --- |
| Idea ID | 001 |
| Working name | Earloop |
| Promise | Five-minute ear-training drills played on a real recorded piano, starting at your level after a 2-minute placement test |
| Buyer | Hobby guitarists, pianists and singers who learned from tabs or sheet music and can't work out a melody or chord by ear. In their words: "I can play songs but I can't figure anything out by ear." |
| Status | Draft |
| Approved by and date | Not yet approved |

## 2. Evidence and filter check

| Field | What to write |
| --- | --- |
| Source product | PitchTrainer (Ear & Pitch Training Studios LLC): [start.trypitchtrainer.app](https://start.trypitchtrainer.app/), [App Store](https://apps.apple.com/us/app/pitch-trainer-ear-training/id6758199236) |
| US Ad Library | [Advertiser page](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&media_type=all&view_all_page_id=988649004329274&search_type=page). Oldest active ad Jun 29, 2026 (151 days on 2026-11-27); about 160 active ads; at least 4 distinct hooks |
| What the source ads show | Hook: "I spent years assuming I just wasn't one of those musical people." Promise: play by ear by training your ear, a skill not a gift. Demo: mostly talking heads; one variant shows a piano-key answer screen |
| Where the source falls short | [App Store reviews](https://apps.apple.com/us/app/pitch-trainer-ear-training/id6758199236?see-all=reviews), read 2026-11-27: "the poor MIDI sound quality is grating" and advanced users forced through basics (Lucas2114, Sep 16); "computer generated sounds are not acceptable quality" (aoeui555, Oct 25); "20 minutes answering repetitive questions… commit to a subscription before lessons begin" (gibbering_mouther, Nov 6) |
| How we are better | 1. Every sound is a recorded piano sample, never a synthesiser. 2. A 2-minute placement test starts each skill at the user's level, and difficulty keeps adapting. 3. The first drill plays within 10 seconds of opening the page, before any question or sign-up |

| # | Filter | Pass | Evidence |
| --- | --- | --- | --- |
| 1 | Proven in the US | Yes | 151 days running, about 160 active ads |
| 2 | Beatable | Yes | Three review complaints, each answered by a difference checked in section 6 (checks 5–7) |
| 3 | Niche | Yes | Hobby musicians who want to play by ear |
| 4 | Demo-able | Yes | A note plays, the user taps "higher", the button turns green and the score ticks up |
| 5 | Small | Yes | About 5 build days: static web app, Web Audio, samples, Stripe, magic-link sign-in |
| 6 | Delivers what it promises | Yes | On first use the buyer hears real piano drills at their placed level and sees a score per skill. The ads promise drills and a score, not "you'll play by ear" |
| 7 | Fits the offer | Yes | $29 once, against a source subscription; an impulse buy for a hobbyist |

### Why it will make money

| Field | What to write |
| --- | --- |
| Paid acquisition that lasts | The source has advertised continuously since at least Jun 29, 2026 (151 days on 2026-11-27) and runs about 160 active ads ([Ad Library](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&media_type=all&view_all_page_id=988649004329274&search_type=page)). An advertiser rarely keeps that many ads running for five months unless they pay back |
| Revenue and scale | [Sensor Tower](https://app.sensortower.com/overview/6758199236?country=US), viewed 2026-11-27, App Store only: **$100K–500K revenue and 50K–100K downloads worldwide last month**. Ranked #72 top-grossing in Music in the US, and released only on Jan 27, 2026. That is $1–10 of revenue per download. Web-funnel sales through start.trypitchtrainer.app are not included, so the true total is higher |
| Buyers pay this price | [Sensor Tower](https://app.sensortower.com/overview/6758199236?country=US), viewed 2026-11-28, lists weekly plans at $2.99, $4.99 and $7.99, monthly at $8.99, and annual at $14.99, $24.99, $29.99, $39.99, $49.99 and $59.99. Reviews: "I think the subscription is worth the money!" (Blue_J, Oct 11); "it is worth every penny" (Lucca_Andy, Aug 22). Our $29 for a year is about what the source charges for a year, not less. We compete on no renewal, no quiz first, real sound and placement, not on price. See [vetting-001-2026-11-28](../ideas/vetting-001-2026-11-28.md) |
| Break-even maths | At $29 (before Stripe fees, as PLAN.md measures), we can afford a cost per purchase of up to $29. *Assumption:* a US Reels cost per click of about $1.00, which gives a break-even click-to-purchase rate of 3.4% (1.7% at a $0.50 click). Checkpoint 3 ($290 spend) needs about 5 purchases to survive, which tests this directly |
| Biggest money risk | The source earns from subscriptions that renew, so it can pay more per buyer than our one-time $29 earns. We win only if more people buy, because the drill plays first and there's no subscription. Checkpoints 2 and 3 ($87 and $290) reveal whether that conversion is there |

## 3. Product scope

| Field | What to write |
| --- | --- |
| Core flow | 1. The ad opens the landing page. 2. "Try a drill free" starts a 10-question higher-or-lower drill at once, with no sign-up. 3. The result screen offers the free 2-minute placement test. 4. Placement sets a level for each skill and shows the plan, with the paywall: "$29 once for a year". 5. Stripe Checkout (card, Apple Pay, Google Pay) collects payment and email. 6. On return the pass is active and today's 5-minute session starts. 7. A sign-in link is emailed for use on other devices |
| Screens | Landing page; free drill; drill result; placement test; placement result and paywall; Stripe Checkout (hosted by Stripe); payment success; home (today's session, skill scores, streak); session; progress (accuracy per skill over time); sign-in (email a link); check your email; credits, terms, privacy and refund policy |
| In version 1 | 1. Instant free drill with no sign-up. 2. Placement test: a 2-minute staircase per skill that skips mastered levels. 3. Four drill types on recorded piano: higher or lower; interval naming (minor 2nd to octave, ascending, descending and together); chord quality (major, minor, diminished, augmented, dominant 7th); melody echo (hear 3–5 notes, tap them back on an on-screen keyboard). 4. Adaptive difficulty: up a level after 8 correct of the last 10, down after 5 wrong of the last 10. 5. Progress: accuracy per skill and a daily streak |
| Out of scope | Guitar or voice sounds; microphone input or singing; rhythm training; perfect-pitch training; reading notation; passwords and social login; community, leaderboards or sharing; native apps; offline mode; teacher or classroom features; reminders by email or push |
| Access | After payment Stripe returns to the success page, which sets a signed session cookie. On any other device the buyer enters their purchase email and gets a one-time sign-in link valid for 15 minutes. No passwords |
| External services and data | Stripe Checkout and webhooks: payment and the pass record. Resend: sign-in emails. Supabase Postgres: buyers (email, Stripe customer ID, pass expiry) and synced progress. Vercel: hosting. Meta Pixel and Conversions API: purchase tracking. Audio: Salamander Grand Piano V3 by Alexander Holm (CC BY 3.0), credited on the credits page, served as compressed files of about 6 MB from the same host |
| Running cost | Under $0.10 per buyer per year before Stripe fees: about 6 MB of audio per new device, a few emails, and database rows within the free tiers at test volume |
| What differs from the source | Own name (Earloop), own visual design, no questionnaire before practice, real piano instead of synthesised tones, a placement test instead of fixed basics, and a one-time price instead of a subscription |

## 4. Offer and landing page

| Field | What to write |
| --- | --- |
| Price and term | $29 one-time for a 1-year pass. No subscription and no auto-renewal |
| What the pass includes | Every drill type, the placement test and progress tracking, for 365 days from purchase, with no daily limit. The free drill and placement test before payment are a sample, not a free trial |
| Refund policy | A full refund within 14 days of purchase, by email, with no questions asked |
| Headline | Ear training that starts at your level |
| Subheadline | Real piano sound, 5-minute drills, and a 2-minute placement test that skips what you already know. $29 once for a year |
| Demo | A looping 8-second phone recording: a note plays, the user taps "Higher", the button turns green, and the score goes from 7/10 to 8/10 |
| Call to action | Try a drill free |
| Page sections | 1. Headline, subheadline, demo and call to action. 2. The four drill types, each with a 3-second clip. 3. "Starts at your level": how the placement test works. 4. "Sounds like a real piano, because it is": a short audio sample. 5. Price: $29 once, a year of practice, no subscription. 6. FAQ: what's included, devices, refunds. 7. Final call to action. 8. Footer with credits, terms, privacy and refund policy |

## 5. Ad creative brief

Who produces the final videos (open decision 3 in PLAN.md) is still open. This brief describes the content only.

| Field | What to write |
| --- | --- |
| Hooks | 1. On screen: two piano notes, buttons "Higher" and "Lower", a tap, the button turns green. Text: "Can you hear which note is higher?" 2. On screen: an interval plays and the answer "Perfect 5th" appears. Text: "Name this interval in 3 seconds." 3. On screen: the placement test jumps from level 1 to level 6. Text: "Already know the basics? It skips them." |
| Script | Each creative runs 12–18 seconds of phone screen recording with captions. Creative 1: the hook (0–3 s); three fast higher-or-lower questions with real piano audio (3–9 s); the score screen (9–12 s); end card "Real piano. 5 minutes a day. $29 once." (12–15 s). Creative 2: the interval hook; two more intervals, one wrong shown in red; the per-skill progress screen; the same end card. Creative 3: the placement hook; the placement result showing a level per skill; the first adapted drill; the same end card |
| Footage needed | From the verification video: the free drill, the placement test and result, an interval drill with one wrong answer, the progress screen, and the paywall showing the price |
| Call to action | Try a drill free, no sign-up |
| Targeting | United States, ages 18–55, interests: guitar, piano, music theory, songwriting, singing |
| Number of creatives | 3 |

## 6. Acceptance checks

| # | Check | Evidence |
| --- | --- | --- |
| 1 | A buyer can pay by card and reach the product | Video |
| 2 | A returning buyer can get back into the product on a second device using an emailed sign-in link | Video |
| 3 | A declined payment (Stripe test card 4000 0000 0000 0002) shows a clear message, and the buyer can retry | Screenshot |
| 4 | Every screen fits a phone screen without sideways scrolling | Screenshots |
| 5 | From opening the landing page, the first drill note plays within 10 seconds, before any question or sign-up | Video with an on-screen timer |
| 6 | Every drill sound comes from the piano sample files and none from an oscillator | Video, plus the browser's network log showing only sample files loading for audio |
| 7 | A tester who answers the placement test perfectly starts above level 1 in all four skills | Video |
| 8 | After 8 correct answers of the last 10 in a skill, that skill's level goes up by one | Screenshots before and after |
| 9 | In melody echo, tapping the right phrase is marked correct, and a wrong note is shown in red at its position | Video |
| 10 | The paywall shows "$29", "one-time" and "no subscription" before checkout | Screenshot |
| 11 | After two sessions the progress screen shows accuracy for each skill practised | Screenshot |
| 12 | Audio plays on an iPhone in Safari with the ring/silent switch set to silent | Video |

## 7. Test plan

| Field | What to write |
| --- | --- |
| Price | $29 |
| Checkpoints | $29: kill if nobody has clicked. $87: kill on zero purchases. $290: kill if revenue is under half of spend. $580: kill if revenue is below spend |
| Full budget and minimum days | $580 (20× price), running at least 3 days |
| Start date | The day the human launches the ads |
| Purchase tracking | The Meta Pixel fires Purchase (value 29, currency USD) on the payment success page. The Stripe webhook sends the same event through the Conversions API. Both use the Stripe Checkout session ID as event_id, so Meta counts it once |

## 8. Result

Filled in when the test ends. The spec is then closed.

| Field | What to write |
| --- | --- |
| Spend | |
| Purchases and revenue | |
| Cost per purchase | |
| Decision | |
| Lesson | |
