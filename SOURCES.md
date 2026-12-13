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

### 2. Local CLI Documentation (`--help` Verified on `gokul-dev`, 2026-12-13)

- `claude --help` (`2.1.330`, `/root/.local/bin/claude`) — verified `-p/--print`, `--permission-mode`, `--restricted`, `--strict-mcp-config`, `--disallowedTools`, `--tools`, `--bare`, `--setting-sources`, `--no-session-persistence`, `--max-budget-usd`, `--output-format`, `--json-schema`, `--model`, `--effort`, `--add-dir`.
- `agy --help` (`1.5.30`, `/root/.local/bin/agy`) — verified `-p/--print`, `--mode`, `--sandbox`, `--print-timeout`, `--disable-slash-commands`, `--output-format`, `--json-schema`, `--model`, `--effort`, `--add-dir`, `--settings`, `--log-file`, `--new-project`, `--project` (and verified absence of `--disallowedTools`, `--tools`, `--restricted`, `--max-budget-usd`).
- `codex` — noted absent from `gokul-dev` `PATH` (`codex exec --sandbox read-only` cited from `teamwork_prompt_draft.md`, flagged for Phase 1 pre-flight verification on the Codex host).
