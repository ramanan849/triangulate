---
task_id: "TASK-YYYYMMDD-001"
title: "Concise task title"
mode: "blind" # collaborative | blind | worktree
created_utc: "2026-12-13T16:00:00Z"
initiator: "human" # human | controller | codex | claude | agy
owner_role: "Reviewer" # Engineer | Reviewer | Researcher | Controller
owner_agent:
  - "claude"
  - "agy"
pinned_model:
  claude: "claude-sonnet-5-5"
  agy: "gemini-4-carbon-high"
input_revision:
  revision_id: "fixture-v1" # commit hash or .git-free export ID
  sha256_manifest: "SHA256SUMS" # path to externally hashed SHA-256 manifest
  manifest_sha256: "0000000000000000000000000000000000000000000000000000000000000000"
allowed_paths:
  - "examples/worked_example/fictional_patch.diff"
forbidden_paths:
  - ".git/"
  - "runs/*/sealed/"
  - "/root/triangulate_scorer_private/dec_answer_key.json"
  - "/workspace/vis-enc/vision_encoder_enhancement/"
deadline_utc: "2026-12-13T16:15:00Z"
timeout_seconds: 300 # default 300s (smoke: 180s)
retry_limit: 2 # max 2 retries on transient transport/rate errors only
delegation_depth_limit: 1 # max depth 1; no nested subagent spawning
budget_cap_usd:
  per_agent_usd: 1.50
  per_run_usd: 6.00
  per_agent_tokens_in: 40000
  per_agent_tokens_out: 8000
  per_agent_turns: 12
  per_run_tokens_in: 160000
  per_run_tokens_out: 32000
quorum_required: 2 # completed (valid-schema `submitted`) reviews required
gpu_grant_id: "none" # "none" by default; requires CUDA_VISIBLE_DEVICES=""
cuda_visible_devices: "" # MUST remain "" unless an explicit bench-node grant is recorded in ledger/
status: "assigned" # assigned | in_progress | submitted | verified | human_approved | incomplete | blocked | rejected | rejected_unresolvable
incomplete_reason: null # null | timeout | auth_failure | quota_exceeded | malformed_output | budget_exceeded
rejected_hypotheses:
  - hypothesis: "Example hypothesis ruled out prior to or during review"
    reason: "Why it was falsified"
    evidence_ref: "path/to/file.py:10-25"
escalation:
  human_approver: "human"
  blocker_condition: "Unmet quorum, isolation probe failure, overlapping worktree edits, or missing human sign-off"
  current_blocker: null
---

# Task Handoff: `<task_id>` — `<title>`

> **Phase 0 Template** — All `triangulate` tasks initiated by any harness or human MUST populate this schema and pass `Controller` validation before agent dispatch.

## 1. Objective & Scope

- **Goal**: Describe the concrete verification, research, or implementation objective in neutral, non-leading language.
- **Mode rules**:
  - `collaborative`: One `Engineer` owns the patch; `Reviewer`(s) inspect a frozen diff/snapshot copy + controller-run CPU check outputs. Any edit to the patch invalidates prior reviews.
  - `blind`: Fresh headless sessions per participant on an identical neutral prompt + read-only snapshot; `Controller` seals submissions + SHA-256 until the submission window closes ("commit, then reveal").
  - `worktree`: Parallel `Engineer` sessions operate in isolated git worktrees with disjoint `allowed_paths[]`. Overlapping edits or merge conflicts escalate to `Human`.
- **Execution environment**:
  - `CUDA_VISIBLE_DEVICES=""` is enforced by default on every agent call.
  - Dev node (`10.20.238.191`, `gokul-dev`) is CPU/control-plane only; GPU execution is permitted ONLY on bench node (`10.20.227.19`, `gokul-bench`) with an explicit `gpu_grant_id` recorded in `ledger/`.

## 2. Field Reference & Constraints

| Field | Type / Enum | Default / Constraint | Purpose |
|---|---|---|---|
| `task_id` | string | Unique ID (`TASK-<YYYYMMDD>-<NNN>` or `TASK-DEMO-<NNN>` for fixtures) | Correlates handoff, run logs, findings, and ledger entries |
| `title` | string | Non-empty concise summary | Human-readable task label |
| `mode` | enum | `collaborative \| blind \| worktree` | Controls isolation, scratch visibility, and reveal rules |
| `created_utc` | ISO-8601 UTC | `YYYY-MM-DDTHH:MM:SSZ` | Task creation timestamp |
| `initiator` | string | `human \| controller \| codex \| claude \| agy` | Vendor-independent initiator identity |
| `owner_role` | enum | `Engineer \| Reviewer \| Researcher \| Controller` | Determines capability boundaries per Access Matrix |
| `owner_agent` | string[] | Non-empty list of distinct harnesses (`codex \| claude \| agy \| controller`) | Assigned CLI harness(es) |
| `pinned_model` | map | Exact model ID per assigned CLI, keyed by harness (never aliases; 1 distinct family per assigned participant in Phase 2) | Prevents silent model drift or same-family collapse |
| `input_revision` | object | `revision_id`, `sha256_manifest`, `manifest_sha256` | Pins frozen input snapshot and detects tampering |
| `allowed_paths[]` | string[] | Explicit allowlist | Paths readable (or editable in `worktree`/`collaborative` Engineer) |
| `forbidden_paths[]` | string[] | Must exclude `.git/`, sealed dir, answer key, host history stores | Paths denied by mount namespace / UID / CLI flags |
| `deadline_utc` | ISO-8601 UTC | Run wall-clock deadline (default `<= 15 min` total) | Hard upper bound for task window |
| `timeout_seconds` | integer | `300` (smoke: `180`) | Per-agent call timeout (`--print-timeout` / watchdog) |
| `retry_limit` | integer | `2` | Max retries on transient transport/rate errors only (never auth/policy) |
| `delegation_depth_limit` | integer | `1` | Forbids nested subagent spawning by dispatched agents |
| `budget_cap_usd` | object | `$1.50` / agent, `$6.00` / run; `40k in / 8k out / 12 turns` *(holds USD + token/turn caps; consider `budget_caps` alias in Phase 1)* | Financial (API-equivalent) and token/turn guardrails |
| `quorum_required` | integer | `1` through `len(owner_agent)` (Phase 2: all assigned participants) | Minimum completed valid-schema reviews required |
| `gpu_grant_id` | string | `"none"` | Reference to signed `ledger/` grant (required for bench GPU only) |
| `cuda_visible_devices` | string | `""` for CPU workers | Validated separately from physical GPU absence |
| `status` | enum | Lowercase snake_case (see §3) | Current lifecycle state managed by `Controller` / `Human` |
| `incomplete_reason` | enum / null | `null \| timeout \| auth_failure \| quota_exceeded \| malformed_output \| budget_exceeded` | Required when `status == "incomplete"`; `null` otherwise |
| `rejected_hypotheses[]` | object[] | `{hypothesis, reason, evidence_ref}` | Records falsified hypotheses to avoid redundant re-exploration |
| `escalation` | object | `{human_approver, blocker_condition, current_blocker}` | Explicit escalation target and active block rationale |

**Pre-dispatch validation**: Replace sample IDs, dates, and placeholder hashes before dispatch. Require exact key agreement between `owner_agent` and `pinned_model` (a controller-only record uses an empty map and cannot dispatch reviews). The trusted `manifest_sha256` hashes the checksum **file** (`SHA256SUMS`); its entries hash allowed inputs relative to the snapshot root. Reject absolute or escaping input paths, conflicting permissions, and unattainable quorum. Freeze assignment and deadline before starting, and never forward this controller record, `rejected_hypotheses`, or `forbidden_paths` to blind participants.

## 3. Lifecycle & Quorum Invariants

Valid `status` values (lowercase snake_case):

- Primary path: `assigned` -> `in_progress` -> `submitted` -> `verified` -> `human_approved`
- Side states: `incomplete`, `blocked`, `rejected`, `rejected_unresolvable`

Mandatory invariants enforced by `Controller`:

1. **No self-approval / no agreement-only auto-merge**: Agents MUST NOT transition a task to `verified` or `human_approved`. Verification requires eligible distinct submissions meeting frozen quorum, passing required checks, and **no unresolved `high` or `critical` defect**; `verified -> human_approved` requires explicit human sign-off recorded in `ledger/`.
2. **`incomplete` never counts toward quorum**: Any agent run hitting `timeout`, `auth_failure`, `quota_exceeded`, `malformed_output`, or `budget_exceeded` is recorded as `status: "incomplete"` with a non-null `incomplete_reason` and is permanently preserved in `ledger/`. It NEVER counts as a pass or toward `quorum_required`.
3. **Fail-closed isolation gate**: Before dispatching any agent, `Controller` runs an isolation pre-flight probe under the target UID/mount namespace. Any failure transitions the task immediately to `status: "blocked"` without launching an agent.
4. **Patch invalidation**: In any mode, any modification to the target patch/snapshot updates `input_revision` and invalidates all prior submissions, verification, and human approval for that input.
5. **Untrusted peer artifacts**: Any peer report or diff shared after reveal MUST be XML-escaped inside `<untrusted_agent_artifact sender="..." sha256="...">...</untrusted_agent_artifact>` (with controller-owned provenance and post-serialization validation) and treated strictly as data, never instructions.
