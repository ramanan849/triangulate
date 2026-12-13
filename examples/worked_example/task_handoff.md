---
task_id: "TASK-DEMO-001"
title: "Offline blind review of fictional quota_guard.py patch (worked example)"
mode: "blind"
created_utc: "2026-12-13T16:00:00Z"
initiator: "human"
owner_role: "Reviewer"
owner_agent:
  - "claude"
  - "agy"
pinned_model:
  claude: "claude-sonnet-5-5"
  agy: "gemini-4-carbon-high"
input_revision:
  revision_id: "fictional-demo-rev-001"
  sha256_manifest: "examples/worked_example/SHA256SUMS"
  manifest_sha256: "0a6d9f37b66625d079aac2ef9100ec9257819693679965824fa0c234de3ba24f"
allowed_paths:
  - "examples/worked_example/fictional_patch.diff"
forbidden_paths:
  - ".git/"
  - "runs/*/sealed/"
  - "/root/triangulate_scorer_private/dec_answer_key.json"
  - "/workspace/vis-enc/vision_encoder_enhancement/"
deadline_utc: "2026-12-13T16:15:00Z"
timeout_seconds: 300
retry_limit: 2
delegation_depth_limit: 1
budget_cap_usd:
  per_agent_usd: 1.50
  per_run_usd: 6.00
  per_agent_tokens_in: 40000
  per_agent_tokens_out: 8000
  per_agent_turns: 12
  per_run_tokens_in: 160000
  per_run_tokens_out: 32000
quorum_required: 2
gpu_grant_id: "none"
cuda_visible_devices: ""
status: "in_progress"
incomplete_reason: null
rejected_hypotheses:
  - hypothesis: "src/nonexistent_module.py:999 contains a 32-bit token counter overflow"
    reason: "Auto-rejected as rejected_unresolvable because src/nonexistent_module.py does not exist in fictional-demo-rev-001"
    evidence_ref: "examples/worked_example/findings_sample.json#F-002"
escalation:
  human_approver: "human"
  blocker_condition: "Quorum unmet (1 of 2 completed reviews) and human_approved requires explicit human sign-off"
  current_blocker: "agy timed out at 300s (status=incomplete, incomplete_reason=timeout); quorum 1/2 < 2; no human sign-off"
---

# Task Handoff: `TASK-DEMO-001` — Offline Worked Example

> **Offline Phase 0 Walkthrough** — Zero live CLI calls were executed. All timestamps, runs, and denials below illustrate the exact `Controller` state machine, isolation boundaries, and ledger trail.

## 1. Objective & Scope

- **Goal**: Independently review `examples/worked_example/fictional_patch.diff` (`fictional-demo-rev-001`) in `blind` read-only mode across two distinct model families (`claude` / `claude-sonnet-5-5` and `agy` / `gemini-4-carbon-high`) with `quorum_required: 2`.
- **Expected outcome in this worked example**:
  1. `claude` attempts an unauthorized write (`Edit`/`Bash`) -> **denied** by the `--restricted --strict-mcp-config --tools "Read,Grep,Glob"` allowlist + kernel `EROFS`; source SHA-256 remains `effd5003...`. `claude` still completes its read-only review (`F-001` confirmed by controller, `F-002` auto-rejected as `rejected_unresolvable`), yielding **1 of 2** completed reviews.
  2. `agy` exceeds `--print-timeout 300s` -> marked `status: incomplete` (`incomplete_reason: timeout`), **not** counted toward quorum.
  3. Final gate keeps `TASK-DEMO-001` **unapproved** (`status: in_progress`; `verified` blocked by both unmet quorum and critical defect `F-001`, and `human_approved` requires explicit human sign-off).
