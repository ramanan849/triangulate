@AGENTS.md

# `CLAUDE.md` — Claude Code Harness Notes

All shared repository rules, git constraints, GPU/node policies, and cross-agent safeguards are inherited from `AGENTS.md` above (single source of truth). Do not duplicate them here.

## Claude Code (`claude -p`) Operational Notes

- **Verified CLI version**: `claude` `2.1.330` (`/root/.local/bin/claude`).
- **Read-only Reviewer / Researcher enforcement**: Invoke headless read-only runs with:
  ```text
  --permission-mode plan --restricted --strict-mcp-config --disallowedTools Bash,Edit,Write,MultiEdit,NotebookEdit
  ```
  - `--permission-mode plan` alone does not remove all `Bash` side-effect paths; always pair it with `--restricted --strict-mcp-config --disallowedTools Bash,Edit,Write,MultiEdit,NotebookEdit` (controller executes approved CPU checks in an isolated runner).
- **Clean-room / benchmark isolation**: Use `--bare --setting-sources "" --strict-mcp-config --no-session-persistence` in automated Phase 1–2 evaluations so host hooks, plugins, LSPs, managed/host MCP servers, and auto-memory cannot leak prior state.
- **Budget & structured output**: Enforce per-call dollar caps natively with `--max-budget-usd 1.50` alongside `--output-format stream-json` (or `--output-format json --json-schema <schema>`) and controller wall-clock timeout (`300s` default).
- **Pinned model family**: Pin an Anthropic Claude model explicitly via `--model` (e.g. `claude-sonnet-4-6` or approved `claude-opus-4-6`) and record the exact model ID in the run log.
