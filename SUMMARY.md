# Session Summary — life-stages

Last updated: 2026-12-31 — legal pages, SEO statics, a11y pass (local only, not yet deployed;
neither is the 2026-07-17 work). Everything through the guided tour is live on prod.

## Where prod stands

| | URL | Status |
|---|---|---|
| **Production** | https://life-stages-90806.web.app | Latest build: AI + editorial redesign + delight/polish. |
| **Legacy archive** | https://life-stages-90806.web.app/legacy.html | Old single-file app, frozen. |

Backend is deployed: 3 Cloud Functions (Node 22), Firestore + Storage rules released. The user
pushes commits via **GitHub Desktop** (the terminal here has no git auth). Tell them the pending
commit count each session: `git rev-list --count origin/main..HEAD`.

## Session 2026-12-31 — launch checklist: legal pages, SEO, a11y (NOT yet deployed)

1. **Privacy policy + Terms** at `/privacy.html` and `/terms.html` (static, editorial look),
   written against the code. Linked from Settings and the welcome screen ("By signing in you
   agree…"). SW denylist + Hosting rewrites so `/privacy` and `/terms` also resolve.
2. **SEO/sharing**: meta description, canonical, Open Graph/Twitter tags, 1200×630 `og-image.png`,
   `robots.txt` (disallows `/legacy.html`), `sitemap.xml`, PNG favicon fallback.
3. **Accessibility**: every visible form control now has an accessible name (Settings/Goals fields
   are real `<label>`s), icon-only buttons have `aria-label`, journal photos have alt text.
4. **Truth fix**: Settings called the lifestyle inputs "only on this device" — they sync to the
   user's cloud doc. Copy corrected.
5. **Found, not fixed** — contrast: `--ink-faint` (2.4:1) and `--accent` as text (3.75:1) fail
   WCAG AA on cream; fixing needs a visible palette change. `deleteJournalPhoto` is never called,
   so removed photos stay in Storage. No in-app account deletion (policy offers email).

## Session 2026-07-17 — mobile scaling fixed for real + field validation (NOT yet deployed)

1. **Off-center/zoom bug root-caused**: the `.with-atmosphere::before` orb (460px, `right:-120px`)
   widened the document to 485px on a 375px phone; the earlier `overflow-x:hidden` only masked it.
   Fixed at the source (`overflow-x: clip` on `.with-atmosphere` + `.container`, which also clips
   the transient page-slide widening). Body scrollWidth now exactly = viewport.
2. **Mobile nav restructured**: brand + gear + sign-in on row 1, tab strip full-width below with
   all five tabs visible — "Progress" used to be silently clipped off-screen (hidden-scrollbar
   overflow). Sign-in button shortens to "Sign in" ≤640px.
3. **App-wide field validation** (`lib/validate.ts`, 24 tests + global `.invalid`/`.field-error`
   in app.css): wrong values turn red + disable submit; blank allowed. Wired: welcome wizard (DOB,
   kids), Settings (draft-buffered DOB/kids/sleep/longevity — invalid never reaches stores), Goals
   (age, target date, best/hardest year), Cashflow (amount/date/budget editor), Savings, Giving,
   Daily check-in (was silently dropping out-of-range values while flashing "Logged ✓"), Composer
   date. Global `button:disabled` opacity. 350 tests, 0 type errors, clean build.

## Session 2026-07-16 — app icon fix + first-time tour (deployed to prod)

1. **PWA icon fixed** — the user's new icon.svg was committed at the legacy root path; copied to
   `frontend/public/`, plus generated `apple-touch-icon.png`/`icon-192`/`icon-512` (iOS ignores
   SVG manifest icons entirely). Re-add to home screen to see it. Note: this deploy also took the
   budget-first work to prod.
2. **First-time app tour (guided walkthrough)** — `stores/tour.ts` + `shared/AppTour.svelte`:
   a bottom-docked coach card that *navigates the real pages* — 9 stops (Today ×3 incl. a full
   wealth-assessment explainer, Journal, Goals ×2, Finance ×2, Progress + swipe tip) — scrolling
   to and ringing each section via `data-tour` anchors (missing anchor degrades to scroll-top).
   An invisible shield keeps steps in sync. Auto-opens once on the blank→initialized transition;
   `tourSeen` device-local; replayable from Settings; arrows/Esc. Gotcha: the coach centers via
   auto margins, not transform (svelte fly overrides inline transforms).
3. **AI milestone suggestions grounded** — prompt now feeds habits/books/journal-snippets/
   completed goals, requires a `basedOn` fact per suggestion (shown as "From your life: …"),
   clamps ages to +1..+5yr, bans cliché goals, temperature 0.7. 329 tests, checks clean.

## Session 2026-07-15 — budget-first Finance + rituals removed (deployed to prod)

1. **Rituals retired** — RitualsSection deleted; `rituals` store/cloud round-trip stays
   read-tolerant; `ritual-first` badge removed; .ics export passes `rituals: []`.
2. **Net worth retired** — NetWorthSection + sparkline deleted; data read-tolerant; peak stays
   in Personal Bests. **Giving target re-anchored to 10% of annualized income** (`annualizeIncome`
   from the cash-flow log). Savings rate now computed from actuals (`actualSavingsRate`, trailing
   3 months); savings-goal progress = Savings-category logs since goal creation (`savedTowardGoal`).
   Financial behavioral scoring re-anchored to budgeting activity; nw badges → `budget-first`/
   `budget-three`.
3. **Monthly Budget** — `BudgetPlan` (expected income + per-category targets, persisted +
   cloud-synced); CashflowSection is now budget-vs-actual: per-category bars turn terracotta→red
   when over, income-vs-expected + left-to-spend header, "Savings" is a first-class category.
4. **AI budget coach** (`BudgetCoach.svelte` in the budget section) — `adviseOnBudget` sends
   month summaries + category totals only (never notes/recipients); returns observations,
   per-category recommendations, and a suggested plan with one-tap "Use as my budget". Unlocks
   once a prior month has data; signed-in only; cached locally (`latestBudgetAdvice`).
   320 tests, 0 type errors, clean build.

## Earlier 2026-07-15 sessions (all deployed; details in git history)

- **Journal reorg + cash-flow tracker** — FutureLetters UI removed (stores stay read-tolerant);
  JournalPulse slimmed; `CashflowEntry` model + hand-rolled 6-month chart; milestones gained
  optional `emoji`.

- **Today de-bloat + icons + swipe** — TexturePanel/GoodNews/DimensionCards removed (Stage
  pruned to {range,name,poetic}); hand-rolled `WealthIcon`/`FlameIcon` replaced decorative
  emojis; touch swipe between TAB_PAGES with directional slide (`lib/swipe.ts`).
- **Delight + UI polish** — hand-rolled confetti, toast system, habit celebrations
  (milestones [7,30,100,365], session double-toast guard), achievement unlock toasts
  (device-local seen store + isApplyingCloud guard), TodayHabitsCard, radius tokens +
  global `.module-section`/`.btn`, legacy-palette purge, focus rings, reduced-motion gating.
  Deferred: wealth white-glass surfaces, AuthPill Google hexes, broader transition sweep.

## Owed by the user (console only — Claude can't do these)

1. ✅ **AI Studio billing — DONE.**
2. **App Check — enforcement pending.** Secret registered, token 400s resolved. Confirm "verified"
   in App Check → APIs Metrics, then enforce for Firestore/Storage/AI Logic. **Don't enforce before
   tokens verify** or prod (incl. AI) breaks.
3. **Firestore PITR / scheduled backups** — optional; recommended.

## Design decisions (don't relitigate)

- **One editorial palette, no theme switcher.** Colours/fonts are CSS vars in `app.css`.
- **No chart library** — hand-rolled SVG radar; confetti is hand-rolled canvas for the same reason.
- **Tasteful delight, not gamification** — no XP/levels/guilt. Celebrations fire only on genuine
  user-caused transitions; achievement "seen" state is device-local by design (see notifier header).
- **Cloud sync = `users/{uid}` doc, `setDoc(merge:true)`;** persisted state flows through
  `stores/persisted.ts`; migration logic lives in each store's `setFromCloud`.
- **AI output is never trusted** (normalized) and **never in the snapshots buffer**; insights local.
- **AI runs on the Gemini Developer API, not Vertex** (`gemini-3.5-flash`; AI Studio billing).

## Known gaps / backlog

- **In-app "delete my account"** (doc + snapshots + versions + Storage photos + auth user) —
  stores increasingly expect it; the privacy policy currently offers deletion by email.

- **App Check enforcement not yet on** — AI calls unprotected from billing abuse until then.
- **Mobile polish** — audit pages at 375px (hero h1, composer-meta wrap, radar grid).
- **In-app version-restore UI** — callables deployed but not surfaced.
- **TodayWealth** renders full results inline; a collapsed summary would be nicer.
- **Deferred Blaze features** — email-send digests, BigQuery export.

## Improvement loop

`improvement-loop/` holds a scored `BACKLOG.json`, ideas inbox, and an email-digest loop (3 scheduled
tasks). See `improvement-loop/LOOP.md`. The scheduled sandbox can't build/test/deploy — that happens
in an interactive Mac session.

## Where to start each session

1. Read `CLAUDE.md` (architecture + conventions) and this file.
2. `git status` + `git rev-list --count origin/main..HEAD` for unpushed state.
3. `preview_start name="frontend-dev"` for the dev server.
4. Confirm with the user what they want *before* coding; deploy preview-channel-first for big changes.
