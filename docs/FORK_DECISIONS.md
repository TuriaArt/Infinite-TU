# FORK_DECISIONS — the fork's memory

Ledger of decisions and confirmed facts for the TuriaArt fork of Infinite-TU.

Rules:
- This file is append-only history: new entries go on top of the entry list; never delete or
  rewrite old entries — fix mistakes by adding a correction entry.
- `docs/DECISIONS.md` is the upstream author's ledger: read for context, never edit.
- Every session (any agent, any chat) must update FORK_DECISIONS.md and OPEN_FRONTS.md before
  the context fills; the owner pastes session summaries into this ledger.
- OPEN_FRONTS.md is worked top-down; a front is closed only when verified in a real build
  (owner field-test or CI green).
- Fork docs live on main: if they are missing in your working branch, run
  `git fetch origin main && git merge origin/main` before starting work.

## Entries

### 2026-11-30 — Owner session (docs bootstrap + terminal verification)
- Fork docs created in docs/ (FORK_DECISIONS.md, FORK_FEATURES.md, OPEN_FRONTS.md). First owner
  commit 84e80e092 pushed to main; git identity configured on the owner's machine
  (turiaart@users.noreply.github.com). Owner now commits locally without the agent.
- Terminal clipboard fix verified in the field: commit 003756e0f ("Terminal: layout-independent
  Ctrl combos and Windows Terminal-style copy/paste") — Ctrl+V and right-click paste both work
  in the owner's build. Files: src/app/panels/TerminalPanel.cpp,
  src/plugin/shell/ShellViewWin.cpp. The commit lives only in arena branches, not main.
- Owner field-test found a behavior bug: plain right-click in the terminal field opens the dock
  menu on every click, contrary to the commit message (see OPEN_FRONTS).
- Owner UX fronts recorded: dock menu belongs in the panel header, not the field; undocked
  panels cannot leave the app window or cross monitor boundaries (owner has three monitors);
  the Terminal is hard-coupled to the agent panel (cannot open without it, the agent panel
  cannot be hidden, resizing the terminal resizes the agent panel).

### 2026-11-29 — Arena agent session (branch arena/44103d12-infinite-tu), from the agent's summary
- Upstream merge: 454aafa merged upstream/main (50d7a67). packs.json keeps both sides' packages:
  tracking, ollama-harness, inpaint.
- Post-merge compile fixes (all errors came with the merge): ceed988 AiSelect.cpp unused
  ModelDir(); ede8c5e NodeParams.h missing <cstddef>; 31d6dcb Rpc.cpp unused index (2 places);
  851f391 Scene2DPaint.cpp six ml includes + a dead variable; bb79ebe -> b7dd0f1
  SelectMaths.cpp:869 MSVC C3493 — final fix is static constexpr without lambda capture
  (accepted by MSVC, clang and gcc; capturing [kCell, kN] fixed MSVC but broke clang
  -Wunused-lambda-capture).
- Design ratchet: upstream code violated two of our fork's checks.
  7e1a660 — the Backslash key (mask overlay in 2D View, View2DPanel.cpp:6010) added to
  LOCAL_KEYS in tools/design/keys_gate.py -> the Shortcut gate step is green.
  9997866 — the PNG saved on the agent's request (View2DPanel.cpp:19990) now builds its path
  via AppPaths::FsPath, and the file-open string was added to ALLOW in check_utf8_paths.py ->
  the "No narrow file opens" step is green; Unicode paths save correctly on Windows.
- CI run 46308172426 @ 9997866: 10 green (Windows x64, Windows ARM64, macOS arm64, Linux
  AppImage x86_64 and aarch64, Linux sanitizers, Linux distro smoke, Platform tests,
  Worker & MCP, Detect platform layers), 3 red (Design ratchet i18n; Linux gcc VIEW2DTEST;
  Linux clang VIEW2DTEST), 1 skipped (Windows x64 theme startup check). Earlier the same day
  all 9 build jobs failed on compilation.
- VIEW2DTEST diagnosis: the [CRASH] label is misleading — it marks any nonzero exit; the test
  itself calls _Exit(1) when a check fails, so it is a failed assertion, not a segfault.
  passed: 63, failed: 1, xfail: 1 (GENSAMPLETEST). Perf is not the cause (perf checks are
  disabled in CI, CI=true). Our edits do not change behavior; the candidates from the merge
  are View2DParityTests.cpp and the mask overlay 45f3cd9e3. The failing check is unknown: the
  log /tmp/infinite_test_VIEW2DTEST.log exists only as a CI artifact, and the sandbox cannot
  download artifacts (also no local X11/GL/Xvfb/apt).
- i18n state: the merge brought new UI strings without translations — 319 missing on each of
  es/de/zh/ja/ru (upstream main carries 415 missing; the base fdb7838 had 0). The check has no
  baseline. Full pass would be about 1600 translations.
- Sandbox notes: .git was externally recreated several times (HEAD reset to fdb7838); each time
  recovered via git fetch + git reset to the branch commit without touching files. Current
  HEAD = 9997866, the working tree is clean and matches GitHub. CI logs are read through
  signed links from the GitHub API.

### Reconstructed — late November (sessions before this ledger existed)
- The terminal clipboard session happened on 2026-11-27 per commit 003756e0f authorship
  (co-authored by arena-agent); the session itself predates the ledger.
- Standing rules agreed with the owner: the fork docs on main are the single source of memory;
  agent session summaries are pasted by the owner into this ledger. The 29.11 summary is the
  first full one — the reconstructed notes below are kept only where they are not covered by
  it, until older chat summaries arrive.
- The owner also mentioned a Google Docs channel: the 29.11 agent offered to post its summary
  there via the google_docs connector (needs the connector enabled in that chat, no re-link).
