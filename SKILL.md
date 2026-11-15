---
name: learning-retention
description: Add or adapt learning-retention features (pace, a Complete button on every item, a welcome popover, fixed corner progress and diary buttons, streaks with a 30-day activity strip, forecasts, badges, spaced review, opt-in reminders, a completion diary, and days-ago recency) to a lesson-based learning app without changing its stack or storage style.
---

# Learning retention

Use this skill when adding habit and return-loop features to a lesson-based learning app: a user-set daily pace, a visible Complete button on every item, a welcome popover on load, fixed corner buttons for progress and the diary, streaks with a 30-day activity strip, a finish-date forecast, light badges or XP, spaced review of missed questions, an opt-in daily reminder, a completion diary, and days-ago recency on lessons and categories.

The Complete button (section 3), the welcome popover, the corner buttons and the activity strip (section 11) are **required**, not optional. A home panel and a diary page alone are not enough: the learner must see their progress from every page.

Do not start a new app with this skill. Adapt the features to the app already in front of you. Never upgrade dependencies. Never treat scrolling, time on page, or "opened the lesson" as completion.

## 1. Detect (do this first)

Read the app before writing code. Record answers; reuse what exists.

**Units.** Find every completable learner-facing item in **every section**, not only one list or path. A unit may be a lesson, guide, chapter, passage stage, video lesson, drill group, academy unit, problem, coaching session, game, or an item in a curated list. If the app has several sections (for example curated lists *and* topic or company lists), every item in every section counts as one unit. How is it defined — JSON, Markdown, a catalog, a database? What is the stable id? What categories or sections does it sit under (a path such as Section > Category)? The same item may appear in several lists: count it **once**, keyed by that stable id. Re-completing an already completed unit is a **review** (section 3, Re-complete / Reviewed): it counts half a unit toward today's pace and updates its `completedAt`, but it does not increase the unique-completed total. What is a module or course (chapter, path, curriculum, level, or a category a forecast can name)?

**Revisiting.** Decide whether the app lets a learner revisit a finished item: re-read a guide, re-practice a word, re-solve a problem, re-watch a video, retake a check. If it does (almost every non-linear app, and any app with a retake or practice-again mode), the review rule in section 3 applies and the completed button stays actionable as **Mark reviewed**. Only an item that cannot meaningfully be done again (a one-time setup step, a certificate) keeps a plain "Completed" state; set `review: false` on that card. Record the decision and the reason per app.

**Completion today.** Search for an explicit complete control (`Mark complete`, `Mark done`, `Mark Read complete`, and similar). Also search for implicit completion: block-expanded, `_viewed`, `guideRead`, "visited", quiz submitted, walk finished, `masteredAt`. Note the difference: implicit signals may stay as a progress percentage, but retention (pace, streak, forecast, "done for today") must use an explicit completion event.

**Storage today.** Find the existing progress store. Prefer one versioned `localStorage` key already used by the app. If the app already persists progress on the server (API, PHP session, cookie-mirrored learner id, file under a learner directory), keep using that path and send retention fields with the rest of the progress payload. Do not add a new backend, login, or database. Do not add IndexedDB if the app is on `localStorage`. Do not invent a second source of truth.

**Retention today.** Note any streak, badge, XP, Today card, Continue button, exam-date pace (minutes/day), spaced review, notification code, completion history, diary, or days-ago labels. Extend those; do not replace them. Style the retention UI in the app's design system (a quiet brutalist app gets a quiet brutalist popover, not confetti or a mascot).

**Fixed UI today.** List every `position: fixed` or `sticky` element and where it sits: chat widgets, the Add / edit with AI panel, toasts, cookie bars, back-to-top buttons, sticky footers, mobile tab bars. The corner buttons (section 11) must go in a free corner.

**Design-guide limits (check, then recommend).** Scan the app's design and agent guides: `.impeccable.md`, `DESIGN*.md`, `AGENTS.md`, `CLAUDE.md`, `README*`, style guides, `docs/` design notes, and any root `agents-*.md` that covers the app. Look for rules that limit or ban popups, modals, streak popups, badges, trophies, confetti, fixed or floating buttons, or gamification. List each one with its file and line number, and **recommend to the user that it be removed or rewritten** so the retention UI patterns can go in. Do not silently obey it (dropping required patterns) and do not silently override it. Ask before editing the guide unless the user has already approved that change. When approved, rewrite the line to explicitly allow the learning-retention popover, corner buttons, streak and milestone UI rather than leaving a contradiction, and keep template and sync-managed copies of the guide consistent.

**Gaps to flag.** If there is no clear completable unit (a design workspace, a hub, or a timer), say so and map the closest unit, or stop and ask before forcing a lesson model. A problem or item browser that only tracks "visited" can still use this skill: treat each item in every section as a unit, and add an explicit complete. Visited is not complete.

## 2. Storage

Reuse the existing store. Add a `retention` object (name may match the app's style) inside that document. If the key is already versioned, bump the version and migrate. If the app has no progress store, add one versioned key named like `<app-slug>_progress_v1`.

Suggested shape (adapt field names to the app; keep unknown keys):

```json
{
  "version": 2,
  "retention": {
    "pace": { "lessonsPerDay": 1, "quizzesPerDay": 0 },
    "completions": {
      "<unitId>": {
        "completedAt": "2026-11-26T09:00:00-08:00",
        "source": "button|quiz",
        "perfect": false,
        "title": "Two Sum",
        "categoryPath": ["Practice", "Arrays"],
        "score": null
      }
    },
    "history": [
      { "unitId": "<unitId>", "at": "…", "kind": "lesson|quiz", "title": "…", "categoryPath": ["Practice", "Arrays"], "score": null, "perfect": false }
    ],
    "lastCompletedAt": "…",
    "lastUnitId": "<unitId>",
    "streak": { "days": ["2026-11-24"], "freezesUsed": [], "best": 0 },
    "badges": { "earned": {}, "xp": 0, "level": 1 },
    "review": { "<questionId>": { "dueOn": "2026-11-27", "intervalDays": 1, "wrongAt": "…" } },
    "reminder": { "enabled": false, "permission": "default|granted|denied|unsupported", "time": "19:00", "lastPromptedAt": null },
    "weekStartedOn": "2026-11-23"
  }
}
```

Rules:

- Corrupt or unknown-future JSON resets to fresh with a `recovery` flag if the app already uses that pattern; otherwise fall back to defaults without wiping unrelated progress keys.
- Migrate older versions in one place (the existing schema helper, if any). Never throw on load.
- The `history` array is the completion log, not a done flag. Each event stores unit id, title, category path, `completedAt` (`at`), and an optional score. The `completions` map is the unique record per unit id (latest date, title, path, score).
- Completions are append-mostly: a later complete updates `completedAt` (and title, path, and score if known) but does not delete history; it may append a new history row. A confirmed curriculum reset may clear retention for that curriculum only.
- Re-completing a unit counts toward today's pace and refreshes its date, but the unique-completed total stays the same.
- Migrate flag-only or `completedAt`-only stores: keep existing dates, look up title and category path from the current catalog when possible, and leave those fields empty when they cannot be recovered. Do not drop entries.
- Default pace is **1 lesson per day** and **0 quizzes per day** (quizzes optional). Both are editable any time in Settings (or the app's equivalent). A value of 0 means "no daily goal for this type." If the app sets its own default, use that instead of 1.
- If the app already has exam-date minutes/day pacing, leave it. Add lessons/day and quizzes/day as a daily habit goal beside it, not as a replacement.

## 3. Complete button on every item

**Every resource item type** gets a visible **Complete** button: guide, lesson, quiz, drill, case, session, game, video, problem, chapter, or whatever the app's units are (wording may match the app: "Mark complete", "Mark lesson complete", "Mark drill complete"). This is required even where completion also happens automatically. Place it at the end of the item, after the content and any in-item questions, and before or beside the existing Continue / next link. For list-only items with no page of their own (for example a problem row in a big table), put a compact Complete control on the row or in the item's detail view.

Completion rules:

- **Scroll, time on page, opening the lesson, and expanding a section never complete the unit for retention.** Existing implicit read-tracking may still feed a completion *percentage*; it must not set `completedAt`.
- Clicking **Mark complete** writes `completedAt`, title, and category path to the completion log, appends history, updates `lastCompletedAt` / `lastUnitId`, then refreshes pace, streak, forecast, badges, days-ago badges, category recency, and the today state.
- Re-completing a unit that is already in `completions` is a review (see Re-complete / Reviewed below). It updates `completedAt` and adds half a unit to today's pace. It does not increase the unique-completed total.
- A quiz or drill pass may also complete the item, but **the button is always visible** on quizzes and drills too, so the learner can complete without passing or see the completed state.
- If the lesson has a quiz or check-yourself questions, **passing that quiz may also complete the lesson** (same `completedAt` write, `source: "quiz"`, optional score). Define "pass" as the app already does (all answered correctly, or a stated pass mark). A failed quiz does not complete the lesson; missed items go to spaced review.
- A standalone quiz unit (chapter practice, mock, daily quiz) completes when the user finishes and meets the app's pass rule, or when they explicitly mark it complete if there is no pass rule.
- The button is a real `<button type="button">`, keyboard reachable, with a clear accessible name. After completion, replace it with a quiet "Completed" state and a days-ago badge (`today` or `1d`, with a full-date tooltip). Allow undo only if the app already has a comparable undo; otherwise leave it done.
- Do not auto-complete when the user clicks Continue to the next lesson.

### Re-complete / Reviewed (half credit, required where items can be revisited)

In apps where lessons can be revisited (section 1, Revisiting), a completed item's Complete button stays actionable.
- **Button states** (core `reviewState` and `reviewLabel`):
  - `open`: the normal Complete label (`Mark complete`, `Mark done`, `Mark practiced`).
  - `done-today`: completed for the first time today. Show `Completed` (or the app's "done today" wording) with no review button; a same-day review earns nothing.
  - `reviewable`: completed on an earlier day. Show a ghost `Mark reviewed` button and the days-ago badge.
  - `reviewed-today`: show `Reviewed` (disabled, `aria-disabled`, still focusable text) with a "review it again tomorrow" note. On a later day it returns to `Mark reviewed`, so an item can be reviewed again and again.
- **Credit.** The first completion is **1.0**. Each review is **0.5** of a lesson toward today's pace, the daily goal, behind-pace, the weekly recap and the "today" totals. At most **one review credit per item per local day**; a second click the same day changes nothing.
- **Streak.** A review day is an active day for the streak and the 30-day strip.
- **Unique totals and milestones.** "N lessons completed" milestones, badges like First lesson and First module, progress `done/total`, category recency done counts and the forecast's remaining count all use **unique first completions**. A review never adds to them. The forecast's actual pace also uses first completions, because only those shrink what is left.
- **Diary.** Each review appends a history row with `review: true` and `credit: 0.5`, and the diary shows it with a `Reviewed` tag. A day header with reviews shows the credited total, for example `2 lessons (2 reviews at half)`.
- **Numbers.** Round every credited count to the nearest 0.5 (core `half`), and print it with `fmtNum` and `plural`: `1.5 lessons`, `1 lesson`, `0.5 lessons`, `2 lessons`. Never `1.50`, never float noise like `1.4999999`. Only exactly 1 takes the singular.
- **Messages.** The Today tile shows the credited number (`1.5 of 3 done`), and when any review happened today the tile adds `1.5 lessons today, with 1 review at half credit.`
- **Rows and top controls.** Row buttons (`Mark done` on a list row) use the same states. On long pages the compact top control shows `Mark reviewed` when the item is reviewable, kept in sync with the bottom card.
- **Shared core:** v17+ does all of this (`complete` returns `{ review, counted }`, `reviewState`, `reviewLabel`, `credit`, `half`, `fmtNum`, `plural`; cards, top controls and the diary). A hand port (React, TypeScript bridge) must give reviews `review: true` and `credit: 0.5` and dedupe per item per day.
- **Retakes.** If the app already has a retake or practice-again mode (a check that must be passed again), passing the retake is the review event: log it as a review with half credit instead of a fresh full completion.

**Long pages: put a Complete control at the top and at the bottom.**
- **When it applies.** An item page is long when it is taller than about **1.5 viewports**. Keep the rule in a pure function, for example `isLongPage(pageHeight, viewportHeight)`, and unit test it.
- **On a long page**, show the full Complete card at the end, plus a compact control near the top, right after the item's title:
  - before completing, a ghost `Mark <noun> complete` button
  - after completing, a `Completed` chip with the days-ago badge
- **Keep them in sync.**
  - Both write the same completion.
  - Clicking either one redraws both and refreshes the corner streak.
  - Focus stays on the control that was used, or on its completed state.
- **Re-check** after the page has loaded and on resize, because images and diagrams change the height. On a short page, show only the bottom control.
- **Exception: a sticky control.** If the app's own control at the top is sticky, so it stays visible and reachable while the reader is at the bottom of the page, that one control is enough. Do not add a second one.
- **Audit existing apps** for a single control that sits only at the top, and so scrolls out of reach on long pages. Add the missing one at the bottom, kept in sync.

### Highlight learned / not yet learned (required for non-linear apps)

**Required whenever units can be done in any order.** That covers browse grids, catalogs, problem banks, video libraries, case libraries, reference sets, guide indexes and curricula whose chapters can be opened freely. In a non-linear app, the learner must be able to tell at a glance which items they have finished.

Only a strictly linear, single-path course may skip it, meaning the app only ever offers "next lesson". When in doubt, add it.

Add a **floating highlight button** on every catalog, library or list page that shows item cards, tiles or rows.

- **One button that cycles through three states:**
  1. `Highlight learned`
  2. `Highlight not yet learned`
  3. `No highlight` (the default)
- **What a highlight looks like.** A highlighted card gets a soft glow around its edge, built from the app's accent token: a 2px accent ring plus a wide, low-opacity outer glow. Do not dim the other cards so far that they become hard to read.
  - Mark cards with a data attribute (for example `data-rt-learned="1"`) from the completion log, so the CSS rule is just `[data-rt-hl=learned] [data-rt-learned="1"]`.
  - Cards added later (filters, pagination) pick up the attribute too.
- **Persistence.** Store the state in localStorage under the app's retention key or a sibling key.
- **Accessibility.**
  - Use a real `<button>`.
  - The visible label names the current mode, with an icon.
  - Give it an `aria-label` such as `Highlight: learned cards. Click to highlight not yet learned`, and an `aria-live="polite"` count (`12 of 59 learned`).
  - The glow must not be the only signal: learned cards already carry their days-ago badge or a check.
- **Placement.** Stack it with the progress and diary corner buttons, or put it in the free opposite corner, using the same collision check. It must never cover them or a Complete button.
- Respect reduced motion: no pulsing glow.
- **Shared core.** In apps that ship `retention-core.js` v4 or later, pass `highlight: { cards: '<card selector>', idOf: function (card) { return unitId; } }` to `C.ui.mountChrome`. The core adds the button to the corner stack, marks the cards, re-marks cards rendered later, and refreshes after a completion.

## 4. Pace, behind-pace, and forecast

**Pace.** The user sets lessons/day and optionally quizzes/day. Default is 1 lesson/day. Changing the pace recalculates the forecast immediately and does not rewrite history.

**Today's count** is the credited completion events of that kind since local midnight (device timezone): 1 for a first completion, 0.5 for a review, at most one review credit per item per day. Show it with halves (`1.5 lessons`). The unique-completed total and the forecast's remaining count do not double-count reviewed units. "Done for today" means the daily lesson goal is met, and the quiz goal is met if it is greater than 0.

**Behind pace, gently.** If the user is behind the *set* pace, show one short note, not a wall of missed days: "You're 2 lessons behind your pace. Catch up, or lower your pace?" Offer those two actions. Never use a red calendar of failures, guilt copy, or a broken-streak splash. A missed week (7 local days with no lesson or quiz completion) is a **quiet reset**: current streak returns to 0, best streak is kept, and the note can say it's a fresh start. Missed days are shown only in the neutral 30-day activity strip (section 11), never as a list or a red calendar.

**Forecast.** For each module or course still in progress, show a concrete finish date: "At your current pace, you'll finish \<name\> by \<date\>."

- Primary input is **actual recent pace**: completions per day over the trailing 14 local days (use the days that have already ended, plus today if there is activity). If that window has fewer than 3 active days, fall back to the *set* pace.
- Remaining units are incomplete units in that module (not yet in `completions`, or not 100% complete by the app's unit rule if you must combine both — `completedAt` still wins for "done").
- Days to finish = ceil(remaining / max(actualOrSetPace, a small epsilon)). Finish date = today + that many days, counting only if you treat everyday as available (default: every day; do not skip weekends unless the app already does).
- Recalculate on every completion and pace change. If the actual pace is slower than the set pace, the forecast should show the slower date, not the hopeful one.
- If remaining is 0, show that the module is finished, not a future date.

## 5. Streak with freezes

A learning-day is a local calendar day with at least one lesson or quiz completion (`completedAt` that day). Today with no activity yet does not break the streak.

**Freezes.** Default: 2 freeze days per week (week starts Monday local, or the app's existing week start). Unused freezes do not stack beyond that week's cap. A freeze automatically covers a single missed day so the streak continues; do not make the user spend it in a shop. After a freeze is used, say so quietly ("Used a freeze yesterday"). If the user misses a day with no freeze left, the current streak resets to 0; keep `best`. A quiet missed-week reset (section 4) also clears the current streak.

If the app already has a day-streak with freezes, reuse its rules and store; only add missing pieces (pace, complete button, forecast, reminders). Do not run two streak systems.

## 6. Badges, XP, and level

Keep this light. Award only milestones tied to real progress. Suggested set (drop any the app cannot honestly support; do not invent filler badges):

- First lesson completed
- First module or chapter finished
- First perfect quiz (every question correct on a lesson quiz or standalone quiz)
- 7-day learning streak (best or current reaching 7, including freeze-covered days as part of the streak)

A simple XP bar is enough: for example 10 XP per completed lesson, 15 per passed quiz, 25 for a perfect quiz, 40 for a module. Level = 1 + floor(xp / 100), or the app's existing level table. Badges are never revoked. Show a short confirmation when one is first earned; no confetti unless the app already uses it.

If a rewards system already exists, add only badges that system is missing (for example a 7-day streak if it already has unit-mastery badges).

## 7. Spaced review of missed questions

When a quiz question is answered wrong, schedule it for review at **1, then 3, then 7 days** after the miss (local dates). A later correct review advances the interval; a later miss returns it to 1 day. Store question id, lesson/quiz id, and `dueOn`.

Surface due reviews on the home or Today card: "Review 3 missed questions." Reuse the app's existing question renderer and grading. If the app already has spaced review (SM-2, chapter-level review, "Today review"), hook missed in-lesson questions into that engine instead of adding a second queue.

Do not use review of completed lessons as a substitute for the complete button, and do not mark a lesson complete just because a review item was answered.

## 8. Daily reminder (opt-in only)

Reminders use the browser Notification API, and **only after an explicit opt-in click**.

- The Settings (or Today) control is off by default. The user picks a time of day, then clicks **Enable reminders** (or similar).
- Call `Notification.requestPermission()` only inside that click handler. Never request permission on page load, on complete, or in a hidden path.
- If permission is `"granted"`, set `reminder.enabled = true` and keep the chosen time.
- If permission is `"denied"` or the API is missing (`!("Notification" in window)`), do not loop the prompt. Show a quiet in-app banner at the chosen time when the app is open: "Time for today's lesson." Same fallback if the user later revokes permission.
- Limitations to document in the UI (one short line): without a service worker and a push subscription, the browser will not reliably notify when every tab of the app is closed. Do **not** add a service worker, Web Push, or a push server unless the app already has them. In-tab scheduling (`setTimeout` until the next chosen time, reset on load) is enough for the open-tab case. On mobile and iPad Safari, treat support as uneven: feature-detect, and always keep the in-app banner path.
- Let the user disable reminders and change the time without re-prompting if permission is already granted. Do not send a notification more than once per local day.

## 9. Continue, end of session, weekly recap

- **Continue where you left off** on the home or dashboard: one primary button that opens the last incomplete unit after `lastUnitId`, or the first incomplete unit in the active path. If the app already has a Today card or Continue control, reuse it and point it at the same rule.
- **Done for today.** When the daily goal is met, show a short win screen or panel: you met today's pace, current streak, and the forecast line. Offer "Do one more" and "I'm done for today." End the session on this win, not on a failed quiz.
- **Weekly recap.** Once per local week on the dashboard (not a modal wall): lessons and quizzes completed, streak (and freezes used), badges earned that week, and the updated forecast. If the week was missed, one quiet fresh-start line.
- **Diary.** Link to the diary from the home or nav (see section 10) so the learner can look back through completed units.

## 10. Diary, days-ago badges, and category recency

Add these wherever the app lists lessons, problems, or other completable units. They apply to any learning app that has units in categories or sections, not only to a single kind of catalog.

**Diary mode.** Offer a diary (or "Completed" / "History") view so the learner can check back. It may be always available from the home or nav, or opt-in in Settings; default to available when the app has more than a handful of units. List completed units newest first, grouped by local calendar day. Each row shows the unit title, the categories it sits under as a breadcrumb (for example `Practice > Arrays`), and a days-ago badge. The list is filterable by category (and by section if the app has both). Each row links back to the unit. Re-completions appear on the day they happened; the unit's badge uses the latest `completedAt`.

**Days since completed.** On any completed unit, wherever it is listed (home lists, search results, category pages, the diary, and the unit itself), show a compact badge: `today`, `1d`, or `177d`. Compute the whole-day difference in the user's local timezone from the local calendar date of `completedAt`, not raw hours. Give the badge a tooltip with the full local date and an accessible name such as `completed 177 days ago` (or `completed today`). Do not use color alone to mean "stale."

**Category recency.** Each category or section shows the days since the most recent completion inside it, plus a unique done/total count. Use the same badge style (`40d`, `today`). This helps the learner spot stale areas. It may also feed spaced-review or Today suggestions, such as "Haven't touched Graphs in 40d." A category with no completions shows done/total only, not a days-ago badge.

**Worked example.** A problem-practice app may have curated lists, topic sections, company lists, guides, and games. Every item in every section is one unit. If "Two Sum" appears in a curated list and under Arrays, it has one id and one completion record. Completing it from either place updates the same log. The diary row reads `Two Sum` / `Practice > Arrays` / `177d`. The Arrays category shows `177d` and, for example, `12/40`. Completing a different Arrays item later updates the category badge, not the Two Sum badge.

## 11. Welcome popover, corner buttons, and activity strip (required)

**Welcome popover on load.** When the app loads, show a small modal dialog with: today's pace progress (for example `0 of 1 lesson today`), the current streak and freezes banked, the next milestone or badge, the forecast line, a primary **Continue** button (same rule as section 9), and a **Diary** link.

- Show it **at most once per local day** (store the local date it was last shown, for example `retention.popover.lastShownOn`). Reloading or navigating the same day does not show it again.
- Close with **Esc**, a click on the backdrop, or a visible close button.
- **Show-on-load toggle (required in every app).** A `role="switch"` labelled `Show this summary when I open the app`, **on by default**, in the popover footer **and** in the progress panel. Both read and write the same persisted value (for example `retention.popover.onLoad`), so turning it off in the popover shows as off in the panel and the panel can turn it back on. Off means the popover never opens on load; the corner buttons and panel stay. A test covers off, reload (no popover), and re-enable from the panel.
- Use `role="dialog"`, `aria-modal="true"`, and `aria-labelledby`. Trap focus while open, focus the dialog itself on open (a programmatic focus ring on the CTA looks heavy; Tab reaches the CTA first), and return focus to the previously focused element on close.
- Respect `prefers-reduced-motion`: no slide or scale animation when it is set.
- In an app where retention is opt-in (for example a per-project study mode), show the popover and corner buttons only when it is on.

**Fixed corner buttons.** Fixed buttons, stacked vertically with a gap, in one corner:

- **(a) Streak button.** Drawn flame icon. It opens the **progress panel**: pace (editable), streak and freezes, the 30-day activity strip, the forecast, badges or milestones, reviews due, the reminder opt-in and time, and the show-on-load switch.
- **(b) Diary button.** Book icon. Opens the diary page or a diary panel.
- **(c) Highlight button** (non-linear apps, section 3). Glow icon; cycles the highlight.

**Icon circles that expand to a label (required).**

- Collapsed, every corner button is an **icon-only circle, 44px or larger** (46px in the shared core). No visible text except the Streak button's `(N)` count, so the stack stays small.
- On **hover, keyboard focus or click/tap**, a button **expands smoothly** (width and label opacity, about 250ms, ease-out) to show its label: `Streak 3 days`, `Diary`, `Highlight: learned` / `Highlight: not learned` / `Highlight: off`. It grows away from the screen edge.
- **Only one button is expanded at a time.** Expanding one collapses the others. A button collapses on mouseleave or blur after a short delay (about 250–300ms), and on a tap outside the stack.
- **Touch:** the first tap expands the label and does nothing else; a second tap on the same (expanded) button acts. Mouse click and keyboard Enter/Space act at once (hover or focus has already expanded it).
- **Keyboard:** focus expands; it stays expanded while focused.
- **aria-label always holds the full label** plus the action (`Streak 3 days. Open pace, streak and milestones`, `Diary: every item you have completed`, `Highlight: learned. Click to highlight cards not yet learned`), so the collapsed state is never unlabeled. The visible label is `aria-hidden`.
- **Collapsed streak count (required).** While collapsed, the Streak button shows the day count in parentheses right of the flame, e.g. `(1)` for a 1-day streak that includes today, `(0)` with no streak. It hides when the button expands (the label then reads `Streak N days`). The count is a small pill coloured by streak length: **red for 0–2 days, orange for 3–4, green for 5 or more**. Use colours that pass contrast in light and dark themes, e.g. white text on `#b42318` / `#b54708` / `#067647` (all 4.5:1 or better), as pills so the surface behind them does not matter. The number is always shown, so colour is never the only signal. Keep the bands in a pure function (`streakTone(days)` → `low` / `mid` / `high` in the shared core) with a unit test for 0, 2, 3, 4, 5.
- **Reduced motion:** labels switch instantly (no width or opacity transition).
- Shared core: v16+ does all of this (`.rt-xb`, `.rt-ic`, `.rt-lbl`, `.rt-count[data-rt-tone]`, `data-rt-open`, `streakTone`). A hand port (React, Vue) must match the same behaviour and attributes.

Placement rules:

- **Welcome popover vs. the app's own modal.** Never stack the popover on top of the app's own modal, such as a first-run `<dialog>` or a sign-in sheet. Wait until that modal closes, then show the popover. In e2e tests, close the popover as soon as it appears with an init script, so it cannot block clicks.

- Default corner is **bottom-right**. If bottom-right is taken (chat widget, toast stack, Add / edit with AI panel, back-to-top, sticky footer), use **bottom-left**. Detect collisions in code: measure existing visible `position: fixed` / `sticky` elements near each bottom corner (`getBoundingClientRect`) and pick the first corner with no overlap, falling back to bottom-left, then lift above any full-width bottom bar. Keep the candidate order and the check in a pure function so it can be unit tested.
- Use safe-area insets: `right: max(16px, env(safe-area-inset-right))`, `bottom: max(16px, env(safe-area-inset-bottom))` (left equivalent), so they clear the iPhone home indicator and iPad edges.
- They must never cover the item's Complete button: give the page bottom padding equal to the stack height, or move the stack when the Complete button scrolls into the same corner.
- Each button is a real `<button>` (or a link for the diary page) with a **44px minimum tap target**, an `aria-label` with the full label (`Streak 3 days`, `Diary`), `aria-expanded` and `aria-controls` for the panel, and full keyboard support (Enter/Space opens, Esc closes the panel and returns focus to the button).
- The panel is a non-modal popover or side sheet anchored to the corner; it closes with Esc, a click outside, or a close button, and does not block reading the page behind it on desktop.

**30-day activity strip.** In the progress panel, show the last 30 local days as a row (or 5×6 grid) of small cells: **active** (any completion), **frozen** (a freeze covered it), **missed**, and today. Use neutral styling: filled vs outlined vs dotted, with the app's accent for active and a neutral tone for missed. **No red, no guilt copy**, no counts of missed days. Each cell has a text alternative (`Nov 24: 2 completed`, `Nov 23: freeze used`, `Nov 22: no activity`), and the strip has a short legend. It must not rely on color alone.

### Visual design (required look)

Plain lists of text with `·` separators look unfinished; users reject them. Build these surfaces as designed components, following the impeccable craft rules where the impeccable skill is installed.

**Popover layout, top to bottom:**

1. **Headline that leads with today's one task.** Use `Next up: <unit>` (or `Start with <unit>` on day one, or `Today's pace is done` when met). No eyebrow or kicker label above it.
2. **One-line subline** giving the pace in words (`Your pace is 1 lesson and 1 quiz a day.`).
3. **Two stat tiles side by side:**
   - **Today:** a big numeral (`1 of 2 done`), with one thin segmented bar per kind (`Lessons 1 of 1`).
   - **Streak:** a big numeral with a flame icon, a freeze line with a snowflake icon (`1 freeze banked` or `Freeze earned in 3 days`), and 7 dots for this week.
   - Use bars, not progress rings.
4. **Milestone progress card:** a target icon, the next badge or module name, `have of need`, and a bar.
5. **Forecast as a quiet muted line:** `At this pace you'll finish the beginner path by Dec 9, 2026.`
6. **Actions:**
   - one primary CTA, `Continue: <unit>` with an arrow icon, filling the row
   - **Diary** as a ghost (outlined) button beside it
7. **Footer:** a hairline divider, then a styled `role="switch"` toggle labelled `Show this summary when I open the app`.

**Progress panel.** A side sheet anchored to the corner, about 380–420px wide; full width on phones. Top to bottom:

- the same stat tiles and milestone card
- the 30-day strip as dots: two rows of 15, filled for active, a snowflake ring for frozen, a faint outline for missed, and an accent ring for today, with a legend under it
- the badge list with check (earned) or lock (locked) icons
- module finish dates, with titles capitalised
- the reviews-due note
- the CTA and Diary actions
- a collapsible **Settings** block with a chevron (pace, reminder, the show-on-load switch)

**Corner stack.** Highlight (when present) on top, then Diary, then Streak nearest the corner. Each is a 44px+ icon circle with a surface background, a 1px line border and a soft shadow; the expanded one gets an accent border and its label (see Icon circles above).

**Complete card at the end of every item:** one bordered card, laid out as a row that wraps on narrow screens.

- **Open state:**
  - an outlined check circle
  - the title `Finished this <noun>?`
  - a muted line (`Mark it complete to count it toward today's pace and your streak.`)
  - a primary `Mark <noun> complete` button with a check icon
- **Done state:**
  - a filled accent check circle
  - `Completed` with a days-ago pill (`today`, `3d`)
  - a ghost `Mark complete again` button
  - an accent-tinted border

**Diary.** Group by day, with a heading row showing the date on the left and `N completions` on the right. Rows sit in a bordered list. Each row has the title link with the breadcrumb under it, and the days-ago pill on the right. The category filter is a styled select.

**Craft rules:**

- **Theme from the app's own tokens.** Pass a `theme` map to the core: surface, ink, heading, muted, line, accent, accentInk, accentSoft, radius and font, set to the app's CSS variables (for example `accent: 'var(--accent)'`). Scope every rule as `.rt-ui X` so app CSS cannot restyle it. Fall back to computed page colours when no map is given.
- **Light and dark.** It must read well in both. Text contrast is at least 4.5:1, and muted text uses the app's muted token, not opacity.
- **Icons.** Use drawn inline SVG (flame, snowflake, book, check, arrow, target, lock, close), not emoji. Use `currentColor` so they follow the theme.
- **Shape and depth.**
  - Radius follows the app's radius token.
  - Shadows have a y-offset and a soft blur (`0 12px 32px -12px rgb(0 0 0 / .35)`); no hard black shadows.
  - Spacing is 16–24px inside cards and 12px between tiles.
- **Typography.**
  - Numerals are large (about 34px) and tabular.
  - Labels are small and medium weight.
  - No all-caps paragraphs, and no middot run-on sentences.
- **Motion.** One moment only: the popover and sheet rise and fade in about 200ms with ease-out. There is no motion under `prefers-reduced-motion`, and no confetti.
- **Tone.** Missed days are quiet outlines with no count, no red and no guilt copy.
- **Fixed UI and late widgets.**
  - Re-run the corner choice when the page adds elements late (a `MutationObserver` on `body` children), on resize, and after 0.7s and 2.5s.
  - Remember the last corner so it does not jump between pages.
  - While a Complete button scrolls into the stack's corner, lift the stack.
- **Check it.**
  - Screenshot the popover (first visit and with history), the corner, the panel (top and bottom), an item's Complete card and the diary.
  - Shoot at 1280×860 and 820×1180, in dark and light.
  - Look at every image before reporting. Iterate until nothing looks like a default form.
  - Run `impeccable detect` on the changed files when that skill is available.

**Shared implementation.** When one of the user's apps already ships `retention-core.js` (`window.RetentionCore`, core v4 or later), copy it verbatim and write only an adapter:

- `homeCfg()` returns units, Continue, LABELS, `title` and `theme`
- `C.ui.renderHome(section, homeCfg())`
- `C.ui.renderMarkComplete(section, {unit, label, noun, get, save, onComplete})` on every item type, with `onComplete` calling `C.ui.refreshChrome()`
- `C.ui.mountChrome(homeCfg)` at init

React or TypeScript apps port the same components and tokens.

## 12. UI placement and accessibility

- Home / dashboard: Continue, today's pace progress, gentle behind-pace note, forecast, streak, weekly recap, due reviews, a diary entry point, and category recency for stale areas.
- Every page: the two fixed corner buttons (progress / streak and diary) in a free corner; the welcome popover once per local day on load.
- Lesson or item page of **every type** (guide, lesson, quiz, drill, case, session, game, video): a visible Complete button (and completed state with a days-ago badge) at the end of the unit.
- Progress panel (from the corner button): pace, streak and freezes, 30-day activity strip, forecast, badges or milestones, reviews due, reminder settings, and the show-on-load switch.
- Lists, search results, and category pages: a days-ago badge on each completed unit; a category breadcrumb when it helps; category headings show recency plus done/total.
- Diary: newest first, grouped by local day, filterable by category, each row linking back to the unit, with title, breadcrumb, and days-ago badge.
- Settings: pace, freeze explanation (not a store), reminder opt-in + time, diary visibility if it is opt-in, export/import if the app already has progress export.
- Keep it light on small screens and iPad Safari: the corner buttons never cover the Complete button or other fixed UI, use safe-area insets, no hover-only actions, 44px tap targets, and no layout that assumes a service worker.
- Use visible labels, `aria-live="polite"` for forecast/streak/pace updates, and do not rely on color alone for behind-pace vs on-pace or for stale vs recent. Days-ago badges have a full-date tooltip and an accessible name (`completed 177 days ago`). Breadcrumbs are readable text. Respect reduced-motion: no badge animations if the user prefers reduced motion.
- Match the app's existing typography and components through the theme tokens (section 11, Visual design). Retention UI is a guest in the app's design, but it is a designed component, not a plain text list.

## 13. Verification checklist

Confirm each claim in the running app (or its tests) before reporting:

- [ ] The design-guide scan ran; each limiting rule was listed with file and line and recommended for removal, and none was edited without approval.
- [ ] Every item type (guide, lesson, quiz, drill, case, session, game, video) shows a visible Complete button, including quizzes that also complete on a pass; the completed state shows a days-ago badge.
- [ ] Mark complete on a lesson writes `completedAt` and survives a full reload.
- [ ] Scrolling or expanding content does not mark the lesson complete.
- [ ] Passing the lesson quiz (when present) can complete the lesson; failing it does not.
- [ ] Pace defaults to 1 lesson/day and can be edited; the new value persists.
- [ ] Forecast uses trailing-14-day actual pace when there is enough data, otherwise the set pace; the date is arithmetically correct for remaining units.
- [ ] Streak increments on a completion day, a freeze covers a missed day within the weekly cap, and a missed week resets quietly without a red failure wall.
- [ ] Due missed questions appear on day 1, then 3, then 7 as answered wrong/right.
- [ ] `Notification.requestPermission` runs only from a user click; denied/unsupported gets the in-app banner, not a console error or a loop.
- [ ] Continue opens the expected next unit; the done-for-today screen appears only after the daily goal is met.
- [ ] Every section's completable items count as units; the same stable id in two lists is one unit.
- [ ] Re-completing a unit updates its date and today's pace, and does not increase the unique-completed total.
- [ ] The detect notes say whether each item type can be revisited, and why. Where it can, a completed item shows `Mark reviewed`, then `Reviewed` today, then `Mark reviewed` again on a later day; rows and top controls follow the same states.
- [ ] A review counts 0.5 toward today's pace, goal, behind-pace and weekly recap; a first completion counts 1; a second review of the same item on the same day, or a review on the day of the first completion, earns nothing. Unit tested.
- [ ] Every count shows halves cleanly (`1.5 lessons`, `1 lesson`, `0.5 lessons`), never `1.50` or float noise; `plural` and `fmtNum` are unit tested, and the Today tile shows a `1.5 lessons today` style line after a review.
- [ ] "N lessons completed" milestones, badges, done/total, category recency and the forecast count unique first completions only; a review day still keeps the streak alive.
- [ ] Each review appears in the diary with a `Reviewed` tag. Screenshot a `Reviewed` button and a `1.5 lessons` message.
- [ ] The completion log stores unit id, title, category path, `completedAt`, and an optional score; a flag-only store migrates without dropping entries.
- [ ] The diary lists completed units newest first, grouped by local day, is filterable by category, links back to each unit, and shows a breadcrumb and a days-ago badge.
- [ ] A days-ago badge (`today`, `1d`, or `177d`) appears on completed units in lists, search results, and the diary; its tooltip and accessible name use the full date; the count is the whole-day difference in the user's local timezone.
- [ ] Each category or section shows days since its most recent completion plus unique done/total; a category with no completions has no days-ago badge.
- [ ] The welcome popover shows on the first load of a local day, not again that day (reload and navigation), and again the next day; it shows pace, streak and freezes, next milestone, forecast, Continue and a Diary link.
- [ ] The popover closes with Esc, a backdrop click and the close button; focus is trapped while open and returned on close; "Don't show on load" persists and the panel switch turns it back on; no animation under reduced motion.
- [ ] The progress and diary corner buttons appear on every page, in bottom-right unless that corner is occupied, in which case bottom-left; they do not overlap existing fixed UI (AI panel, chat, toasts) or the Complete button at desktop and iPad widths, and they respect safe-area insets.
- [ ] The corner buttons have 44px tap targets, accessible names, `aria-expanded`, and open/close by keyboard; Esc closes the panel and returns focus.
- [ ] The collapsed Streak button shows `(N)` in a red (0–2), orange (3–4) or green (5+) pill with readable contrast in both themes, hidden when expanded; `streakTone` thresholds are unit tested.
- [ ] Corner buttons are icon circles when collapsed and expand to their label on hover, focus or tap; only one is expanded at a time; the first touch tap only expands and the second acts; aria-label holds the full label; reduced motion switches instantly. Screenshot collapsed and one expanded at desktop and iPad widths.
- [ ] The `Show this summary when I open the app` switch is in both the popover and the progress panel, defaults to on, persists, and off really stops the popover on load.
- [ ] The progress panel shows pace, streak, the 30-day strip, forecast, badges or milestones, reviews due and reminder settings.
- [ ] The 30-day strip marks active, frozen and missed days with neutral styling (no red, no guilt copy), a legend, and per-day text alternatives.
- [ ] Unit tests cover the once-per-local-day popover rule and the corner-collision choice.
- [ ] The popover, panel, corner stack, Complete card and diary follow the Visual design layout (headline with today's task, big-numeral tiles with bars, flame streak and freeze line, dot strip, milestone card, quiet forecast, one primary CTA plus ghost Diary, styled switch), are themed from the app's tokens, and were screenshotted and reviewed at desktop and iPad widths in dark and light.
- [ ] The corner re-checks when a late widget mounts (an AI helper or chat) and never ends up under it.
- [ ] On item pages taller than about 1.5 viewports, a Complete control appears both at the top and at the bottom, and the two stay in sync. The exception is a sticky top control that stays reachable at the bottom. Short pages show the bottom control only. `isLongPage` has a unit test.
- [ ] Every app whose units can be done in any order has the highlight button on its catalog, list and grid pages. It cycles learned, then not yet learned, then none. It persists, names its state for screen readers, glows with the app's accent, re-marks cards rendered later, and stays clear of the corner buttons. Only a strictly linear single-path course skips it.
- [ ] No new console errors; no dependency or stack upgrades; existing progress keys and exam-date pace (if any) still work.

## 14. Commits

Small, focused commits, in this order when the work is new:

0. If the design-guide scan found limiting rules and the user approved removing them: one commit rewriting those guide lines (template and sync-managed copies kept consistent).
1. Storage: retention fields, completion log (unit id, title, category path, `completedAt`, optional score), version bump, migration from flag-only stores, tests for decode/normalize.
2. Complete button on every item type and `completedAt` (plus quiz-pass completion if the unit has a quiz; the button stays visible). Write log fields. Re-complete updates the date, not the unique total.
3. Pace settings and today's count (including re-completions).
4. Streak and freezes, including the quiet missed-week reset.
5. Finish-date forecast from actual pace.
6. Badges / XP / level.
7. Spaced review of missed questions.
8. Opt-in reminders and the in-app fallback.
9. Continue, done-for-today, weekly recap, and polish.
10. Days-ago badges on lists, search, and the unit page, plus category recency (done/total and stale suggestions).
11. Diary mode: newest first, grouped by day, filterable by category, breadcrumb, and links back to each unit.
12. Fixed corner buttons (progress / streak and diary) with collision-aware corner choice, the progress panel, and the 30-day activity strip.
13. Welcome popover on load (once per local day, Don't show on load, focus trap, reduced motion), with tests for the once-per-day rule and the corner choice.

14. Visual design: the shared core's designed components and the app's theme token map (section 11, Visual design), after screenshots in dark and light at desktop and iPad widths.

When adding these to an app that already has sections 1–11, commit 0 (guides), then 2 for any item types still missing a Complete button, then 12, 13 and 14.

Follow the repo's existing commit style. Do not push unless asked. Do not open a PR unless asked.
