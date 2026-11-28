# Stage 1 shortlist (US rules), 2026-11-27

Two ideas, judged against the filters in PLAN.md as of commit `bf717c3` (US target market, "Beatable", "Delivers what it promises", $29 one-time pass). This replaces [shortlist-2026-11-27.md](shortlist-2026-11-27.md), which used the old Korea filters.

Only #1 passes all seven filters on the evidence. **#2 is rejected:** it had no public reviews to prove filter 2. On 2026-11-27 the human chose to keep the rule against signing up in a source's funnel, so filter 2 cannot be shown. Its section is kept as a record.

## How the evidence was gathered

- **Ad Library:** searched in Claude in Chrome on 2026-11-27, signed out of Facebook, US, active ads. "Oldest active start date" is the oldest among the ads loaded (about 30 per page).
- **Landing pages:** opened without signing up, entering data or paying.
- **Reviews:** read on the App Store and Trustpilot, the only review sources PLAN.md allows.

---

## 1. Ear training with real instrument sound (source: PitchTrainer)

Log ID 001, re-evaluated under the new filters.

- **Source:** PitchTrainer by Ear & Pitch Training Studios LLC. [US Ad Library page](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&media_type=all&view_all_page_id=988649004329274&search_type=page)
- **US evidence:** oldest active ad started Jun 29, 2026 (151 days). About 160 active ads, grouped into creatives of 2 to 5 ads each. At least 4 distinct hooks.
- **Landing page:** [start.trypitchtrainer.app](https://start.trypitchtrainer.app/), which says "Stop guessing, start playing by ear" and leads into a long quiz. There is also an [App Store listing](https://apps.apple.com/us/app/pitch-trainer-ear-training/id6758199236) with a 4.7 rating from 630 ratings.
- **Price and model:** a subscription. The price is not shown on the landing page or the App Store page, and reviews confirm a subscription is required before any lesson.
- **First 3 seconds:** mostly UGC talking heads with big captions ("I spent years assuming I just wasn't one of those musical people"). One variant opens on the app's piano-key answer screen.

### Where the source falls short

From [App Store reviews](https://apps.apple.com/us/app/pitch-trainer-ear-training/id6758199236?see-all=reviews), read on 2026-11-27:

| Problem | Review |
| --- | --- |
| The sound is robotic | "the poor MIDI sound quality is grating" (Lucas2114, Sep 16). "computer generated sounds are not acceptable quality for me" (aoeui555, Oct 25) |
| It ignores the user's level | Advanced users who score perfectly are still forced through basic lessons (Lucas2114, Sep 16) |
| A long quiz and a paywall come before any practice | "20 minutes answering repetitive questions… You have to commit to a subscription before lessons begin" (gibbering_mouther, Nov 6). Others report an aggressive subscription pop-up on first open and no reply from support |

### How we are better

1. **Real instrument sound:** recorded piano and guitar samples from freely licensed sample sets, instead of MIDI tones.
2. **A 2-minute placement test:** it skips every level the user has already mastered, and keeps adjusting difficulty as they answer.
3. **Practice within 10 seconds:** the first drill starts without a questionnaire, and the user pays only after they have seen it work.

### Filters

| # | Filter | Result | Reason |
| --- | --- | --- | --- |
| 1 | Proven in the US | Pass | 151 days running, about 160 active ads, at least 4 hooks |
| 2 | Beatable | Pass | Reviews name three specific failures, and each of our differences can be checked in a screen recording |
| 3 | Niche | Pass | Hobby musicians who want to play by ear |
| 4 | Demo-able | Pass | A note plays, the user taps an answer, it turns green and the score ticks up |
| 5 | Small | Pass | Web Audio playback of samples, about 5 drill types and an adaptive level model; no accounts beyond email access, no content library |
| 6 | Delivers what it promises | Pass, on one condition | The ad must promise what the product does (drills with real sound and a measured score), not "you'll play by ear", which depends on practice |
| 7 | Fits the offer | Pass | $29 once against a source subscription; an easy impulse buy for a hobbyist |

**Our version:** a mobile web app for hobby guitarists, pianists and singers. The first drill starts immediately. A short placement test sets the level, and daily 5-minute sessions cover intervals, higher or lower, chord quality and melody echo, all played with real instrument samples. A visible accuracy score per skill shows progress. It gets our own name, design and copy.

---

## 2. Listing photos to video for realtors (source: VideoTour.AI). Rejected (filter 2 unproven)

- **Source:** VideoTour.AI, plus persona pages that run its ads ("Allison Carter, Realtor", "Alexander Montclair, Realtor", "Sarah Taylor, Realtor", "Top AI Tools for Realtors"). [US Ad Library search](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&media_type=all&q=videotour.ai&search_type=keyword_unordered)
- **US evidence:** oldest active ad started Jul 18, 2025 (497 days, by far the longest seen). About 190 active ads across the brand page and the persona pages, with many distinct creatives.
- **Landing page:** [videotour.ai](https://videotour.ai/). Realtors upload up to 60 photos, and the AI adds pan, zoom and tilt motion, picks and syncs music, and writes captions. It also serves hospitality, tourism and restaurants.
- **Price and model:** a subscription. There is a free tier of 1 video, then $29, $59 and $99 per month, with a Black Friday offer of 40% off for life.
- **First 3 seconds:** phone-frame text over house photos ("Turn 20 photos into a stunning property video in just 2 minutes", "This tool turns 60 photos into a house tour"), plus persona realtors talking to camera.

### Where the source falls short

**Not proven.** VideoTour.AI has no Trustpilot page and no App Store or Google Play app, so the sources PLAN.md allows contain no public reviews. I did not sign up for the free tier, because PLAN.md forbids signing up in a source's funnel.

### Candidate advantage

1. **The video is made on the phone, in the browser, in under a minute.** No upload queue and no account before the first video.
2. **Photos are only moved, never altered.** The software adds camera motion and text but never generates or changes the rooms, so the video stays faithful to the listing.
3. **Ready for listing sites and social media:** an unbranded export for listing-service rules (MLS) and a branded 9:16 export for Reels in one step.

None of these is backed by a complaint about the source. Only advantage 1 is checkable without the source's own product, so filter 2 is unproven.

### Filters

| # | Filter | Result | Reason |
| --- | --- | --- | --- |
| 1 | Proven in the US | Pass | 497 days running, about 190 active ads |
| 2 | Beatable | **Unproven** | No public reviews; the advantage above is a hypothesis |
| 3 | Niche | Pass | Residential real estate agents posting listings |
| 4 | Demo-able | Pass | Photos go in, and a moving house tour plays; the strongest demo of any idea so far |
| 5 | Small | Pass | Pan and zoom, text overlays, music and export, done in the browser; no AI image generation needed |
| 6 | Delivers what it promises | Pass | The buyer gets a finished video from their own photos on first use |
| 7 | Fits the offer | Pass | $29 once against the source's $29–99 a month; an easy impulse buy for an agent |

**Note:** the source runs ads through persona pages posing as realtors. Under PLAN.md we would not do that ourselves.

**Our version:** a mobile web app for listing agents. Pick up to 30 listing photos, choose a style, and get a 30–60 second tour with gentle camera motion, room labels, price and address text, and music, exported both unbranded and branded. It never changes what the photos show. It gets our own name, design and copy.

---

## Other ideas considered in this round

VideoTour.AI is logged as 045, and 24 more are logged as 046–069 in [LOG.md](LOG.md). Most failed filter 5: they need a trained model, a large data set or a licensed catalogue (music transcription, coin ID, fishing maps, food scanners). Several failed filter 1, with only one active ad.

## Hard to apply

- **Filter 2 without reviews:** many web-only sources have no reviews on the App Store, Google Play or Trustpilot. Under the current PLAN.md they cannot pass filter 2 unless we may try the source's free tier with a throwaway email. That needs your decision.
- **Filter 6 and ad copy:** PitchTrainer passes only if our ads promise the drill and the measured score, not the outcome of playing by ear.
