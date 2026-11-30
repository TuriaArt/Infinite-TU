# FORK_FEATURES.md — Fork Features Registry

What our fork adds or adapts on top of upstream (merge-base 51593e2; upstream/main = 50d7a67 as of 2026-11-29).
Status values: arena-only = in arena branches, not merged to main; merged-to-main via cherry-pick/merge is stated explicitly.

| ID | Feature | Commit(s) | Files | Status |
|----|---------|-----------|-------|--------|
| F1 | Fork registry docs (FORK_DECISIONS.md, FORK_FEATURES.md, OPEN_FRONTS.md) | 84e80e092..fd9366927 | docs/ | on main |
| F2 | SearchPathW fix (6-arg signature, processenv.h) | 8ed29cc | platform search-path code | arena-only |
| F3 | Tool-calls RPC pipeline: ResolveNode numeric index + node names (@ring, ring#2), ResolveNodeField expansion {dst\|index\|node\|target\|id}; verbs get_params, set_param, delete_node, set/get_node_position, import, fit_view_node, focus, expand_node, auto_wire_inputs, set_bypass, set_expr/bind_mod/unbind_mod, reset_param | 8ed29cc, fdb7838 | src/app/graph/Rpc.cpp, src/app/graph/RpcTerminal.cpp | arena-only; standalone TU-tests PASSED |
| F4 | RPC self-test: end-to-end name-addressed get_params (@ring) in RunRpcBatchTest (MiscTests.cpp); checks real value "1 0 0", bare name, pinned @ring#index, unknown-name errors | 2bae719 | tests (MiscTests.cpp) | LOST, to be recreated — was a local-only test in the 05c3862c sandbox; that sandbox died without a push, so the commit is unrecoverable from this clone. Test-only; no production functionality was affected (F3 RPC pipeline is intact). Recreate the self-test when convenient. |
| F5 | Upstream merge (50d7a67) + merge compile fixes: AiSelect.cpp (ModelDir), NodeParams.h (<cstddef>), Rpc.cpp (unused index), Scene2DPaint.cpp (core/ml includes, dead var), SelectMaths.cpp (MSVC C3493 -> static constexpr, no capture) | 454aafa; ceed988, ede8c5e, 31d6dcb, 851f391, b7dd0f1 | see per-commit | arena-only (branch arena/44103d12) |
| F6 | Design ratchet: Backslash (2D mask overlay) in LOCAL_KEYS | 7e1a660 | tools/design/keys_gate.py | arena-only |
| F7 | Agent-requested PNG saves via AppPaths::FsPath + open-file string in check_utf8_paths ALLOW (fixes Windows Unicode paths) | 9997866 | src/app/panels/View2DPanel.cpp, tools design check | arena-only |
| F8 | Terminal clipboard fix: layout-independent Ctrl combos (WM_KEYDOWN -> kInKey), Ctrl+V paste, Ctrl+C/L/D keep ETX/FF/EOT; Windows Terminal-style right-click; self-test paste mode. Known bug: plain right-click opens the dock menu | 003756e0f | src/app/panels/TerminalPanel.cpp, src/plugin/shell/ShellViewWin.cpp | arena-only; owner-verified; right-click bug open |

Notes:
- Upstream also fixed our stale baseline on its side: 1e5ff8d18 (baseline regenerated), 72a0409c5 (named source outputs) — arrived with the 454aafa merge.
- CI as of 9997866 (run 46308172426): 10 green, 3 red (i18n, VIEW2DTEST gcc, VIEW2DTEST clang), 1 skipped (Windows x64 theme startup check).
