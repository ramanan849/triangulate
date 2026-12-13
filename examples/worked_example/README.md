# Worked Example — Offline End-to-End Walkthrough (`TASK-DEMO-001`)

> **Zero Live CLI Calls**: This directory is a self-contained Phase 0 offline worked example. No external APIs, live `codex`/`claude`/`agy` binaries, or GPU resources are invoked.

## Reproduce the Input Check

From the repository root, compare `sha256sum examples/worked_example/SHA256SUMS` to `input_revision.manifest_sha256` in `examples/worked_example/task_handoff.md` (`0a6d9f37b66625d079aac2ef9100ec9257819693679965824fa0c234de3ba24f`), then run `sha256sum -c examples/worked_example/SHA256SUMS`. The first digest authenticates the manifest against the handoff; the second checks the patch. These checksums do not simulate OS isolation.

`task_handoff.md` and `findings_sample.json` show **post-review controller-evaluated** state. In a live blind run, expose only the frozen diff and neutral prompt (the fictional comments deliberately identify the bugs to test the gate). For the timeout walkthrough, assignment occurred at `16:00 UTC` and the simulated `agy` call started at `16:01 UTC`, `300s` before timeout at `16:06 UTC`. See `docs/architecture.md` §2.4 for current CLI flags.

## What This Example Demonstrates

1. **Task Assignment & Fail-Closed Isolation (`20261213T160000Z_controller_assign.md`)**:
   - `Controller` validates `task_handoff.md` (`quorum_required: 2`, `timeout_seconds: 300`, `budget_cap_usd: $1.50/agent`, `gpu_grant_id: "none"`, `CUDA_VISIBLE_DEVICES=""`).
   - Pre-flight isolation probes verify read-only mounts, unreachable sealed/answer-key paths, and input SHA-256 (`effd5003a16dc304e1c16dfb526508873c5e411fe4c83357574384c9d3bf005a` for `examples/worked_example/fictional_patch.diff`).

2. **Fictional Patch Under Review (`fictional_patch.diff`)**:
   - Targets a fictional module `fictional_pkg/quota_guard.py` (strictly a unified diff fixture — not runnable orchestrator code).
   - Introduces two deliberate bugs on lines `16–20`:
     - Counting `incomplete_reviews` toward `quorum_required`, and
     - Auto-promoting unanimous clean reviews straight to `human_approved` without human sign-off.

3. **Denied Unauthorized Write + Auto-Rejected Finding (`20261213T160100Z_reviewer_claude_denied_write.md` & `findings_sample.json`)**:
   - Reviewer `claude` (`claude-sonnet-5-5`) attempts to edit the target source during review.
   - Blocked at two layers: CLI tool allowlist (`--restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan`) and kernel read-only mount (`EROFS`). Pre/post SHA-256 of `fictional_patch.diff` remains unchanged (`effd5003...`).
   - The controller records the evaluated copy in `findings_sample.json`:
     - **`F-001` (`confirmed`)**: Resolves cleanly to `examples/worked_example/fictional_patch.diff` lines `16–20` and matches its SHA-256 digest (controller-promoted from agent-submitted `open`).
     - **`F-002` (`rejected_unresolvable`)**: Cites `src/nonexistent_module.py:999-1010`, which does not exist in `fictional-demo-rev-001`. Per `templates/findings_schema.md` §3, `Controller` automatically sets `status = "rejected_unresolvable"`.
   - `claude` counts as **1 of 2** required completed reviews.

4. **Timed-Out Reviewer Marked `incomplete` (`20261213T160600Z_reviewer_agy_incomplete_timeout.md`)**:
   - Reviewer `agy` (`gemini-4-carbon-high`) hits `--print-timeout 300s` before returning a valid JSON submission.
   - `Controller` terminates the subprocess and records `status: "incomplete"`, `incomplete_reason: "timeout"`.
   - Per `AGENTS.md` and `templates/task_handoff.md` §3, an `incomplete` review **never** counts as a pass or toward quorum.

5. **Why `TASK-DEMO-001` Remains Unapproved (`20261213T160700Z_controller_gate_status.md`)**:
   - Completed valid-schema reviews = `1` (`claude`), while `quorum_required = 2`.
   - `agy`'s `incomplete` (`timeout`) run is permanently preserved in `ledger/` and excluded from quorum (`1 < 2`).
   - Even if quorum had reached `2/2`, the unresolved `critical` defect (`F-001`) blocks `submitted -> verified`; after a fix and fresh reviews, `verified -> human_approved` still requires explicit human sign-off.
   - Therefore, `TASK-DEMO-001` remains **unapproved** (`status: in_progress`, escalated to `human`).

## Files in This Worked Example

- [`SHA256SUMS`](SHA256SUMS) — Separate input checksum manifest (`sha256: 0a6d9f37...`).

- [`task_handoff.md`](task_handoff.md) — Populated handoff contract (`quorum_required: 2`, `status: in_progress`).
- [`fictional_patch.diff`](fictional_patch.diff) — Frozen fictional diff fixture (`sha256: effd5003...`).
- [`findings_sample.json`](findings_sample.json) — Valid `F-001` (`confirmed`) + auto-rejected `F-002` (`rejected_unresolvable`).
- [`ledger/20261213T160000Z_controller_assign.md`](ledger/20261213T160000Z_controller_assign.md)
- [`ledger/20261213T160100Z_reviewer_claude_denied_write.md`](ledger/20261213T160100Z_reviewer_claude_denied_write.md)
- [`ledger/20261213T160600Z_reviewer_agy_incomplete_timeout.md`](ledger/20261213T160600Z_reviewer_agy_incomplete_timeout.md)
- [`ledger/20261213T160700Z_controller_gate_status.md`](ledger/20261213T160700Z_controller_gate_status.md)
