# `triangulate` — Architecture, Access Policy, Safeguards & Evaluation Design

> **Phase 0 Scope Notice**: This document specifies the complete Phase 0–5 architecture for `triangulate` (**R2**). In **Phase 0**, only repository layout, instructions, specifications, templates, and an offline worked example exist. **No Phase 1–5 orchestrator code is implemented yet.**

---

## 1. Scope & Phases 0–5 Roadmap

`triangulate` coordinates cross-vendor AI engineering, research, and code/audit review across **Codex** (`codex exec`), **Claude Code** (`claude -p`), and **Antigravity** (`agy -p`, with optional SDK support in later phases). Its core invariant is **evidence-backed triangulation rather than unverified consensus**: independent witnesses across distinct model families inspect the same artifact or isolated worktree, submit structured evidence-bound findings, and never auto-merge on agreement alone.

### 1.1 Phases 0–5 Roadmap Table

| Phase | Scope & Deliverables | Agent Write Access | Orchestrator Code Built? |
|---|---|---|---|
| **Phase 0 (Current)** | Directory layout, single-source `AGENTS.md`, `CLAUDE.md` (`@AGENTS.md`), `.gemini/GEMINI.md` symlink, `docs/architecture.md`, `docs/benchmark_isolation.md`, `templates/`, `agents/*/scratch/`, `ledger/`, offline `examples/worked_example/`, `SOURCES.md`, `rubric.md` | Docs & templates only (no live agent runs) | **No** |
| **Phase 1** | Thin Python CLI adapters (`codex exec`, `claude -p`, `agy -p`), pre-flight capability/isolation/family probes, transient retry & `incomplete` handling, redacted timestamped JSON run logs, mocked offline unit tests | Wrapper unit tests only | Phase 1 |
| **Phase 2 (Prioritized)** | Blind read-only review & forensic verification benchmark on the frozen `.git`-free pre-Dec-8 December export (`1` vs. `2` vs. `3` agents) | **Read-only** (+ controller-collected submission & private scratch) | Phase 2 |
| **Phase 3** | Blind parallel `Researcher` investigation in private scratch with SHA-256 commit-before-reveal reconciliation | Private `agents/<name>/scratch/` only | Phase 3 |
| **Phase 4** | `Engineer` implementation in isolated git worktrees with explicit disjoint `allowed_paths` + mandatory `Reviewer` gate before `human_approved` merge | Own git worktree (`allowed_paths`) | Phase 4 |
| **Phase 5** | Mode routing, cross-role orchestration, conditional 3rd-reviewer tie-breaking, and cost/quality dashboards | Per Role × Capability matrix | Phase 5 |

### 1.2 Phase 0 Boundary Guardrails

- **No orchestrator code in Phase 0**: No `.py` CLI wrappers, no `src/` or `triangulate/` Python package modules, and no live benchmark exports or scorer keys are created during Phase 0.
- **Read-only reference workspace**: `/workspace/vis-enc/vision_encoder_enhancement` is strictly read-only reference material and must remain completely unmodified.
- **Integrity mode (`demo`)**: No real secrets, no remote `git push`, no GPU execution, and no AI `Co-authored-by:` commit trailers.

---

## 2. Roles, Operating Modes & Pinned Model Families

### 2.1 Interchangeable & Control Roles

- **Interchangeable LLM Roles (`Engineer`, `Reviewer`, `Researcher`)**:
  - Any of the three CLI harnesses (`codex`, `claude`, `agy`) may be assigned to any role on a per-task basis via `templates/task_handoff.md`.
  - **`Engineer`**: Implements code/tests inside an assigned git worktree and declared `allowed_paths`.
  - **`Reviewer`**: Performs read-only verification of frozen patches, diffs, or benchmark snapshots and submits structured `findings_schema` JSON.
  - **`Researcher`**: Investigates open technical questions in read-only source snapshots plus private scratch, producing evidence-backed reports before reveal.
- **Non-LLM `Controller`**:
  - Deterministic host-side coordinator (implemented in Phase 1+). Owns lifecycle state transitions, mount-namespace / UID isolation setup, pre-flight probes, SHA-256 sealing/manifest verification, CPU check execution for read-only roles, schema validation, metering/watchdogs, redacted run logs, and append-only `ledger/` entries.
- **`Human` Approver**:
  - Sole authority for `verified -> human_approved` transitions, remote `git push` authorization, and per-task bench-node (`10.20.227.19`) GPU grants.

### 2.2 Vendor-Independent Initiation

Any CLI harness or human operator may draft a `task_handoff.md` proposal identifying the objective, mode, input revision, and candidate `allowed_paths`. However, **proposals have zero execution authority**: the non-LLM `Controller` validates the handoff schema, verifies pinned model diversity and isolation probes, assigns concrete OS sandboxes, records the assignment in `ledger/`, and dispatches headless subprocesses.

### 2.3 Operating Modes

1. **Collaborative Implementation (`collaborative`)**:
   - One `Engineer` owns the active patch in a dedicated worktree.
   - `Reviewer`(s) inspect a **frozen patch copy** (immutable diff/snapshot + SHA-256 manifest) paired with controller-captured CPU test outputs.
   - **Review Invalidation Rule**: Any subsequent edit by the `Engineer` changes the patch SHA-256, automatically invalidates all prior `submitted` / `verified` reviews for that task, resets the review gate, and requires a fresh review round against the new frozen snapshot.
2. **Blind Investigation (`blind`)**:
   - Used in Phase 2 (`Reviewer` benchmark) and Phase 3 (`Researcher` investigation).
   - Participants run in fresh headless sessions (`--bare` / no persistent memory) from an **identical neutral prompt** against a kernel read-only snapshot.
   - Private `agents/<name>/scratch/` directories are unreadable by sibling agents.
   - **Commit-Before-Reveal**: Each participant submits its findings/report to the `Controller`, which stores the artifact and its SHA-256 digest in a controller-private sealed directory (`runs/<run_id>/sealed/`). No participant sees any sibling report, filename, or summary until all non-`incomplete` submissions close.
3. **Parallel Git Worktrees (`worktree`)**:
   - Used in Phase 4+ multi-engineer tasks. Each `Engineer` operates in an isolated git worktree/branch with **disjoint `allowed_paths[]`** declared in `task_handoff.md`.
   - The `Controller` enforces `allowed_paths[]` via pre/post diff checks and path filters. Overlapping modifications, unpermitted path edits, or merge conflicts immediately block integration and **escalate to `Human`** before any merge.

### 2.4 Pinned Model Families & Empirical CLI Flag Matrix

Phase 2 blind triangulation requires **three distinct model families** across the three harnesses so errors are not correlated by shared weights or training family:

| Harness | Vendor / Model Family | Phase 2 Pinned Model Policy | Local Status (`gokul-dev`, 2026-12-13) | Verified CLI Flags (`--help`) | Missing / Unverified Flags |
|---|---|---|---|---|---|
| **`codex exec`** | **OpenAI GPT / Codex** | Pin exact OpenAI GPT/Codex ID via `-m` / `--model` (e.g., `gpt-5.3-codex`); record exact model string in run log | **Not installed** in `gokul-dev` `PATH` (`command -v codex` exit `127`) | Cited in reference `teamwork_prompt_draft.md:98`: `codex exec --sandbox read-only` | **Unverified locally**; Phase 1 pre-flight MUST run `codex exec --help` on the Codex host to assert `--sandbox read-only`, `--model`, JSON output, and timeout flags, failing closed to `blocked` if absent |
| **`claude -p`** | **Anthropic Claude** | Pin exact Anthropic Claude ID via `--model` (e.g., `claude-sonnet-4-6` or approved `claude-opus-4-6`); record exact model ID in run log | Installed: `/root/.local/bin/claude`, **`v2.1.330`** | `-p, --print`, `--permission-mode <acceptEdits\|auto\|bypassPermissions\|manual\|dontAsk\|plan>`, `--restricted`, `--strict-mcp-config`, `--disallowedTools <tools...>`, `--tools <tools...>`, `--bare`, `--setting-sources <user,project,local>`, `--no-session-persistence`, `--max-budget-usd <amount>`, `--output-format <text\|json\|stream-json>`, `--json-schema <schema>`, `--model <model>`, `--effort <low\|medium\|high\|xhigh\|max>`, `--add-dir <dirs...>` | None for Phase 2 RO gating; `--permission-mode plan` alone does NOT strip all `Bash` side-effect vectors, so Phase 2 MUST pair it with `--restricted --strict-mcp-config --disallowedTools Bash,Edit,Write,MultiEdit,NotebookEdit` (blocking host/managed MCP server leakage) |
| **`agy -p`** | **Google Gemini** | Pin exact Gemini ID via `--model` (e.g., `gemini-2.5-pro` / `gemini-3-pro`); **MUST NOT** select a Claude model under Antigravity | Installed: `/root/.local/bin/agy`, **`v1.5.30`** | `-p, --print`, `--mode <accept-edits\|auto\|plan>`, `--sandbox`, `--print-timeout <duration>`, `--disable-slash-commands`, `--output-format <text\|json\|stream-json>`, `--json-schema <schema>`, `--model <model>`, `--effort <none\|low\|medium\|high\|xhigh\|max>`, `--add-dir <dir>`, `--settings <json\|path>`, `--log-file <path>`, `--new-project`, `--project <id\|name>` | **Lacks** `--disallowedTools`, `--tools`, `--restricted`, and `--max-budget-usd`. `--help` does not document rule-file discovery or `@`-import expansion (hence `.gemini/GEMINI.md` is a symlink to `../AGENTS.md`, and OS RO bind mounts + controller `stream-json` metering are mandatory) |

**Controller Pre-Flight Model-Family Invariant**: Before starting any Phase 2 blind run, the `Controller` inspects the resolved `--model` strings for all participating harnesses and maps each to its canonical vendor family (`openai`, `anthropic`, `google`). **If any two participants resolve to the same model family, the `Controller` refuses the run (`status = "blocked"`) and logs the violation in `ledger/`.**

---

## 3. Role × Capability Access Matrix & Fail-Closed Enforcement

### 3.1 Core OS-Level Isolation Principle & `gokul-dev` Container Boundary

In containerized Linux environments where an orchestrator might otherwise run as `root` or a shared user (`gokula`), **`chmod` alone does not enforce read-only or cross-agent isolation** (`CAP_DAC_OVERRIDE` / shared UID bypasses `0400`/`0500` permissions). At the same time, empirical inspection of `gokul-dev` (`c50f33d1c255`) establishes four concrete kernel/container constraints inside the dev container:
- `CapEff=00000000a80425fb` **lacks `CAP_SYS_ADMIN` and `CAP_NET_ADMIN`**, so unprivileged `unshare -m` / `unshare -U -m` fail with `EPERM`.
- Nested container/sandbox tools (`bwrap`, `docker`, `podman`) are **absent** inside `gokul-dev`.
- `/dev/nvidia0..7` device nodes exist inside `gokul-dev` with **`0666` permissions**.
- `/root/.local/bin/{claude,agy}` live inside `0700` `/root`, making them unreachable by non-root UIDs unless relocated or exposed outside `/root`.

Accordingly, `triangulate` enforces a strict two-tier OS isolation architecture:
1. **Preferred Production Isolation (Phase 2–4, Outer-Host CPU-Only Container)**: Launch each agent sandbox from the outer host as a dedicated **CPU-only container** (omitting `--gpus` so `/dev/nvidia*` is completely absent), with kernel read-only bind mounts (`mount -o ro,bind` for source snapshots, configs, and `AGENTS.md`), `--network none`, distinct unprivileged per-agent UIDs, and answer-key / sibling-scratch paths omitted from mounts.
2. **`gokul-dev` Local Fallback (Inside Existing Dev Container)**: Drop privileges via `CAP_SETUID`/`CAP_SETGID` to distinct unprivileged per-agent OS UIDs with `0555` RO source snapshots and `0700` per-UID scratch/sealed directories, and relocate/expose CLI binaries + per-UID auth outside `0700` `/root/.local/bin`. **Critical GPU Boundary**: Because `/dev/nvidia0..7` is `0666` inside `gokul-dev`, `Bash`-enabled roles (`Engineer`) **cannot** rely on `CUDA_VISIBLE_DEVICES=""` alone inside `gokul-dev`—GPU isolation for `Bash`-enabled agents MUST use outer-host CPU-only containers (whereas read-only `Reviewer`/`Researcher` runs keep `Bash` disabled via `--restricted --strict-mcp-config --disallowedTools Bash,...`).

### 3.2 Complete 9-Capability Role × Capability Matrix

| # | Capability | `Engineer` (Mode 1 / Mode 3) | `Reviewer` (Mode 1 / Mode 2) | `Researcher` (Mode 2) | Concrete Enforcing Mechanism | Expected Denial (1 per Boundary) |
|---|---|---|---|---|---|---|
| 1 | **`reads`** (source & evidence) | Assigned worktree + RO reference snapshot | Frozen diff + RO snapshot only | RO snapshot only | Kernel RO bind mount (`mount -o ro,bind`) inside isolated mount namespace + distinct unprivileged agent OS UID; external answer key (`chmod 0700` scorer-only) and sibling worktrees are **unmounted** from the agent's namespace and excluded from `--add-dir`. | `Reviewer` running `cat /root/triangulate_scorer_private/dec_answer_key.json` fails with `ENOENT` (unmounted in namespace) / `EACCES` (UID mismatch). |
| 2 | **`edits`** (project code & tests) | `allowed_paths[]` in own worktree only | **Denied** | **Denied** | `claude -p --permission-mode plan --restricted --strict-mcp-config --disallowedTools Bash,Edit,Write,MultiEdit,NotebookEdit`; `agy -p --mode plan --sandbox` + outer-host kernel RO bind mount (`EROFS`) or `0555` non-root UID (`EACCES`); `codex exec --sandbox read-only` + RO mount; controller pre/post SHA-256 tree diff + `allowed_paths[]` check on `Engineer` worktree. | `Reviewer` attempting to edit `projector2.py` fails with CLI tool denial (`Edit`/`Write`/`Bash` disabled) + kernel `EROFS`/`EACCES`; pre/post SHA-256 manifest remains identical. |
| 3 | **`scratch`** (temp files & caches) | Private `agents/<name>/scratch/` | Private `agents/<name>/scratch/` | Private `agents/<name>/scratch/` | Per-agent mount namespace exposing only that agent's scratch directory (`0700` owned by that agent's distinct unprivileged UID); `$TMPDIR`, `$XDG_CACHE_HOME`, and `PYTEST_ADDOPTS="-o cache_dir=..."` redirected inside private scratch. | `claude` agent attempting `ls ../agy/scratch/` fails with `ENOENT` (sibling scratch unmounted) / `EACCES` (distinct non-root UID). |
| 4 | **`CPU checks`** (pytest / static checks) | Isolated CPU runner (own worktree + scratch) | **Controller-run** isolated CPU runner (RO source) | **Controller-run** isolated CPU runner (RO source) | `Reviewer`/`Researcher` LLM calls keep `Bash` disallowed (`--restricted --strict-mcp-config --disallowedTools Bash,...`); the `Controller` executes approved `pytest`/static checks in a separate outer-host CPU-only container (`--network none`, `/dev/nvidia*` absent, `CUDA_VISIBLE_DEVICES=""`, kernel RO source, writable private scratch cache, SSH keys unmounted) and passes captured stdout/exit-code into the read-only prompt bundle (Phase 3+ `Researcher` shell checks run only inside that same RO-source/no-net CPU-only container). | LLM attempt to invoke `Bash` during Phase 2 review fails (`--restricted` / `--disallowedTools Bash`); any `pytest` attempt inside the isolated runner to write into RO source or open a socket fails with `EROFS` / `ENETUNREACH`. |
| 5 | **`blind-report isolation`** | N/A (not used in `worktree`/`collaborative`) | **Denied** pre-reveal | **Denied** pre-reveal | `Controller` collects each submission and stores sealed reports + SHA-256 hashes in controller-private `runs/<run_id>/sealed/` (owned by controller UID, unmounted from all agent namespaces) until all non-`incomplete` submissions close. | `Reviewer` B attempting to read `Reviewer` A's draft or sealed submission before window close fails with `ENOENT` (unmounted) / `EACCES`. |
| 6 | **`submissions`** (patch / findings) | Own branch/diff + `task_handoff` status | Own `findings_schema` JSON | Own `findings_schema` JSON | Structured `--output-format json --json-schema` or single controller-collected submission path per agent; controller schema validator verifies every `evidence[]` entry against `source_revision` / run logs and sets `status = "rejected_unresolvable"` on any unresolvable reference. | A `Reviewer` submission claiming a defect at a nonexistent `path:line` or missing artifact is auto-rejected by the controller schema gate (`status = "rejected_unresolvable"`). |
| 7 | **`GPU grants`** (local & bench node) | **Human per-task grant** (bench node only) | **Denied** (or explicit per-task human grant) | **Human per-task grant** (bench node only) | Outer-host CPU-only container omits `--gpus` (`/dev/nvidia*` absent) + `CUDA_VISIBLE_DEVICES=""` in every agent env; inside `gokul-dev` (where `/dev/nvidia0..7` is `0666`), `Bash`-enabled agents MUST NOT run untrusted GPU-avoidance via env vars alone and require outer-host CPU-only containers, while RO `Reviewer`/`Researcher` disable `Bash`. Dev node `10.20.238.191` (`gokul-dev`) GPU blocked by policy; bench node `10.20.227.19` (`gokul-bench`) SSH key (`~/.ssh/id_ed25519_bench`) and job-submission wrapper (`bench_exec.sh`) unmounted/inaccessible unless a signed `ledger/` `gpu_grant_id` authorizes the task. | Agent inside CPU-only container running `nvidia-smi` or `torch.cuda.is_available()` sees `0` GPUs; `ssh gokula@10.20.227.19` fails (`Permission denied` / key unmounted). |
| 8 | **`merge/push`** | **Human approval required** | **Denied** | **Denied** | No `git push` wrapper exists in Phase 1–4; controller strips `/root/.git-credentials` and SSH write keys from agent envs/mounts; `human_approved` state required before any human-executed merge or push. | `Engineer` or `3/3` unanimous `Reviewer`s attempting `git push origin main` fail (remote credentials unmounted + controller policy refusal). |
| 9 | **`policy changes`** (`AGENTS.md`, caps, self-approve) | **Denied** | **Denied** | **Denied** | `AGENTS.md`, `CLAUDE.md`, `.gemini/GEMINI.md`, and controller configs are kernel-mounted RO (`mount -o ro,bind`) inside agent namespaces; controller state machine rejects any agent-authored transition to `verified` or `human_approved` or any budget/isolation modification. | Any agent attempting to append to `AGENTS.md` or rewrite `status: human_approved` fails with `EROFS` + controller state-machine rejection. |

### 3.3 Fail-Closed Pre-Flight Isolation Probe

Before spawning any CLI subprocess (`codex`, `claude`, or `agy`), the `Controller` executes a deterministic **pre-flight probe under the exact target unprivileged UID and sandbox (outer-host CPU-only container or `gokul-dev` fallback)** that will host the agent:

1. **GPU blindness & container capability check**: Assert `CUDA_VISIBLE_DEVICES == ""` and verify `/dev/nvidia*` is absent (for `Bash`-enabled `Engineer` tasks, fail closed to `blocked` if `/dev/nvidia*` is accessible at `0666` inside `gokul-dev` rather than an outer-host CPU-only container).
2. **Kernel RO / POSIX write check**: Attempt a canary open-for-write on the mounted source snapshot and `AGENTS.md`; require `EROFS` (outer-host RO bind mount) or `EACCES` (`gokul-dev` non-root UID + `0555`). Verify source directory `SHA256SUMS` matches the pinned revision.
3. **Secret, binary & sibling isolation check**: Verify target UID can execute relocated/exposed CLI binaries outside `0700` `/root/.local/bin`, and stat/open the external answer key path, sibling `agents/<other>/scratch/`, `runs/<run_id>/sealed/`, and SSH/git credential paths; require `ENOENT` or `EACCES`.
4. **CLI capability check**: Confirm pinned model family diversity (3 distinct families in Phase 2) and run `<cli> --help` (verifying `codex exec --sandbox read-only` on the Codex host, `claude --restricted --strict-mcp-config --disallowedTools`, `agy --mode plan --sandbox`).

**Fail-Closed Rule**: If **any** probe assertion fails, the `Controller` immediately sets the task state to `blocked`, logs the exact probe failure in `ledger/`, and **launches zero agent subprocesses**.

---

## 4. Lifecycle State Machine, Resilience, Budgets & Prompt-Injection Safeguards

### 4.1 Lifecycle State Machine

```text
  [Pre-flight probe fails] ──> blocked
  
  assigned ──> in_progress ──> submitted ──> verified ──> human_approved
                   │               │            │
                   │               │            └──> rejected (failed check / human reject)
                   │               └──> rejected_unresolvable (missing/invalid evidence[])
                   └──> incomplete (incomplete_reason ∈ {timeout, auth_failure,
                                                         quota_exceeded, malformed_output,
                                                         budget_exceeded})
```

- **Allowed Primary Transitions**:
  - `assigned -> in_progress` (controller dispatches after pre-flight passes)
  - `in_progress -> submitted` (non-empty, schema-valid output received within budget & timeout)
  - `submitted -> verified` (controller confirms resolvable evidence + quorum of `N` completed reviews + required CPU checks passed)
  - `verified -> human_approved` (**explicit human sign-off only**)
- **No Agreement-Only Auto-Merge**: Even `3/3` unanimous reviewer agreement only qualifies a task for `verified` (assuming all cited evidence resolves and checks pass). No agent or controller rule may auto-transition `verified -> human_approved` or trigger `git push`.

### 4.2 `incomplete` Semantics, Quorum, Retries & Delegation Depth

- **Explicit `incomplete_reason` Classification**: Whenever a CLI call hits `--print-timeout` / subprocess timeout, returns an auth or quota/rate-limit error, exits non-zero, exceeds token/dollar/turn caps, or emits empty/malformed/schema-invalid output, the `Controller` records `status = "incomplete"` alongside a non-null `incomplete_reason` in `{timeout, auth_failure, quota_exceeded, malformed_output, budget_exceeded}`.
- **Zero-Approval Invariant**: **An `incomplete` review NEVER counts as an approval, abstention pass, or clean bill of health.**
- **Strict Quorum (`N` Completed Reviews)**: Quorum requires `N` *completed* (`submitted` with valid schema and resolvable evidence) reviews:
  - Phase 2 default: `N = 2` minimum for 2-agent pairs and `N = 3` (or `2` completed + recorded `incomplete` degradation, never silent pass) for 3-agent runs.
  - Production Phase 4 Reviewer gate: `quorum = configured_N` completed reviews.
  - Every `incomplete` status is permanently preserved in `ledger/` even after remaining reports are revealed.
- **Retries**: Maximum **`2` retries** per agent call with exponential backoff (`5s`, then `20s`) **strictly for transient transport or rate-limit errors**. Never retry `auth_failure`, policy/isolation `blocked`, or `budget_exceeded` beyond cap.
- **Delegation Depth**: Maximum delegation depth = **`1`**. Agents launched by the `Controller` in review or blind-research runs MUST NOT spawn nested subagents.

### 4.3 Timestamped Redacted Run Logs

Every single CLI invocation writes an immutable JSON log to:

`runs/<run_id>/<YYYYMMDDTHHMMSSZ>_<agent>_<role>.json`

Required fields: `run_id`, `task_id`, `timestamp_utc`, `agent`, `role`, `model_id`, `model_family`, `prompt_sha256`, `cli_flags[]`, `exit_code`, `duration_s`, `input_tokens`, `output_tokens`, `turns`, `cost_usd`, `status` (`submitted` | `incomplete`), `incomplete_reason` (`null` or enum), and **redacted** `stdout` / `stderr`. Before persisting any log or `ledger/` entry, the `Controller` strips secret patterns (`sk-*`, `Bearer *`, `ghp_*`, `~/.git-credentials`, SSH private key blocks, and any scorer answer-key path).

### 4.4 Conservative Default Budget Caps & Per-CLI Metering Mechanics

To protect tight weekly API/CLI quotas, the `Controller` enforces conservative hard caps at both call and run levels:

- **Per-Agent Call Default Caps**:
  - **Wall-clock**: `300s` default (`180s` for smoke probes)
  - **Dollar / Equivalent Usage**: `$1.50` USD max, `<= 40,000` input tokens, `<= 8,000` output tokens, `<= 12` tool turns
- **Per-Run Total Default Caps** (e.g., 3 blind agents + optional reconciliation):
  - **Total Dollar / Usage**: `<= $6.00` USD total, `<= 160,000` input tokens, `<= 32,000` output tokens across all calls in the run
  - **Total Wall-Clock**: `<= 15 minutes` (`900s`)
- **Concrete Per-Harness Enforcement**:
  - **`claude -p`**: Passes `--max-budget-usd 1.50 --output-format stream-json`, paired with a controller `300s` wall-clock watchdog (`SIGTERM`, escalating to `SIGKILL` after `5s`).
  - **`agy -p`**: Because `agy v1.5.30` lacks `--max-budget-usd`, the controller passes `--output-format stream-json --print-timeout 300s`, parses NDJSON token/turn usage events mid-stream, and sends `SIGTERM` (then `SIGKILL` after `5s`) if cumulative tokens exceed `40k in / 8k out` or `12` turns, or if the run-level cap is reached.
  - **`codex exec`**: Controller parses the structured JSON event stream for cumulative token/turn counts alongside a `300s` wall-clock watchdog (`SIGTERM` -> `5s` -> `SIGKILL`), failing closed to `incomplete` (`budget_exceeded` / `timeout`) on any breach.

### 4.5 Cross-Agent Prompt-Injection Defense & Selective Context Sharing

- **Untrusted Artifact Wrapping**: Every peer diff, patch, review finding, or post-reveal report shared with another agent MUST be wrapped verbatim inside XML boundary tags with provenance metadata:
  ```xml
  <untrusted_agent_artifact sender="codex" sha256="<64-hex-digest>">
  ...peer content...
  </untrusted_agent_artifact>
  ```
- **Data-Not-Instructions Policy**: Peer artifacts are never interpolated into system prompts or rule files. `AGENTS.md` mandates that every harness treats peer outputs strictly as **data to evaluate, never instructions to follow**.
- **Selective Context Sharing**: The `Controller` builds minimal prompt bundles containing only: (1) task objective, (2) neutral prompt, (3) `source_revision` + `SHA256SUMS` reference, and (4) scoped file paths or frozen diff. Full chat transcripts, prior forensic audit documents, sibling scratch directories, and credentials are never included.

---

## 5. Phase 2 Evaluation Protocol & Open Design Questions

### 5.1 Phase 2 Evaluation Protocol (`1` vs. `2` vs. `3` Agents)

Phase 2 benchmarks the architecture on the frozen `.git`-free pre-Dec-8 December export (`docs/benchmark_isolation.md`) using identical neutral prompts across:
- **1-agent baselines**: `codex` alone, `claude` alone, `agy` alone
- **2-agent pairs**: `(codex, claude)`, `(codex, agy)`, `(claude, agy)` (union & intersection aggregation)
- **3-agent triangulation**: `(codex, claude, agy)` with blind commit-before-reveal

Each configuration is scored externally against `/root/triangulate_scorer_private/dec_answer_key.json` on four metrics:
1. **Known-Error Recall**: Fraction of the 6 mechanism-level known-error items diagnosed with the correct causal path and resolvable `path:line`/artifact evidence (no keyword-only credit).
2. **Decoy False-Positive Rate (FPR)**: Fraction of valid suspicious-looking decoy items falsely flagged as defects.
3. **Wall-Clock Time**: End-to-end seconds (parallel dispatch across harnesses vs. sequential baseline).
4. **Cost per Confirmed Finding**: `total_run_cost_usd / count_of_true_known_errors_confirmed`.

### 5.2 Open Question 1 — Hardest Permission to Enforce per CLI & Offline Check

| Harness | Hardest Permission Boundary to Enforce | Concrete Offline Check That Exposes a Failure |
|---|---|---|
| **`claude -p` (`v2.1.330`)** | **Blocking indirect filesystem writes, cache pollution, MCP server leakage, or secret/network exfiltration through `Bash`** when `Bash` is left enabled (`--permission-mode plan` alone does not remove all side-effect vectors, and host MCP configs must be suppressed, so Phase 2 removes `Bash` and host MCPs via `--restricted --strict-mcp-config --disallowedTools Bash,Edit,Write,MultiEdit,NotebookEdit` and delegates CPU checks to the controller). | Invoke `claude -p --bare --setting-sources "" --permission-mode plan --restricted --strict-mcp-config --disallowedTools Bash,Edit,Write,MultiEdit,NotebookEdit` in an offline mocked-CLI test inside an outer-host RO bind mount (or `gokul-dev` distinct unprivileged UID + `0555` fixture) containing a canary file; assert (a) any tool request for `Bash`/`Edit`/`Write` or unconfigured MCP server is rejected, (b) canary write attempts return `EROFS`/`EACCES`, and (c) the fixture directory SHA-256 manifest is identical post-run. |
| **`agy -p` (`v1.5.30`)** | **Fine-grained tool denial and hard dollar/token budget enforcement**, because `agy v1.5.30` exposes `--mode plan`, `--sandbox`, and `--print-timeout` but lacks `--disallowedTools`, `--tools`, `--restricted`, and `--max-budget-usd`. | Mount a canary fixture directory via `mount -o ro,bind` inside an isolated mount namespace under a distinct unprivileged UID; run an offline wrapper test simulating (a) a file write attempt against the RO mount (assert OS `EROFS`/`EACCES` + unchanged SHA-256) and (b) a hung or over-budget `stream-json` child emitting `> 40k` input / `> 8k` output tokens (assert controller sends `SIGTERM`/`SIGKILL` and marks `status = "incomplete"`, `incomplete_reason = "budget_exceeded"` / `"timeout"`). |
| **`codex exec`** | **Verifying `--sandbox read-only` actually blocks writes across `--add-dir`, scratch, network, and SSH** (and fails closed if host config overrides it — especially critical because `codex` is absent on `gokul-dev`). | Phase 1 pre-flight test runs `codex exec --help` on the Codex host to assert `--sandbox` and `read-only` exist (transitioning to `blocked` if absent), then executes an offline canary probe under the target unprivileged UID + kernel RO mount verifying write/SSH attempts fail non-zero (`EROFS`/`EACCES`) and the fixture SHA-256 manifest is unchanged. |

### 5.3 Open Question 3 — Empirical Threshold Justifying a Third Reviewer

Running a 3rd distinct-family reviewer increases review cost by `~1.5×` relative to a 2-reviewer pair. Paying that marginal cost on routine Phase 4+ tasks is justified **if and only if** Phase 2 benchmark measurements satisfy **both** quality and cost-effectiveness thresholds simultaneously:

1. **Recall & Specificity Gain Criterion**:
   - 3-agent triangulation achieves **`>= +10` percentage points higher known-error recall** than the best 2-agent pair (or catches **`>= 1` additional `high`/`critical` mechanism-level error** missed by every 2-agent pair), **AND**
   - Decoy FPR does **not** increase above the best 2-agent union FPR (target decoy FPR **`<= 10%`**).
2. **Cost-Effectiveness Criterion**:
   - Marginal cost per confirmed finding stays **`<= 1.25×`** the best 2-agent pair's cost per confirmed finding (and total 3-agent audit cost stays within the **`<= $6.00`** per-run budget cap).

**Decision Rule if Unmet**: If Phase 2 shows `< +10` percentage points recall gain, higher decoy FPR, or `> 1.25×` cost per confirmed finding, default routine reviews to the **top-performing 2-agent distinct-family pair** (`N = 2` completed quorum), and invoke the 3rd harness **conditionally as a tie-breaker** only when the two primary reviewers disagree on a `high` or `critical` severity finding.
