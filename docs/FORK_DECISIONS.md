# FORK_DECISIONS.md — Fork Ledger

Owner: TuriaArt (Olga). Fork of n1m21n/Infinite at merge-base 51593e2.
This file is the fork's memory across sessions and chats.

## Standing rules
1. This file, FORK_FEATURES.md and OPEN_FRONTS.md are the fork's source of truth. Chat history is not; assume the next chat has no memory.
2. docs/DECISIONS.md is the upstream author's ledger: read for context, never edit it.
3. At the end of every session, before context fills, update FORK_DECISIONS.md and OPEN_FRONTS.md and push.
4. Fork docs live on main. If they are missing in a working branch: `git fetch origin main && git merge origin/main`.
5. Before touching upstream-shared code, survey how upstream does it and record the decision here.
6. Owner verifies fixes in the field before a front is closed.

## Journal

### 2026-11-29, 02:12 — Session arena/05c3862c: RPC tool-calls pipeline, baseline mystery, upstream scouting (before the upstream merge)
Date from the owner's screenshot of that chat (timestamp 29 Nov 2026 02:12); this session ran before the upstream merge the same day.

Completed:
- SearchPathW fix (6-argument signature, processenv.h) — CI run #20 green. Commit 8ed29cc.
- Tool-calls pipeline fixes, commit fdb7838 (pushed to the arena branch): on the receiving side ResolveNode (Rpc.cpp) now accepts a numeric index and node names (@ring, ring#2); ResolveNodeField (RpcTerminal.cpp) expands object fields {dst|index|node|target|id}. Connected: get_params, set_param, delete_node, set/get_node_position, import, fit_view_node, focus, expand_node, auto_wire_inputs (Rpc.cpp); set_bypass, set_expr/bind_mod/unbind_mod, reset_param (RpcTerminal.cpp). Standalone TU-tests PASSED. Prompts and @-addressing intentionally untouched (agreed with owner).
- Baseline byte-diff root cause found: the diff is 38 lines, all aud-lines. Baseline (tests/headless/names/patch_1.canonical.inf) has 3 fields; the writer (Patch.cpp:317) writes 4 (+srcOutput). srcOutput was added in commit 51593e2 — the same commit that created the baseline — so the baseline is stale, not a regression. No unordered containers in the Write path (writer walks a std::vector; PatchSchema.cpp uses std::map); the record order was never changed since 51593e2.
- Self-test, end-to-end name-addressed get_params: commit 2bae719, LOCAL ONLY, NOT PUSHED. Adds a block to RunRpcBatchTest (MiscTests.cpp): create Ring -> set_param fillColor=1 0 0 -> get_params with node:"@ring" -> checks the real value "1 0 0" (plus bare name, pinned @ring#index, unknown-name errors).
- Upstream scouting: remote upstream = n1m21n/Infinite.git, upstream/main = 50d7a67, merge-base = 51593e2. At that moment origin/main stood on the merge-base: no new upstream-only commits, no conflicts or overlap with our @-addressing/tool-calls (Rpc.cpp) work. Upstream baseline patch_1 untouched (same stale writer state as ours). The merge was deferred at the owner's request — nothing merged, pushed or changed that night.

Resolution status at folding time (2026-11-30):
- Stale baseline: resolved by the upstream merge on 2026-11-29 (1e5ff8d18 regenerated the baseline upstream, 72a0409c5 added named source outputs) — our manual regeneration is unnecessary.
- CI run #21 (on fdb7838) was aborted by the owner; job failures were never diagnosed. PREVIOUSLY marked "dead, superseded by later green runs" — that was WRONG: the identical Linux job-failure set recurred in run #32 (2026-11-30, commit 9f62145). Run #21 is a long-standing Linux build problem, not resolved. Superseded by OPEN_FRONTS item 4 (Linux build broken).
- Still alive: 2bae719 is not pushed (see OPEN_FRONTS.md); end-to-end Ollama verification ("what fill value does @ring have") was never run in the GUI — owner-side task.

Agent's technical notes / dead ends (kept so the next agent does not rediscover them):
- `gh run rerun-jobs` is not a command; correct form is `gh run rerun --job <id>`.
- Never job-rerun while another run is in_progress: rerunning #15 once cancelled a live run (RERUN-CANCELLATION).
- CI logs are unreachable from the agent sandbox: `gh run view --log-failed` -> EOF; API logs -> 302 to blob.core.windows.net (blocked). Get log tails from the owner.
- Full local build impossible in the sandbox (wayland-scanner/X11/onnxruntime/gl3.h, no mingw). Only standalone TU-tests and the headless canonicalize driver over core files work.
- std::bad_function_call in the canon driver -> solved: driver without Validate (Read -> Resolve -> Write).
- external/stb/stb_image.cpp does not exist (header-only); stb_stub.cpp with STB_IMAGE_IMPLEMENTATION/STB_IMAGE_WRITE_IMPLEMENTATION is linked instead.
- edit_file with escaped newlines/quotes writes literal \" — the reliable way is a python3 script.
- Push rejected (remote had 10 commits) -> stash + rebase -> fdb7838; stash content already in remote -> git stash drop.
- .git was recreated externally several times (HEAD rolled back to fdb7838); restored each time via git fetch + reset on the branch commit without touching files.

### 2026-11-29 — Session arena/44103d12: upstream merge day (from the agent's summary)

The merge:
- 454aafa — merged upstream/main (50d7a67). packs.json keeps packages from both sides: tracking, ollama-harness, inpaint.

Compile errors, all introduced by the merge:
- ceed988 — AiSelect.cpp: unused ModelDir()
- ede8c5e — NodeParams.h: missing <cstddef>
- 31d6dcb — Rpc.cpp: unused variable index (2 places)
- 851f391 — Scene2DPaint.cpp: 6 include core/ml/* ("Ml" has not been declared) + dead variable n
- b7dd0f1 — SelectMaths.cpp:869 MSVC C3493. Two attempts: capturing [kCell, kN] fixed MSVC but broke clang (-Wunused-lambda-capture); final form — static constexpr without capture, accepted by MSVC, clang and gcc.

Design ratchet (upstream code violating our fork checks):
- 7e1a660 — Backslash key (mask overlay in 2D View, View2DPanel.cpp:6010) added to LOCAL_KEYS in tools/design/keys_gate.py. "Shortcut gate" step green.
- 9997866 — the PNG saved by agent request (View2DPanel.cpp:19990) now builds its path via AppPaths::FsPath; the open-file string added to ALLOW in check_utf8_paths.py. "No narrow file opens" green; Windows Unicode paths now save correctly.

Last CI run (46308172426, commit 9997866):
- success (10): Windows x64, Windows ARM64, macOS arm64, Linux AppImage x86_64, Linux AppImage aarch64, Linux sanitizers (ASan+UBSan), Linux distro smoke, Platform tests, Worker & MCP, Detect platform layers.
- failure (3): Design ratchet (i18n), Linux gcc (VIEW2DTEST), Linux clang (VIEW2DTEST).
- skipped (1): Windows x64 theme startup check.
- In the morning all 9 build jobs failed on compilation; all fixed during the session.

Awaiting owner decisions (recorded as PROPOSALs in OPEN_FRONTS.md):
1. i18n blocks Design ratchet: 319 missing strings x es/de/zh/ja/ru (~1600 translations). Baseline for the check does not exist; on fdb7838 there were 0 untranslated, in upstream main there are 415. Options: translate all now, or freeze the baseline at the merge point and translate incrementally.
2. VIEW2DTEST red on Linux gcc and clang: 63 passed, 1 failed, xfail 1 (GENSAMPLETEST). The [CRASH] label is misleading — the test calls _Exit(1) whenever a check fails; it is a failed check, not a segfault. Perf is not the culprit (CI disables perf). Our changes do not affect the behavior; prime suspects are View2DParityTests.cpp and the mask overlay from 45f3cd9e3. Which check fails is unknown; the log lives only in CI artifacts. Proposal: patch driver.sh to print [FAIL] lines from /tmp/infinite_test_VIEW2DTEST.log into the job log.

Minor tails (not blocking):
- Backslash is only in LOCAL_KEYS, so it is invisible in Help and Settings -> Keys; needs a row in kShortcuts (HelpWindows.cpp).
- In the same handler, PNG file.string() in the error text may mishandle Unicode paths on Windows. Rare; left untouched.

### 2026-11-27 — Terminal clipboard fix (commit 003756e0f; owner-verified 2026-11-30)
Commit message: "Terminal: layout-independent Ctrl combos and Windows Terminal-style copy/paste".
- Ctrl combinations are taken from the virtual-key path (WM_KEYDOWN -> kInKey), so they no longer depend on the keyboard layout: the WM_CHAR character for Ctrl+C/V/... never enters the input stream (AltGr still composes). Fixes the RU-layout bug where Ctrl+V/C/L/D typed Cyrillic letters.
- Ctrl+V pastes from the clipboard; Ctrl+C/L/D keep their ETX/FF/EOT control characters.
- Right-click follows Windows Terminal: over a selection it copies at once without a menu, on empty space it pastes; Shift+right-click keeps the dock menu as the fallback path.
- Terminal self-test gains a paste mode driving Ctrl+V through the ImGui input and checking the pty output.
- Files: src/app/panels/TerminalPanel.cpp (+63), src/plugin/shell/ShellViewWin.cpp (+7). Co-authored-by: arena-agent.

Disposition: the commit lives only in the arena branches (arena/44103d12-infinite-tu, arena/05c3862c-infinite-tu), NOT in main. Local main builds do not contain it — that is why the owner originally believed the fix "was not made".

Owner verification (2026-11-30): Ctrl+V and right-click paste both work in the owner's arena build. Owner retest: plain right-click over a selection still opens the dock menu — recorded as a behavior bug in OPEN_FRONTS.md.

### 2026-11-30 — Owner session: field verification and UX feedback
- Terminal clipboard fix verified in the field (see above).
- UX feedback recorded as fronts:
  1. The dock context menu ("Положение закрепления" / "Закрыть терминал") must belong to the terminal panel/tab header, not to every right-click inside the text field. Field right-click must stay pure Windows-Terminal copy/paste (the menu currently opens on every plain right-click — bug).
  2. Undocked panels cannot leave the app window or travel to other monitors (owner has three); they clip at the app border, which makes undocking pointless on multi-monitor setups. Likely needs real OS-level windows in the platform layer — survey before promising.
  3. The Terminal is hard-coupled to the agent panel: it only opens while the agent panel is open, the agent panel cannot be hidden, and resizing the terminal resizes the agent panel. Terminal must be an independent panel (own open/close, own resize); the owner uses the terminal without any agent.
- Note: reconstructed entries from the consolidation of 2026-11-30 have been superseded by the real agent summaries above (real hashes and dates in place).

### 2026-11-30 — Session arena/3e317d7b: terminal right-click bug fixed (OPEN_FRONTS item 3)
- Root cause: MenuParts::RightPressed() is a plain IsMouseClicked check — it does not consume the click. The copy/paste block (TerminalPanel.cpp) and DrawDockMenu both fired on every plain right-click in the field, so the dock menu opened on top of the Windows Terminal-style copy/paste. Shift+right-click also triggered copy/paste (the block never checked Shift).
- Fix (commit 9f62145, pushed to arena/3e317d7b): DrawDockMenu requires Shift for the terminal path (chat=true keeps plain right-click); the copy/paste block now excludes Shift. Field right-click is pure copy/paste; dock menu only on Shift+right-click. Upstream convention checked first: CurveEditorPanel/DrumPanel/FieldPatcherPanel gate their dock menus on the header rect — moving the menu to the tab header is OPEN_FRONTS item 5, not done here.
- Item 1 status: NOT done — origin/main (9ceb1e7) still lacks 003756e0f (verified: no Ctrl+V/paste-probe code in origin/main's TerminalPanel.cpp). Cherry-pick to main remains an owner action.
- Item 2 status: 2bae719 is absent from this shallow clone (was local-only in the 05c3862c sandbox) — cannot push or drop from here; owner-side check still needed.
- Sandbox note: this clone is shallow (1 commit each side); `git merge origin/main` fails with "unrelated histories" and `git fetch --unshallow` times out. Fork docs were read via `git show origin/main:docs/...` and checked out into the arena branch for updating.
### 2026-11-30 — Run #32 Linux build break (CI run 46489035750, commit 9f62145)
- Symptom: all five Linux jobs failed (Linux gcc, Linux clang, Linux sanitizers ASan+UBSan, Linux AppImage x86_64, Linux AppImage aarch64). macOS (arm64) cancelled; Windows x64 / ARM64 still in_progress at check time.
- Fingerprint matches CI run #21 (2026-11-29, aborted) exactly → long-standing Linux problem resurfacing, NOT a regression from the right-click fix (9f62145 is small, Windows-only logic, no new deps, no OS-specific compile paths). Run #21's old "dead/superseded" note is corrected above.
- Logs NOT retrievable from the agent sandbox: `gh api .../jobs/<id>/logs` returns a 302 to blob.core.windows.net and fails with EOF; `curl` to the SAS URL fails with SSL_ERROR_SYSCALL — the sandbox cannot reach blob storage. Owner to supply the failed-job logs.
- Recorded as OPEN_FRONTS item 4 (Linux build broken), priority above panels; panels (item 5) and terminal/agent decoupling (item 7) are blocked until this is diagnosed and the build is green. Classification (compile error vs missing dependency vs test) is deferred pending logs; the all-config scope points away from a single-test failure.

### 2026-11-30 — First full arena→main merge by owner; main is now the unified base
- The owner merged both arena branches into `main`:
  - `arena/44103d12` → main via **39074035c** (pushed). Landed: the full build-fix series (31d6dcb, 851f891, b7dd0f1, ceeed98, ede8c5e, …), F3 RPC work (ResolveNode, LocalProtocol, name addressing), the local harness (LocalProtocol.cpp/h, HarnessConfig.cpp/h, ChatTests.cpp), and new i18n work (lang/*.tsv, Noto fonts).
  - `arena/3e317d7b` → main via **59911a747** (pushed). Landed cleanly (incl. the 9f62145 right-click fix); the only conflicts were in the three registry docs (FORK_DECISIONS.md, FORK_FEATURES.md, OPEN_FRONTS.md) and were resolved in favour of my versions as the current ones.
- **main is now the single unified base.** New fork branches must be forked from `main` (not from an older arena branch) — the #32 Linux break was caused by my branch being forked from fdb7838 before the arena/44103d12 build fixes existed.
- CI confirmation: run #33 (39074035c) shows the **Linux BUILD is green** — `Linux sanitizers (ASan+UBSan)`, `Linux AppImage (x86_64)`, `Linux AppImage (aarch64)` and `Linux distro smoke` all succeeded. The only reds are the known ones: `Design ratchet` (= i18n, OPEN_FRONTS item 8) and `Linux (gcc)`/`Linux (clang)` (= VIEW2DTEST, item 9). This closes OPEN_FRONTS item 4 (was run #32's all-Linux break) as a branch desync, not a regression.
- Run #34 (59911a747) was still queued behind #33 at write time (CI heavily backlogged; #33's Windows jobs ran >50 min). Its Linux result is already determined by #33 (identical build fixes) plus a Windows-only right-click change, so it cannot regress Linux; formal per-job result to be appended when #34 lands.

### 2026-11-30 — Dock-menu placement recon (OPEN_FRONTS item 5, standing rule 5)
- Survey of upstream approach before touching the terminal dock menu. Confirmed convention: panels open the dock menu only when the right-click lies inside the **header/tab rect**, via `MenuParts::RightPressed() && ImGui::IsMouseHoveringRect(mn, mx) && !ImGui::IsAnyItemHovered()`:
  - `CurveEditorPanel.cpp:2592` (menu `##curveDockMenu`)
  - `DrumPanel.cpp:384` — `DrawDockMenu(ImVec2 mn, ImVec2 mx)`, called at :642 with the header strip `ImVec2(origin.x+width, origin.y + tok::control_h)`
  - `FieldPatcherPanel.cpp:744` (menu `##fpDockMenu`)
- Current fork state: `TerminalPanel::DrawDockMenu` (TerminalPanel.cpp:696) gates on `window hover + menuKey(chat||Shift) + reported + overItem`, with NO header rect. The terminal-field caller (:1094) therefore still opens the dock menu over the field (now only on Shift, per item 3). `sTabHovered` exists, so a tab strip is drawable to target.
- Plan (recorded, not yet coded): pass the terminal panel's header/tab rect into `DrawDockMenu` and require the right-click to lie within it for the terminal path; the chat path keeps plain right-click. This is the step AFTER item 3 and replaces the Shift-as-workaround from item 3 with the upstream header-rect convention.
- Deferred: the sandbox cannot compile or run the GUI (blob.core.windows.net blocked, no Linux build here), so the change cannot be self-verified; implementation + owner field verification (rule 6) belong to a dedicated turn.

## Decisions log (owner calls)
- Merge policy: upstream merges are explicit owner decisions; the 2026-11-23 scouting was deferred on the owner's request, the merge happened 2026-11-29 in arena/44103d12.
- i18n: owner decision pending (full translation pass vs incremental with a frozen baseline). PROPOSAL: freeze baseline at the merge point, translate incrementally.
- VIEW2DTEST diagnosis: PROPOSAL — make driver.sh print [FAIL] lines into the CI job log.
