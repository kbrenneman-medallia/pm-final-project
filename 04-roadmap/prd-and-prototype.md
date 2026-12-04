# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **A1a · Spotlight Curated Rail v1.** A rail of 3–5 titles hand-picked by StreamLine editors, first on home and above the fold, each with the editor's one-line reason to watch. It is for Wanderers and Casual Browsers (78% of the base), and it serves both the Discerning Viewer, who lost trust in the algorithm (UXR-04), and the Overwhelmed Browser, who scrolls for 20 minutes and gives up (UXR-01). Primary metric: median browse time before first play, −25% vs. control. Guardrail: Power User churn flat, LTV ≥ $14.20.
- **My finalized Must-Haves (after overriding the AI):**
  1. The rail is first on home, above the fold, with no scrolling needed.
  2. A hard cap of 3–5 titles, with no "see more."
  3. Editors choose every title, the rail is labeled "Hand-picked by StreamLine editors," and every card shows the editor's "why." *(I merged the AI's separate "editor-only" and "label" Musts, and after testing the prototype I promoted the "why" from Should to Must.)*
  4. No more than one title per franchise (BUG-1091).
  5. Titles the viewer has already finished are hidden. *(The AI had this as a Should; I promoted it. If a 3–5 title rail shows things I've already watched, it saves no time.)*
  6. The rail stays fresh: a finished pick is replaced by the editors' next pick, and a new set is published on a regular schedule. *(The AI had a weekly refresh as a Should; I promoted it and added replace-on-finish.)*
- **What I demoted from Must → Should/Won't, and why:**
  - **Play in one tap from the card → Should.** Viewers can still reach Play through the detail page, so the primary outcome doesn't depend on it.
  - **Feature flag, control group, and browse-time tracking → a launch requirement, not a user-facing Must.** They don't address the moment of misery, but we can't read the −25% target or check the guardrail without them.
  - **Ordering picks per viewer (A5a) and AI-written "Why You'll Love This" reasons (A2) → Won't (now).** Human curation has to prove itself first, and an AI reason that gets a title wrong would damage the trust this persona already lost (UXR-10).
- **One thing my PRD makes explicit that a vague brief would have missed:** What happens when the editors' set runs out. If fewer than 3 unwatched picks remain, the rail shows an end card ("You've seen this week's picks. New ones arrive Monday.") and **never fills the gap with algorithm titles**. A vague brief would let engineering pad the rail, quietly rebuilding the "warehouse" (UXR-04) the feature exists to replace.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** Clicking through the prototype showed that the editor's **why** is what makes a pick trustworthy, not a nice-to-have on the detail screen. I made it a Must and put it on every rail card (FR3: human-written, 90 characters or fewer; a title without one is ineligible). The first "why" lines then read like plot summaries, so the PRD now defines the "why" as a **reason to watch, not a synopsis**, moves the plot to a separate synopsis on the detail screen, and adds a pre-publish editorial check: *Does it give a reason to watch? Does it avoid retelling the plot?*
- **My shareable prototype URL:** [`04-roadmap/prototype.html`](https://github.com/kbrenneman-medallia/pm-final-project/blob/main/04-roadmap/prototype.html), a single self-contained HTML file. Download it and open it in any browser; no install or login needed.
