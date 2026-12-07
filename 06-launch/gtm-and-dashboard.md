# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Spotlight Curated Rail** gives subscribers a short list of titles hand-picked by StreamLine editors, so they spend the evening watching, not scrolling. The launch is a **56-day early-access beta (Tier M)** for Wanderers and Casual Browsers who browse in the evening and give up without watching. The beta uses **owned and in-product channels only**: the rail itself, a first-run explainer, and a weekly picks email that deep-links straight to the rail. Earned reach (shareable "This week's Spotlight" cards, Letterboxd/Reddit seeding, an in-product feedback loop) is **seeded and owned, not hoped for**. There is **no paid media**. If the beta clears its exit criteria, it graduates to a **Tier L, all-segment GA** at week 10. Positioning: *human curation at mainstream-catalog scale. Picked by people, with a reason, refreshed every Monday.*

## Success dashboard

All results are **treatment vs. an 80/20 holdout**, which is mandatory because the beta runs over the holidays, when everyone's viewing goes up.

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| **Median browse time before first play** (session open → first play ≥10 min), evening sessions *(primary)* | Pull pre-launch, per segment | **−25%** vs. holdout | Read at weeks 2, 5, 8 |
| Evening sessions with a real watch (% of 6–11pm sessions with ≥1 title played ≥10 min) | Pull pre-launch | **+8 pts** vs. holdout | Weekly, weeks 1–8 |
| Rail completion rate (films ≥70% watched; series → episode 2 started) | Catalog average (pull) | **≥ catalog avg + 10 pts** | Weekly, weeks 1–8 |
| Rail impression → play rate *(early warning)* | n/a (new surface) | **≥5% by week 2** | Weeks 1–2, then weekly |
| Mo. 0→1 retention, Wanderers + Casual Browsers *(north star)* | 63% (Full Library, Nov) | Close toward Spotlight cohorts' 74–79% | Day 30 and day 90 |
| **Guardrail:** Power User churn and LTV | LTV $14.20 | Churn flat; LTV **≥ $14.20** | Monthly through day 90 |
| **Guardrail:** total weekly watch minutes per user | Pull pre-launch | **Not below** holdout | Weekly |

---

## Plan details

### 1. Goal → audience

- **Goal:** engagement among people who already subscribe but don't get value from it. They browse and don't watch. The business case is **retention**, not acquisition.
- **Targetable cohort (behavioral):** Wanderer and Casual Browser subscribers with **≥6 months tenure** who opened the app **≥3 evenings/week (6–11pm local)** in the last 30 days, where **≥40% of those sessions ended with no title played ≥10 minutes**. Cohort size: **[N]**, split randomly **80/20 treatment/holdout**. Power Users are excluded (PRD FR8).
- **Mindset overlay (for messaging, not targeting):** the Discerning Viewer. Watching is a deliberate evening activity, and they have lost trust in the algorithm (UXR-04, UXR-10).
- *Thresholds are starting points. Calibrate them against baseline before launch, but commit to a number.*

### 2. Launch tier

| Phase | Tier | Reach | Spend |
|---|---|---|---|
| Beta, weeks 0–8 | **M** | Targeted cohort, owned + in-product | $0 paid media |
| GA, decision at week 10 | **L** | All segments and devices (Power Users last, behind the guardrail) | Set in the GA decision memo |

- **Why not L now:** a closed, targeted beta with one owned channel and no paid spend is a Tier M motion. Tier L is earned by the beta results.
- **Revenue logic:** a **[X]-pt reduction in churn** among treated users vs. holdout ≈ **$[Y]/yr** at GA scale, against curator cost of **$[Z]/yr**. Human curation has a marginal cost that algorithms don't, so GA needs a curator staffing model.
- **Differentiation claim:** true against Netflix and Disney+, not against MUBI or the Criterion Channel. Claim *"human curation at mainstream-catalog scale,"* not *"nobody has solved curation."*

### 3. Channels

| Channel | Type | Why it reaches this audience | Activity | Owner |
|---|---|---|---|---|
| **In-product rail + first-run explainer** | Owned | They're already in the app at 8pm, browsing | Rail pinned first on home; an explainer card on first view (how it's picked, refresh cadence, 👍/👎); a "New this week" badge on Mondays | PM + Design |
| **Weekly picks email** | Owned | Reaches existing subscribers outside the app, before the evening | 3 picks, each with the editor's "why." Deep-links to the rail **on the user's most-used device** (usually the TV). Sent at 4–6pm local. Has its own email holdout (A6). | Marketing |
| **Shareable picks + community seeding** | Earned (seeded) | This audience talks about what it watches on Letterboxd, Reddit, and in group chats, not in branded hashtags | A "This week's Spotlight" share card with editor bylines. Monitor and seed Letterboxd/Reddit. Target: **[N] organic mentions** by week 8. | Social/community manager |
| **Feedback loop** (replaces "user reviews") | Earned (collected) | App store reviews are low-volume and about the app as a whole. In-product feedback reaches beta users. | 👍/👎 per pick, plus a one-question pulse at week 5. Quotes gathered with consent for GA. | PM + Research |

- **Week 5 "tell your friends":** share **individual picks**, not access. Inviting non-subscribers is acquisition, and subscribers outside the cohort can't get access anyway.

### 4. Owners, enablement & gaps

| Activity | Owner | Due |
|---|---|---|
| Plan, post-launch metrics, GA decision memo | **PM** | Ongoing; memo by week 10 |
| Curation: weekly set of 8–10, "why" lines, editorial check | **Editorial lead [name]** | 2 sets banked by week −2 |
| Emails: week 0 (first picks), week 5 (pulse + share), week 8 (transition) | **Marketing / account team** | Drafts by week −2 |
| In-product placement, explainer, share card | **PM + Design** | Week −2 |
| Support FAQ + macros | **CX lead [name]** | Week −2 |
| Social / community monitoring | **Community manager [name]** | Week 0 onward |
| Instrumentation, holdout, dashboard | **Data/analytics [name]** | QA'd by week −2 |
| Review of the "hand-picked by editors" claim | **Legal / brand [name]** | Week −3 |

**Enablement: the answers, not just the topics**
- **Who picks:** a team of **[N] StreamLine editors** chooses every title. No algorithm picks or ranks them (FR3).
- **How the list is built:** each week editors publish **8–10 titles**. The rail shows **3–5** at a time, with at most one per franchise and nothing you've already finished. When you finish a pick, the next one takes its place.
- **Why a title is there:** every card carries the editor's **"why,"** a reason to watch (90 characters or fewer), not a plot summary.
- **Cadence:** a **new set every Monday**. If you've seen them all, the end card says so, and the gap is never filled by the algorithm.
- **When a pick misses:** *"Picks are made by people, so not every one will land. Tap 👎 and the editors will see it."* Present this as a strength, not a disclaimer.

**Budget:** $0 paid media. Budget is needed for curator hours ($[Z] for the beta), design time for the share card, and analytics time.

**End of beta:** treated users **keep the rail through day 90** (the M3 retention window) and GA. Taking it away at week 8 would remove the feature from the most engaged users and break the retention read.

**Timeline**

| Week | Milestone |
|---|---|
| −3 | Legal/brand claim review |
| −2 | Curators staffed, 2 sets banked; FAQ, emails, explainer, share card ready; instrumentation and holdout QA'd |
| 0 | Early access opens. Rail on for treatment; email #1 with the first 3 picks. |
| 2 | Early-warning read → go / adjust / pause |
| 5 | Email #2 (pulse + share a pick); mid-beta read |
| 8 | Email #3 (what happens next); final beta read |
| 10 | GA decision memo |
| 13 (day 90) | Retention read: Mo. 0→1 and guardrail |

### 5. Early-warning diagnostic

Read at weeks 2 and 5. The PM owns the action.

| Browse time ↓ | Watch time ↑ | What it means | Action |
|---|---|---|---|
| ✅ | ✅ | Working | Hold course |
| ✅ | ❌ | Viewers start picks, then abandon them: **the picks miss** | Check rail completion and 👎 rate; retune selection criteria at the next Monday set |
| ❌ | ✅ | The lift isn't coming from the rail (holidays, a big release) | If rail share of starts is below **15%**, test placement and visibility |
| ❌ | ❌ | The rail isn't seen or isn't trusted | If impression→play is below **5%** at week 2, fix placement and explainer; if still below at week 5, **pause** |

**Stop rule:** if Power User churn rises or their LTV drops below $14.20, or any Power User/holdout session sees the rail, turn the flag off (PRD safety triggers).

### Open items before sign-off

- Fill in the bracketed values: cohort size, curator headcount and cost, churn-to-revenue estimate, named owners.
- Pull baselines for browse time, evening watch sessions, and completion.
- The M1 Value Proposition still targets the "heavy playlist curator cohort." Update it to Wanderers + Casual Browsers before the final deck (carried over from M3).
