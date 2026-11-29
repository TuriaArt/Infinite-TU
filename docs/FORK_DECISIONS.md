# Fork decisions

The owner's standing decisions for the Infinite-TU fork. Newest first.
This file is fork-only. docs/DECISIONS.md belongs to the upstream author — read it for
context, never edit it. Every session must update this file and docs/OPEN_FRONTS.md at
the end of the session (before context fills up).

## Working policy
- 2026-11-30 Owner: fork policy — from upstream we take only what we lack (bugfixes, new
  capabilities). Fork-owned features stay ours, are never redesigned to match upstream, and do
  not touch upstream's core logic. Upstream's code owns the core behavior; we add around it.
- 2026-11-30 Owner: never guess whether upstream has a feature — check the registry in
  docs/FORK_FEATURES.md, or verify in the code. Ask only when the code cannot answer.
- 2026-11-30 Owner: conformance-gate failures on upstream code with a small, safe,
  behavior-preserving fix: apply directly and note in the report (e.g. narrow file opens).
  Behavioral or semantic failures (like VIEW2DTEST): report and stop, wait for a ruling.
- 2026-11-30 Owner: agent sessions must keep docs/FORK_DECISIONS.md and docs/OPEN_FRONTS.md
  current. The 2026-11-25..29 gap was chat-only; it is backfilled here by the owner.

## Fork features and UI
- 2026-11-30 Owner: the "Свой агент" panel is a universal OpenAI-compatible provider connector
  (fork-only; upstream ships only cloud providers). Rules: provider is detected from the base
  URL (known local ports 11434/1234/8080 → Ollama/LM Studio/llama.cpp; otherwise remote);
  Model ID is an output filled by choosing from the model list, never a required input;
  the model-list action auto-launches known local servers or a user-supplied start command
  (optional preset field); the connection row is status-only. Ollama is one preset, not a
  special case — no UI logic may reference Ollama by name.
- 2026-11-30 Owner: known defects of the current panel (to fix): «Проверить»/«Запустить
  Ollama» overlap in the same rect in the «Соединение» row and neither is clickable (both
  presets); «Просмотр моделей» is a silent no-op when Model ID is empty because validation
  blocks before the models call (confirmed on OpenRouter with a valid key and URL).

## Gates, CI and diagnostics
- 2026-11-30 Owner: i18n missing strings are ratcheted per language from a baseline
  (319 missing at the fdb7838 merge — upstream's own debt; upstream main is red at 415).
  The gate fails only on a count above baseline. Fork-added UI strings are translated,
  never baselined.
- 2026-11-30 Owner: the upstream Backslash key is registered in keys_gate LOCAL_KEYS only
  (tools/design/keys_gate.py); it stays undocumented in kShortcuts so upstream's table is
  untouched. Trade-off accepted: "" is invisible in Help and Settings → Keys. Revisit only
  if the author documents it upstream.
- 2026-11-30 Agent (owner approved): driver.sh prints failing [FAIL] check names after a
  [CRASH] exit (plus the sDockOk state) so VIEW2DTEST failures are visible in CI logs.
  Diagnostic only, no exit-code change. Note: [CRASH] in driver.sh means any non-zero exit,
  not a segfault.
- 2026-11-30 Owner: the sandbox cannot build/run VIEW2DTEST (no X11/GL/ALSA headers, no
  apt, no cmake/ninja) — CI is the only lab for it.

## Environment hazards
- 2026-11-30 Owner: the sandbox ".git may be recreated externally" is a known hazard.
  After any suspicious git state: check HEAD, recover via `git reset FETCH_HEAD` (or
  `git fetch origin <branch>` and reset to it), never touch the working tree. Recovered
  twice (2026-11-29/30); commits 7e1a660 and 9997866 survived intact.

## Closed fronts
- 2026-11-30 static constexpr without capture: confirmed green on all toolchains
  (MSVC x64 + ARM64, clang macOS + AppImage x2, gcc, sanitizers) — front closed.
- 2026-11-30 View2DPanel.cpp:19995 narrow open: fixed as conformance (commit 9997866) —
  AppPaths::FsPath used because `file` is fs::path (FsPath takes const std::string&);
  path construction switched from ANSI-capable fs::path(string) to FsPath; the literal
  ofstream line allowlisted in scripts/check_utf8_paths.py. CI green on the check.
- 2026-11-30 keys_gate Backslash (commit 7e1a660): registered in LOCAL_KEYS, Shortcut gate
  green (250 documented rows, 0 undocumented). GATE_FILE actual path is tools/design/
  keys_gate.py, not .github/scripts/ as first assumed.
