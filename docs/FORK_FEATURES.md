# Fork features

Living registry of fork-owned features vs upstream code. Update in the same commit as any
fork feature. Read this before asking "does upstream have it?" — the answer is here.

| Feature | Origin | Touches | Status |
|---|---|---|---|
| Свой агент — universal OpenAI-compatible provider (Ollama, LM Studio, llama.cpp, OpenRouter, custom base URL; optional API key; custom start command) | fork-only (upstream ships only cloud providers: Gemini, Claude, Cursor, etc.) | agent settings panel, provider config, agent worker | active; redesign in progress — spec in docs/FORK_DECISIONS.md 2026-11-30 |
| Backslash mask-view toggle registration | upstream key (ImGuiKey_Backslash in View2DPanel.cpp), registered in our fork via LOCAL_KEYS | tools/design/keys_gate.py only | active |
| i18n missing-strings baseline | fork-side gate change | i18n drift check + baseline file | to implement (decision 2026-11-30) |
| driver.sh [FAIL] diagnostics | fork-side diagnostic | driver.sh ~697-702 | to implement |

## Rules
- Every fork-only feature commit updates this registry in the same PR.
- Fork features are never removed or redesigned to match upstream.
- Upstream bugfixes we take; upstream core logic we do not touch.
