# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

A 50/50 A/B test of **A1a · Spotlight Curated Rail v1** for Wanderers and Casual Browsers (78% of the base). Treatment accounts see a rail of 3–5 titles hand-picked by StreamLine editors, first on home, refreshed weekly. Control accounts see today's home. Power Users are excluded from both arms. The test runs for 56 days after a 2-week logging pre-period. It ships only if search time falls by the target amount without hurting retention, watch time or 30-minute play completion in the treated segments.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | A hand-picked editorial rail of 3–5 titles, first on home, will cut the time Wanderers and Casual Browsers spend searching for something to watch, so more of them start and finish a title, stay in the app and come back. |
| Experiment design (A/B, etc.) | A/B test behind a feature flag, randomized by account, 50/50 split. Treatment: the Spotlight rail, tested as one package (placement, 3–5 cap, editor "why" lines, franchise rule, hide-finished, weekly refresh). Control: today's home and recommendations, same eligibility filter. Power Users excluded from both arms. 2-week pre-period to log per-account baselines, then 56 days (8 weekly refresh cycles). Sample: 7,550 accounts per arm, to be recomputed from the pre-period baseline (see Sample size). |
| Primary metric | Share of accounts whose search time (session open → first non-resume play) falls ≥ 25% vs. their own pre-period. Target: +2 pts, treatment vs. control. Accounts need ≥ 4 sessions in each period. Also reported: the continuous search time, analyzed with CUPED. |
| Guardrail metric | In the treated segments (Wanderers + Casual Browsers): 28-day churn not up > 0.5 pt, watch minutes per user not down > 2%, 30-minute play completion not down > 1 pt, home load p95 not up > 200 ms. Power User churn and LTV ($14.20) are protected by keeping Power Users out of general release, not by an in-test guardrail, because they never see the treatment. |
| Decision rule (ship / kill / pivot) | **Ship** to Wanderers + Casual Browsers in the quarterly drop if, at day 56: the primary metric is ≥ +2.0 pts with the 95% CI lower bound > 0; no guardrail breaches; the weeks 7–8 effect is ≥ 50% of the full-period effect; and editors published ≥ 8 eligible titles every week. **Pivot** (one redesign, then re-test) if the effect is positive but the CI includes 0, or the late-weeks effect fades. **Kill** if the CI upper bound is < +1 pt or any guardrail breaches. Power Users stay excluded at general release regardless of outcome. |

## Experiment details

### Variant vs. control

- **Treatment:** Home with the Spotlight rail as the first module (FR1–FR8 in `04-roadmap/prd-and-prototype.md`). The rail is tested as a package. A win validates the rail, not editorial curation on its own. Separating the two would need a third arm with an algorithm-filled rail in the same UI.
- **Control:** Today's home and recommendations, with no rail. Same eligibility (Wanderer or Casual Browser, not a Power User).
- **Held constant:** the watching experience, "next up," and genre, cast and other browsing. The rail does push existing home rows below the fold. That is part of the treatment, so plays from non-rail rows are tracked to catch cannibalization.

### Test build requirements

- **Hide the counter:** log "Found in M:SS from opening the app" but don't show it. On screen, it would change the playback experience and prime users to pick faster.
- **Remove the stand-in:** take the "Mark as finished" demo control out of the test build. Completion comes only from server-side watch history (≥ 90%).
- **Exclude resumes:** leave them out of search time in both arms, so rail cards tagged "Continue" don't count as instant finds.
- **Tag plays by source:** instrument rail impression → card tap → play with a source attribute. That fixes the funnel gap where Spotlight users can't be separated from non-users.

### Sample size and duration

| Control share of accounts meeting the 25% cut | Accounts per arm for +2 pts (80% power, α = .05) |
|---|---|
| 25% | ~7,350 |
| 30% | ~8,200 |
| 40% | ~9,400 |
| 50% | ~9,800 |

- **When 7,550 is enough:** it covers +2 pts only if the control share is ≤ ~26%. Regression to the mean could push the control share to 30–40%. In that case, raise the sample to ~9,500 per arm, or make the continuous search time the primary metric, which with CUPED needs fewer accounts.
- **Traffic needed:** ~15,100+ eligible accounts with pre-period data, enrolled within the window.
- **Analysis rules:** analyze every assigned account (intent-to-treat), not just Spotlight users. Fix each account's persona at the moment it's randomized. No interim significance calls.
- **Window:** 56 days covers 8 refresh cycles and a full 28-day churn window. It is shorter than the 90-day decision window in `03-analytics/hypothesis-and-metrics.md`. The Mo. 0→1 and Mo. 1→2 retention read stays at 90 days.

## Pressure test (Module 5 lab)

1. **One change, or a bundle?** A bundle. It's acceptable as one treatment if declared. Attribution breakers that were removed: the on-screen "Found in M:SS" counter and the "Mark as finished" stand-in. Rail placement is declared part of the treatment.
2. **Does the primary metric capture the moment of misery?** Partly. It measures time spent searching, but a fast pick abandoned at minute 6 still counts. 30-minute play completion is a hard guardrail to cover that gap.
3. **Primary metric vs. guardrail?** They're distinct. The original Power User guardrail can't move, because Power Users never see the rail. It is replaced with guardrails on the treated segments plus a release-scope rule for Power Users.
4. **Is the sample realistic?** It's borderline. 7,550 per arm works only if the control share is ≤ ~26%. Confirm it from the pre-period before launch.
5. **Is the decision rule holdable?** The original "general release if positive" wasn't. It's rewritten above with thresholds, confidence bounds and named outcomes.

## Open before launch

- Run the 2-week pre-period. Record the baseline control share and recompute the sample size.
- Fill in the readout owner and approver for the decision rule.
- Readout timing: 56 days after enrollment closes lands after Sprint 6. Move the readout to Sprint 8 or launch earlier.
- The investigation into why plays drop off between start and 30 minutes (content quality, autoplay/next-up, load issues) is separate from this test.

## Findings & decision _(after running it)_

Not run yet. Record results against the decision rule above after the day-56 readout.
