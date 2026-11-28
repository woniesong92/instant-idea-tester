# Spec 070: Saywell, speaking-voice feedback

## 1. Summary

| Field | What to write |
| --- | --- |
| Idea ID | 070 |
| Working name | Saywell |
| Promise | Read a 20-second passage aloud and see your pitch variety, speaking pace and every filler word, then fix one with a 1-minute drill and measure the change |
| Buyer | Professionals who have been told they sound monotone or rushed in meetings and presentations. In their words: "People say I sound bored even when I'm not." "I talk way too fast when I'm nervous." |
| Status | Draft |
| Approved by and date | Not yet approved |

## 2. Evidence and filter check

| Field | What to write |
| --- | --- |
| Source product | Vocal Image: AI Speaking Coach: [vocalimage.app](https://www.vocalimage.app/en/), [App Store](https://apps.apple.com/us/app/vocal-image-speaking-coach/id1535324205) (4.5 stars, 11K ratings) |
| US Ad Library | [Ad Library search](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&media_type=all&q=vocal%20image&search_type=keyword_exact_phrase), across the "Vocal Image App" and "Speak with Impact" pages. Oldest active ad Mar 19, 2026 (253 days on 2026-11-27); about 120 active ads; at least 5 distinct hooks |
| What the source ads show | Hook: "Your tone decides if they listen or forget." Promise: train your voice to hold attention and speak with authority. Demo: the app screen over a portrait, and people speaking on a street, a stage or in a meeting |
| Where the source falls short | [App Store reviews](https://apps.apple.com/us/app/vocal-image-speaking-coach/id1535324205?see-all=reviews), read 2026-11-27: exercises "cycled randomly regardless of your goals, prior results, or progress" and the AI coach "hallucinates filler words" (Matthew-3XSQ, 02/26/2025); "the same daily plan as everyone else" (Thesammyd, Nov 5); metrics in hertz the user "can't correlate" with improvement (icytime, 01/21/2025); 11 minutes of "two AI bots talk[ing] to each other" (Aimayli, Sep 4); $80 charged on day one of the trial (Grimmjoww578912) |
| How we are better | 1. One goal at a time: the user picks monotone, too fast or filler words, and every drill targets it. 2. Checkable feedback: each filler word is marked in the transcript and plays back on tap, and pitch variety is a line against a target band, not hertz. 3. All practice, no lectures: a session is read, feedback, a 1-minute drill, read again, before and after |

| # | Filter | Pass | Evidence |
| --- | --- | --- | --- |
| 1 | Proven in the US | Yes | 253 days running, about 120 active ads |
| 2 | Beatable | Yes | Five review complaints, answered by differences checked in section 6 (checks 6, 9 and 10) |
| 3 | Niche | Yes | Professionals told they sound monotone or rushed. The source sells to everyone who speaks, so ads and copy stay with this group |
| 4 | Demo-able | Yes | Someone speaks one sentence and a flat grey pitch line appears; they repeat it with more lift and the line moves into the green band |
| 5 | Small | Yes | About 6 build days: browser recording, pitch tracking in JavaScript, one speech-to-text API, written drills and passages, Stripe, magic-link sign-in |
| 6 | Delivers what it promises | Yes | On first use the buyer sees three measured numbers from their own voice, with filler words they can play back. The ads promise measurement and drills, not "speak with authority" |
| 7 | Fits the offer | Yes | $29 once, against about $80–90 a year; an easy buy before a presentation or interview |

### Why it will make money

| Field | What to write |
| --- | --- |
| Paid acquisition that lasts | The source has advertised continuously since at least Mar 19, 2026 (253 days on 2026-11-27) and runs about 120 active ads across two pages ([Ad Library](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&media_type=all&q=vocal%20image&search_type=keyword_exact_phrase)). The app has been on sale since Oct 2020 and still advertises, which suggests acquisition pays back |
| Revenue and scale | [Sensor Tower](https://app.sensortower.com/overview/1535324205?country=US), viewed 2026-11-27, App Store only: **$100K–500K revenue and 5K–50K downloads worldwide last month**. That is $2–100 of revenue per download. Its site claims 4M downloads in total, and it has 11K App Store ratings |
| Buyers pay this price | In-app purchases range from $7.99 to $129.99 (Sensor Tower summary). Reviews: "worth the $90 for the year" (Thesammyd, Nov 5); charged "80$ on day one" (Grimmjoww578912, 07/09/2023). Buyers already pay about 3× our $29 |
| Break-even maths | At $29 (before Stripe fees), we can afford a cost per purchase of up to $29. *Assumption:* a US Reels cost per click of about $1.00, which gives a break-even click-to-purchase rate of 3.4% (1.7% at a $0.50 click). Speech-to-text costs under $10 per buyer per year even at the daily cap, so it doesn't change break-even. Checkpoint 3 ($290 spend) needs about 5 purchases to survive |
| Biggest money risk | The source makes a lot per download from $80–130 annual plans, so it can afford expensive buyers. At $29 we need roughly 3× as many buyers per click to match. The browser also asks for microphone access before the first result, which may lose people. Checkpoints 2 and 3 ($87 and $290) reveal both |

## 3. Product scope

| Field | What to write |
| --- | --- |
| Core flow | 1. The ad opens the landing page. 2. "Try it free" asks for microphone access and shows a 20-second passage. 3. The user reads it aloud and taps stop. 4. Within 10 seconds the results show pitch variety, pace and filler words, each with a one-line plain-English meaning. 5. The user picks one goal to fix, and the paywall offers "$29 once for a year". 6. Stripe Checkout (card, Apple Pay, Google Pay) collects payment and email. 7. A 1-minute drill for the chosen goal, then a re-read and the before-and-after numbers |
| Screens | Landing page; microphone permission help; read-aloud recording; results; goal choice and paywall; Stripe Checkout (hosted by Stripe); payment success; drill; before and after; home (today's session, current goal, last numbers); history (each measure over time); passage library; sign-in (email a link); check your email; terms, privacy and refund policy |
| In version 1 | 1. Recording and three measures. Pitch variety is the standard deviation, in semitones, of the voiced pitch frames, tracked in the browser with the pitchy library (MIT licence). Below 1.5 shows as "flat", 1.5–2.5 as "some variety", above 2.5 as "lively". Pace is words per minute from the transcript over speaking time, excluding pauses over 1 second, with a target band of 130–160. Filler words are uh, um, er, ah and hmm, counted from the transcript, each marked with its timestamp. 2. Goal choice (monotone, too fast or filler words), with 6 written drills per goal. 3. A session of read, feedback, one drill, read again, and before and after. 4. History: each measure plotted per session. 5. A library of 30 passages we write, each 15–60 seconds long |
| Out of scope | AI chat coach or role-play; video lessons; accent coaching; voice feminisation or masculinisation; singing; feedback on slides or content; live analysis during real meetings; detecting "like" and "you know"; native apps; team plans; reminders by email or push; storing audio |
| Access | After payment Stripe returns to the success page, which sets a signed session cookie. On any other device the buyer enters their purchase email and gets a one-time sign-in link valid for 15 minutes. No passwords |
| External services and data | Deepgram pre-recorded speech-to-text (Nova model, filler_words=true, word timestamps, mip_opt_out=true so audio is not used for model training): transcript, pace and filler words. Audio is sent from our server to Deepgram and deleted after analysis; we store only the transcript and numbers. Stripe Checkout and webhooks: payment and the pass record. Resend: sign-in emails. Supabase Postgres: buyers, pass expiry, sessions and measures. Vercel: hosting. Meta Pixel and Conversions API: purchase tracking |
| Running cost | Speech-to-text is the only real cost. Analysis is capped at 6 recordings of up to 60 seconds per user per day. A typical buyer does about 2 recordings of 30 seconds a day, or about $1.60 a year at Deepgram's published rate of about $0.0043 per minute. The cap limits the worst case to about $9.40 a year. The rate is rechecked at build; if it is above $0.01 per minute, the daily cap drops so the worst case stays under $10. Everything else is within free tiers at test volume |
| What differs from the source | Own name (Saywell), own visual design, one goal at a time instead of a mixed daily plan, filler words the user can play back and check, pitch shown against a target band instead of in hertz, no AI talking heads, and a one-time price instead of a subscription |

## 4. Offer and landing page

| Field | What to write |
| --- | --- |
| Price and term | $29 one-time for a 1-year pass. No subscription and no auto-renewal |
| What the pass includes | Unlimited sessions for 365 days, with analysis capped at 6 recordings a day of up to 60 seconds each; all drills, passages and history. The single free analysis before payment is a sample, not a free trial |
| Refund policy | A full refund within 14 days of purchase, by email, with no questions asked |
| Headline | See exactly how you sound |
| Subheadline | Read 20 seconds aloud and get your pitch variety, pace and every "um", then fix one thing with a 1-minute drill. $29 once for a year |
| Demo | A looping 8-second phone recording: a sentence is spoken, a flat grey pitch line draws, two "um"s light up red in the transcript, and the pace gauge reads 182 wpm |
| Call to action | Try it free |
| Page sections | 1. Headline, subheadline, demo and call to action. 2. The three measures, each with a short clip and what it means. 3. "Pick one thing to fix": how goals and drills work. 4. Before and after example screens. 5. Privacy: audio is analysed, then deleted. 6. Price: $29 once, a year, no subscription. 7. FAQ: devices, microphone, refunds. 8. Final call to action. 9. Footer with terms, privacy and refund policy |

## 5. Ad creative brief

Who produces the final videos (open decision 3 in PLAN.md) is still open. This brief describes the content only.

| Field | What to write |
| --- | --- |
| Hooks | 1. On screen: someone says one work sentence and a flat grey pitch line labelled "Flat" draws. Text: "This is what 'you sound bored' looks like." 2. On screen: a transcript where three "um"s light up red one by one. Text: "Count your ums in 20 seconds." 3. On screen: the pace gauge needle swings into red at 190 wpm. Text: "Do you talk too fast when you're nervous?" |
| Script | Each creative runs 15–20 seconds of phone screen recording with captions and the recorded voice. Creative 1: the flat-line hook (0–3 s); the monotone drill (3–8 s); the re-read with the line in the green band (8–13 s); the before-and-after card (13–16 s); end card "See how you sound. $29 once." (16–19 s). Creative 2: the "um" hook; a tap on a red "um" plays it back; the filler-word drill; the re-read showing fewer "um"s; the same end card. Creative 3: the pace hook; the pacing drill with its on-screen beat; the re-read at 150 wpm; the same end card |
| Footage needed | From the verification video: the first recording and results, each of the three drills, a before-and-after screen for each goal, a filler word playing on tap, and the paywall showing the price |
| Call to action | Try it free, 20 seconds |
| Targeting | United States, ages 25–55, interests: public speaking, Toastmasters, presentations, career development, LinkedIn |
| Number of creatives | 3 |

## 6. Acceptance checks

| # | Check | Evidence |
| --- | --- | --- |
| 1 | A buyer can pay by card and reach the product | Video |
| 2 | A returning buyer can get back into the product on a second device using an emailed sign-in link | Video |
| 3 | A declined payment (Stripe test card 4000 0000 0000 0002) shows a clear message, and the buyer can retry | Screenshot |
| 4 | Every screen fits a phone screen without sideways scrolling | Screenshots |
| 5 | Results with all three measures appear within 10 seconds of stopping a 20-second recording | Video with an on-screen timer |
| 6 | A test recording with exactly 5 deliberate "um"s shows at least 4 of them, and shows none that weren't said; tapping each plays that moment | Video |
| 7 | Reading the test passage in a deliberately flat voice shows "flat", and reading it with exaggerated intonation shows "lively" | Video |
| 8 | Reading the 100-word test passage in about 30 seconds shows a pace between 180 and 220 wpm | Screenshot |
| 9 | Choosing the "too fast" goal shows only pacing drills, and choosing "monotone" shows only pitch drills | Screenshots |
| 10 | After a drill and re-read, the before and after numbers appear side by side | Screenshot |
| 11 | After three sessions, history shows each measure for all three | Screenshot |
| 12 | Denying microphone access shows a clear message on how to allow it in Safari and Chrome | Screenshots |
| 13 | Recording and analysis work in iPhone Safari and Android Chrome | Video on each |
| 14 | No audio is stored: after a session the database and file storage hold only the transcript and numbers | Screenshot of the tables and storage |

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
