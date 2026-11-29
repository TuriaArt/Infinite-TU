# OPEN_FRONTS — work queue (top-down)

## Owner-run housekeeping (no agent needed)
1. Bring 003756e0f (terminal copy/paste) to main: cherry-pick locally — `git fetch origin`,
   `git cherry-pick 003756e0f`, `git push`, then rebuild and confirm right-click paste in a
   main build. This front closes automatically once the arena branch merges to main.

## Agent work (fresh chat; merge origin/main into your branch first)
2. Terminal right-click bug: plain right-click opens the dock menu (Положение закрепления /
   Закрыть терминал) on every field click; expected Windows-Terminal behavior is copy over a
   selection / paste on empty space, with the dock menu only on Shift+right-click. Small and
   field-verified — good first task.
3. Move the dock menu to the terminal panel header/tab; the field right-click must never open
   it. Second step of the same redesign, after front 2.
4. Undocked panels are clipped by the app window and cannot cross monitor boundaries. Survey
   the platform layer first (real OS windows vs in-app overlay), estimate before code.
   Acceptance test: the owner's three-monitor setup.
5. Terminal/agent panel decoupling: the Terminal cannot open without the agent panel, the agent
   panel cannot be hidden, resizing the terminal resizes the agent panel. Goal: the Terminal is
   a standalone panel. Survey the shared layout code before touching anything.

## Needs an owner decision (propose options, do not implement unilaterally)
6. i18n blocks the Design ratchet: 319 missing lines per language, 5 languages (about 1600
   translations); upstream main carries 415 missing; the base fdb7838 had 0; the check has no
   baseline. Options: (a) a full translation pass; (b) relax or baseline the gate.
   PROPOSAL: fix the baseline at the merge commit so new strings are tracked as a delta, then
   translate incrementally. Owner confirms.
7. VIEW2DTEST (Linux gcc + clang, 1 failed check, 63 passed, 1 xfail GENSAMPLETEST): identify
   the failing check by patching driver.sh to print the [FAIL] lines from
   /tmp/infinite_test_VIEW2DTEST.log into the CI job log. PROPOSAL: do it as one small change;
   candidates to watch are View2DParityTests.cpp and the mask overlay 45f3cd9e3.

## Small tails (non-blocking)
- The Backslash shortcut is in LOCAL_KEYS only, so it is invisible in Help and Settings ->
  Keys; needs a kShortcuts row (HelpWindows.cpp).
- The agent-saved PNG error text uses file.string(); a Unicode path on Windows may be mangled
  in the error message (rare case, deliberately skipped on 29.11).
