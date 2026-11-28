# Stage 1 prompt: find ideas

Give the text below to an agent in a session with this repo attached. It runs stage 1 of the pipeline and stops at a shortlist for the human to pick from.

Before using it, the agent's environment must reach the Meta Ad Library. An earlier attempt from a cloud session with headless Chromium was refused, so a real browser (for example Claude in Chrome) may be needed. The agent must never log in to Facebook.

```
You're doing stage 1 (Find ideas) of the pipeline in this repo,
woniesong92/instant-idea-tester. Read AGENTS.md and PLAN.md first. They
define the rules, the seven idea filters and the file conventions, so I
won't repeat them here.

GOAL
Produce a ranked shortlist of 5 ideas that pass all seven idea filters.
I will pick 2 of them for the pilot. Stop there: do not write specs and do
not build anything.

CHECK ACCESS FIRST
The only allowed idea source is the Meta Ad Library
(facebook.com/ads/library). An earlier attempt from a cloud session using
headless Chromium got an HTTP 403 and an empty result list, even with
www.facebook.com and static.xx.fbcdn.net allowed. So before anything else,
search for a large, well-known advertiser and confirm you see real ads with
start dates. If you cannot get real results, stop and tell me exactly what
you tried and what came back. Do not fall back on memory, web search or
other sites, and do not present any idea without an Ad Library link you
actually opened.

Never log in to Facebook or any Meta account, and never accept a prompt
to log in. Use the Ad Library signed out. If the browser is already
signed in to Facebook, stop and tell me before searching. If Meta blocks
searches or asks you to log in, stop and tell me what you saw.

HOW TO SEARCH
1. In the US library, search active video ads for consumer software. Use
   many narrow keywords (specific hobbies, life events, professions, pets,
   parenting, study, faith, fitness subgroups, small money tasks) rather
   than generic terms like "AI app". Niche is a filter, so broad
   categories are wasted effort.
2. For each promising ad, open the advertiser's page in the Ad Library.
   Record the oldest active ad's start date and how many active ads and
   creative variants it runs. Keep it only at 30+ days with several
   variants.
3. Open the advertiser's landing page. Record what the product does, the
   price and the pricing model.
4. Search the Korean library (country KR) for an equivalent advertiser,
   using both Korean and English terms. Record the terms, the date and
   what you found.
5. Apply the remaining filters from PLAN.md as written. If a filter is
   hard to judge, say so rather than guessing in the idea's favour.

Look at enough candidates that the shortlist is a real selection: at
least 30 considered.

WHAT TO RECORD
- ideas/LOG.md: one row for every idea you considered, including every
  one that failed, with the filters it failed.
- ideas/shortlist-YYYY-MM-DD.md: the 5 survivors, ranked. For each:
  - advertiser name and US Ad Library link
  - oldest active start date, number of active ads and variants
  - landing page link, price and pricing model
  - what the first 3 seconds of their ad show
  - Korean search terms, date and result
  - each of the seven filters with pass and a one-line reason
  - one paragraph on the version we would build for Korea, as our own
    product and not a copy

RANKING
Rank by strength of US evidence first (longest running, most variants),
then by how clearly the value shows in 3 seconds, then by how small the
build is. Prefer sources that sell a web app from a landing page over
App Store apps, since that is the purchase path we use.

WHEN DONE
Commit and push to main. Then report: the 5 ideas in one line each, how
many ideas you considered, and any filter that was hard to apply.
```
