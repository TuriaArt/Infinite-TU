# Fork Features Registry

Registry of features/work that exist in this fork (or were done for it) and their relation
to upstream. One row per feature. Statuses: done / in progress / front (see OPEN_FRONTS.md).

| Feature | Status | Where | Upstream? |
|---|---|---|---|
| Fork docs system (this ledger) | done | docs/FORK_*.md, docs/OPEN_FRONTS.md | no, ours |
| Terminal clipboard fix (layout-independent Ctrl, WT-style copy/paste) | done, not on main | 003756e0f; src/app/panels/TerminalPanel.cpp, src/plugin/shell/ShellViewWin.cpp | no, ours |
| Terminal right-click behavior fix (plain click must not open dock menu) | front | see OPEN_FRONTS.md | no, ours |
| Universal connector | in progress | see FORK_DECISIONS.md ledger | no, ours |
| i18n token baseline | done | tools/website/token_baseline.json | adaptation |
| driver.sh CI patch (named failing checks) | in arena branch | tools/ | adaptation |

When a feature lands, moves to main, or changes status — update this table the same session.
