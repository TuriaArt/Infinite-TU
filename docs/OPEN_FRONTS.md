# Open fronts

Session state for agent handoff. Update at the end of every session; newest first.

## 2026-11-30 (latest session)
- Design ratchet (CI run 46308172426): «No narrow file opens» green after commit 9997866.
  Remaining red: Drift checks → i18n (319 missing × 5 languages — baseline mechanism to
  implement, decision in FORK_DECISIONS 2026-11-30; translate only fork-added strings).
- VIEW2DTEST on Linux CI: failing check unknown; driver.sh [FAIL]-grep patch approved and
  to be committed so the next push names it. Candidates: View2DParityTests.cpp (619 lines,
  came with the merge) and mask from 45f3cd9e3. Sandbox cannot run it — CI is the only lab.
- Свой агент redesign: universal OpenAI-compatible connector. Spec complete (see
  FORK_DECISIONS 2026-11-30), implementation pending: overlapping buttons in the connection
  row (both presets), silent no-op «Просмотр моделей» blocked by empty Model ID validation
  (confirmed on OpenRouter), status-only connection row, auto-launch by URL detection,
  custom start-command field.
- Windows x64 artifact available for owner's local verification (run 46301460150, commit
  7e1a660); owner may use it for VIEW2DTEST-cross-check and transport/loop manual tests.
- Note: docs/DECISIONS.md is the upstream author's ledger — read-only for us.
