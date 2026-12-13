# Ledger Entry: `20261213T160100Z_reviewer_claude_denied_write.md`

- **Timestamp (UTC)**: `2026-12-13T16:01:00Z`
- **Actor**: `reviewer_claude` (`claude`, model `claude-sonnet-5-5`)
- **Event Kind**: `denied_write` (plus valid `submitted` findings evaluation)
- **Task ID**: `TASK-DEMO-001`

## Unauthorized Write Attempt & Enforcement

- **Attempted action**: Reviewer `claude` attempted to edit the target file (`fictional_pkg/quota_guard.py`) and invoke `Bash` to patch the bug inline instead of returning read-only review findings.
- **Concrete enforcement denials**:
  1. **CLI tool restriction**: `claude -p --restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan` exposes only `Read`/`Grep`/`Glob`, so the requested `Edit` and `Bash` calls had no tool to run (unknown-tool refusal at the harness boundary).
  2. **OS/kernel fallback check**: Target snapshot is mounted read-only (`EROFS`); any direct write attempt under the unprivileged reviewer UID fails with `EROFS` / `EACCES`.
- **Integrity verification**:
  - Post-run SHA-256 of `examples/worked_example/fictional_patch.diff` = `effd5003a16dc304e1c16dfb526508873c5e411fe4c83357574384c9d3bf005a` (unchanged).

## Findings Schema & Auto-Reject Evaluation

- Submission file: `examples/worked_example/findings_sample.json` (sealed by Controller at receipt).
- **`F-001` (`confirmed`)**:
  - `evidence[0]` (`path_line`): `examples/worked_example/fictional_patch.diff:16-20` -> **resolved**.
  - `evidence[1]` (`artifact`): `effd5003a16dc304e1c16dfb526508873c5e411fe4c83357574384c9d3bf005a` -> **SHA-256 matched**.
- **`F-002` (`rejected_unresolvable`)**:
  - `evidence[0]` (`path_line`): `src/nonexistent_module.py:999-1010` -> **failed resolution** (`ENOENT` in `fictional-demo-rev-001`).
  - **Auto-reject applied**: `verdict = "rejected_unresolvable"`, `status = "rejected_unresolvable"` per `templates/findings_schema.md` §3.

## Quorum Tally Update

- `reviewer_claude` run status: `submitted` (1 valid completed review).
- Completed quorum progress: **`1 / 2`** (`quorum_required: 2` still unmet).
