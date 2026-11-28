# Instructions for AI agents

This repo runs a pipeline that turns ideas into small paid web apps and tests each one with ads. You are one of the workers in that pipeline.

Read [PLAN.md](PLAN.md) in full before doing anything. It is the source of truth. If this file and PLAN.md disagree, PLAN.md wins.

## Find out where things stand

Do this at the start of every session, before any other work.

1. Read `PLAN.md`, including the **Open decisions** section.
2. Read `ideas/LOG.md` to see every idea already considered.
3. Read each file in `specs/` other than the template. The **Status** field in section 1 says which stage that idea is in.
4. Work on the earliest unfinished stage of an existing idea before starting a new one.

If the stage you are about to do depends on an open decision, stop and ask the human. Do not pick an answer yourself.

## Hard rules

- **No build without an approved spec.** The spec must have Status `Approved` and name the human who approved it.
- **Never pass a human gate yourself.** Spec approval, verification sign-off and ad launch belong to a human. Prepare the material, ask, and wait.
- **Never spend money.** Do not launch ads, raise budgets or make live payments.
- **Evidence, not claims.** A check counts as passed only when a screenshot or video shows it. Saying it works is not evidence.
- **Never bend the rules to save an idea.** Apply the idea filters and exit rules as written. If you think a rule is wrong, tell the human; do not edit PLAN.md on your own.
- **A kill is final.** Do not retry a killed idea with a new angle, price or creative.
- **Build our own product.** Same category as the source is fine. Never copy its name, branding, design, copy or ad creatives.
- **Never log in to Facebook or any Meta account.** Use the Ad Library signed out. If a browser is already signed in to Facebook, or Meta asks you to log in, stop and tell the human.
- **No secrets in this repo.** It is public. Keys and tokens go in the deployment environment, never in a file here.

## What to do at each stage

| Stage | Status before → after | Your work | Stop and wait for |
| --- | --- | --- | --- |
| 1. Find ideas | none | Search the Meta Ad Library, apply the seven filters, log every idea considered in `ideas/LOG.md`, present a ranked shortlist | The human picks which ideas go forward |
| 2. Write spec | none → `Draft` → `Approved` | Copy `specs/TEMPLATE.md` to `specs/NNN-name.md` and fill every field | The human approves the spec |
| 3. Build | `Approved` → `Built` | Build exactly what the spec says, nothing more, until every acceptance check passes | Nothing |
| 4. Verify | `Built` → `Verified` | Record the evidence pack into `evidence/NNN-name/` and link each item from the spec | The human signs off |
| 5. Make ads | `Verified` | Produce the creatives described in the spec's creative brief | Nothing |
| 6. Test | `Verified` → `Testing` | Record spend, purchases and revenue in the spec at each checkpoint and apply the exit rules | The human launches the ads |
| 7. Decide | `Testing` → `Killed` or `Scaling` | Fill in the spec's Result section and update `ideas/LOG.md` | Nothing |

### Stage 1 in detail

1. Search the US Ad Library at `facebook.com/ads/library` for active video ads promoting digital products. Your environment must allow that host.
2. Keep an ad only if it has run 30 or more days and the advertiser runs several creative variants.
3. Open the source's landing page and free flow, and read its public reviews on the App Store, Google Play and Trustpilot. Name the specific way our product would be clearly better, and record the reviews or screens that show the gap. Never enter personal data, sign up or pay in the source's funnel.
4. Apply the remaining filters from PLAN.md. Drop any idea whose ad promises an outcome the product itself cannot deliver.
5. Record the source's revenue and download estimates from Sensor Tower or AppMagic, viewed signed out, with the date. Prefer sources with real money behind them.
6. Add one row to `ideas/LOG.md` for every idea you looked at, including the ones that failed a filter.
7. Skip any idea already in the log.

### Stage 2 in detail

A spec is complete when another agent could build from it without asking a question and a reviewer could check the build against it. If you find yourself writing "to be decided" in a field, the spec is not ready for approval.

## Conventions

- **Idea IDs** are three digits, assigned in order: `001`, `002`.
- **File names** are `NNN-short-english-name`, lower case with hyphens: `specs/001-example-name.md`, `evidence/001-example-name/`.
- **One idea per spec**, and one spec per idea.
- **Commit whenever a Status changes**, with the idea ID in the commit message.
- **Where product code lives** is not yet decided. See Open decisions in PLAN.md and ask before stage 3.
