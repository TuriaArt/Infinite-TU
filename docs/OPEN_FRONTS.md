# Open Fronts

Work queue for the fork. Work top-down. Check off (mark DONE with a date) when closed.

- [ ] **Merge arena work to main.** The terminal clipboard fix (003756e0f) and the
  driver.sh CI patch live only in the arena branches (arena/44103d12-infinite-tu,
  arena/05c3862c-infinite-tu), not main. Local Windows builds from main do not have them.
  Preferred: `git fetch origin && git cherry-pick 003756e0f` for the terminal fix; the big
  2026-11-29 merge (ML code, ~72k lines) rides to main separately.

- [ ] **Terminal BUG: plain right-click opens the dock menu.** Commit 003756e0f promises:
  plain right-click over a selection copies, on empty space pastes, dock menu only on
  Shift+right-click. Owner-verified behavior: the dock menu ("Положение закрепления" /
  "Закрыть терминал") opens on EVERY plain right-click in the field. Fix
  src/app/panels/TerminalPanel.cpp so field right-click behaves like Windows Terminal.
  Good first task for a new agent session.

- [ ] **Terminal: move the dock menu to the panel header/tab.** Second step after the bug
  fix: "Положение закрепления"/"Закрыть терминал" should live on the panel/tab header, and
  plain right-click in the field must never open it.

- [ ] **Panels: floating (undocked) panels are clipped by the app window.** They cannot
  cross monitor boundaries. Owner has three monitors. Needs a survey of the platform layer
  (real OS windows vs in-app overlay) BEFORE code; estimate first.

- [ ] **Terminal/agent panel decoupling.** Terminal cannot open without the agent panel,
  the agent panel cannot be hidden, and the terminal resize actually resizes the agent
  panel. Goal: Terminal is a standalone panel (own open/close, own resize). Inventory how
  the two panels share layout code before touching anything.
