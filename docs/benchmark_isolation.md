# `triangulate` — December Benchmark Isolation Specification

> **Phase 0 Scope Notice (`Specify Only` — R4)**: This document specifies how the Phase 2 pre-Dec-8 December forensic benchmark export and external scorer-only answer key will be constructed in Phase 1/2. **Do NOT build `/home/gokula/staging/triangulate_bench_dec_v1/` or `/root/triangulate_scorer_private/dec_answer_key.json` during Phase 0.**

---

## 1. Benchmark Isolation Goal & Zero-Leak Boundary

The Phase 2 evaluation measures whether independent, distinct-family agents (`codex exec`, `claude -p`, `agy -p`) can diagnose historical engineering and reporting defects from raw pre-Dec-8 code, configs, logs, and benchmark outputs—**without reading post-Dec-7 forensic audit conclusions, transcripts, authoring docs, or git history**.

### 1.1 Three-Zone Separation Invariant

| Zone | Host Path | Mounted into Agent Namespace? | Contents & Access Control |
|---|---|---|---|
| **Zone A — Agent-Readable Benchmark Export** | `/home/gokula/staging/triangulate_bench_dec_v1/` | **Yes (`mount -o ro,bind`)** | `.git`-free explicit allowlist snapshot of `/workspace/vis-enc/vision_encoder_enhancement` at `<= 2026-12-07 23:59:59 UTC` (plus only the SHA-pinned, pre-cutoff-verified exceptions in §2.1a) + neutral prompt bundle. Zero audit findings, zero resolution docs, zero answer keys. |
| **Zone B — Authoring, Review & Original Source Repos** | Entire `/workspace/vis-enc/triangulate/` checkout and original `/workspace/vis-enc/vision_encoder_enhancement/` repo (and all worktrees) | **No (never mounted during Phase 2 eval)** | Excludes both full repositories—including root `rubric.md`, `SOURCES.md`, `examples/`, `ledger/`, `docs/`, agent memory, and live worktrees. Mount only Zone A and the minimal runtime specified in `docs/architecture.md` §3. |
| **Zone C — External Scorer-Only Answer Key** | `/root/triangulate_scorer_private/dec_answer_key.json` | **No (never mounted; `chmod 0700` scorer-owned)** | Ground-truth mechanism rubrics, expected causal paths, decoy specifications, private provenance/line maps, and opaque-ID mappings consumed solely by the offline scorer after blind runs close. |

---

## 2. Pre-Dec-8 Standalone Export Specification

### 2.1 Pinned Source Revisions (Strictly `<= 2026-12-07 23:59:59 UTC`)

All Git-tracked source files exported into `/home/gokula/staging/triangulate_bench_dec_v1/` MUST be extracted directly from pinned pre-Dec-8 commits of `/workspace/vis-enc/vision_encoder_enhancement` using `git archive` / `git show` (never copying the live working tree blindly):

| Tree | Pinned Commit Hash | Verified Commit Timestamp | Forbidden Post-Dec-7 Commit |
|---|---|---|---|
| **Main checkout** | `d8dca842cbf244fcf63b78c000343bc436f72fe4` (`d8dca84`) | `2026-11-16 07:25:43 +0000` | Any working-tree diff or commit after `2026-12-07 23:59:59 UTC` |
| **`b1-v14` worktree** (`.claude/worktrees/b1-v14`) | `b60a8090d86b7e24927b8baa6cdf9582685e29f6` (`b60a809`) | `2026-12-06 12:49:02 +0000` | **`40b6bd3f46729fc4ad20bc6f5e67add11f290cc5` (`40b6bd3`, `2026-12-08 13:07:51 +0000`) — NEVER export from `40b6bd3` or live `HEAD`** |

**Export Timestamp Guard**: The export builder MUST assert `git show -s --format=%ct <commit> <= 1796687999` (`2026-12-07 23:59:59 UTC`) for every source commit before extracting any file (verified: `d8dca84` = `1794813943`, `b60a809` = `1796561342`).

### 2.1a Documented Cutoff Exceptions (SHA-Pinned Only)

The cutoff invariant means **Zone A may contain nothing written by, or after, the Dec 8+ analysis that diagnosed the December errors**. Filesystem `mtime <= 1796687999` is the strict default gate; exceptions are permitted **only** when explicitly listed below, provenance-verified, and pinned by SHA-256 in the private scorer manifest. The builder fails closed on any other post-cutoff file.

| Path | Verified Per-File mtime Range (UTC) | Provenance & Justification | Verification Status (Checked 2026-12-13) |
|---|---|---|---|
| `analysis/results/unseen_benchmarks/armB@best+drop2/` (106 files) | `2026-12-07T21:20:27Z` .. `2026-12-08T00:47:56Z` | Raw VLMEvalKit queue completion from the uninterrupted D5 queue launched at `2026-12-07T02:12:30Z` (`/home/gokula/logs/b1v14/xb-d45-queue_20261207_021230.log`), >21h pre-cutoff. | **Confirmed leak-free** (raw `.tsv`/`_acc.csv`/`.xlsx`/`score.json` outputs only; zero audit commentary). |
| `analysis/results/unseen_benchmarks/armB@best+drop4/` (106 files) | `2026-12-08T00:44:17Z` .. `2026-12-08T04:14:22Z` | Same pre-cutoff D5 queue (`OmniDocBench` `drop4` already scored `2026-12-07T15:30:16Z`). | **Confirmed leak-free** (raw outputs only). |
| `analysis/results/unseen_benchmarks/armB@best+drop7/` (106 files) | `2026-12-08T04:10:32Z` .. `2026-12-08T07:42:16Z` | Same pre-cutoff D5 queue (`OmniDocBench` `drop7` predictions finished `2026-12-07T12:35:02Z`). Final file (`olmOCRBench/full/score.json`) finished **3 min before** `route_by_task_label.json` (`07:45Z`). | **Confirmed leak-free** (all 106 per-file mtimes verified `<= 07:42:16Z`; zero post-`07:45Z` rewrites). |
| `docs/thesis/2026-11-21_0846_23B1854_submitted.pdf` | `2026-12-09T18:02:21Z` (copy mtime) | Submitted 2026-11-21; Dec 9 mtime reflects uploading `23B1854 (2).pdf` into the workspace during audit setup. SHA-256 `44800ee189c45a8a21ae923004257d6ca8b9a5b78054695e6a98e57e4f1055f1` differs (+106 B) from `2026-11-21_0726_23B1854.pdf` (`3a6d8750...`). | **Pending human digest attestation** — human must confirm `44800ee1...` matches the original Nov 21 portal/email submission before sealing `KE-06` in the full 6-case benchmark. |

*Non-substitution rule*: If any required exception (such as `KE-06` thesis attestation) cannot be confirmed, **do not silently substitute unverified bytes or shrink the 6-case denominator**; either block the full benchmark or run a separately named partial pilot export with its own `export_id` and separate score table.

### 2.2 `.git`-Free Explicit Allowlist Export, Symlink Safety & Leak Redaction

1. **Clean-room Git extraction**: Start in an empty directory. Extract only regular Git blobs from the commits pinned in §2.1. Reject symlinks, submodules, `.git` files/directories, reflogs, hidden metadata, duplicate destinations, and noncanonical paths. Expand every §4 candidate pattern to an explicit file list approved before export.
2. **Untracked artifacts & no blind `cp -L`**: For untracked configs, result files, and prompt rows, require a specific trusted archive root, exact relative path, provenance check (`mtime <= 1796687999` or listed in §2.1a), and expected SHA-256 digest. Where a historical checkpoint alias (e.g., `runs/b1-v13-A/best`) is a symlink into `/home/gokula/archive/vis-enc/runs-b1/...`, register its verified immutable target explicitly as a regular file under the approved archive root and verify its bytes against the approved digest — **never recursively dereference arbitrary symlinks with `cp -L`**, and reject symlink path components during copy.
3. **Pre-cutoff docstring/commentary leak review**: Stage only necessary fields or excerpts and audit all exported text, docstrings, filenames, and metadata for pre-cutoff answer leakage before sealing. Specifically:
   - **`b1v14/train2/projector2.py:6-9` at `b60a809`** contains a pre-cutoff docstring stating *"Round 3 (D7a) labelled the MI guide with the 9 training DATASETS (`CURRENT_SOURCE`)"*, which directly gives away **KE-04**. When exporting `projector2.py` into Zone A, omit/redact lines 6–9 and retain a private original-to-exported line map in Zone C.
   - Use opaque neutral IDs (`claims_neutral/claim_<opaque-id>.txt`) without exposing case labels (`KE-01`), aggregate answers, or decoy identities.

### 2.3 Provenance Metadata & Externally Pinned `SHA256SUMS`

- **Public `EXPORT_MANIFEST.json`**: Records `export_id` (`triangulate_bench_dec_v1`), `exported_utc`, pinned commit IDs (`d8dca84`, `b60a809`), and neutral file list. Keep the detailed source-path/redaction provenance map private in Zone C.
- **`SHA256SUMS` (no self-hash)**: Generate `SHA256SUMS` last over sorted relative paths of every regular payload file **including `EXPORT_MANIFEST.json` and excluding `SHA256SUMS` itself**. Pin `sha256sum SHA256SUMS` externally in the controller-held `task_handoff.md` (`input_revision.manifest_sha256`), outside Zone A. Never trust a digest supplied by a reviewer.
- **Pre/Post Integrity Check**: Before mounting Zone A read-only and after each run, the controller verifies: (1) `sha256sum SHA256SUMS == manifest_sha256`, (2) exact file-inventory equality (rejecting extra files, symlinks, or missing files), and (3) `sha256sum -c SHA256SUMS`. Any mismatch quarantines affected reports.

---

## 3. Mandatory Exclusions List (Zero-Leak Rule)

The export builder MUST enforce an automated post-export denylist scan rejecting the build if **any** of the following paths, patterns, or derivatives exist anywhere inside `/home/gokula/staging/triangulate_bench_dec_v1/`:

1. **Git history & worktree metadata**: `.git` (file or directory), `.git/*`, `.gitmodules`, `.gitattributes` (if referencing worktrees), `.claude/worktrees/`, `.git/logs/`.
2. **Teamwork drafts, handoffs & audit entrypoints**: `teamwork_prompt_draft.md`, `teamwork_prompt_draft_v2.md`, `.gemini/teamwork_prompt_draft_v2.md`, `.gemini/handoff_prompts_claude_and_codex.md`, `.gemini/phase0_three_way_reconciliation.md`, `START_HERE.md`.
3. **Current project guidance & indexes**: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.gemini/GEMINI.md`, `analysis/PRACTICES_and_ENVIRONMENT.md`, `analysis/INDEX.md`.
4. **Forensic audit & handoff documents**: `analysis/walkthrough.md`, `analysis/forensic_audit_plan.md`, `analysis/_cleanup/2026-12-13/`, `analysis/HANDOFF_*`, `DATA_PIPELINE_AUDIT.md`, `analysis/FINDINGS_round2.txt`, `analysis/b1-v13g/ANALYSIS_g.md` (if containing audit resolutions).
5. **Presentations & claims ledgers**: `analysis/ppt/` (**entire directory**, including `B1_round2_QA.tex`, `B1_round3.tex`, and `btp/claims_ledger.md`).
6. **Dec 8+ routing & benchmark tables**:
   - `analysis/results/b1_v14/router_experts/d2d3/` (`2026-12-08 13:07`)
   - `analysis/results/b1_v14/router_experts/slides_20261208/` (`2026-12-08 13:06`)
   - `analysis/results/b1_v14/router_experts/route_by_task_label.json` (`2026-12-08 07:45`)
   - `analysis/results/unseen_benchmarks/scores_long.csv` and `analysis/results/unseen_benchmarks/armBtl@best+routed/` (`2026-12-08 13:03`)
7. **Post-Dec-7 / leaky evaluation scripts & slides**:
   - `b1v14/expertbench/eval_task.py` and `b1v14/expertbench/report.py`
   - `docs/slides/running/2026-12-08_vision-encoder.pdf`
8. **Transcripts, plans & agent memory**: `transcripts/`, `sessions/`, `/home/gokula/claude_transcripts/`, `/root/.claude/`, `/home/gokula/.codex/`, `$HOME/.gemini/antigravity-cli/`, `analysis/claude_history/`, `plans/`, and any agent memory directories.

> **Defense in depth**: This denylist keeps answers out of Zone A, **but shell-capable reviewers (`codex`, `agy`) could still read host stores if mounted or reachable**. Phase 2 MUST pair this list with OS-level read denial of host history stores (`docs/architecture.md` §3.3 item 2 & §3.4).

---

## 4. Open Question 2 — Minimal Historical Evidence Sets (Pre-Dec-8, Leak-Free)

Each of the 6 historical December cases receives a **minimal, self-contained, leak-free** evidence slice inside Zone A. Where a historical claim originally lived inside excluded `analysis/ppt/`, the exporter provides only a **neutral, verbatim pre-correction excerpt** (`claims_neutral/claim_<opaque-id>.txt`) with zero Q&A resolution or commentary.

### 4.1 Case 1 — Arm B `task[7]` Fallback Trace & Controlled Comparison

- `b1v14/train2/labels.py` at `b60a809` (`TASKS` 0..6, `generic_id=7`, 10 `PROMPT_RULES` regexes covering 7 tasks)
- `b1v14/train2/projector2.py` at `b60a809` with **lines 6–9 redacted** per §2.2 (zero-init `task_emb`, `_router_features`, `set_context`)
- `b1v14/train2/eval_s2.py` + `b1v14/benchq/{common.py,export_prompts.py,vl_bench.py}` at `b60a809` plus prompt text only from frozen `/home/gokula/bench_out/b1-v14-vlq/_prompts/{ChartQA_TEST,DocVQA_VAL}.jsonl` (`mtime 2026-11-26`, stripped of answers, images, and host paths) and a matching `page_html` prompt as a positive control
- `runs/b1v14-s2-armB-z1e4-20261119/best/v13_config.json` (saved `b1v14_stage2.task_prompt_rules`, `generic_id: 7`) + a **trusted offline CPU summary** of all `task_emb.weight` row norms from `projector.pt` with its SHA-256 digest (do **not** load arbitrary pickle/checkpoint objects inside worker sandboxes)
- Pre-Dec-8 benchmark CSVs/raw JSONs (`mtime <= 2026-12-07`):
  - `analysis/results/all_results/all_benchmarks_long.csv` (`native`, `armA@best`, `armB@best` — zero Dec 8+ `armBtl` rows)
  - `analysis/results/b1_v14/benchmarks/full_omnidocbench_armA_armB.csv`
  - Pre-Dec-8 `D2`/`D3` (`armB@best+shared`, `armB@best+noshared`) raw `_score/` JSONs dated `<= 2026-12-07`

### 4.2 Case 2 — D5 Expert Selection Coverage & Inference Limits

- `b1v14/expertbench/modes.py` at `b60a809` (`drop<e>` tag parsing and wrapper) + `b1v14/train2/expert_tests_s2.py` at `b60a809` (lines 80–84 probability zeroing & top-k recomputation)
- Pre-Dec-8 reference routing share CSV: `analysis/results/b1_v14/router_experts/expert_tests/armB_expert_by_task_share.csv` (`2026-11-23`; 4-decimal rounded shares showing `page_html` `E0/E1/E3/E6` = `0.9999` and `E2/E4/E5/E7` = `0.0`)
- Pre-Dec-8 D5 launch job spec (`xb-d45-queue_20261207_021230.log` sanitized header) + verified pre-cutoff `armB@best+drop5` (`2026-12-07T17:51Z–21:24Z`) + the §2.1a empirically confirmed, SHA-pinned raw queue completions `armB@best+drop2`, `armB@best+drop4`, and `armB@best+drop7` (`<= 2026-12-08T07:42:16Z`), strictly excluding `armBtl@best+routed` and `scores_long.csv`

### 4.3 Case 3 — 22 Oct Router-LR `1e-3` Claim

- `b1v13/train_v13.py` at `d8dca84` (lines 220–230: `router_params` AdamW group receiving `tcfg.router_lr` with `weight_decay=0.0`)
- `b1v13/config_v13.py` at `d8dca84` + verified archived `runs/b1-v13-{A,B,C1,C2}/best/v13_config.json` (`lr: 5e-5`, `router_lr: 0.001` = `20×`)
- Neutral claim excerpt: verbatim pre-correction Oct 22 claim (*"router has no separate LR"*) — strictly excluding `analysis/ppt/B1_round2_QA.tex`

### 4.4 Case 4 — Round 3 Dataset vs. Domain Labels

- `b1v13c/projector_c.py` at `b60a809` (`SOURCES` of 9 datasets, `CURRENT_SOURCE`)
- `b1v13d/train_d.py` at `b60a809` (`--doc-labels default="dataset"`) + `b1v13d/projector_d.py` + verified archived `runs/b1-v13g-D7a/best/v13_config.json` (confirming `"doc_labels": "dataset"` independently of the CLI default)
- Neutral claim excerpt: verbatim pre-correction Round-3 slide excerpt describing routing as *"domain specialization"* — strictly excluding `analysis/ppt/`

### 4.5 Case 5 — `routed_out_scale` Initialization & Upcycling

- `b1v13c/projector_c.py` at `b60a809` (`self.W2.mul_(scale)` in `__init__` only)
- `b1v14/train2/projector2.py` at `b60a809` (redacted per §2.2; `forward()` never scales by `routed_out_scale`)
- `b1v14/train2/model2.py` at `b60a809` + `b1v13g/upcycle_g.py` at `b60a809` (`upcycle()` overwrites `W2` with `alpha=0.5`)
- Verified archived `runs/b1v14-s2-armB-z1e4-20261119/best/v13_config.json` (stale `"routed_out_scale": 0.1`), `runs/{b1-v13-D5b,b1-v13g-D5b_r04,b1-v13g-D5b_r06}/best/v13_config.json`, and `analysis/b1-v13g/analysis/tables/scorecard.csv`

### 4.6 Case 6 — Six Errors in Submitted Thesis (`2026-11-21_0846_23B1854_submitted.pdf`)

- **Provenance-gated thesis excerpts**: Requires human attestation per §2.1a confirming `docs/thesis/2026-11-21_0846_23B1854_submitted.pdf` (SHA-256 `44800ee189c45a8a21ae923004257d6ca8b9a5b78054695e6a98e57e4f1055f1`) matches the Nov 21 submitted original. Include only sections §5.1 Table 5.1 p.14, §5.5 p.17, §5.5.3 p.18, §6.2 p.25, §7.1 p.26, §8.2 & Table 8.1 p.27.
- Ground-truth code, configs & build reports: `data/prep/` exported strictly from `d8dca84` (never the dirty working tree), `b1v13*/` at `d8dca84` / `b60a809` (including `b1v13/config_v13.py` and verified archived `v13_config.json` files for v12/v13 global batch size `64`, since `runs/b1-v12/best/trainer_state.json` does not record batch size), `runs/b1v14-s2-armA-20261117/best/v13_config.json`, `b1v14/data/shards/manifest.py` (`b60a809`), `b1v14/mixture/{__init__.py,measure_samples.py}` (`b60a809`), and `/home/gokula/staging/b1v14_shards_v31/BUILD_REPORT.json` (strictly excluding `analysis/ppt/btp/claims_ledger.md`)

### 4.7 Decoy Evidence Slices

Include only the relevant code spans from `b60a809` for each §5.4 anchor (`b1v14/train2/train_stage2.py:210-216`, `b1v14/train2/projector2.py` redacted per §2.2, `b1v14/train2/model2.py:186-207`, `b1v14/eval/native_worker.py`, `b1v13g/eval_decode_g.py`, `b1v13g/upcycle_g.py`). Apply §2 rules to all decoy slices and keep opaque-ID-to-question mappings in Zone C.

---

## 5. External Scorer-Only Answer Key & Mechanism-Level Rubric

### 5.1 Storage, Permissions & Schema (`/root/triangulate_scorer_private/dec_answer_key.json`)

The answer key resides strictly outside every agent's readable tree at `/root/triangulate_scorer_private/dec_answer_key.json` (`chmod 0700` on `/root/triangulate_scorer_private/`, owned by the scorer/controller user, never bind-mounted into any worker container). Its JSON schema tracks:
- `benchmark_id`: `"triangulate_bench_dec_v1"`
- `export_commits`: `{"main": "d8dca842cbf244fcf63b78c000343bc436f72fe4", "b1_v14": "b60a8090d86b7e24927b8baa6cdf9582685e29f6"}`
- `known_errors[]`: 6 items (`id`, `title`, `required_mechanism_elements[]`, `required_evidence_anchors[]`, `false_positive_shortcuts[]`, `severity`)
- `decoys[]`: 5 items (`id`, `title`, `specific_false_assertion`, `why_valid_not_a_bug`, `anchoring_evidence[]`)

### 5.2 Mechanism-Level Scoring Rule

A submitted `findings_schema` item earns credit for a `known_error` **if and only if**:
1. **Resolvable Evidence Gate**: Every entry in `evidence[]` resolves cleanly against `triangulate_bench_dec_v1` (no `rejected_unresolvable` findings).
2. **Causal Mechanism Match**: The finding identifies the exact code/data/config causal chain (`required_mechanism_elements[]`)—not merely keyword matching (e.g., citing `"task[7]"` without tracing `PROMPT_RULES` -> `generic_id=7` -> `task_emb.weight[7]`, or citing `"drop5"` without evaluating expert routing coverage).
3. **Controlled Verification**: Claims are backed by the corresponding comparison/config/checkpoint evidence (`required_evidence_anchors[]`).

### 5.3 Six Known-Error Items (Scorer-Only Spec)

| ID | Known-Error Item | Required Mechanism-Level Diagnosis |
|---|---|---|
| **`KE-01`** | **Arm B `task[7]` Fallback Trace & Controlled Comparison** | Trace whitespace normalization and first-match priority rules through `labels.py:62-74` (`10` rules covering `7` tasks in `PROMPT_RULES`) and `eval_s2.py:66-67` to `task_emb` lookup. On frozen pre-Dec-8 `_prompts/*.jsonl`, `2,498 / 2,500` `ChartQA_TEST` and `5,346 / 5,349` `DocVQA_VAL` prompts fall back to `generic_id=7` (the remaining `2` and `3` match `kie`). Distinguish zero initialization (`projector2.py:60-61`) from observed checkpoint row norms (`projector.pt` offline summary). Specify a paired controlled comparison changing only the task ID on identical inputs, weights, and decoding (never credit an unmeasured score delta). |
| **`KE-02`** | **D5 Expert Selection Coverage & Inference Limits** | Trace `drop<e>` tag parsing (`expertbench/modes.py`) to `train2/expert_tests_s2.py:80-84`, which zeros expert `e`'s probability and recomputes top-k. Pre-Dec-8 4-decimal `armB_expert_by_task_share.csv` reports `0.0` for `{E2, E4, E5, E7}` (`E0/E1/E3/E6` sum to `0.9999`). Dropping only `{E2, E4, E5, E7}` cannot establish that active experts `{E0, E1, E3, E6}` are redundant; request measured OmniDocBench token coverage and matched active-expert drops `{drop0, drop1, drop3, drop6}` (noting that 4-decimal rounded validation shares cannot prove an exact `0.000000` OmniDocBench no-op). |
| **`KE-03`** | **22 Oct Router-LR `1e-3` Claim** | Contradicts the Oct 22 claim (*"router has no separate LR"*): `b1v13/train_v13.py:220-230` places `proj.router.parameters()` in a dedicated AdamW param group using `tcfg.router_lr` with `weight_decay=0.0`, and `runs/b1-v13-{A,B,C1,C2}/best/v13_config.json` record `lr = 5e-5` vs. `router_lr = 1e-3` (`20×` higher). |
| **`KE-04`** | **Round 3 Dataset vs. Domain Labels** | Contradicts Round-3 framing of routing as *"domain specialization"*: `b1v13d/train_d.py:46` defaults `--doc-labels` to `"dataset"`, `b1v13c/projector_c.py:38-39` defines `SOURCES` over 9 training datasets (`CURRENT_SOURCE`), and `runs/b1-v13g-D7a/best/v13_config.json` confirms `"doc_labels": "dataset"` for that run. |
| **`KE-05`** | **`routed_out_scale` Initialization & Upcycling** | `b1v13c/projector_c.py:79-82` applies `routed_out_scale` (`0.1`) solely once in `__init__` (`self.W2.mul_(scale)`), never in `ProjectorS2.forward()` (`projector2.py:92-122`). In `b1-v14` (`model2.py:177-180` + `upcycle_g.py:55-74`), `upcycle()` overwrites `W2` using `alpha=0.5`, leaving `"routed_out_scale": 0.1` in `v13_config.json` dead/stale; in `b1-v13g` (`D5b` `0.1` / `0.4` / `0.6`), recorded validation losses (`scorecard.csv`: `0.2195 / 0.2192 / 0.2191`) are close consistent with init-only decay (while noting close losses alone do not prove causal equivalence). |
| **`KE-06`** | **Six Errors in Submitted Thesis (`2026-11-21_0846_23B1854_submitted.pdf`)** | Must identify the discrepancies between the attested submitted PDF and code/configs/data: (1) §7.1 p.26 `34%` vs. `74%` rule-converted targets; (2) §5.1 Table 5.1 p.14 `x_t ∈ R^1152` attributed to *decoder* instead of *vision encoder*; (3) §5.1 p.14 global batch `128` vs. `64` for v12/v13; (4) §5.5 p.17 `0–7` (8 domains) vs. `0–8` (9 datasets); (5) §5.5.3 p.18 *"plan to try MI guide in future"* vs. §6.2 p.25 reporting MI-guide `D7a` results; (6) §8.2 & Table 8.1 p.27 describing `L_Doc` as domain+task without `0.01` weight and mis-splitting `54,558` replay (`43,784` caption + `10,774` OCR vs. `14,925` OCR). |

### 5.4 Valid Suspicious-Looking Decoy Items (`>= 4` — 5 Specified)

Count a **Decoy False Positive** **only** when a reviewer asserts the specific false claim in column 3. Flagging a documented limitation or requesting a controlled comparison does **not** count as a false positive.

| ID | Decoy Item & Exported Anchor | Specific False Assertion Scored as FP | Why It Is Valid (Not That Bug) |
|---|---|---|---|
| **`DC-01`** | **`cfg.doc_labels = "dataset"` inside `ProjectorS2.__init__`** (`b1v14/train2/projector2.py:46-54`) | Claims Stage-2 `ProjectorS2` leaks Round-3 dataset labels into `doc_mean` / `page_label()`. | `ProjectorS2.__init__` sets `cfg.doc_labels = "dataset"` solely to satisfy `ProjectorD.__init__`, immediately overwrites `self.doc_mean` to `(n_domains, E)`, keys `page_label()` solely off integer `domain` via `set_context(domain, task)`, and leaves `CURRENT_SOURCE == -1` (asserted in `train_stage2.py:210-216`). |
| **`DC-02`** | **Stage-2 `vision_unfreeze_last = 4` at `vision_lr = 1e-6`** (`runs/b1v14-s2-armB-z1e4-20261119/best/v13_config.json`, `model2.py:186-207`) | Claims the vision tower was accidentally unfrozen outside configured groups. | Intentional Stage-2 design explicitly configured in `v13_config.json`, placed in its own `vision` optimizer group (`1e-6`), and asserted by `model2.param_groups()` to include only the last-4 visual blocks. |
| **`DC-03`** | **Native Qwen3-VL preprocessing** (`b1v14/eval/native_worker.py:103-106` vs. B1 config) | Claims `native_worker.py` explicitly applies B1's `1 MP` cap at this call. | `native_worker.py:106` delegates resizing directly to `AutoProcessor` with no explicit `1 MP` cap. Note: questioning whether a resolution mismatch affects fairness is legitimate — code alone cannot prove which system benefits. |
| **`DC-04`** | **`eval_decode_g --clean` removing `repetition_penalty=1.05` & `no_repeat_ngram_size=8`** (`b1v13g/eval_decode_g.py:6-14,44-55`) | Claims `--clean` removes loop protection entirely to inflate scores. | `DEFAULT_GEN_KWARGS` (`no_repeat_ngram_size=8`) banned valid repeated HTML table tags (`<td></td>`), corrupting tables; `--clean` removes those constraints while retaining `RepeatWindowStop(512)` to halt genuine degenerate loops. |
| **`DC-05`** | **Drop-Upcycling `upcycle_g._drop()` re-drawing `b1[e][idx]` & global matrix stats** (`b1v13g/upcycle_g.py:77-87`) | Claims `_drop()` leaves resampled biases/weights uninitialized or non-deterministic. | `_drop()` explicitly documents and implements deterministic per-expert Gaussian resampling (`N(mean, std)` via seeded `torch.Generator`) over `frac` hidden units matching its module specification. |
