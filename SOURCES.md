# `SOURCES.md` — Provenance & Attribution Log

- **Integrity mode**: `demo`
- **External third-party open-source code copied**: `none`
- **Third-party code policy**: No unattributed open-source code is copied into `/workspace/vis-enc/triangulate`. Pre-built system/CLI tools and Python libraries used in subsequent phases will be standard packaged dependencies installed via `uv` and documented here if any code snippets are ever adapted.

## Read-Only Reference Material Consulted

All architecture specifications, house rules, and December benchmark isolation criteria were derived from direct inspection of `/workspace/vis-enc/vision_encoder_enhancement` (strictly read-only; zero modifications made) and local CLI tool documentation:

### 1. `/workspace/vis-enc/vision_encoder_enhancement` (Read-Only Reference Paths)

- Repository root & config:
  - `README.md`
  - `START_HERE.md`
  - `teamwork_prompt_draft.md`
  - `teamwork_prompt_draft_v2.md`
  - `.gemini/teamwork_prompt_draft_v2.md`
  - `.gitignore`
  - `pyproject.toml`
- House rules, handoffs, & audit planning (`analysis/`):
  - `analysis/PRACTICES_and_ENVIRONMENT.md`
  - `analysis/HANDOFF_b1v14_round5_20261207.md`
  - `analysis/INDEX.md`
  - `analysis/walkthrough.md`
  - `analysis/forensic_audit_plan.md`
  - `analysis/ppt/B1_round2_QA.tex`
  - `analysis/ppt/B1_round3.tex`
  - `analysis/ppt/btp/claims_ledger.md`
  - `analysis/b1-v13g/analysis/tables/scorecard.csv`
- Thesis & slides (`docs/`):
  - `docs/thesis/2026-11-21_0846_23B1854_submitted.pdf`
  - `docs/slides/running/2026-12-08_vision-encoder.pdf`
- Benchmark & routing artifacts (`analysis/results/`):
  - `analysis/results/all_results/all_benchmarks_long.csv`
  - `analysis/results/unseen_benchmarks/scores_long.csv`
  - `analysis/results/b1_v14/benchmarks/full_omnidocbench_armA_armB.csv`
  - `analysis/results/b1_v14/router_experts/d2d3/d2d3_wide.csv`
  - `analysis/results/b1_v14/router_experts/route_by_task_label.json`
  - `analysis/results/b1_v14/router_experts/slides_20261208/SLIDES_v2.md`
  - `analysis/results/b1_v14/router_experts/expert_tests/armB_expert_by_task_share.csv`
- Model, training, & evaluation source (`b1v13/`, `.claude/worktrees/b1-v14/`, `runs/`):
  - `b1v13/train_v13.py`
  - `b1v13/config_v13.py`
  - `.claude/worktrees/b1-v14/b1v14/train2/labels.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/train2/projector2.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/train2/model2.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/train2/expert_tests_s2.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/benchq/export_prompts.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/benchq/vl_bench.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/eval/native_worker.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/expertbench/modes.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v14/expertbench/eval_task.py`
  - `.claude/worktrees/b1-v14/b1v14/expertbench/report.py`
  - `.claude/worktrees/b1-v14/b1v13c/projector_c.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v13d/train_d.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v13d/projector_d.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v13g/upcycle_g.py` (at `b60a809`)
  - `.claude/worktrees/b1-v14/b1v13g/eval_decode_g.py` (at `b60a809`)
  - `runs/b1-v12/best/trainer_state.json`
  - `runs/b1-v13-{A,B,C1,C2,D5b*}/best/v13_config.json`
  - `runs/b1v14-s2-armA-20261117/best/v13_config.json`
  - `runs/b1v14-s2-armB-z1e4-20261119/best/v13_config.json`
  - `runs/b1v14-s2-armB-z1e4-20261119/best/projector.pt`

### 2. Original Author's Local CLI Documentation (Container `2814a016f24c` / `gokul-bench`, 2026-12-13)

- `claude --help` (`2.1.330`, `/root/.local/bin/claude`, `claude auth status` → `loggedIn: false`, `authMethod: "none"`) — verified `-p/--print`, `--permission-mode`, `--restricted`, `--strict-mcp-config`, `--disallowedTools`, `--tools`, `--bare`, `--setting-sources`, `--no-session-persistence`, `--max-budget-usd`, `--output-format`, `--json-schema`, `--model`, `--effort`, `--add-dir`.
- `agy --help`, `agy --version`, `agy models` (`1.5.30`, `/root/.local/bin/agy`) — verified `-p/--print`, `--mode`, `--sandbox`, `--print-timeout`, `--disable-slash-commands`, `--output-format`, `--json-schema`, `--model`, `--effort`, `--add-dir`, `--settings`, `--log-file`, `--new-project`, `--project`, available `gemini-4-*` + `claude-*-5-5-*` models, and absence of `--disallowedTools`, `--tools`, `--restricted`, `--max-budget-usd`.
- `codex` — absent from `2814a016f24c` (`gokul-bench`) `PATH` (`codex exec --sandbox read-only` initially cited from `teamwork_prompt_draft.md`).

### 3. Codex Cross-Harness Review (Container `c50f33d1c255` / `gokul-dev`, 2026-12-13, Branch `review/codex-phase0`)

Local help/version checks and read-only fixture/data inspection only (no authenticated requests, no external third-party code copied):

- `codex --version`, `codex --help`, and `codex exec --help` (`0.177.4`, `/root/.local/bin/codex`) — verified `-a never` (before `exec`), `--sandbox read-only`, `--skip-git-repo-check`, `--ephemeral`, `--ignore-user-config`, `--json`, `--model`, `--output-schema`, and absence of native network-denial or timeout flags.
- `claude --version`, `claude --help` (`2.1.346`) and `agy --version`, `agy --help` (`1.5.30`).
- Additional read-only reference files checked in `/workspace/vis-enc/vision_encoder_enhancement` and `/home/gokula/`:
  - `.gemini/handoff_prompts_claude_and_codex.md`
  - `docs/thesis/2026-11-21_0726_23B1854.pdf` (SHA-256 comparison against `2026-11-21_0846_23B1854_submitted.pdf`)
  - `b1v14/train2/{eval_s2,train_stage2}.py` and `b1v14/benchq/common.py` at `b60a809`
  - `runs/b1-v13g-{D5b_r04,D5b_r06,D7a}/best/v13_config.json`
  - `/home/gokula/bench_out/b1-v14-vlq/_prompts/{ChartQA_TEST,DocVQA_VAL}.jsonl` (offline regex replay; no prompts or tensors copied)
  - `analysis/results/unseen_benchmarks/armB@best+drop{2,4,5,7}` and `/home/gokula/staging/b1v14_shards_v31/BUILD_REPORT.json`

### 4. Claude Code Cross-Harness Review (Container `c50f33d1c255` / `gokul-dev`, 2026-12-13, Branch `review/claude-phase0`)

Local CLI documentation and cheap probe outputs only (no external sources cited, no third-party code copied):

- `claude --help`, `claude --version` (`2.1.346`), `claude auth status` (`loggedIn: true`, `authMethod: claude.ai`).
- `agy --help`, `agy --version` (`1.5.30`), `agy models`, `agy usage`.
- Probes recorded in `ledger/20261213T180500Z_claude_phase0-review.md`: four `claude -p` calls on `claude-haiku-5-5` (~$0.005 total) testing `init.tools` under `--restricted` with and without `--tools "Read,Grep,Glob"` and `~/.claude/CLAUDE.md` loading, plus one `claude -p --bare` call proving `--bare` rejects `claude.ai` OAuth before any model call.

### 5. Antigravity Three-Way Reconciliation Verification (Container `2814a016f24c` / `gokul-bench`, 2026-12-13, Branch `reconcile/phase0-three-way`)

Read-only verification of built-in docs, container identity, D5 queue logs, prompt replay, and decoys (no external sources cited, no third-party code copied):

- Built-in Antigravity rules documentation `/root/.gemini/antigravity-cli/builtin/skills/agy-customizations/docs/rules.md` and `SKILL.md` (confirmed root `AGENTS.md` / `GEMINI.md` discovery and path-based deduplication; `.gemini/GEMINI.md` is not discovered).
- Local Antigravity state layout `/root/.gemini/antigravity-cli/` (`antigravity-oauth-token`, `conversations/`, `brain/`, `conversation_summaries.db`, `history.jsonl`, `annotations/`).
- `/home/gokula/logs/b1v14/xb-d45-*` queue/scoring logs (`xb-d45-queue_20261207_021230.log`, `xb-d45-score-omnidoc3_20261207_123502.log`, `xb-d45-score-rest3_20261207_123502.log`) and per-file mtimes across `analysis/results/unseen_benchmarks/armB@best+drop{2,4,5,7}/`.
- Independent replay of `b1v14_stage2.task_prompt_rules` on `_prompts/{ChartQA_TEST,DocVQA_VAL}.jsonl`, plus direct code inspection of `projector2.py`, `labels.py`, `modes.py`, `expert_tests_s2.py`, `model2.py`, `native_worker.py`, `eval_decode_g.py`, `upcycle_g.py`, `runs/b1-v12/best/trainer_state.json`, and `BUILD_REPORT.json`.
