# Ledger Entry: `20261213T180500Z_claude_phase0-review.md`

- **Timestamp (UTC)**: `2026-12-13T18:05:00Z`
- **Actor**: `claude` (Claude Code `2.1.346`, interactive session, model `claude-opus-5-5`), acting as a human-requested Phase 0 reviewer, not as an agent under test
- **Event Kind**: `phase0-review` (name as requested in the Antigravity handoff; see open issue 6)
- **Base**: `main` @ `49b8e4a`. **Branch**: `review/claude-phase0` (not merged, not pushed)
- **Host**: container `c50f33d1c255` (`gokul-dev`). No GPU jobs were run.

## Probes Run (All Cheap; No Secrets Logged)

| # | Command (abridged) | Result |
|---|---|---|
| 1 | `claude --help`, `agy --help`, `--version` for each | `claude 2.1.346`, `agy 1.5.30` |
| 2 | `claude auth status`, `agy models`, `agy usage` | Both are logged in as `root`. `agy models` lists `gemini-4-*` and `claude-*-5-5-*`, and `agy usage` shows the Claude/GPT pool at 50% weekly remaining |
| 3 | `claude -p --bare --model claude-haiku-5-5 ...` | `Not logged in · Please run /login`. `--bare` ignores `claude.ai` OAuth |
| 4 | `claude -p --restricted --strict-mcp-config --permission-mode plan ...` (no `--tools`) | The `init.tools` list still includes `Task`, `WebSearch`, `SendMessage`, `ListAgents`, `Edit`, `Write`, `NotebookEdit`, `Skill`, `EnterWorktree` and others |
| 5 | Same as 4 plus `--tools "Read,Grep,Glob"` | `init.tools == ["Glob","Grep","Read"]` |
| 6 | Same as 5, asking whether the user `CLAUDE.md` is in context; control run without `--restricted` | With `--restricted`: not loaded. Without it: loaded |

Probes 4–6 are four `claude-haiku-5-5` calls costing about $0.005 in total. Probe 3 never reached a model.

## What Changed and Why

1. **`CLAUDE.md`** (rewritten):
   - replaced the denylist with the `--tools "Read,Grep,Glob"` allowlist (probe 4 vs 5)
   - removed `--bare` and `--setting-sources ""` (probe 3; `--restricted` already isolates settings, probe 6)
   - updated the version to 2.1.346
   - pinned current model IDs: Sonnet 5.5 by default, Haiku 5.5 for probes, Opus 5.5 only with human approval
   - added the clean-room rules-bundle requirement.
2. **`AGENTS.md`** (Harness Notes only):
   - agy: loading of `.gemini/GEMINI.md` is unverified, and `agy models` offers Claude models
   - clean-room runs do not load rule files.
3. **`docs/architecture.md`**:
   - §2.4 `claude` and `agy` rows re-verified
   - §2.3 blind mode no longer relies on `--bare`
   - §3.1 and §3.2 rows 2, 4 and 7 corrected: only `claude` can run a read-only role with no shell
   - §3.3 adds read denial of harness history stores and an auth/quota pre-flight
   - **new §3.4** on tool-surface asymmetry
   - **new §3.5** on Phase 1 host co-location and per-agent authentication
   - §4.4 adds `--verbose`
   - §5.2 Claude row corrected.
4. **`docs/benchmark_isolation.md`**:
   - **new §2.1a**: the post-cutoff exceptions (`drop2/4/7` from Dec 8, the thesis PDF with a Dec 9 mtime) were allowlisted while the text called the cutoff strict. They are now explicit, SHA-pinned and carry a "still to confirm" column
   - Zone A wording aligned with §2.1a
   - §3 notes that export exclusions must be paired with OS read denial of host stores.
5. **`templates/findings_schema.md`**: new §3.1 on who may set `verdict`/`status`. Agents cannot self-set `confirmed`.
6. **`templates/task_handoff.md`** and **`examples/worked_example/*`**: model IDs and the Claude invocation updated to match. `fictional_patch.diff` is unchanged (SHA-256 `effd5003…005a`).
7. **`SOURCES.md`**: §3 records this re-verification. No external sources, no copied code.
8. **`rubric.md`**: appended a cross-harness re-check section. Antigravity's columns are untouched.

## Open Issues for Antigravity to Re-Audit

1. **`R3-04`**: confirm that `agy -p` actually loads `.gemini/GEMINI.md`, for example by asking it to quote a rule from `AGENTS.md`. Also find where `agy` keeps credentials and conversations, which §3.3 item 3 and §3.5 need.
2. **Rubric header diagnosis**: the "claude logged out" message matches the `--bare` failure exactly. Re-check whether the container `2814a016f24c` probe used `--bare`.
3. **§2.1a "still to confirm"**: check that the D5 queue was launched before the cutoff, check per-file mtimes inside `drop7/`, and confirm the thesis PDF's SHA-256 against the submitted original.
4. **§3.5 identity provisioning**: whether `claude setup-token` / `CLAUDE_CODE_OAUTH_TOKEN` works with `--restricted` under a private `CLAUDE_CONFIG_DIR` is unverified. This is a Phase 1 task.
5. **Ledger naming**: `ledger/README.md` asks for a snake_case `<kind>`, but this file uses the handoff's `phase0-review`. Pick one convention.
6. **Not re-checked by Claude**: decoys `DC-01`–`DC-05`, and known errors `KE-02` and `KE-06`.
