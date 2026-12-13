# Ledger Entry: `20261213T181800Z_agy_phase0_reconcile.md`

- **Timestamp (UTC)**: `2026-12-13T18:18:00Z`
- **Actor**: `agy` (Antigravity `1.5.30`, container `2814a016f24c` / `gokul-bench`)
- **Event Kind**: `phase0_reconcile`
- **Base**: `main` @ `49b8e4a` · **Branch**: `reconcile/phase0-three-way` (not merged, not pushed)
- **Inputs Reconciled**: `review/codex-phase0` (`159412e`) and `review/claude-phase0` (`fd8e0a8`)

## Summary of Reconciliation

Synthesized the verified improvements from both cross-harness reviews plus new empirical checks into `reconcile/phase0-three-way`:

1. **Antigravity rules discovery (`R3-04` fixed)**: Built-in `agy-customizations/docs/rules.md` confirmed Antigravity loads root `AGENTS.md` and root `GEMINI.md` (deduplicated by resolved path), not `.gemini/GEMINI.md`. Removed `.gemini/GEMINI.md` and added root `GEMINI.md -> AGENTS.md`.
2. **CLI & isolation contract**: Combined Codex's verified `codex 0.177.4` invocation and removal of the unsafe GPU-container fallback + positive controls + live-egress vs. offline-CPU-runner distinction with Claude's probe-verified `claude 2.1.346` allowlist (`--tools "Read,Grep,Glob"`, no `--bare` under OAuth), §3.4 tool-surface asymmetry, §3.3 auth/quota check, and OS read denial of `/root/.claude/projects/`, `/home/gokula/.codex/`, and `$HOME/.gemini/antigravity-cli/`. Clarified `2814a016f24c` (`gokul-bench`, `claude auth status` `loggedIn: false`) vs. `c50f33d1c255` (`gokul-dev`).
3. **Lifecycle, math, templates & worked example**: Adopted Codex's critical-defect verification gate, frozen Phase 2 quorum, XML-escaped artifact wrapping, fixed §5.3 baseline-pair math, `pinned_model` map, 4-step findings validation, and `examples/worked_example/SHA256SUMS` (`0a6d9f37...`), merged with Claude's real model IDs (`claude-sonnet-5-5`, `gemini-4-carbon-high`), §3.1 controller/human-only `confirmed`, and reconciled §4.4 OAuth-compatible budget reservation.
4. **Benchmark isolation**: Adopted Codex's non-self-hashing externally pinned `SHA256SUMS`, expanded Zone B, `projector2.py:6-9` docstring leak redaction, `_prompts/{ChartQA_TEST,DocVQA_VAL}.jsonl` (re-verified `2,498/2,500` & `5,346/5,349` -> `generic(7)`), `D7a` config, offline tensor norm summary, rounded `0.9999` `KE-02` wording, and narrowed `DC-03`–`DC-05`. Kept Claude's §2.1a SHA-pinned exceptions after confirming `drop2/4/7` launched `2026-12-07T02:12:30Z` and finished `<= 2026-12-08T07:42:16Z`; retained human digest attestation gate on `docs/thesis/2026-11-21_0846_23B1854_submitted.pdf` (`44800ee1...`) and corrected §4.6 batch-size config pointer.
5. **Provenance & append-only hygiene**: Preserved both `20261213T180407Z_codex_phase0-review.md` and `20261213T180500Z_claude_phase0-review.md` verbatim, standardized `snake_case` in `ledger/README.md` with a grandfather note, and kept all three rubric audit tables intact in `rubric.md`.
