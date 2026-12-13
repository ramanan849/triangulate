@AGENTS.md

# `CLAUDE.md` — Claude Code Harness Notes

All shared repository rules, git constraints, GPU/node policies, and cross-agent safeguards are inherited from `AGENTS.md` above (single source of truth). Do not duplicate them here.

## Claude Code (`claude -p`) Operational Notes

- **Verified CLI versions**: `claude` `2.1.346` on container `c50f33d1c255` (`gokul-dev`, re-verified 2026-12-13 via `claude --help` plus four Haiku probe calls ~$0.005; see `ledger/20261213T180500Z_claude_phase0-review.md`) and `2.1.330` on `2814a016f24c` (`gokul-bench`). Always re-check `claude --version`, effective flags, and managed settings under the target worker UID in pre-flight; never infer worker readiness from an interactive login.
- **Read-only Reviewer / Researcher invocation** (allowlist, not denylist):
  ```text
  claude -p --restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan \
    --no-session-persistence --model <pinned-id> --max-budget-usd 1.50 \
    --output-format stream-json --verbose
  ```
  - **`--tools "Read,Grep,Glob"` is mandatory.** Probe on `2.1.346`: `--restricted --strict-mcp-config --permission-mode plan` without `--tools` still exposed `Task` (breaks delegation depth 1), `WebSearch`, `SendMessage`/`ListAgents` (breaks blind isolation), `Edit`, `Write`, `NotebookEdit`, `Skill`, `EnterWorktree`, `CronDelete`, `ScheduleWakeup`, `PushNotification`, `DesignSync`, and `ToolSearch`. With the allowlist, stream-json `init.tools` equaled `["Glob","Grep","Read"]` exactly.
  - `--restricted` removes code-running tools, confines file tools to CWD + `--add-dir`, refuses `bypassPermissions`, ignores user/project/local settings files, and kept `~/.claude/CLAUDE.md` out of context in the probe (making `--setting-sources ""` redundant). Managed enterprise settings may still apply and must be checked under the worker UID.
  - Pre-flight MUST assert `init.tools == ["Glob", "Grep", "Read"]` exactly and fail closed to `blocked` otherwise.
- **Do NOT use `--bare` with `claude.ai` OAuth logins.** `--bare` skips automatic `CLAUDE.md` discovery and normal Anthropic OAuth/keychain credentials, accepting only `ANTHROPIC_API_KEY` or an `apiKeyHelper` via `--settings`. Under `claude.ai` OAuth it exits with `Not logged in · Please run /login`. Use `--bare` only if/when a dedicated API-key worker identity is provisioned (see [docs/architecture.md](docs/architecture.md) §3.5).
- **Clean-room neutral rules delivery**: Because Zone A exports omit `CLAUDE.md`/`AGENTS.md` and `--restricted` drops user settings, the controller passes the role-relevant neutral rules bundle explicitly via `--append-system-prompt-file <bundle>`, identical across all three harnesses.
- **Budget & structured output**: `--max-budget-usd 1.50` caps API-equivalent spend per call; under subscription logins (`claude.ai`), the binding constraint is the account's weekly/5-hour quota, so pre-flight also checks `claude auth status` (`loggedIn: true`). Pair `--output-format stream-json --verbose` (or `--output-format json --json-schema <schema>` for final structured output) with the controller `300s` process-group watchdog.
- **Pinned model ID**: Pin a full Anthropic model ID via `--model` and record requested + resolved IDs in the run log: `claude-sonnet-5-5` default for Reviewer/Researcher, `claude-haiku-5-5` for probes, `claude-opus-5-5` only with explicit per-task human approval. Never pass moving aliases like `sonnet`.
