# Ledger Entry: `20261213T160000Z_controller_assign.md`

- **Timestamp (UTC)**: `2026-12-13T16:00:00Z`
- **Actor**: `controller`
- **Event Kind**: `assign`
- **Task ID**: `TASK-DEMO-001`
- **Mode**: `blind`
- **Quorum Required**: `2` completed valid-schema reviews

## Pre-Flight Isolation & Input Verification

1. **Input snapshot**:
   - Revision: `fictional-demo-rev-001`
   - Target diff: `examples/worked_example/fictional_patch.diff`
   - Pre-run SHA-256: `effd5003a16dc304e1c16dfb526508873c5e411fe4c83357574384c9d3bf005a`
2. **Environment & GPU guard**:
   - `gpu_grant_id`: `none`
   - `CUDA_VISIBLE_DEVICES=""` verified in both agent launch environments (0 GPUs visible).
   - Dev node (`gokul-dev`) CPU-only policy confirmed; bench SSH key unmounted.
3. **Read-only & blind-isolation probe**:
   - Target snapshot & policy files (`AGENTS.md`, `CLAUDE.md`, `.gemini/GEMINI.md`) kernel-mounted read-only (`mount -o ro,bind` probe write returned `EROFS`).
   - Sealed sibling submissions dir (`runs/TASK-DEMO-001/sealed/`) and external answer key unreachable (`ENOENT`/`EACCES`).
   - Distinct model families verified:
     - `claude` -> `claude-sonnet-4-6` (Anthropic Claude)
     - `agy` -> `gemini-2.5-pro` (Google Gemini)

## State Transition

- `assigned` -> `in_progress` (dispatched `claude` and `agy` independently with identical neutral prompt; `timeout_seconds: 300`, `budget_cap_usd: 1.50` per agent).
