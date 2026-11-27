By Weng (Weng Fei Fung)

<a target="_blank" href="https://github.com/Siphon880gh" rel="nofollow"><img src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" alt="Github" data-canonical-src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" style="max-width:8.5ch;"></a>
<a target="_blank" href="https://www.linkedin.com/in/weng-fung/" rel="nofollow"><img src="https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin&labelColor=blue" alt="Linked-In" data-canonical-src="https://img.shields.io/badge/LinkedIn-blue?style=flat&amp;logo=linkedin&amp;labelColor=blue" style="max-width:10ch;"></a>
<a target="_blank" href="https://www.youtube.com/@WengTeachesCode/" rel="nofollow"><img src="https://img.shields.io/badge/Youtube-red?style=flat&logo=youtube&labelColor=red" alt="Youtube" data-canonical-src="https://img.shields.io/badge/Youtube-red?style=flat&amp;logo=youtube&amp;labelColor=red" style="max-width:10ch;"></a>

# Learning Retention Skill

An agent skill that turns any lesson-based learning app (a curriculum, a course trainer, a coding coach, a vocabulary list) into one you keep coming back to. It adds a daily pace, streaks with freezes, milestones, spaced review, reminders, a completion diary and half-credit reviews, built into the app's own stack and storage instead of bolted on.

![Welcome popover with today's pace, streak, next milestone and the show-on-load switch](screenshots/01-welcome-popover-accent.png)
**Welcome popover** in Accent, a pronunciation word list: today's pace, the streak, the next milestone and a Continue button.

## Why

Most learning apps track *what* you finished, but nothing pulls you back tomorrow. This skill adds the small habit loop that does: a clear goal for today, visible progress on every page, a streak worth protecting, and an honest forecast of when you'll finish. It never counts opening or scrolling a page as learning; you press Complete.

## What it adds

| Feature | What the learner sees |
|---|---|
| **Complete on every item** | A real Complete (or Mark practiced, Mark as finished) button on every lesson, guide, problem or word line, in every section, not just one list. |
| **Reviewed, half credit** | On a later day a done item reads **Mark reviewed**. Reviewing counts as half a lesson, at most once per item per day, so totals read like `1.5 lessons today, with 1 review at half credit`. |
| **Daily pace** | A goal you set (lessons and quizzes per day), with a gentle behind-pace note and a finish-date forecast from your recent pace. |
| **Streak with freezes** | Consecutive active days. Freezes cover a missed day so one off day doesn't wipe the streak. |
| **Badges or milestones** | Light badges, XP and level, or a quiet milestone list for series-style courses. Milestones count first completions only. |
| **Spaced review** | Missed quiz questions come back 1, 3 and 7 days after a miss. |
| **Reminders** | An opt-in daily browser notification at a time you choose, with an in-app fallback. Off until you turn it on. |
| **Diary** | Every completion, newest first, with category breadcrumbs, `today` / `3d` / `177d` badges and a `Reviewed` tag on reviews. |
| **Category recency** | How long since you last touched each category, so neglected topics stand out. |
| **Welcome popover** | A small summary when the app opens, with a **Show this summary when I open the app** switch. |
| **Corner buttons** | Fixed icon buttons for streak, diary and highlight that expand to a label one at a time. The collapsed streak shows its day count `(N)`: red for 0 to 2 days, orange for 3 to 4, green for 5 or more. |
| **30-day strip** | Active, frozen, rest and today cells in the progress panel. |
| **Highlight cycle** | Required on non-linear apps: one button cycles *learned*, *not yet learned* and *off*, with a soft card-edge glow. |
| **Long pages** | Complete at the top and the bottom of long lessons, unless the top control is sticky. |

## Screenshots

**Corner buttons, collapsed and expanded** (finviz-studies): icons only until you hover, focus or tap, and only one is open at a time.

<img src="screenshots/02-corner-collapsed-streak-3-finviz-studies.png" alt="Collapsed corner buttons with an orange (3) streak count" width="200"> <img src="screenshots/03-corner-expanded-streak-5-finviz-studies.png" alt="Streak button expanded to read Streak 5 days with a green ring" width="300">

**Progress panel with half credit** (Accent): `1.5 of 3 done`, the streak and freeze, the next milestone, the 30-day strip, badges and finish dates.

![Progress panel showing 1.5 of 3 lessons done today with one review at half credit](screenshots/04-progress-panel-half-credit-accent.png)

**Reviewed rows** (Leetcode Practice Coach): done today, Mark reviewed on a later day, then Reviewed.

![Problem rows showing Reviewed, Mark reviewed, Done today and Mark done buttons](screenshots/05-reviewed-rows-leetcode-coach.png)

**Highlight learned** (Leetcode Practice Coach): learned cards get a soft edge glow.

![Algorithm guide cards with learned cards outlined and the Learned highlight button in the corner](screenshots/06-highlight-learned-leetcode-coach.png)

**Diary** (Accent): grouped by day, with breadcrumbs, days-ago badges and Reviewed tags.

![Diary listing practiced word lines by day with today, 1d and 2d badges and Reviewed half tags](screenshots/07-diary-accent.png)

**Long pages: Complete at the top** (Notes to Curriculum template)

![Lesson page with a Mark lesson complete button under the title](screenshots/08-long-page-top-complete-curriculum-template.png)

**Long pages: and at the bottom** (finviz-studies)

![Bottom of a case page with a Finished this case card and a Mark as finished button](screenshots/09-long-page-bottom-finish-finviz-studies.png)

## How to use it

1. Copy this folder into your project's skills folder, for example `.agents/skills/learning-retention/` (Cursor, Claude Code and other agents that read `SKILL.md` skills), or into your global skills folder.
2. Open your learning app's repo and ask your agent: *"Add the learning-retention system to this app."*
3. The agent follows [`SKILL.md`](SKILL.md) section by section: detect, storage, Complete buttons, pace, streak, and so on, then runs the verification checklist and commits in small steps.

The skill adapts the app in front of it. It never starts a new app, swaps the stack or upgrades dependencies.

## The detect step

Before writing any code, the agent surveys the app:

- every completable item in every section (lessons, guides, problems, word lines, quizzes)
- where progress is stored today (a `localStorage` key, a server API, a session)
- any streak, badge or pacing the app already has, so it extends them instead of running two systems
- whether the app is linear or non-linear (non-linear apps get the highlight cycle)
- design guides or rules that limit popups or fixed buttons, which it flags and recommends removing so the retention UI can show

## Works with your stack

- **Shared core.** Plain ES5 apps get a small shared `retention-core.js` (no build step, no dependencies) that handles state, half credit, streaks, the popover, corner buttons and diary. React, TypeScript or other stacks get a faithful port of the same rules.
- **Storage.** One versioned `localStorage` key by default, or the app's own server storage when it already has one. Old flag-only progress migrates without losing dates.
- **Theme.** Components read the app's own color, type and spacing tokens, in dark and light.

## Accessibility and design

- Real buttons with clear accessible names, `aria-expanded` on the corner buttons, and 44px tap targets.
- The popover is a proper dialog: focus is trapped while open and returned on close.
- Touch: the first tap shows a corner button's label, the second acts.
- Reduced motion turns off transitions and the highlight glow.
- Corner buttons stay clear of the Complete button and device safe areas.
- Gentle copy: being behind pace gets one short note with a choice to catch up or lower the pace, and missed days are quiet outlines with no red and no guilt.

## What's in this repo

| Path | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill itself: 14 sections, from detect to commits, with a verification checklist. |
| [`screenshots/`](screenshots/) | Screenshots from apps that use it. |
