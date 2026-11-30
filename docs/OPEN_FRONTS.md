# OPEN_FRONTS.md — Open Work Queue

Work top-down. Re-check each item against reality before starting — earlier items may have been finished by the owner or another agent.

1. **Housekeeping (owner/agent):** cherry-pick 003756e0f (terminal clipboard fix) to main, then `git push`. Check `git log origin/main --oneline -5` first — may already be done. After pushing, verify locally on Windows: Ctrl+V, right-click copy/paste in the Terminal.

2. **Recreate the RPC self-test (F4) — LOW PRIORITY:** commit 2bae719 (name-addressed get_params end-to-end test from arena/05c3862c) is lost — that sandbox died without a push and the object is absent from this clone (`git branch --contains 2bae719 -a` → nowhere). No functionality was affected (F3 RPC pipeline intact). Recreate the test in RunRpcBatchTest when convenient; do NOT block other fronts on it.

3. **Terminal right-click BUG — FIXED 2026-11-30 (commit 9f62145, branch arena/3e317d7b, pushed):** plain right-click is now pure Windows Terminal copy/paste; the dock menu opens only on Shift+right-click (chat panel keeps plain right-click). Awaiting owner field verification before closing.

4. **Linux build broken (run #32, commit 9f62145, 2026-11-30) — BLOCKER, priority above panels:** All five Linux jobs failed: `Linux (gcc)`, `Linux (clang)`, `Linux sanitizers (ASan+UBSan)`, `Linux AppImage (x86_64)`, `Linux AppImage (aarch64)`. `macOS (arm64)` was cancelled; `Windows (x64)` and `Windows (ARM64)` were still in_progress at check time. The exact failing set is identical to CI run #21 (2026-11-29, aborted, logs never retrieved) → this is a **recurrence of the long-standing Linux problem, NOT a regression from the right-click fix**. 9f62145 is a small, logically-contained, field-verified Windows-side change with no new dependencies and no OS-specific compile paths, so it cannot be the cause. **Classification (compile error vs missing dependency vs test) is UNKNOWN** — the agent sandbox cannot fetch GH Actions logs (blob.core.windows.net is network-blocked here; confirmed EOF on `gh api` and SSL_ERROR_SYSCALL on curl). **Owner to provide the run #32 failed-job logs.** Because the break hits every Linux config at once (not a single test), it most likely is a compile error or a missing dependency/toolchain issue rather than a test failure — but do not commit to that until the logs are in. Standing rule: a green main is required, so the Linux build must be fixed first. **Do NOT start the dock-menu/panel work (item 5) or the terminal/agent decoupling (item 7) until this is diagnosed and resolved.**

5. **Dock menu placement (second step after item 3):** move the dock menu to the terminal panel header/tab; the field should never open it.

6. **Floating panels clipped by the app window:** undocked panels cannot cross monitor boundaries (owner has three monitors). Design fix needed in the platform layer — real OS windows vs in-app overlay; survey first, estimate before promising. Acceptance test: a panel can be dragged to another monitor and stays there.

7. **Terminal/agent panel decoupling:** Terminal cannot open without the agent panel, the agent panel cannot be hidden, and resizing the terminal resizes the agent panel. Goal: Terminal is a standalone panel (own open/close, own resize). Inventory how the two panels share layout code before touching anything.

8. **i18n blocks Design ratchet:** 319 missing strings x es/de/zh/ja/ru (~1600 translations); no baseline for the check (fdb7838 had 0 untranslated, upstream main has 415). PROPOSAL (owner decision pending): freeze the baseline at the merge point and translate incrementally; do NOT silently weaken the check.

9. **VIEW2DTEST red on Linux gcc/clang (1 failed, 63 passed):** the [CRASH] label means any nonzero exit, not a segfault; suspects are View2DParityTests.cpp and the mask overlay from 45f3cd9e3. PROPOSAL: patch driver.sh to print [FAIL] lines from /tmp/infinite_test_VIEW2DTEST.log into the job log; then diagnose from the printed check names. Note: the earlier stale-baseline suspect is resolved by the upstream merge (1e5ff8d18). **Distinct from item 4** — this is a single test, while #32 breaks the whole Linux build across all five jobs.

10. **Minor tails:** Backslash needs a row in kShortcuts (HelpWindows.cpp) so it shows in Help and Settings -> Keys; PNG error text uses file.string() — possible Unicode path garbling on Windows in the error message.
