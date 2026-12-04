# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Initiative: **StreamLine Spotlight**. Primary metric (M3): **median browse time before first play** (target −25%). Guardrail: **Power User churn flat, LTV ≥ $14.20**. Team: 10 people, two-week sprints, quarterly release (6 sprints per cycle)._

_Backlog: the Lab 1 StreamLine A1–A10 table. Two big bets are split: A1 into a v1 row (A1a, Now) and a full rollout (A1, Next); A5 into a ranking-only v1 (A5a, Next) and the full AI queue (A5, Later)._

### Scoring

Quadrant rule: Value 4–5 = high; Effort 1–2 = low. Quick Win = high value, low effort · Major Project = high value, high effort · Fill-In = low value, low effort · Time Sinker = low value, high effort.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A1a | Spotlight Curated Rail v1: hand-picked home rail for Wanderers + Casual Browsers, behind a flag | 5 | 3 | Major Project | 70 Core | Now | Replaces the "warehouse" scroll with a short, hand-picked list, the kind of curation that won UXR-04's trust; Power Users keep their current home (guardrail). |
| A1 | Spotlight Curated Rail, full rollout: all segments and devices, weekly editorial refresh | 5 | 4 | Major Project | 70 Core | Next | Scales the rail only after A1a shows browse time falling; Power Users join last, behind the guardrail. |
| A2 | "Why You'll Love This" label | 4 | 2 | Quick Win | 70 Core | Next | A one-line reason a title fits cuts decision paralysis (UXR-01, UXR-12), but a generic AI reason risks the very trust this persona lost (UXR-10), and there's no hover on TV; scope it carefully after A1a proves the rail. |
| A3 | Hidden Gem Badge | 3 | 1 | Fill-In | 70 Core | Later | Answers "no hidden gems" (UXR-02) cheaply, but a badge adds signal without shortening the search; a distraction this quarter. |
| A4 | Mood-Based Entry Point | 4 | 3 | Major Project | 70 Core | Later | Strong fit for Casual Browsers ("quiet Sunday", UXR-09), but it filters the Spotlight rail, so it needs the full rail (A1) and per-viewer ranking (A5a) first; Next already holds two sequenced major projects. |
| A5a | Personalized Spotlight Queue v1: rank the editors' rail and email picks per viewer | 5 | 3 | Major Project | 70 Core | Next | Narrows an already short, curated list to the 2–3 titles that fit each viewer, cutting browse time further; humans still choose the titles, so it avoids the distrust of the algorithm (UXR-02, UXR-10). Ranks on A1a/A6 play and click data. |
| A5 | Personalized Spotlight Queue, full: AI-generated "Your Spotlight" list per taste profile | 4 | 5 | Major Project | 10 Explore | Later | The engine still doesn't learn (BUG-1091), and viewers distrust algorithmic picks (UXR-10); prove per-viewer ranking (A5a) before letting AI choose the titles. |
| A6 | Spotlight Digest Email | 4 | 2 | Quick Win | 20 Adjacent | Now | Copies the exact workaround that pulled UXR-04 away (a competitor's "two hand-picked films a week"), so viewers open the app with a pick already chosen; low effort because it reuses A1a's editorial picks. |
| A7 | Curator Profiles | 3 | 3 | Time Sinker | 10 Explore | Cut | Following curators adds another surface to browse before we know the curated rail earns trust. |
| A8 | Watch Party (Spotlight) | 2 | 5 | Time Sinker | 20 Adjacent | Cut | A sales request for group viewing; does nothing for a solo viewer's time to choose, and sync plus chat is very costly. |
| A9 | Advanced Filter Engine | 3 | 2 | Fill-In | 70 Core | Later | More knobs mostly help Power Users who already know what they want; for Wanderers, more choice is the problem (UXR-12). |
| A10 | Offline Download | 2 | 4 | Time Sinker | 20 Adjacent | Cut | A sales request unrelated to choosing what to watch; DRM and licensing work for no browse-time gain. |

### Now

_This cycle (one quarterly release, Sprints 1–6). One major project v1 plus one quick win that moves browse time._

- **A1a · Spotlight Curated Rail v1 (Major Project, 70 Core).** **Ships:** a hand-picked editorial rail at the top of home with 3–5 titles, refreshed weekly, for Wanderers and Casual Browsers behind a feature flag, with a holdout control; Power Users excluded. **Done when:** live to the test cohort by the end of Sprint 4, and the Sprint 6 readout shows median browse time vs. control with the Power User churn/LTV guardrail checked; general release in the quarterly drop if positive.
- **A6 · Spotlight Digest Email (Quick Win, 20 Adjacent).** **Ships:** a weekly email with 3 picks taken from the A1a editorial rail, each with a one-line editor note and a deep link straight to play, sent to Wanderers and Casual Browsers in the test cohort, with its own email holdout group so its effect can be separated from the rail's; Power Users excluded. **Done when:** the first send goes out by the end of Sprint 4, alongside the rail launch, and the Sprint 6 readout shows browse time for sessions that start from the email vs. the holdout, plus open-to-play rate and an early Mo. 1 retention signal.

### Next

_The next one to two cycles. One line of scope each._

- **A1 · Spotlight Curated Rail, full rollout (Major Project, first):** all segments and devices with a weekly editorial refresh; Power Users added last, behind the guardrail.
- **A5a · Personalized Spotlight Queue v1 (Major Project, after A1):** reorder the editor-picked rail and digest titles for each viewer using A1a/A6 plays, clicks, and completions; no AI-chosen titles.
- **A2 · "Why You'll Love This" label (Quick Win, scoping started):** start with editor-written reasons on Spotlight rail titles, shown on focus on TV and on hover on web, in its own test group; switch to AI-written reasons only after a quality check.

### Later

_10% explore bets plus the rest of the backlog. Each is an outcome and where the request came from._

- **A5 · Personalized Spotlight Queue, full (10 Explore):** each viewer gets an AI-generated "Your Spotlight" list tuned to their taste profile, built on A5a's proven ranking. _Source: M3 Cohort data._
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

**Now: 50 / 50 / 0** (A1a is 70 Core; A6 is 20 Adjacent). The core slot is the rail itself; the second slot takes the rail's picks to the inbox, the channel where the competitor won this persona. The only 10% bet with Value 4+ (A5) is Effort 5, too big for the second slot. Across the whole scored backlog the mix is 58 / 25 / 17 (7 Core, 3 Adjacent, 2 Explore of 12 rows).

_____

## PRD snippets

**Spotlight Curated Rail v1 (A1a)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The big picture

**Vision:** Open StreamLine and see a few titles a person chose for tonight, so choosing takes seconds instead of a 20-minute scroll.

**Press release**

> *StreamLine brings back the curator.* Starting this quarter, Wanderers and Casual Browsers who open StreamLine see Spotlight first: three to five films and series hand-picked by StreamLine's editors, each with a one-line note on *why* it's worth your evening, with at most one from any franchise and nothing the viewer has already finished. Viewers told us the catalog "became a warehouse" (UXR-04), that one action film turns into three sequels (UXR-02, BUG-1091), and that they scroll for twenty minutes and close the app with nothing watched (UXR-01). Spotlight replaces that scroll with a short list a person stands behind, and says why.
>
> Spotlight stays fresh without growing. When a viewer finishes a pick, the editors' next pick takes its place, and a new set arrives every week. There is no "see more" and no endless row, just a few good choices and a reason to trust them. For the discerning viewer who left for a competitor's "two hand-picked films a week," Spotlight brings that ritual back inside StreamLine.

**Personas served**
- **The Discerning Viewer** (M2 primary: UXR-04, UXR-02, UXR-10). Watching is a deliberate evening activity; they have lost trust in the algorithm and want a credible human pick. In v1 this means Discerning Viewers within the Wanderer and Casual segments, because Power Users are left out of the test to protect the guardrail.
- **The Overwhelmed Browser**: Wanderers and Casual Browsers, 78% of the base (M2 secondary: UXR-01, UXR-12, UXR-09). They open the app with no title in mind and give up after scrolling.

**Success metrics**
- **Primary:** median browse time before first play (session open → play) falls **25%** vs. the holdout control, for the Wanderer and Casual Browser test cohort.
- **Guardrail:** Power User churn stays **flat** and their LTV stays **≥ $14.20** (Power Users never see the rail in v1).

### 2. The details

**User stories**

1. *As an* Overwhelmed Browser who opens StreamLine with no title in mind, *I want* a few picks waiting at the top of home *so that* I can start something without scrolling.
   - **Acceptance:** On home load the rail and all its cards are visible without scrolling. It shows 3–5 titles. Selecting a card and pressing Play logs a first-play event with time since session open.
2. *As a* Discerning Viewer who stopped trusting the algorithm, *I want* to see that a person chose these picks, why they chose each one, and that they aren't sequels of each other *so that* I can trust them the way I trusted the competitor's weekly email.
   - **Acceptance:** The rail header always reads "Hand-picked by StreamLine editors." Every card shows the editor's "why" line on the rail itself, without opening the title. Every title has an editor ID. No two titles in the rail share a franchise, including after a replacement.
3. *As a* viewer who finished one of this week's picks, *I want* the rail to replace it with a fresh editor pick *so that* Spotlight never fills up with things I've already seen.
   - **Acceptance:** A finished title is gone on the next home load. The next unwatched, franchise-compatible title from the editors' set fills its slot, and a notice names the new pick. A title the viewer started but didn't finish stays, marked "Continue."

**Screens to build**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Home with the Spotlight rail** | App bar (StreamLine wordmark, theme toggle) · Spotlight header "Spotlight · Hand-picked by StreamLine editors" + "This week's picks" · 3–5 pick cards (poster tile, title, year · genre, **editor's "why" line** of 90 characters or fewer; "Continue" tag if started) · "New pick added" notice when a slot is replaced · "You've seen this week's picks" end card when fewer than 3 unwatched remain · regular home rows below the fold, unchanged |
| 2 | **Feature core: Pick detail** | Back to home · poster tile · title, year, runtime, genre · "Hand-picked by StreamLine editors" badge · one-line synopsis (what it's about) · editor's "why" in full, marked "Why we picked it" (why it's worth watching) · primary **Play** button |
| 3 | **Success / confirmation: Now playing** | "Now playing" title · playback placeholder with progress bar · "Found in M:SS from opening the app" (the primary metric, made visible) · **Mark as finished** (demo stand-in for completion) · **Back to home** |

**Functional requirements** (from the Must Haves)

1. **FR1 · Placement.** The Spotlight rail is the first module on home. Its header and every card are fully visible without scrolling at a 1280×720 TV viewport and a 390×844 mobile viewport.
2. **FR2 · Hard cap.** The rail shows at least 3 and at most 5 titles whenever the editors' set has 3 or more eligible titles. There is no "see more," expand, or horizontal infinite scroll.
3. **FR3 · Editor-only, labeled, explained.** 100% of rail titles come from the published editor set and carry an editor ID; 0% come from the recommendation engine. The "Hand-picked by StreamLine editors" label renders every time the rail does. 100% of rail cards show a human-written "why" line of 90 characters or fewer on the card itself; a title without one is ineligible. The "why" is the editor's **reason, not a synopsis**: it says what makes the title worth an evening, or when and for whom it works (e.g., "Proof a thriller doesn't need explosions: all the tension lives in the silences," not "A crew attempts a heist inside a train car"). The plot goes in the synopsis on the detail screen.
4. **FR4 · Franchise rule.** At any moment the rail holds at most 1 title per franchise ID, including after a replacement.
5. **FR5 · Hide finished.** Any title the viewer has finished (≥ 90% watched, from server-side watch history, not device-local) is never rendered in the rail.
6. **FR6 · Replace on finish.** When a rail title is finished, the next home load fills its slot with the next eligible title in the editors' set order (unfinished, not already shown, franchise-compatible).
7. **FR7 · Scheduled refresh.** Editors publish a new set on a regular schedule (default weekly, 8–10 titles). On publish, the rail rebuilds from the new set, still applying FR4 and FR5.
8. **FR8 · Launch gate.** The rail renders only for Wanderer and Casual Browser accounts in the treatment flag; Power Users and the holdout never see it. Session-open and first-play timestamps are logged for both arms.

**Smart behaviors**

| Situation (If…) | Outcome (Then…) |
|---|---|
| A viewer finishes a rail pick | On the next home load it is removed, the next eligible editor pick fills the slot, and a notice says "New pick from the editors: [title]" |
| The next pick in the set shares a franchise with a title already in the rail | Skip it and take the next eligible title; the skipped title stays in the set for later |
| A viewer starts a pick but doesn't finish it | It stays in its slot with a "Continue" tag and is not replaced |
| Fewer than 3 eligible titles remain in the set | Show the remaining 1–2 plus an end card: "You've seen this week's picks. New ones arrive Monday." Never backfill from the algorithm. |
| The editors publish a new weekly set | The rail rebuilds from the new set (unfinished titles only, franchise rule applied) on the next home load |
| A title in the set loses its license mid-week | Remove it at render and fill the slot as if it were finished |
| The account is a Power User or in the holdout | No rail; home is unchanged |
| An editor pick has no "why" line, runs over 90 characters, or only restates the plot (fails editorial review) | The title is ineligible until an editor fixes it; never truncate it mid-thought or auto-generate a replacement |
| The viewer presses Play on a rail pick | Log first play with time since session open, the primary metric |

**Technical constraints (what not to build)**
- **No external APIs.** The editors' sets, catalog data, and watch history are local mock data in the prototype file.
- **No login.** The viewer's segment (Wanderer, Casual Browser, Power User) is switched with an on-screen demo control.
- **In-memory state only** (`useState` if built in React; one plain state object in the single-file HTML). No localStorage, backend, database, or analytics SDK.
- No video playback, recommendation model, AI-written text, or image hosting. Posters are CSS tiles.

### 3. The logistics

**Features out** (Won't Have, now)
- Ordering picks per viewer → **A5a**, Next.
- AI-written "Why You'll Love This" reasons → **A2**, Next; the trust risk must be tested first.
- Spotlight Digest Email → **A6**, a separate Now item that reuses this rail's set.
- Autoplay trailers on the rail (sensory overload, UXR-05).
- "More like this / not for me" feedback, ratings, and Curator Profiles (A7, cut).
- Save to My List from the rail, blocked by the sync bug BUG-1058.
- Power Users in the test (guardrail).

**Edge cases**
- **Set runs out.** The viewer finishes every pick before the next publish → show the end card; never pad with algorithm titles (that would rebuild the warehouse).
- **Franchise collision.** Every remaining eligible title collides with the rail → show fewer cards plus the end card rather than break FR4.
- **Cross-device history gap.** A title was finished on TV but the phone doesn't know yet (BUG-1058/1061 pattern) → eligibility uses server-side watch history only, never device-local state.
- **Poster fails to load** → show a solid text tile with the title; the card stays selectable.
- **Mature content on a kids or restricted profile** → titles above the profile's maturity rating are ineligible, even if editors picked them.
- **Safety / hallucination guard.** The rail can only render titles that exist in the published editor set *and* the live catalog with an editor ID. Any title without one is blocked, logged, and never shown. Every "why" line is human-written and reviewed; v1 generates no text, so no AI reason can misdescribe a title.

**Decision log**
1. **Hard cap at 5, no "see more," even though editors pick 8–10.** The extra titles are a hidden queue that keeps the rail fresh, not a longer row. Showing them would recreate the warehouse that drove UXR-04 away.
2. **Editors only; no per-viewer ordering or AI in v1.** The "why" is written by editors and is about the title, not the viewer. Personalization (A5a) and AI-written, taste-based reasons (A2) wait until this rail proves human curation lowers browse time. That keeps v1 inside one major-project slot and keeps the trust signal clean for the Discerning Viewer.

**Evals**
1. **Time-on-task:** in prototype usability sessions, median time from home load to Play on a Spotlight pick is **≤ 30 seconds**, against the 20-minute scroll in UXR-01, and at least 4 of 5 participants name the editor's "why" as a reason for their choice. Before each weekly publish, 100% of "why" lines pass a two-question editorial check: *Does it give a reason to watch?* and *Does it avoid retelling the plot?* In production, median browse time before first play falls **25%** vs. control.
2. **Rule accuracy:** across 1,000 simulated home renders with random watch histories, **100%** show zero finished titles, at most 1 title per franchise, 3–5 titles (or the end card), and only titles with an editor ID and a "why" line of 90 characters or fewer.
3. **Safety triggers:** **0** Power User or holdout sessions see the rail, and **0** titles from outside the editor set render. Any occurrence pages the team and turns the flag off. If Power User churn rises or their LTV drops below $14.20, rollout stops.

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html), a single-file clickable prototype. It shows the full A1a flow: open home, pick from 3–5 hand-picked titles with no scroll, each card showing the editor's one-line "why", press Play, see the browse time, then mark the title finished to watch the rail replace it (finished titles hidden, one title per franchise, Power Users see no rail).
