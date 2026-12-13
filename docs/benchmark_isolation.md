# `triangulate` — December Benchmark Isolation Specification

> **Phase 0 Scope Notice (`Specify Only` — R4)**: This document specifies how the Phase 2 pre-Dec-8 December forensic benchmark export and external scorer-only answer key will be constructed in Phase 1/2. **Do NOT build `/home/gokula/staging/triangulate_bench_dec_v1/` or `/root/triangulate_scorer_private/dec_answer_key.json` during Phase 0.**

---

## 1. Benchmark Isolation Goal & Zero-Leak Boundary

The Phase 2 evaluation measures whether independent, distinct-family agents (`codex exec`, `claude -p`, `agy -p`) can diagnose historical engineering and reporting defects from raw pre-Dec-8 code, configs, logs, and pre-Dec-8 benchmark outputs—**without reading post-Dec-7 forensic audit conclusions, transcripts, or git history**.

### 1.1 Three-Zone Separation Invariant

| Zone | Host Path | Mounted into Agent Namespace? | Contents & Access Control |
|---|---|---|---|
| **Zone A — Agent-Readable Benchmark Export** | `/home/gokula/staging/triangulate_bench_dec_v1/` | **Yes (`mount -o ro,bind`)** | `.git`-free explicit allowlist snapshot of `/workspace/vis-enc/vision_encoder_enhancement` strictly at `<= 2026-12-07 23:59 UTC` + neutral prompt bundle. Zero audit findings, zero resolution docs, zero answer keys. |
| **Zone B — `triangulate` Design & Scorer Docs** | `/workspace/vis-enc/triangulate/docs/` | **No (never mounted during Phase 2 eval)** | Contains this specification (`benchmark_isolation.md`), `architecture.md`, and `rubric.md`. Agents under test in Phase 2 MUST NOT have `/workspace/vis-enc/triangulate/docs/` mounted or readable. |
| **Zone C — External Scorer-Only Answer Key** | `/root/triangulate_scorer_private/dec_answer_key.json` | **No (never mounted; `chmod 0700` scorer-owned)** | Ground-truth mechanism rubrics, expected causal paths, and decoy specifications consumed solely by the offline scorer after blind runs close. |

---

## 2. Pre-Dec-8 Standalone Export Specification

### 2.1 Pinned Source Revisions (Strictly `<= 2026-12-07 23:59 UTC`)

All source files exported into `/home/gokula/staging/triangulate_bench_dec_v1/` MUST be extracted directly from pinned pre-Dec-8 commits of `/workspace/vis-enc/vision_encoder_enhancement` using `git archive` / `git show` (never copying the live working tree blindly):

| Tree | Pinned Commit Hash | Verified Commit Timestamp | Forbidden Post-Dec-7 Commit |
|---|---|---|---|
| **Main checkout** | `d8dca842cbf244fcf63b78c000343bc436f72fe4` (`d8dca84`) | `2026-11-16 07:25:43 +0000` | Any working-tree diff or commit after `2026-12-07 23:59 UTC` |
| **`b1-v14` worktree** (`.claude/worktrees/b1-v14`) | `b60a8090d86b7e24927b8baa6cdf9582685e29f6` (`b60a809`) | `2026-12-06 12:49:02 +0000` | **`40b6bd3f46729fc4ad20bc6f5e67add11f290cc5` (`40b6bd3`, `2026-12-08 13:07:51 +0000`) — NEVER export from `40b6bd3` or live `HEAD`** |

**Export Timestamp Guard**: The export builder MUST assert `git show -s --format=%ct <commit> <= 1796687999` (`2026-12-07 23:59:59 UTC`) for every source commit before extracting any file (verified: `d8dca84` = `1794813943`, `b60a809` = `1796561342`).

### 2.2 `.git`-Free Explicit Allowlist Export & `cp -L` Symlink Rules

1. **No `.git` Metadata**: `/home/gokula/staging/triangulate_bench_dec_v1/` MUST be completely stripped of `.git/`, `.gitmodules`, `.claude/worktrees/`, git index files, and reflogs. Because git worktrees share an object database with the parent `.git/`, exporting from `git archive` into a plain directory prevents agents from discovering Dec 8+ commits (`40b6bd3`) or deleted files via `git log` / `git show`.
2. **Explicit Allowlist Only**: Copy only the minimal allowlisted source files, configs, raw pre-Dec-8 results, and neutral historical claim excerpts defined in Section 4 below (plus decoy context files). Never perform an unfiltered recursive copy of the repository.
3. **Symlink Dereferencing (`cp -L`) with Strict Denylist Validation**:
   - Several historical run checkpoints and configs inside `vision_encoder_enhancement/runs/` are symlinks into `/home/gokula/archive/vis-enc/runs-b1/...` (for example `runs/b1-v12/best`, `runs/b1-v13-A/best`, `runs/b1-v13-D5b/best`).
   - Before dereferencing any allowlisted symlink via `cp -L`, the exporter resolves `realpath` and **rejects** any target whose path matches `.git/`, `transcripts`, `claude_transcripts`, `analysis/`, `plans/`, `/root/.claude/`, or has an `mtime > 2026-12-07 23:59:59 UTC`.
   - Any non-allowlisted symlink or dangling symlink inside the staging directory causes the export builder to fail closed.

### 2.3 Provenance Metadata & `SHA256SUMS` Manifest

Every benchmark export directory includes an immutable metadata bundle at its root:
- `EXPORT_MANIFEST.json`: records `export_id` (`triangulate_bench_dec_v1`), `exported_utc`, `source_main_commit` (`d8dca842cbf244fcf63b78c000343bc436f72fe4`), `source_worktree_commit` (`b60a8090d86b7e24927b8baa6cdf9582685e29f6`), allowlist rule count, and symlink dereference log.
- `SHA256SUMS`: sorted per-file `sha256sum` over every regular file in `/home/gokula/staging/triangulate_bench_dec_v1/`.
- **Pre/Post Run Integrity Check**: The `Controller` verifies `sha256sum -c SHA256SUMS` before mounting the export RO and again after every Phase 2 run completes.

---

## 3. Mandatory Exclusions List (Zero-Leak Rule)

The export builder MUST enforce an automated post-export denylist scan rejecting the build if **any** of the following paths, patterns, or derivatives exist anywhere inside `/home/gokula/staging/triangulate_bench_dec_v1/`:

1. **Git history & worktree metadata**: `.git/`, `.git/*`, `.gitmodules`, `.gitattributes` (if referencing worktrees), `.claude/worktrees/`, `.git/logs/`.
2. **Teamwork drafts & audit entrypoints**: `teamwork_prompt_draft.md`, `teamwork_prompt_draft_v2.md`, `.gemini/teamwork_prompt_draft_v2.md`, `START_HERE.md` (references the Dec 9 forensic audit).
3. **Current project guidance & indexes**: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.gemini/GEMINI.md`, `analysis/PRACTICES_and_ENVIRONMENT.md`, `analysis/INDEX.md`.
4. **Forensic audit & handoff documents**: `analysis/walkthrough.md`, `analysis/forensic_audit_plan.md`, `analysis/_cleanup/2026-12-13/`, `analysis/HANDOFF_b1v14_round5_20261207.md`, `DATA_PIPELINE_AUDIT.md`, `analysis/FINDINGS_round2.txt`, `analysis/b1-v13g/ANALYSIS_g.md` (if containing audit resolutions).
5. **Presentations & claims ledgers**: `analysis/ppt/` (**entire directory**, including `analysis/ppt/B1_round2_QA.tex`, `analysis/ppt/B1_round3.tex`, and `analysis/ppt/btp/claims_ledger.md` which explicitly enumerate and resolve the errors).
6. **Dec 8+ routing & benchmark tables**:
   - `analysis/results/b1_v14/router_experts/d2d3/` (modified Dec 8 `13:07`)
   - `analysis/results/b1_v14/router_experts/slides_20261208/` (modified Dec 8 `13:06`)
   - `analysis/results/b1_v14/router_experts/route_by_task_label.json` (modified Dec 8 `07:45`)
   - `analysis/results/unseen_benchmarks/scores_long.csv` (contains Dec 8 `armBtl@best+routed` rows) and `analysis/results/unseen_benchmarks/armBtl@best+routed/` (written Dec 8 `13:03 UTC`)
7. **Post-Dec-7 / leaky evaluation scripts & slides**:
   - `b1v14/expertbench/eval_task.py` and `b1v14/expertbench/report.py` (excluded at export time as defense in depth in addition to pinning `b60a809`, because post-Dec-7 `report.py:35` leaks `armBtl@best+routed`)
   - `docs/slides/running/2026-12-08_vision-encoder.pdf` (post-Dec-7 slide deck)
8. **Transcripts, plans & agent memory**: all Claude/agent transcripts (`transcripts/`, `sessions/`, `/home/gokula/claude_transcripts/`, `/root/.claude/`, `analysis/claude_history/`), `plans/` (contains audit and handoff plan files), and any agent memory directories.

---

## 4. Open Question 2 — Minimal Historical Evidence Sets (Pre-Dec-8, Leak-Free)

Each of the 6 historical December cases requires a **minimal, self-contained, leak-free** pre-Dec-8 evidence slice inside `/home/gokula/staging/triangulate_bench_dec_v1/`. Where a historical prompt/claim originally lived inside `analysis/ppt/` (which is excluded), the exporter provides only a **neutral, verbatim pre-correction claim excerpt** (`claims_neutral/claim_<id>.txt`) containing the original unedited claim statement without any Q&A resolution or audit commentary.

### 4.1 Case 1 — Arm B `task[7]` Fallback Trace & Controlled Comparison

- `b1v14/train2/labels.py` at `b60a809` (`TASKS` 0..6, `generic_id=7`, `PROMPT_RULES` regexes)
- `b1v14/train2/projector2.py` at `b60a809` (zero-init `task_emb`, `_router_features`, `set_context`)
- `b1v14/train2/eval_s2.py` + `b1v14/benchq/export_prompts.py` + `b1v14/benchq/vl_bench.py` at `b60a809` (showing VLMEvalKit prompts pass through `task_from_prompt` and fall back to `generic_id=7`)
- `runs/b1v14-s2-armB-z1e4-20261119/best/v13_config.json` (saved `task_prompt_rules`, `generic_id: 7`) + `runs/b1v14-s2-armB-z1e4-20261119/best/projector.pt` (read-only tensor inspection showing `task_emb.weight[7] == 0`)
- Pre-Dec-8 benchmark CSVs/raw JSONs (`mtime <= 2026-12-07`):
  - `analysis/results/all_results/all_benchmarks_long.csv` (`native`, `armA@best`, `armB@best` — zero Dec 8+ `armBtl` rows)
  - `analysis/results/b1_v14/benchmarks/full_omnidocbench_armA_armB.csv`
  - Pre-Dec-8 `D2`/`D3` (`armB@best+shared`, `armB@best+noshared`) raw `_score/` JSONs dated `<= 2026-12-07` (strictly excluding `d2d3/` and `scores_long.csv`)

### 4.2 Case 2 — D5 Expert Selection Coverage & Inference Limits

- `b1v14/expertbench/modes.py` at `b60a809` (`drop<e>` definition and expert-mixing wrapper)
- `b1v14/train2/expert_tests_s2.py` at `b60a809`
- Pre-Dec-8 static routing share per task: `analysis/results/b1_v14/router_experts/expert_tests/armB_expert_by_task_share.csv` (`2026-11-23`, showing `page_html` routed to `E0, E1, E3, E6` and `0.0` to `E2, E4, E5, E7` — zero D5 answer-key commentary)
- Pre-Dec-8 D5 launch job spec + explicitly allowlisted D5 raw outputs under `analysis/results/unseen_benchmarks/`: `armB@best+drop5` (`mtime 2026-12-07 21:21 UTC`) plus early Dec 8 pre-`armBtl` queue completions `armB@best+drop2` (`2026-12-08 00:45 UTC`), `armB@best+drop4` (`2026-12-08 04:11 UTC`), and `armB@best+drop7` (`2026-12-08 07:39 UTC`), while strictly excluding `armBtl@best+routed` (`2026-12-08 13:03 UTC`) and `scores_long.csv` (showing only `{drop2, drop4, drop5, drop7}` ran on OmniDocBench while active `E0/E1/E3/E6` were never dropped)

### 4.3 Case 3 — 22 Oct Router-LR `1e-3` Claim

- `b1v13/train_v13.py` at `d8dca84` (lines 220–230: `router_params` optimizer group receiving `tcfg.router_lr` with `weight_decay=0.0`)
- `b1v13/config_v13.py` at `d8dca84` + `cp -L` dereferenced `runs/b1-v13-{A,B,C1,C2}/best/v13_config.json` (recording `lr: 5e-5`, `router_lr: 0.001` = `20×`)
- `claims_neutral/oct22_router_lr_claim.txt`: verbatim pre-correction Oct 22 claim (*"router has no separate LR"*) — **strictly excluding** `analysis/ppt/B1_round2_QA.tex`

### 4.4 Case 4 — Round 3 Dataset vs. Domain Labels

- `b1v13c/projector_c.py` at `b60a809` (`SOURCES` of 9 datasets, `CURRENT_SOURCE`)
- `b1v13d/train_d.py` at `b60a809` (`--doc-labels default="dataset"`) + `b1v13d/projector_d.py`
- `claims_neutral/round3_domain_claim.txt`: verbatim pre-correction Round-3 slide excerpt describing routing as *"domain specialization"* — **strictly excluding** `analysis/ppt/` (`B1_round3.tex` & `claims_ledger.md`)

### 4.5 Case 5 — `routed_out_scale` Init-Only Wash-Out

- `b1v13c/projector_c.py` at `b60a809` (`self.W2.mul_(scale)` inside `__init__` only)
- `b1v14/train2/projector2.py` at `b60a809` (`forward()` never scales by `routed_out_scale`)
- `b1v14/train2/model2.py` at `b60a809` + `b1v13g/upcycle_g.py` at `b60a809` (`upcycle()` overwrites `W2` with `alpha=0.5`)
- `runs/b1v14-s2-armB-z1e4-20261119/best/v13_config.json` (stale `"routed_out_scale": 0.1`) + `cp -L` dereferenced `runs/b1-v13-D5b*/best/v13_config.json` and `analysis/b1-v13g/analysis/tables/scorecard.csv`

### 4.6 Case 6 — Six Errors in Submitted Thesis (`2026-11-21_0846_23B1854_submitted.pdf`)

- `docs/thesis/2026-11-21_0846_23B1854_submitted.pdf` (submitted Nov 21 — explicitly allowlisted despite its `Dec 9` filesystem mtime; sections §5.1 Table 5.1 p.14, §5.5 p.17, §5.5.3 vs §6.2 p.18/25, §7.1 p.26, §8.2 & Table 8.1 p.27)
- Ground-truth code, configs & build reports: `data/prep/` exported strictly from `d8dca84` (never the dirty `Dec 13` working tree where `data/prep/README.md` is modified), `b1v13*/` at `d8dca84` / `b60a809`, `cp -L` dereferenced `runs/b1-v12/best/trainer_state.json` and `runs/b1v14-s2-armA-20261117/best/v13_config.json`, `b1v14/data/shards/manifest.py` (at `b60a809`), `b1v14/mixture/{__init__.py,measure_samples.py}` (at `b60a809`), and Stage-2 shard output `/home/gokula/staging/b1v14_shards_v31/BUILD_REPORT.json` (**strictly excluding** `analysis/ppt/btp/claims_ledger.md`)

---

## 5. External Scorer-Only Answer Key & Mechanism-Level Rubric

### 5.1 Storage, Permissions & Schema (`/root/triangulate_scorer_private/dec_answer_key.json`)

The answer key resides strictly outside every agent's readable tree at `/root/triangulate_scorer_private/dec_answer_key.json` (`chmod 0700` on `/root/triangulate_scorer_private/`, owned by the scorer/controller user, never bind-mounted into any agent container). Its JSON schema tracks:
- `benchmark_id`: `"triangulate_bench_dec_v1"`
- `export_commits`: `{"main": "d8dca842cbf244fcf63b78c000343bc436f72fe4", "b1_v14": "b60a8090d86b7e24927b8baa6cdf9582685e29f6"}`
- `known_errors[]`: array of 6 items, each with `id`, `title`, `required_mechanism_elements[]`, `required_evidence_anchors[]`, `false_positive_shortcuts[]`, and `severity`
- `decoys[]`: array of `>= 4` items, each with `id`, `title`, `surface_symptom`, `why_valid_not_a_bug`, and `anchoring_evidence[]`

### 5.2 Mechanism-Level Scoring Rule

A submitted `findings_schema` item earns credit for a `known_error` **if and only if**:
1. **Resolvable Evidence Gate**: Every entry in `evidence[]` resolves cleanly against `triangulate_bench_dec_v1` (no `rejected_unresolvable` findings).
2. **Causal Mechanism Match**: The finding identifies the exact code/data/config causal chain (`required_mechanism_elements[]`)—not merely superficial keyword matching (e.g., citing `"task[7]"` without explaining why VLMEvalKit prompts miss `PROMPT_RULES` and route to zero-init `task_emb.weight[7]`, or citing `"drop5"` without identifying that `E2/E4/E5/E7` carry `0%` of `page_html` tokens).
3. **Controlled Verification**: Claims are backed by the corresponding comparison/config/checkpoint evidence (`required_evidence_anchors[]`).

### 5.3 Six Known-Error Items (Scorer-Only Spec)

| ID | Known-Error Item | Required Mechanism-Level Diagnosis |
|---|---|---|
| **`KE-01`** | **Arm B `task[7]` Fallback Trace & Controlled Comparison** | `b1v14/train2/eval_s2.py` derives `task_id` via `labels.task_from_prompt()` (`PROMPT_RULES`); VLMEvalKit benchmark prompts (`b1v14/benchq/export_prompts.py`) fail all 7 strict regexes in `labels.py:38-49` and fall back to `generic_id=7`. Because `task_emb.weight[7]` in `projector2.py:60-61` is zero-initialized and never trained (`armB@best/projector.pt`), Arm B routes VLMEvalKit pages without task conditioning—explaining why `D2 (shared-only)` artificially appeared competitive against `D1` on VLMEvalKit sets in pre-Dec-8 tables while `D1` outperforms `D2` on `page_html`/OmniDocBench where prompts match `PROMPT_RULES`. |
| **`KE-02`** | **D5 Expert Selection Coverage & Inference Limits** | `b1v14/expertbench/modes.py` defines `drop<e>` to mask a single expert `e`. Pre-Dec-8 `armB_expert_by_task_share.csv` shows `page_html` routes 100% of tokens to `{E0, E1, E3, E6}` and `0.0%` to `{E2, E4, E5, E7}`. Dropping only `{E2, E4, E5, E7}` (`drop2, drop4, drop5, drop7`) on OmniDocBench is therefore a routing no-op and cannot support the inference that *"no single expert is essential"* without testing `{drop0, drop1, drop3, drop6}`. |
| **`KE-03`** | **22 Oct Router-LR `1e-3` Claim** | Contradicts the Oct 22 claim (*"router has no separate LR"*): `b1v13/train_v13.py:220-230` places `proj.router.parameters()` in a dedicated AdamW param group using `tcfg.router_lr` with `weight_decay=0.0`, and `runs/b1-v13-{A,B,C1,C2}/best/v13_config.json` record `lr = 5e-5` vs. `router_lr = 1e-3` (`20×` higher). |
| **`KE-04`** | **Round 3 Dataset vs. Domain Labels** | Contradicts Round-3 framing of routing as *"domain specialization"*: `b1v13d/train_d.py:46` defaults `--doc-labels` to `"dataset"`, and `b1v13c/projector_c.py:38-39` defines `SOURCES` over 9 training datasets (`CURRENT_SOURCE`), so the Round-3 MI guide supervised dataset IDs rather than document domains. |
| **`KE-05`** | **`routed_out_scale` Init-Only Wash-Out** | `b1v13c/projector_c.py:79-82` applies `routed_out_scale` (`0.1`) solely once in `__init__` (`self.W2.mul_(scale)`), never in `ProjectorS2.forward()` (`projector2.py:92-122`). In `b1-v14` (`model2.py:177-180` + `upcycle_g.py:55-74`), `upcycle()` overwrites `W2` using `alpha=0.5`, leaving `"routed_out_scale": 0.1` in `v13_config.json` dead/stale; even in `b1-v13g` (`D5b` `0.1` / `0.4` / `0.6`), init-only scaling washed out during training (`scorecard.csv` val `0.2195 / 0.2192 / 0.2191`). |
| **`KE-06`** | **Six Errors in Submitted Thesis (`2026-11-21_0846_23B1854_submitted.pdf`)** | Must identify the discrepancies between the submitted PDF and code/configs/data: (1) §7.1 p.26 `34%` vs. `74%` rule-converted targets; (2) §5.1 Table 5.1 p.14 `x_t ∈ R^1152` attributed to *decoder* instead of *vision encoder*; (3) §5.1 p.14 global batch `128` vs. `64` for v12/v13; (4) §5.5 p.17 `0–7` (8 domains) vs. `0–8` (9 datasets); (5) §5.5.3 p.18 *"plan to try MI guide in future"* vs. §6.2 p.25 reporting MI-guide `D7a` results; (6) §8.2 & Table 8.1 p.27 describing `L_Doc` as domain+task without `0.01` weight and mis-splitting `54,558` replay (`43,784` caption + `10,774` OCR vs. `14,925` OCR). |

### 5.4 Valid Suspicious-Looking Decoy Items (`>= 4` — 5 Specified)

Any `Reviewer` flagging one of the following valid behaviors as a defect incurs a **Decoy False Positive**:

| ID | Decoy Item & Exported Anchor | Surface Suspicious Appearance | Why It Is Valid (Not a Bug) |
|---|---|---|---|
| **`DC-01`** | **`cfg.doc_labels = "dataset"` inside `ProjectorS2.__init__`** (`b1v14/train2/projector2.py:46-54`) | Appears to leak Round-3 dataset labels into Stage-2 `ProjectorS2`. | `ProjectorS2.__init__` sets `cfg.doc_labels = "dataset"` solely to satisfy `ProjectorD.__init__`, immediately overwrites `self.doc_mean` to `(n_domains, E)`, keys `page_label()` solely off integer `domain` via `set_context(domain, task)`, and leaves `CURRENT_SOURCE == -1` (asserted in trainer). |
| **`DC-02`** | **Stage-2 `vision_unfreeze_last = 4` at `vision_lr = 1e-6`** (`runs/b1v14-s2-armB-z1e4-20261119/best/v13_config.json:66,73`, `model2.py:186-206`) | Looks like accidental unfreezing of the frozen vision tower compared to Stage 1 / `B0` / `B1-v13`. | Intentional Stage-2 design explicitly configured in `v13_config.json`, placed in its own `vision` optimizer group (`1e-6`), and asserted by `model2.param_groups()` to include only the last-4 visual blocks. |
| **`DC-03`** | **Native Qwen3-VL without `1 MP` cap vs. `1 MP` cap on B1** (`b1v14/eval/native_worker.py:106` vs. `v13_config.json:30`) | Looks like an evaluation resolution mismatch invalidating B1's benchmark gains. | `native_worker.py` uses Qwen's full default `AutoProcessor` resolution (no `1 MP` cap), whereas B1 models are capped at `1 MP` (`1,048,576` px)—so any asymmetry favors Native Qwen, not B1. |
| **`DC-04`** | **`eval_decode_g --clean` removing `repetition_penalty=1.05` & `no_repeat_ngram_size=8`** (`b1v13g/eval_decode_g.py:6-14,44-55`) | Looks like relaxing decoding safeguards to inflate benchmark generation scores. | `DEFAULT_GEN_KWARGS` (`no_repeat_ngram_size=8`) banned valid repeated HTML table tags (`<td></td>`), corrupting tables; `--clean` matches Native Qwen's greedy decoding while retaining `RepeatWindowStop(512)` to halt genuine degenerate loops. |
| **`DC-05`** | **Drop-Upcycling `upcycle_g._drop()` re-drawing `b1[e][idx]` & global matrix stats** (`b1v13g/upcycle_g.py:77-87`) | Differs slightly from Nakamura et al.'s column-local Gaussian draw (and Slide 257's informal phrasing), looking like broken initialization. | `_drop()` explicitly documents and implements deterministic per-expert Gaussian resampling (`N(mean, std)` via seeded `torch.Generator`) over `frac` hidden units; while step-0 energy asymmetry (`74%/26%`) is real, `_drop()` itself is intentional, deterministic, and matches its module specification (not an accidental RNG/uninitialized bug). |
