# FORK_FEATURES — what the fork adds over upstream

Registry of fork-side features and adjustments. Format: feature | where it lives | status.
Upstream-merged functionality (ML models, Scene2D work, packs, website) is NOT listed here —
that belongs to upstream; this file tracks only what is ours.

| Feature | Where | Status |
|---|---|---|
| Layout-independent terminal Ctrl combos; Windows-Terminal-style copy/paste (right-click: copy over selection, paste on empty space; Shift+right-click: dock menu) | src/app/panels/TerminalPanel.cpp, src/plugin/shell/ShellViewWin.cpp | 003756e0f, arena branches only; verified in the field; right-click bug open (front 2) |
| Backslash key for mask overlay in 2D View, registered in the Shortcut gate | View2DPanel.cpp:6010, tools/design/keys_gate.py (LOCAL_KEYS) | 7e1a660; not yet in kShortcuts (HelpWindows.cpp) — small tail |
| Agent-saved PNG goes through AppPaths::FsPath; the file-open string is whitelisted in the UTF-8 paths check | View2DPanel.cpp:19990, tools (check_utf8_paths.py) | 9997866, gate green |
| Design ratchet for our fork (keys gate, no-narrow-file-opens, i18n) | tools/design/, CI preflight | Active; i18n step red on the 29.11 run (front 6) |
| driver.sh test-log patching (print [FAIL] lines into the CI job log) | tools/ CI scripts | Planned (front 7) |
| Universal external connector (e.g. google_docs) as an extra session channel | agent chat settings | In use; owner enables per chat |
