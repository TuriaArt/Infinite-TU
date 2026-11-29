# Fork Decisions Ledger (TuriaArt fork of Infinite)

This file is the source of truth for this fork. Chats die; this ledger does not.
When a chat and this file disagree, this file wins.

## Standing rules

- `docs/DECISIONS.md` is the upstream author's ledger: read for context, **never edit**.
- Every assistant session must, **before its context fills**, append new decisions to this
  file and update `docs/OPEN_FRONTS.md`.
- Fork policy: prefer small, reversible, additive changes; keep upstream merges feasible;
  any change that touches shared layout or platform code starts with a survey of how the
  upstream does it, not with code.
- Reconstructed entries (marked *reconstructed*) were written from owner memory + git
  history because the original session happened before this ledger existed. Trust them,
  but if a detail looks wrong, fix it here and note the fix.

## Ledger

- 2026-11-2x (reconstructed) — Fork policy established: we keep a fork of the upstream
  Infinite app; upstream `docs/DECISIONS.md` is read-only for us; our state lives in
  FORK_DECISIONS.md / FORK_FEATURES.md / OPEN_FRONTS.md.

- 2026-11-2x (reconstructed) — Universal connector: designed as the fork's own bridging
  feature; details in FORK_FEATURES.md.

- 2026-11-2x (reconstructed) — i18n baseline: an upstream CI preflight checks i18n; our
  fork keeps a token baseline to stay green. See `tools/website/token_baseline.json`.

- 2026-11-2x (reconstructed) — Backslash: path handling decision recorded during fork
  work on Windows paths; agent must not re-litigate without reading this entry.

- 2026-11-2x (reconstructed) — driver.sh patch: applied so CI names the real failing
  check (needed to diagnose VIEW2DTEST). Lives in the arena branch; part of the
  "merge arena work to main" front in OPEN_FRONTS.md.

- 2026-11-2x (reconstructed) — Sandbox hazards: noted during agent runs; agent must not
  fight the sandbox, work within it.

- 2026-11-30 — Terminal clipboard fix confirmed in commit `003756e0f` ("Terminal:
  layout-independent Ctrl combos and Windows Terminal-style copy/paste", co-authored by
  arena-agent). Ctrl combos come from the virtual-key path (WM_KEYDOWN -> kInKey), so
  RU/EN layout no longer types letters or diacritics instead of shortcuts; Ctrl+V pastes,
  Ctrl+C/L/D keep ETX/FF/EOT. Right-click follows Windows Terminal: copy over a selection,
  paste on empty space, Shift+right-click keeps the dock menu. Files:
  `src/app/panels/TerminalPanel.cpp`, `src/plugin/shell/ShellViewWin.cpp`.
  NOTE: the commit lives only in the arena branches, not main.

- 2026-11-30 — Owner verified the fix in the field: Ctrl+V pastes AND right-click paste
  works. Follow-up: plain right-click opens the dock menu ("Положение закрепления" /
  "Закрыть терминал") on every click in the field — flagged as a behavior bug, see
  OPEN_FRONTS.md.

- 2026-11-30 — Owner (UX feedback, front): the dock context menu belongs to the terminal
  panel header/tab, not to every right-click inside the text field. Field right-click must
  stay pure Windows-Terminal copy/paste. Second step after the bug fix.

- 2026-11-30 — Owner (UX feedback, front): undocked panels must be able to leave the app
  window and travel to other monitors. Owner has three monitors; current clipping makes
  undocking useless. Likely needs real OS-level windows in the platform layer — survey
  before promising.

- 2026-11-30 — Owner (UX feedback, front): the Terminal is hard-coupled to the agent
  panel — it only opens while the agent panel is open, the agent panel cannot be hidden,
  and resizing the terminal resizes the agent panel. Terminal must be an independent panel.
  Owner uses the terminal standalone, without any agent.
