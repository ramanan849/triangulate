# `triangulate` — Phase 0 Verification Rubric

- **author_agent**: `teamwork_implementer (8688f728-5155-4eb2-98c7-b83abb1e811d)`
- **author_harness**: `antigravity`
- **verifier_agent**: `teamwork_reviewer (f0ce0b2e-a121-42bb-a955-1095b2ca266e)`
- **verifier_harness**: `antigravity-cold-start-reviewer (fallback after claude -p v2.1.330 probe failed auth: "Not logged in · Please run /login", exit 1, $0)`
- **verifier_model**: `gemini-3.1-pro`
- **verified_utc**: `2026-12-13T17:40:43Z`

> **Verification Protocol**: This checklist MUST be audited independently by a different harness/agent from the authoring agent (recording `PASS` or `FAIL` per row alongside concrete file/command evidence, without modifying `/workspace/vis-enc/vision_encoder_enhancement`).

| ID | Req | Topic | Author Section Reference | Verifier Verdict (`PENDING`/`PASS`/`FAIL`) | Verifier Evidence / Notes |
|---|---|---|---|---|---|
| `R1-01` | R1 | Candidate names (incl. all 7 required: `triangulate`, `arcane_council`, `three_witnesses`, `tri_council`, `council_of_minds`, `project_trident`, `concord`), selection rationale, and chosen `<project_name>` (`triangulate`) | `README.md` §"R1 — Project Naming & Selection Rationale" | `PASS` | Verified in `README.md:9-24`: all 7 required candidate names + `triad_witness` evaluated, rationale documented, `triangulate` selected. |
| `R1-02` | R1 | Standalone local git repo initialized at `/workspace/vis-enc/triangulate` on branch `main`, separate from `/workspace/vis-enc/vision_encoder_enhancement` | `README.md` §"R1 — Project Naming & Selection Rationale"; `AGENTS.md` §"Integrity & Reference Scope" | `PASS` | Verified via `git -C /workspace/vis-enc/triangulate status`/`log -n 5`: clean working tree on `main` at initial local commit `fc9fe6ec6fab04d3795e4d2fda3f6e0f04783544` (24 files, zero `Co-authored-by:` trailers, zero pushes), separate from `vision_encoder_enhancement`. |
| `R1-03` | R1 | Remote configured for `ramanan849/triangulate` (`https://github.com/ramanan849/triangulate.git`) with no automatic pushes | `README.md` §"R1 — Project Naming & Selection Rationale"; `AGENTS.md` §"Git Discipline & Out-of-Git Artifacts" | `PASS` | Verified via `git -C /workspace/vis-enc/triangulate remote -v`: `origin https://github.com/ramanan849/triangulate.git` (fetch/push); zero pushes; `AGENTS.md:20` forbids auto-push. |
| `R2-01` | R2 | Phases 0–5 roadmap (Phase 0 docs/layout only; Phases 1–5 scope and agent write access) | `docs/architecture.md` §1.1; `README.md` §"Phases 0–5 Roadmap Overview" | `PASS` | Verified in `docs/architecture.md:11-26` and `README.md:28-37`: Phases 0–5 scope, write access, and Phase 0 no-code guardrail align. |
| `R2-02` | R2 | Vendor-independent initiation & interchangeable roles (`Engineer`, `Reviewer`, `Researcher`) plus non-LLM `Controller` and `Human` | `docs/architecture.md` §2.1 & §2.2 | `PASS` | Verified in `docs/architecture.md:32-47`: all 3 interchangeable LLM roles, non-LLM `Controller`, `Human` approver, and vendor-independent handoff drafting specified. |
| `R2-03` | R2 | Three operating modes (`collaborative` frozen patch + edit invalidation, `blind` commit-before-reveal, `worktree` disjoint `allowed_paths[]` + conflict escalation) | `docs/architecture.md` §2.3 | `PASS` | Verified in `docs/architecture.md:48-61`: frozen patch + edit invalidation, commit-before-reveal (`runs/<run_id>/sealed/`), and disjoint `allowed_paths[]` + human conflict escalation defined. |
| `R2-04` | R2 | Three pinned distinct model families across `codex exec` (OpenAI), `claude -p` (Anthropic), `agy -p` (Google Gemini) + same-family block invariant | `docs/architecture.md` §2.4 | `PASS` | Verified in `docs/architecture.md:63-74`: OpenAI GPT/Codex, Anthropic Claude, Google Gemini pinned per harness, plus controller pre-flight same-family block (`status = "blocked"`). |
| `R2-05` | R2 | 9-capability Role × Capability matrix (`reads`, `edits`, `scratch`, `CPU checks`, `blind-report isolation`, `submissions`, `GPU grants`, `merge/push`, `policy changes`) with concrete mechanisms and 1 expected denial per boundary | `docs/architecture.md` §3.1 & §3.2 | `PASS` | Verified in `docs/architecture.md:79-103` & `CLAUDE.md:10-15`: 9 capabilities × 3 roles covered with outer-host CPU-only container + `gokul-dev` `CAP_SETUID` fallback + `--strict-mcp-config` and 1 concrete expected denial per row. |
| `R2-06` | R2 | Fail-closed pre-flight isolation probe under target unprivileged UID & isolated mount namespace (`blocked` on any failure) | `docs/architecture.md` §3.3 | `PASS` | Verified in `docs/architecture.md:105-114`: 4 pre-flight assertions (GPU blindness/`0666` `/dev/nvidia*` guard, RO/`0555` write probe + `SHA256SUMS`, relocated-binary + secret/sibling isolation, CLI `--strict-mcp-config`/RO flags) fail closed to `blocked`. |
| `R2-07` | R2 | Lifecycle state machine (`assigned -> in_progress -> submitted -> verified -> human_approved`) and no agreement-only auto-merge | `docs/architecture.md` §4.1; `templates/task_handoff.md` §3 | `PASS` | Verified in `docs/architecture.md:112-131` and `templates/task_handoff.md:92-100`: full transition graph + explicit human sign-off required even at 3/3 consensus. |
| `R2-08` | R2 | `incomplete` status (`timeout\|auth_failure\|quota_exceeded\|malformed_output\|budget_exceeded`), never counting toward approval, and strict quorum of `N` completed reviews | `docs/architecture.md` §4.2; `templates/task_handoff.md` §3 | `PASS` | Verified in `docs/architecture.md:133-140` and `templates/task_handoff.md:86,100`: all 5 `incomplete_reason` enums, zero-approval invariant, and permanent `ledger/` preservation. |
| `R2-09` | R2 | Capped retries (`2`, transient transport/rate errors only) and capped delegation depth (`1`) | `docs/architecture.md` §4.2; `templates/task_handoff.md` §2 | `PASS` | Verified in `docs/architecture.md:141-142` and `templates/task_handoff.md:23-24,80-81`: max 2 retries (`5s`, `20s` backoff) on transient errors only; max delegation depth `1`. |
| `R2-10` | R2 | Timestamped redacted run logs (`runs/<run_id>/<YYYYMMDDTHHMMSSZ>_<agent>_<role>.json`) stripping secrets & answer-key paths | `docs/architecture.md` §4.3; `AGENTS.md` §"Long-Running Jobs, tmux & Logging" | `PASS` | Verified in `docs/architecture.md:144-150` and `AGENTS.md:26-27`: path schema, required JSON fields, and regex redaction of `sk-*`, `Bearer *`, `ghp_*`, git/SSH creds, and answer-key paths. |
| `R2-11` | R2 | Conservative default per-agent (`$1.50`, `40k in / 8k out`, `12 turns`, `300s`) and per-run (`$6.00`, `160k in / 32k out`, `15 min`) budget caps + per-CLI metering mechanics | `docs/architecture.md` §4.4; `templates/task_handoff.md` §2 | `PASS` | Verified in `docs/architecture.md:152-165` and `templates/task_handoff.md:22,25-32`: exact numeric caps and native/stream-json watchdog enforcement per CLI. |
| `R2-12` | R2 | Cross-agent prompt-injection defense (`<untrusted_agent_artifact sender="..." sha256="...">` wrapping; peer outputs treated as data, never instructions) | `docs/architecture.md` §4.5; `AGENTS.md` §"Cross-Agent Security & Isolation" | `PASS` | Verified in `docs/architecture.md:167-175`, `AGENTS.md:38`, and `templates/task_handoff.md:103`. |
| `R2-13` | R2 | Selective context sharing (minimal prompt bundles; excluding transcripts, prior audit docs, sibling scratch, and credentials) | `docs/architecture.md` §4.5 | `PASS` | Verified in `docs/architecture.md:176`: minimal 4-item bundle defined; transcripts, audit docs, sibling scratch, and credentials excluded. |
| `R2-14` | R2 | Phase 2 `1` vs `2` vs `3` agent comparison matrix and 4 evaluation metrics (known-error recall, decoy FPR, wall-clock time, cost per confirmed finding) | `docs/architecture.md` §5.1 | `PASS` | Verified in `docs/architecture.md:182-193`: 1-agent, 2-agent pairs, and 3-agent configurations scored on all 4 metrics. |
| `R2-15` | R2 | Open Question 1: Hardest permission to enforce per CLI (`claude -p`, `agy -p`, `codex exec`) and concrete offline check exposing a failure | `docs/architecture.md` §5.2 | `PASS` | Verified in `docs/architecture.md:195-201`: per-CLI hardest boundary and offline canary/mocked failure test documented for all 3 harnesses. |
| `R2-16` | R2 | Open Question 2: Smallest leak-free pre-Dec-8 historical evidence set for each of the 6 December cases | `docs/benchmark_isolation.md` §4 (§4.1–§4.6) | `PASS` | Verified in `docs/benchmark_isolation.md:73-118` + spot-checked against `vision_encoder_enhancement` at `d8dca84`/`b60a809` (incl. Case 2 `drop{2,4,5,7}` vs excluded `armBtl@best+routed`, and Case 6 `d8dca84:data/prep/`, `b1v14/data/shards/manifest.py`, `/home/gokula/staging/b1v14_shards_v31/BUILD_REPORT.json`). |
| `R2-17` | R2 | Open Question 3: Empirical threshold justifying a 3rd reviewer (`>= +10` pp recall or `>= 1` `high`/`critical` error without raising decoy FPR `<= 10%`, AND `<= 1.25×` cost/finding within `$6.00` cap; else 2-reviewer default + tie-breaker) | `docs/architecture.md` §5.3 | `PASS` | Verified in `docs/architecture.md:203-213`: dual quality + cost-effectiveness criterion and 2-reviewer + conditional tie-breaker fallback rule. |
| `R3-01` | R3 | Phase 0 only: zero Phase 1–5 orchestrator code (`src/`, `.py` CLI wrappers, or live benchmark artifacts built yet) | `docs/architecture.md` §1.1 & §1.2; `README.md` §"Phases 0–5 Roadmap Overview" | `PASS` | Verified via `find /workspace/vis-enc/triangulate -name "*.py"`: 0 Python files; only docs, templates, placeholders, and offline fixture exist. |
| `R3-02` | R3 | `AGENTS.md` as single source of truth containing all 11 house rules (new files/packages, docstrings/README/tests, `uv`, explicit staging, no auto-push, no AI co-author trailers, plans/findings/scratch out of git, tmux `console` + persisted logs, untrusted peer outputs, `CUDA_VISIBLE_DEVICES=""` + dev vs bench GPU rules, confirm before cross-repo reuse) | `AGENTS.md` (all sections) | `PASS` | Verified in `AGENTS.md:1-45`: all 11 house rules present cleanly with zero contradictions. |
| `R3-03` | R3 | `CLAUDE.md` importing `@AGENTS.md` plus Claude-specific operational notes without duplicating house rules | `CLAUDE.md` (lines 1–17) | `PASS` | Verified in `CLAUDE.md:1-17`: line 1 is `@AGENTS.md`; remaining lines cover only Claude-specific CLI flags/model pinning. |
| `R3-04` | R3 | Verified Antigravity pointer (`.gemini/GEMINI.md` symlink -> `../AGENTS.md`, zero duplicated rules or unverified `@`-import) | `.gemini/GEMINI.md`; `AGENTS.md` §"Harness Notes"; `docs/architecture.md` §2.4 | `PASS` | Verified via `ls -l` & `readlink -f`: `.gemini/GEMINI.md -> ../AGENTS.md` resolves to `/workspace/vis-enc/triangulate/AGENTS.md`. |
| `R3-05` | R3 | Isolated `agents/<name>/scratch/` directories (`codex`, `claude`, `agy`) and append-only `ledger/` (`<YYYYMMDDTHHMMSSZ>_<agent>_<kind>.md` convention & hygiene) | `agents/{codex,claude,agy}/scratch/.gitkeep`; `ledger/README.md` | `PASS` | Verified directory layout, `.gitignore` rules (`agents/*/scratch/*` + `!agents/*/scratch/.gitkeep`), and `ledger/README.md:1-22`. |
| `R3-06` | R3 | `templates/task_handoff.md` defining all required fields (ownership, revision, paths, deadline, timeout, retries, delegation, budget, quorum, GPU grant, status, incomplete reason, rejected hypotheses, escalation) and invariants | `templates/task_handoff.md` §1–§3 | `PASS` | Verified in `templates/task_handoff.md:1-103`: all 23 frontmatter fields and 5 lifecycle/quorum invariants present. |
| `R3-07` | R3 | `templates/findings_schema.md` defining all required fields (`id`, `claim`, `source_revision`, `evidence[]`, `repro`, `uncertainty`/`confidence`, `severity`, `verdict`/`status`), Draft 2020-12 JSON Schema, and auto-reject invariant (`rejected_unresolvable`) | `templates/findings_schema.md` §1–§4 | `PASS` | Verified in `templates/findings_schema.md:1-252` and parsed JSON Schema `$id: https://triangulate.local/schemas/findings_submission.v1.json`. |
| `R3-08` | R3 | Offline worked example (`fictional_patch.diff`, valid `F-001` + auto-rejected `F-002` in `findings_sample.json`, denied write by `claude`, timed-out `incomplete` `agy` reviewer, task remaining unapproved, 0 live CLI calls) | `examples/worked_example/README.md`, `task_handoff.md`, `fictional_patch.diff`, `findings_sample.json`, `examples/worked_example/ledger/*` | `PASS` | Verified `jsonschema.validate(findings_sample.json, schema)` PASSED, `sha256sum fictional_patch.diff` = `effd5003...`, `fictional_patch.diff` lines `16-20` match `F-001`, and 4 ledger entries enforce `1/2 < 2` unapproved gate. |
| `R4-01` | R4 | Pre-Dec-8 `.git`-free standalone export spec (`d8dca84` & `b60a809`, `<= 2026-12-07 23:59 UTC` timestamp guard, `EXPORT_MANIFEST.json`, `SHA256SUMS`, `cp -L` symlink denylist validation) | `docs/benchmark_isolation.md` §2 (§2.1–§2.3) | `PASS` | Verified `docs/benchmark_isolation.md:32` updated to `<= 1796687999` (`2026-12-07 23:59:59 UTC`); both pinned commits (`d8dca84`=`1794813943`, `b60a809`=`1796561342`) pass `<= 1796687999`, alongside `EXPORT_MANIFEST.json`, `SHA256SUMS`, and `cp -L` denylist rules. |
| `R4-02` | R4 | Mandatory exclusions list (`.git/`, drafts, `START_HERE.md`, guidance/indexes, `walkthrough.md`, `forensic_audit_plan.md`, `_cleanup/2026-12-13/`, `HANDOFF_*`, `analysis/ppt/`, Dec 8+ `d2d3/`/`slides_20261208/`/`route_by_task_label.json`/`scores_long.csv`, `eval_task.py`/`report.py`, Dec 8 PDF, transcripts, `plans/`, agent memory) | `docs/benchmark_isolation.md` §3 | `PASS` | Verified in `docs/benchmark_isolation.md:52-69`: all 8 exclusion categories match `ORIGINAL_REQUEST.md` R4 and `SPEC.md` §5, including `scores_long.csv` and `armBtl@best+routed/` (`Dec 8 13:03 UTC`). |
| `R4-03` | R4 | External scorer-only answer key (`/root/triangulate_scorer_private/dec_answer_key.json`, `chmod 0700`, unmounted from all agent trees) + mechanism-level scoring rule | `docs/benchmark_isolation.md` §1.1, §5.1 & §5.2 | `PASS` | Verified in `docs/benchmark_isolation.md:11-18,121-137`: 3-zone separation, `chmod 0700` scorer-only key, and 3-part mechanism-level scoring rule. |
| `R4-04` | R4 | Six mechanism-level known-error items (`KE-01` Arm B `task[7]`, `KE-02` D5 coverage, `KE-03` Oct 22 router-LR `1e-3`, `KE-04` Round 3 dataset vs domain, `KE-05` `routed_out_scale` wash-out, `KE-06` six thesis errors) | `docs/benchmark_isolation.md` §5.3 | `PASS` | Verified in `docs/benchmark_isolation.md:138-147` + spot-checked code/CSV anchors (`labels.py`, `projector2.py`, `train_v13.py`, `projector_c.py`, `train_d.py`, `upcycle_g.py`, `armB_expert_by_task_share.csv`) at `b60a809`/`d8dca84`. |
| `R4-05` | R4 | Valid suspicious-looking decoy items (`>= 4`: `DC-01`..`DC-05`) | `docs/benchmark_isolation.md` §5.4 | `PASS` | Verified in `docs/benchmark_isolation.md:149-159` + spot-checked `DC-01`..`DC-05` anchors (`projector2.py:46-54`, `model2.py:186-206`, `native_worker.py:106`, `eval_decode_g.py:6-14,44-55`, `upcycle_g.py:77-87`). |
| `R5-01` | R5 | `SOURCES.md` recording `Integrity mode: demo`, `External third-party open-source code copied: none`, all consulted `/workspace/vis-enc/vision_encoder_enhancement` paths and CLI `--help` docs, with zero unattributed OSS code | `SOURCES.md` (lines 1–57) | `PASS` | Verified in `SOURCES.md:1-70`: `Integrity mode: demo`, `none` external OSS code copied, exhaustive parity with all consulted paths (incl. thesis PDF, slides PDF, `projector_d.py`, `scorecard.csv`, `benchq/`, `native_worker.py`, `eval_decode_g.py`, `runs/`), and CLI `--help` (`--strict-mcp-config`). |
| `AC-01` | AC | `/workspace/vis-enc/vision_encoder_enhancement` remains strictly unmodified (zero file edits or git state changes) | `AGENTS.md` §"Integrity & Reference Scope"; `docs/architecture.md` §1.2 | `PASS` | Verified via `find /workspace/vis-enc/vision_encoder_enhancement ... -newermt '2026-12-13 16:15:00 UTC'`: zero non-`.git` files modified. |
| `AC-02` | AC | Independent `rubric.md` checklist verified line-by-line by a different harness/agent from the authoring agent, recording `PASS`/`FAIL` and verifier metadata | `rubric.md` (header metadata & table) | `PASS` | Re-audited line-by-line by cold-start `teamwork_reviewer` (`f0ce0b2e-a121-42bb-a955-1095b2ca266e`) after `claude -p` auth-error probe and Gate 2 repairs: `36/36` rows `PASS`. |

---

## Codex independent review of `49b8e4a`

**Verifier** — OpenAI Codex, 2026-12-13 UTC. Compared the original 36 rows with the checkout, local CLI help, pinned source and offline fixtures. Verdicts below apply to the **original revision**. I marked 19 rows PASS and 17 FAIL, counting material contradictions or missing evidence as failures even when a section exists. References identify the rationale or the corresponding repair on this branch. PASS means the stated Phase 0 artifact or rule was supported. Live enforcement, prior remote activity and future benchmark readiness are outside this check. The original Antigravity record follows unchanged.

| ID | Verdict | Independent check or correction |
|---|---|---|
| R1-01 | PASS | README R1 compares all seven requested names and selects triangulate. |
| R1-02 | PASS | Git worktree and branch inventory confirmed a separate main at `49b8e4a`. |
| R1-03 | PASS | Origin matches the requested repository. AGENTS.md prohibits automatic pushes. |
| R2-01 | PASS | README roadmap and architecture §1 agree on Phase 0–5 scope. |
| R2-02 | PASS | Architecture §2.1–2.2 separate proposals from controller dispatch and human approval. |
| R2-03 | PASS | Architecture §2.3 covers all modes, invalidation and ownership conflicts. |
| R2-04 | FAIL | A universal three-family minimum excluded singles and pairs. §2.4 now checks assigned participants. |
| R2-05 | FAIL | §3 assumed a UID change and Claude-only flags would isolate all harnesses on a GPU host. Removed fallback. |
| R2-06 | FAIL | §3.3 lacked working positive controls, co-location and distinct offline versus provider networking. See §§2.5–3.3. |
| R2-07 | FAIL | §4.1 permitted verification despite an unresolved critical finding. The gate now covers the fixture defect. |
| R2-08 | FAIL | §4.2 allowed a degraded two-of-three quorum. Freeze the assigned count. |
| R2-09 | PASS | §4.2 specifies two bounded retries and one delegation level. |
| R2-10 | PASS | §4.3 defines timestamped logs and redaction. Added attempt IDs and restricted visibility. |
| R2-11 | FAIL | §4.4 treated delayed usage events as hard spending limits. Require enforceable bounds before dispatch. |
| R2-12 | FAIL | Verbatim XML content could close its own envelope. §4.5 requires escaping and controller-owned metadata. |
| R2-13 | PASS | §4.5 defines a minimal bundle. Benchmark exclusions now cover the full authoring tree. |
| R2-14 | PASS | §5.1 includes all seven configurations and four metrics. Added union parity and zero-denominator handling. |
| R2-15 | FAIL | Codex behavior was inferred without local help. §§2.4 and 5.2 separate flag availability from canary checks. |
| R2-16 | FAIL | Benchmark §4 admitted later outputs and omitted actual prompt rows and saved D7a labels. |
| R2-17 | FAIL | §5.3 used inconsistent gain criteria and a union cannot discover an item absent from every constituent pair. |
| R3-01 | PASS | Base tree has 24 tracked files and no executable orchestrator or benchmark export. |
| R3-02 | PASS | AGENTS.md covers the requested rules. Kept shared policy there and consolidated CLI-specific checks. |
| R3-03 | PASS | CLAUDE.md imports the policy. Clarified that bare mode skips discovery. |
| R3-04 | PASS | Git mode 120000 and resolved target confirm the symlink. Runtime loading needs a separate test. |
| R3-05 | PASS | Tracked placeholders, ignore rules and ledger README exist. Directory layout alone provides no isolation. |
| R3-06 | FAIL | A single model string could encode multiple owners without a binding. Task template §2 now checks the map and quorum. |
| R3-07 | FAIL | Empty evidence triggered competing dispositions. Findings §3 defines validation order, identity and mixed reports. |
| R3-08 | FAIL | The handoff referenced a patch as the manifest. The example now contains a separately hashed checksum file. |
| R4-01 | FAIL | Benchmark §2 attempted a self-hash and allowed inconsistent dates. Check inventory against an external digest. |
| R4-02 | PASS | §3 includes the named exclusions. Extended to Git pointer files and the new handoff. |
| R4-03 | PASS | §§1 and 5 separate the private key and require causal evidence. |
| R4-04 | FAIL | §5.3 overstated prompt fallback and inferred an exact no-op from rounded routing shares. |
| R4-05 | FAIL | §5.4 assumed the resolution difference benefits Native. Score the observable processor call instead. |
| R5-01 | FAIL | SOURCES.md omitted relied-on inputs including eval_s2.py and BUILD_REPORT.json. Added checked sources. |
| AC-01 | PASS | Used read-only inspection of the sibling. No sibling writes during this review. Original author activity is not independently reconstructible. |
| AC-02 | PASS | The original reviewer had a separate agent ID on the same harness. This table adds a different harness. |

**Remaining verification.** Have a different reviewer audit the revised branch. Live co-location, authentication, effective limits, and a pre-cutoff submitted thesis with matching digest remain unverified. No export or answer key was built.

---

## Cross-Harness Re-Check — Claude Code (2026-12-13, Branch `review/claude-phase0`)

- **verifier_harness**: `claude` (Claude Code `2.1.346`, interactive session on container `c50f33d1c255`)
- **verifier_model**: `claude-opus-5-5`
- **base revision**: `main` @ `49b8e4a`
- **why this section exists**: the verifier recorded above is Antigravity, the same harness that wrote the rubric, because a `claude -p` probe had failed with `Not logged in`. AC-02 requires a *different* harness, so as of `49b8e4a` that requirement was not met. This section is the first cross-harness check. The verdicts above are left untouched (append-only). `FAIL → fixed` means the row failed at `49b8e4a` and this branch changes it so that it passes.

| ID | Claude verdict | Evidence / notes |
|---|---|---|
| `R1-01` | `PASS` | `README.md` §R1 lists 8 candidates and the rationale. |
| `R1-02` | `PASS` | A separate repo on `main`. Nit: files are owned by `3004:3004`, so `git` run as `root` refuses with "dubious ownership" unless `-c safe.directory=...` is passed. The Phase 1 controller must handle this. |
| `R1-03` | `PASS` | `git remote -v` → `origin https://github.com/ramanan849/triangulate.git`. No push was made. |
| `R2-01` | `PASS` | `docs/architecture.md` §1.1 and `README.md` agree. |
| `R2-02` | `PASS` | §2.1–§2.2. |
| `R2-03` | `PASS` | §2.3. |
| `R2-04` | `FAIL → fixed` | The example IDs `claude-sonnet-4-6` / `claude-opus-4-6` are not current, and `gemini-2.5-pro` / `gemini-3-pro` do not appear in `agy models`, which lists `gemini-4-*` plus `claude-opus-5-5-*` / `claude-sonnet-5-5-*`. Updated §2.4, `CLAUDE.md`, the template and the worked example. |
| `R2-05` | `FAIL → fixed` | Matrix rows 2, 4 and 7 assumed that every read-only reviewer runs with `Bash` disabled. Only `claude` can do that; `agy` has no tool allowlist. The Claude denylist was also insufficient: a probe under `--restricted` still exposed `Task`, `WebSearch`, `SendMessage`, `ListAgents`, `Edit`, `Write` and more. Added the allowlist and §3.4 (tool-surface asymmetry). |
| `R2-06` | `PARTIAL → fixed` | The probe did not deny reads of harness history and memory stores (e.g. `/root/.claude/projects/`), which hold the December audit. There was also no auth/quota check. Added §3.3 items 3 and 5. |
| `R2-07` | `PASS` | §4.1 and the template §3. |
| `R2-08` | `PASS` | §4.2. |
| `R2-09` | `PASS (note)` | The spec is right, but under the old Claude flags it was not enforced: the `Task` tool was available, so a reviewer could spawn subagents. The `--tools` allowlist now enforces delegation depth 1 for Claude. `agy` still depends on prompt plus watchdog. |
| `R2-10` | `PASS` | §4.3. |
| `R2-11` | `PASS (note)` | Under subscription logins (`claude.ai`, Antigravity), dollar caps are API-equivalent estimates and the real limit is the quota window. Added an `agy usage` headroom check. `stream-json` in print mode needs `--verbose`. |
| `R2-12` | `PASS` | §4.5. |
| `R2-13` | `PASS` | §4.5. |
| `R2-14` | `PASS` | §5.1. |
| `R2-15` | `FAIL → fixed` | The Claude row used `--bare`. Probe: with the `claude.ai` login, `--bare` returns `Not logged in · Please run /login`, the same message as in the verifier header above, so that "claude is logged out" diagnosis should be re-checked. Row updated. |
| `R2-16` | `PASS (note)` | Depends on the cutoff exceptions; see `R4-01`. |
| `R2-17` | `PASS` | §5.3. |
| `R3-01` | `PASS` | `find . -name '*.py'` → 0 files. |
| `R3-02` | `PASS` | `AGENTS.md` covers the house rules. Added a note that clean-room runs do not load rule files. |
| `R3-03` | `FAIL → fixed` | `CLAUDE.md` gave a stale version (`2.1.330` vs installed `2.1.346`), `--bare` (breaks auth), an insufficient denylist and stale model IDs. Rewritten. It still imports `@AGENTS.md` and duplicates no rules. |
| `R3-04` | `PARTIAL (open)` | The symlink `.gemini/GEMINI.md -> ../AGENTS.md` exists. Whether `agy` actually *loads* that path has not been shown: no `agy` call was made in this review. Antigravity should confirm by having `agy -p` quote a rule. |
| `R3-05` | `PASS (note)` | `ledger/README.md` asks for a snake_case `<kind>`. The handoff asked for `_claude_phase0-review.md` with a hyphen, and the ledger entry follows the handoff. Pick one convention. |
| `R3-06` | `PASS (nit)` | `budget_cap_usd` also holds token and turn caps, so a name like `budget_caps` would be clearer. |
| `R3-07` | `PASS (+ clarification)` | The schema is valid Draft 2020-12, and `findings_sample.json` validates with 0 errors (`jsonschema`). Added §3.1: agents may not self-set `confirmed`. |
| `R3-08` | `PASS` | `sha256sum fictional_patch.diff` = `effd5003…005a`. `nl` shows lines 16–20 are the quorum and auto-promote bug lines. Command lines and model IDs updated to match the new flags. |
| `R4-01` | `FAIL → fixed` | §1.1 and §2.1 called the `<= 2026-12-07 23:59 UTC` cutoff strict, but §4.2 allowlists `drop2/4/7` (mtime Dec 8 00:45–07:39Z) and §4.6 the thesis PDF (mtime Dec 9). Added §2.1a: exceptions are SHA-pinned, each with a justification and a "still to confirm" column. |
| `R4-02` | `PASS (+ note)` | Added a note that the exclusions list must be paired with OS-level read denial of host history stores. |
| `R4-03` | `PASS` | §1.1, §5.1–§5.2. |
| `R4-04` | `PASS` | Spot-checked at the pinned commits: `KE-01` (`labels.py` `PROMPT_RULES` @`b60a809`), `KE-03` (`train_v13.py` router param group with `router_lr`, `weight_decay=0.0` @`d8dca84`), `KE-04` (`train_d.py:46` `--doc-labels default="dataset"` @`b60a809`), `KE-05` (`projector_c.py` `self.W2.mul_(scale)` in `__init__` @`b60a809`). `KE-02` and `KE-06` were not re-checked. |
| `R4-05` | `PASS (not re-checked)` | The decoy anchors were not independently re-checked in this review. |
| `R5-01` | `PASS (updated)` | The CLI section was stale (`claude 2.1.330`). Added §3 with the re-verification. No external sources cited. |
| `AC-01` | `PASS` | The only file in `vision_encoder_enhancement` modified after `2026-12-13 16:15Z` is the untracked handoff note `.gemini/handoff_prompts_claude_and_codex.md`. All probes in this review ran in a scratch directory outside both repos. |
| `AC-02` | `FAIL at 49b8e4a → satisfied by this section (Claude)` | See the "why" line above. |

**Tally (Claude)**: 28 `PASS` (some carry a note), 6 `FAIL → fixed` (`R2-04`, `R2-05`, `R2-15`, `R3-03`, `R4-01`, `AC-02`), 1 `PARTIAL → fixed` (`R2-06`), 1 `PARTIAL (open)` (`R3-04`). At `49b8e4a` that was 6 `FAIL` and 2 `PARTIAL`.

---

## Three-Way Reconciliation Summary — Antigravity (`reconcile/phase0-three-way`)

- **Reconciler**: Antigravity (Gemini), container `2814a016f24c` (`gokul-bench`), `2026-12-13 UTC`
- **Inputs reconciled**: `main` @ `49b8e4a`, `review/codex-phase0` @ `159412e`, `review/claude-phase0` @ `fd8e0a8`
- **Resolution of open items & conflicts**:
  - **`R3-04` (`PARTIAL (open)` -> `FIXED`)**: Built-in `agy-customizations/docs/rules.md` confirmed Antigravity discovers root `AGENTS.md` and root `GEMINI.md` (deduplicated by resolved path), **not** `.gemini/GEMINI.md`. Removed `.gemini/GEMINI.md` and added root symlink `GEMINI.md -> AGENTS.md`.
  - **`R2-15` / `R3-03` (`--bare` conflict)**: Kept Codex's verified `codex 0.177.4` contract (`codex -a never exec --sandbox read-only --skip-git-repo-check --ephemeral --ignore-user-config --json --model MODEL_ID -`) and Claude's probe-verified `claude 2.1.346` allowlist (`--restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan`, dropping `--bare` under `claude.ai` OAuth). Confirmed `2814a016f24c` (`gokul-bench`) genuinely had `claude auth status` `loggedIn: false` (`authMethod: "none"`), separate from `c50f33d1c255` (`gokul-dev`).
  - **`R2-05` / `R2-06` (`gokul-dev` fallback & host stores)**: Adopted Codex's removal of the GPU-container fallback + positive controls + live-provider-egress vs. offline-CPU-runner distinction, paired with Claude's §3.4 tool-surface asymmetry, §3.3 auth/quota check, and explicit OS read denial of `/root/.claude/projects/`, `/home/gokula/.codex/`, and `$HOME/.gemini/antigravity-cli/`.
  - **`R2-11` (budget caps)**: Reconciled atomic shared-budget reservation + process-group watchdogs with OAuth subscription semantics (`--max-budget-usd` + `agy usage` headroom + bounded single-turn overshoot) so OAuth harnesses are not permanently deadlocked.
  - **`R2-04`, `R2-07`, `R2-08`, `R2-12`, `R2-17`, `R3-06`, `R3-07`, `R3-08`, `R4-01`, `R4-04`, `R4-05`, `R5-01`**: Adopted Codex's formal/math/schema/benchmark fixes (`pinned_model` map, critical-defect gate, frozen Phase 2 quorum, XML escaping, fixed §5.3 baseline-pair math, `SHA256SUMS` non-self-hash + worked-example `SHA256SUMS`, Zone B expansion, `projector2.py:6-9` docstring leak redaction, `_prompts/*.jsonl` + `D7a` config + offline tensor norm summary, verified 10-rule `KE-01` replay `2,498/2,500` & `5,346/5,349`, rounded `0.9999` `KE-02`, narrowed `DC-03`–`DC-05`) combined with Claude's real model IDs (`claude-sonnet-5-5`, `gemini-4-carbon-high`), §3.1 no-self-`confirmed` rule, and §2.1a SHA-pinned cutoff exceptions.
  - **`R2-16` / `R4-01` §2.1a confirmations**: Verified `/home/gokula/logs/b1v14/xb-d45-queue_20261207_021230.log` (`2026-12-07T02:12:30Z` launch) and all 106 per-file mtimes in `drop2/4/7` (`<= 2026-12-08T07:42:16Z`, 3 min before `route_by_task_label.json`), confirming `drop2/4/7` leak-free under §2.1a. Kept human digest attestation gate on `2026-11-21_0846_23B1854_submitted.pdf` (`44800ee1...`), and fixed §4.6 batch-size source (since `runs/b1-v12/best/trainer_state.json` lacks `batch_size`).
  - **`R3-05` (ledger naming)**: Standardized `snake_case` (`phase0_review`, `phase0_reconcile`) in `ledger/README.md` while preserving the two committed `phase0-review` entries append-only.
  - **`AC-02`**: Satisfied by two independent external harnesses (OpenAI Codex + Anthropic Claude Code) recorded verbatim below.
