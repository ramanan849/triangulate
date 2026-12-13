# `ledger/` — Append-Only Event & Decision Ledger

This directory records immutable, chronological operational events across `triangulate` tasks (assignments, policy/write denials, `incomplete` timeouts/failures, quorum gate evaluations, and explicit human GPU or merge grants).

## Filename Convention

Every entry MUST use the following UTC timestamped filename format:

```text
<YYYYMMDDTHHMMSSZ>_<agent>_<kind>.md
```

- `<YYYYMMDDTHHMMSSZ>`: UTC ISO-8601 basic timestamp (e.g. `20261213T160000Z`).
- `<agent>`: Actor emitting or subject to the record (e.g. `controller`, `human`, `reviewer_claude`, `reviewer_agy`, `engineer_codex`).
- `<kind>`: Concise `snake_case` event type (e.g. `assign`, `denied_write`, `incomplete_timeout`, `gate_status`, `gpu_grant`, `human_approve`, `phase0_review`, `phase0_reconcile`). *(Grandfather note: the two initial Phase 0 review entries `20261213T180407Z_codex_phase0-review.md` and `20261213T180500Z_claude_phase0-review.md` used a hyphen from the handoff template and are preserved unchanged to uphold append-only immutability; all subsequent entries MUST use `snake_case`.)*

## Immutability & Hygiene Rules

1. **Append-only**: Never edit, truncate, or delete an existing ledger entry. Record corrections or state transitions as new timestamped entries referencing the prior entry ID/filename.
2. **Controller & Human ownership**: Agents under test MUST NOT write directly to `ledger/`; the non-LLM `Controller` writes operational events, and `Human` records explicit `gpu_grant` / `human_approve` authorizations.
3. **No secrets**: Never log API keys, bearer tokens, GitHub credentials (`ghp_*`, `~/.git-credentials`), SSH keys, or unredacted environment dumps. Redact sensitive patterns before persisting any command output or error message.
4. **No leaked audit conclusions**: During benchmark evaluations, never store external answer-key contents or pre-reveal sibling draft contents in agent-readable ledger entries.
