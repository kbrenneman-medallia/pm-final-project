# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Initiative: **StreamLine Spotlight**. Primary metric (M3): **median browse time before first play** (target −25%). Guardrail: **Power User churn flat, LTV ≥ $14.20**. Team: 10 people, two-week sprints, quarterly release (6 sprints per cycle)._

_Backlog note: the Lab 1 guide's A1–A10 table was not available in this repo, so these 10 items are my own backlog, built from the M2 research and bug evidence (UXR-01 to UXR-12, BUG-1042 to BUG-1121). A big bet is split into a v1 row (A1a) and a full rollout row (A1)._

### Scoring

Quadrant rule: Value 4–5 = high; Effort 1–2 = low. Quick Win = high value, low effort · Major Project = high value, high effort · Fill-In = low value, low effort · Time Sinker = low value, high effort.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1a | Spotlight v1: "Two picks tonight" editorial row on home (Wanderers + Casual Browsers, behind a flag) | 5 | 3 | Major Project | 70 Core | Now | Directly replaces the "warehouse" scroll with the two hand-picked films that won UXR-04's trust; targets the 78% segment and leaves the Power User home screen unchanged (guardrail). |
| A1 | Spotlight full rollout: personalized picks per taste cluster, all segments, all devices, weekly refresh | 5 | 5 | Major Project | 70 Core | Next | Scales A1a only after browse time drops in test; adding Power Users last protects the guardrail. |
| A2 | Fix "Because you watched" franchise repetition: cap same-franchise titles per row (BUG-1091) | 4 | 2 | Quick Win | 70 Core | Now | Stops one viewing from becoming a fixed preference (UXR-02, BUG-1091), so the first row is worth choosing from and browse time falls. |
| A3 | "More like this / not this franchise" feedback on picks | 4 | 2 | Quick Win | 70 Core | Next | Lets viewers correct the engine themselves (future-state Stage 2), which feeds A1 personalization. |
| A4 | Mood & occasion browse rows ("quiet Sunday", "book club pick") | 4 | 3 | Major Project | 70 Core | Next | Gives Casual Browsers a way in without a title in mind (UXR-09, UXR-12), cutting time spent scrolling. |
| A5 | Descriptive / natural-language search (BUG-1080) | 4 | 5 | Major Project | 70 Core | Later | Fixes the fallback when picks miss ("slow quiet French drama" returns an action film, UXR-07), but it is a large search rebuild; A1–A4 reduce browsing first. |
| A6 | My List cross-device sync (BUG-1058, 340+ tickets) | 4 | 3 | Major Project | 70 Core | Later | Keeps a chosen pick from vanishing between phone and TV (UXR-06); a platform-team fix that protects completion more than browse time. |
| A7 | Autoplay trailer off switch and volume respect (UXR-05) | 3 | 1 | Fill-In | 70 Core | Later | Reduces sensory overload on home but doesn't shorten the search; a distraction this quarter. |
| A8 | "Two picks this week" email / push digest | 4 | 2 | Quick Win | 20 Adjacent | Later | Competes on the exact channel that pulled UXR-04 away, but only once in-app picks are proven worth sending. |
| A9 | Friend-to-friend pick sharing (social recommendations) | 3 | 4 | Time Sinker | 10 Explore | Cut | Friends are trusted over the algorithm (UXR-10, one session), but StreamLine has no social graph; high effort for unproven value. |
| A10 | AI "evening concierge": ask in plain language, get two picks with reasons | 4 | 5 | Major Project | 10 Explore | Later | An unproven bet on conversational choosing; could cut browse time to near zero if trust holds, but depends on A5 search and A1 data. |

### Now

_This cycle (one quarterly release, Sprints 1–6). One major project v1 plus one quick win that moves browse time._

- **A1a · Spotlight v1, "Two picks tonight" (Major Project, 70 Core).** **Ships:** an editor-curated home row with two titles and a one-line "why this, why you" note for Wanderers and Casual Browsers, behind a feature flag, with a holdout control and Power Users excluded. **Done when:** live to the test cohort by the end of Sprint 4, and the Sprint 6 readout shows median browse time vs. control with the Power User churn/LTV guardrail checked; general release in the quarterly drop if the result is positive.
- **A2 · Fix "Because you watched" repetition (Quick Win, 70 Core).** **Ships:** a franchise cap (no more than one title from the same franchise per row) plus a variety rule, closing BUG-1091. **Done when:** live to all users by the end of Sprint 2, with the share of same-franchise titles in the row down and no drop in browse-to-play conversion.

### Next

_The next one to two cycles. One line of scope each._

- **A1 · Spotlight full rollout (Major Project):** personalized picks by taste cluster, weekly refresh, all devices; Power Users added last, behind the guardrail.
- **A4 · Mood & occasion rows (Major Project):** 5–8 editor-defined mood rows on home, tagged from the existing metadata.
- **A3 · "More like this / not this franchise" (Quick Win, scoping started):** a two-button control on Spotlight and recommendation cards that feeds the ranking.

### Later

_10% explore bets plus the rest of the backlog. Each is an outcome and where the request came from._

- **A10 · AI evening concierge (10 Explore):** viewers describe their mood in plain language and get two reasoned picks. _Source: the future-state journey's "guide, not just a player" vision; the UXR-02 wish for a human-style curator._
- **A8 · Weekly "two picks" email / push (20 Adjacent):** StreamLine, not a competitor, delivers the weekly pick. _Source: UXR-04 lapsed subscriber, who left for a competitor's weekly email._
- **A5 · Descriptive search:** a search for a mood or description returns relevant titles. _Source: BUG-1080 and UXR-07 ("slow quiet French drama")._
- **A6 · My List cross-device sync:** a title saved on the phone is waiting on the TV. _Source: BUG-1058 (340+ support tickets this quarter), UXR-06, UXR-11._
- **A7 · Autoplay trailer control (Fill-In):** home no longer blasts trailers at full volume. _Source: UXR-05._

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A9 | Friend-to-friend pick sharing | Time Sinker: needs a social graph StreamLine doesn't have (Effort 4), and the evidence is a single session (UXR-10). Spotlight's editorial picks test the same need, a trusted human source, much more cheaply. Revisit only if A1 shows trust in human picks. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0** (2 of 2 items are 70 Core: A1a, A2). This is deliberate. Both slots go to the core discovery problem behind the primary metric, and no 10% explore bet scores Value 4–5 at low enough effort to take the second slot this cycle. The 20 Adjacent (A8) and 10 Explore (A10) bets are kept in Later. Across the whole scored backlog the mix is 73 / 9 / 18 (8 Core, 1 Adjacent, 2 Explore of 11 rows).

_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
