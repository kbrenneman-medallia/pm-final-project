# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Initiative: **StreamLine Spotlight**. Primary metric (M3): **median browse time before first play** (target −25%). Guardrail: **Power User churn flat, LTV ≥ $14.20**. Team: 10 people, two-week sprints, quarterly release (6 sprints per cycle)._

_Backlog: the Lab 1 StreamLine A1–A10 table. The big bet A1 is split into a v1 row (A1a, Now) and a full rollout row (A1, Next)._

### Scoring

Quadrant rule: Value 4–5 = high; Effort 1–2 = low. Quick Win = high value, low effort · Major Project = high value, high effort · Fill-In = low value, low effort · Time Sinker = low value, high effort.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1a | Spotlight Curated Rail v1: hand-picked home rail for Wanderers + Casual Browsers, behind a flag | 5 | 3 | Major Project | 70 Core | Now | Replaces the "warehouse" scroll with a short, hand-picked list, the kind of curation that won UXR-04's trust; Power Users keep their current home (guardrail). |
| A1 | Spotlight Curated Rail, full rollout: all segments and devices, weekly editorial refresh | 5 | 4 | Major Project | 70 Core | Next | Scales the rail only after A1a shows browse time falling; Power Users join last, behind the guardrail. |
| A2 | "Why You'll Love This" label | 4 | 2 | Quick Win | 70 Core | Now | A one-line reason a title fits cuts decision paralysis (UXR-01, UXR-12) and rebuilds trust in an engine that feels built to keep people scrolling (UXR-10). |
| A3 | Hidden Gem Badge | 3 | 1 | Fill-In | 70 Core | Later | Answers "no hidden gems" (UXR-02) cheaply, but a badge adds signal without shortening the search; a distraction this quarter. |
| A4 | Mood-Based Entry Point | 4 | 3 | Major Project | 70 Core | Later | Strong fit for Casual Browsers ("quiet Sunday", UXR-09), but it filters the Spotlight rail, so it needs A1's full rail first; the team can't run two major projects at once. |
| A5 | Personalized Spotlight Queue | 4 | 5 | Major Project | 10 Explore | Later | An unproven AI bet: the current engine doesn't learn (BUG-1091), so prove human curation (A1) before automating it per taste profile. |
| A6 | Spotlight Digest Email | 4 | 2 | Quick Win | 20 Adjacent | Next | Meets viewers where the competitor's "two hand-picked films a week" pulled UXR-04 away; they open the app with a pick already chosen. Sends A1's picks, so it follows A1a. |
| A7 | Curator Profiles | 3 | 3 | Time Sinker | 10 Explore | Cut | Following curators adds another surface to browse before we know the curated rail earns trust. |
| A8 | Watch Party (Spotlight) | 2 | 5 | Time Sinker | 20 Adjacent | Cut | A sales request for group viewing; does nothing for a solo viewer's time to choose, and sync plus chat is very costly. |
| A9 | Advanced Filter Engine | 3 | 2 | Fill-In | 70 Core | Later | More knobs mostly help Power Users who already know what they want; for Wanderers, more choice is the problem (UXR-12). |
| A10 | Offline Download | 2 | 4 | Time Sinker | 20 Adjacent | Cut | A sales request unrelated to choosing what to watch; DRM and licensing work for no browse-time gain. |

### Now

_This cycle (one quarterly release, Sprints 1–6). One major project v1 plus one quick win that moves browse time._

- **A1a · Spotlight Curated Rail v1 (Major Project, 70 Core).** **Ships:** a hand-picked editorial rail at the top of home with 3–5 titles, refreshed weekly, for Wanderers and Casual Browsers behind a feature flag, with a holdout control; Power Users excluded. **Done when:** live to the test cohort by the end of Sprint 4, and the Sprint 6 readout shows median browse time vs. control with the Power User churn/LTV guardrail checked; general release in the quarterly drop if positive.
- **A2 · "Why You'll Love This" label (Quick Win, 70 Core).** **Ships:** a one-line AI reason ("Because you liked quiet character dramas") on hover on web and on focus on TV/mobile, for Spotlight rail and recommendation titles, with editor review of the reason templates. **Done when:** live to all users by the end of Sprint 2, with browse-to-play conversion up on labeled titles and no drop in 30-minute completion.

### Next

_The next one to two cycles. One line of scope each._

- **A1 · Spotlight Curated Rail, full rollout (Major Project):** all segments and devices with a weekly editorial refresh; Power Users added last, behind the guardrail.
- **A6 · Spotlight Digest Email (Quick Win, scoping started):** a weekly email with 3 personalized picks from the rail, deep-linking straight to play.

### Later

_10% explore bets plus the rest of the backlog. Each is an outcome and where the request came from._

- **A5 · Personalized Spotlight Queue (10 Explore):** each viewer gets a "Your Spotlight" list tuned to their taste profile. _Source: M3 Cohort data._
- **A4 · Mood-Based Entry Point:** viewers pick a mood at login and see a rail that fits it. _Source: M2 UXR (UXR-09, "quiet Sunday")._
- **A3 · Hidden Gem Badge (Fill-In):** high-quality, little-watched titles get noticed. _Source: M3 Data._
- **A9 · Advanced Filter Engine (Fill-In):** viewers who know what they want narrow by decade, language, or runtime. _Source: Engineering._

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A7 | Curator Profiles | Time Sinker (Value 3, Effort 3): adds another place to browse before A1 proves viewers trust editorial picks. Revisit if A1a's rail beats control. |
| A8 | Watch Party (Spotlight) | Time Sinker (Value 2, Effort 5): a sales request with no link to browse time or to the solo, deliberate-evening persona; real-time sync and chat would use most of a cycle. |
| A10 | Offline Download | Time Sinker (Value 2, Effort 4): a sales request that doesn't help anyone choose; DRM and licensing cost with no metric gain. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0** (2 of 2 items are 70 Core: A1a, A2). This is deliberate. Both slots go to the core discovery problem behind the primary metric. The only 10% bet with Value 4+ (A5) is Effort 5, too big for the second slot. The 20 Adjacent quick win (A6) comes next, once the rail has picks to send. Across the whole scored backlog the mix is 55 / 27 / 18 (6 Core, 3 Adjacent, 2 Explore of 11 rows).

_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
