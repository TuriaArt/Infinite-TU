# OPEN_FRONTS.md — Open Work Queue

Work top-down. Re-check each item against reality before starting — earlier items may have been finished by the owner or another agent.

1. **Housekeeping (owner/agent):** cherry-pick 003756e0f (terminal clipboard fix) to main, then `git push`. Check `git log origin/main --oneline -5` first — may already be done. After pushing, verify locally on Windows: Ctrl+V, right-click copy/paste in the Terminal.

2. **Recreate the RPC self-test (F4) — LOW PRIORITY:** commit 2bae719 (name-addressed get_params end-to-end test from arena/05c3862c) is lost — that sandbox died without a push and the object is absent from this clone (`git branch --contains 2bae719 -a` → nowhere). No functionality was affected (F3 RPC pipeline intact). Recreate the test in RunRpcBatchTest when convenient; do NOT block other fronts on it.

3. **Terminal right-click BUG — FIXED 2026-11-30 (commit 9f62145, branch arena/3e317d7b, pushed):** plain right-click is now pure Windows Terminal copy/paste; the dock menu opens only on Shift+right-click (chat panel keeps plain right-click). Awaiting owner field verification before closing.

4. **Linux build broken (run #32) — CLOSED 2026-11-30 as branch desync (resolved by merges 39074035c + 59911a747):** All five Linux jobs failed on run #32 (commit 9f62145); the failing set matched CI run #21 exactly. Root cause was **branch desync, not a regression**: my branch (9f62145) was forked from fdb7838 *before* the arena/44103d12 build-fix series (31d6dcb, 851f891, b7dd0f1, ceeed98, ede8c5e, …), so it lacked them. RESOLVED by the owner merging both arena branches into main — 39074035c (arena/44103d12: build fixes, F3 RPC, LocalProtocol harness, i18n lang/*.tsv + Noto fonts) and 59911a747 (arena/3e317d7b: right-click fix + registry docs; registry conflicts resolved in favour of my versions). CI run #33 (39074035c) confirmed the **Linux BUILD is green** — `Linux sanitizers (ASan+UBSan)`, `Linux AppImage (x86_64)`, `Linux AppImage (aarch64)` and `Linux distro smoke` all succeeded — and the only reds are the **known** ones (`Design ratchet` = i18n, `Linux (gcc)`/`Linux (clang)` = VIEW2DTEST). Run #34 (59911a747) was still queued behind #33 at closing time; its Linux result is already determined by #33 (identical build fixes) plus a Windows-only right-click change, so it cannot regress Linux — formal per-job result will be appended when #34 lands. Owner field verification (rule 6) still applies. The dock-menu/panel and terminal/agent work (items 5 and 7) are now unblocked.

5. **Dock menu placement (second step after item 3):** move the dock menu to the terminal panel header/tab; the field should never open it.

6. **Floating panels clipped by the app window:** undocked panels cannot cross monitor boundaries (owner has three monitors). Design fix needed in the platform layer — real OS windows vs in-app overlay; survey first, estimate before promising. Acceptance test: a panel can be dragged to another monitor and stays there.

7. **Terminal/agent panel decoupling:** Terminal cannot open without the agent panel, the agent panel cannot be hidden, and resizing the terminal resizes the agent panel. Goal: Terminal is a standalone panel (own open/close, own resize). Inventory how the two panels share layout code before touching anything.

8. **i18n blocks Design ratchet:** 319 missing strings x es/de/zh/ja/ru (~1600 translations); no baseline for the check (fdb7838 had 0 untranslated, upstream main has 415). PROPOSAL (owner decision pending): freeze the baseline at the merge point and translate incrementally; do NOT silently weaken the check.

9. **VIEW2DTEST red on Linux gcc/clang (1 failed, 63 passed):** the [CRASH] label means any nonzero exit, not a segfault; suspects are View2DParityTests.cpp and the mask overlay from 45f3cd9e3. PROPOSAL: patch driver.sh to print [FAIL] lines from /tmp/infinite_test_VIEW2DTEST.log into the job log; then diagnose from the printed check names. Note: the earlier stale-baseline suspect is resolved by the upstream merge (1e5ff8d18). **Distinct from item 4** — this is a single test, while #32 breaks the whole Linux build across all five jobs.

10. **Minor tails:** Backslash needs a row in kShortcuts (HelpWindows.cpp) so it shows in Help and Settings -> Keys; PNG error text uses file.string() — possible Unicode path garbling on Windows in the error message.
