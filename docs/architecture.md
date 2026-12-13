# `triangulate` — Architecture, Access Policy, Safeguards & Evaluation Design

> **Phase 0 Scope Notice**: This document specifies the complete Phase 0–5 architecture for `triangulate` (**R2**). In **Phase 0**, only repository layout, instructions, specifications, templates, and an offline worked example exist. **No Phase 1–5 orchestrator code is implemented yet.**

---

## 1. Scope & Phases 0–5 Roadmap

`triangulate` coordinates cross-vendor AI engineering, research, and code/audit review across **Codex** (`codex exec`), **Claude Code** (`claude -p`), and **Antigravity** (`agy -p`, with optional SDK support in later phases). Its core invariant is **evidence-backed triangulation rather than unverified consensus**: independent witnesses across distinct model families inspect the same artifact or isolated worktree, submit structured evidence-bound findings, and never auto-merge on agreement alone.

### 1.1 Phases 0–5 Roadmap Table

| Phase | Scope & Deliverables | Agent Write Access | Orchestrator Code Built? |
|---|---|---|---|
| **Phase 0 (Current)** | Directory layout, single-source `AGENTS.md`, `CLAUDE.md` (`@AGENTS.md`), root `GEMINI.md` symlink, `docs/architecture.md`, `docs/benchmark_isolation.md`, `templates/`, `agents/*/scratch/`, `ledger/`, offline `examples/worked_example/`, `SOURCES.md`, `rubric.md` | Docs & templates only (no live agent runs) | **No** |
| **Phase 1** | Thin Python CLI adapters (`codex exec`, `claude -p`, `agy -p`), co-location & pre-flight capability/isolation/family probes, transient retry & `incomplete` handling, redacted timestamped JSON run logs, mocked offline unit tests | Wrapper unit tests only | Phase 1 |
| **Phase 2 (Prioritized)** | Blind read-only review & mechanism-level benchmark on the frozen `.git`-free pre-Dec-8 December export (`1` vs. `2` vs. `3` agents) | **Read-only** (+ controller-collected submission & private scratch) | Phase 2 |
| **Phase 3** | Blind parallel `Researcher` investigation in private scratch with SHA-256 commit-before-reveal reconciliation | Private `agents/<name>/scratch/` only | Phase 3 |
| **Phase 4** | `Engineer` implementation in isolated git worktrees with explicit disjoint `allowed_paths` + mandatory `Reviewer` gate before `human_approved` merge | Own git worktree (`allowed_paths`) | Phase 4 |
| **Phase 5** | Mode routing, cross-role orchestration, conditional 3rd-reviewer tie-breaking, and cost/quality dashboards | Per Role × Capability matrix | Phase 5 |

### 1.2 Phase 0 Boundary Guardrails

- **No orchestrator code in Phase 0**: No `.py` CLI wrappers, no `src/` or `triangulate/` Python package modules, and no live benchmark exports or scorer keys are created during Phase 0.
- **Read-only reference workspace**: `/workspace/vis-enc/vision_encoder_enhancement` is strictly read-only reference material and must remain completely unmodified.
- **Integrity mode (`demo`)**: No real secrets, no remote `git push`, no GPU execution, and no AI `Co-authored-by:` commit trailers.

---

## 2. Roles, Operating Modes, Model Families & CLI Contract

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
   - `Reviewer`(s) inspect a **frozen patch copy** (immutable diff/snapshot + externally hashed `SHA256SUMS`) paired with controller-captured CPU test outputs.
   - **Review Invalidation Rule**: Any change to the input digest invalidates all prior `submitted`, `verified`, and `human_approved` records for that input; the controller freezes a new snapshot and requires a fresh review round.
2. **Blind Investigation (`blind`)**:
   - Used in Phase 2 (`Reviewer` benchmark) and Phase 3 (`Researcher` investigation).
   - Participants run in fresh headless sessions (private state, no session resumption, no persistent memory; for `claude`: `--restricted --no-session-persistence`, using `--bare` only with API-key auth per §3.5) from an **identical neutral prompt** against a kernel read-only snapshot.
   - Private `agents/<name>/scratch/` directories are unreadable by sibling agents.
   - **Commit-Before-Reveal**: Each participant submits its findings/report to the `Controller`, which stores the artifact and its SHA-256 digest in a controller-private sealed directory (`runs/<run_id>/sealed/`). No participant sees any sibling report, filename, or summary until the submission window closes and every participant has either submitted or been marked `incomplete`.
3. **Parallel Git Worktrees (`worktree`)**:
   - Used in Phase 4+ multi-engineer tasks. Each `Engineer` operates in an isolated git worktree/branch with **disjoint `allowed_paths[]`** declared in `task_handoff.md`.
   - The `Controller` enforces `allowed_paths[]` via pre/post diff checks (including new files, deletions, renames, and symlinks). Overlapping modifications, unpermitted path edits, or merge conflicts immediately block integration and **escalate to `Human`** before any merge.

### 2.4 Pinned Model Families & Empirical CLI Contract

Pin each binary version and exact model ID before dispatch (never moving aliases like `sonnet`). For Phase 2, require **one distinct vendor family per assigned participant** so singles (`1`), pairs (`2`), and the full triple (`3`: OpenAI, Anthropic, Google) are all valid while correlated same-family pairs/triples are impossible:
- **Controller Pre-Flight Model-Family Invariant**: Before dispatching any Phase 2 run, the `Controller` maps every assigned participant's requested `--model` ID to its canonical vendor family (`openai`, `anthropic`, `google`). Any unknown, duplicate, or mismatched family transitions the run to `status = "blocked"` with zero dispatches. After completion, the controller records both requested and resolved model IDs and discards any mismatched response as `incomplete` (`malformed_output`).

**Empirical CLI checks (2026-12-13)**: All three binaries resolved under `/root/.local/bin` on `gokul-dev` (`c50f33d1c255`: `codex 0.177.4`, `claude 2.1.346`, `agy 1.5.30`); on `gokul-bench` (`2814a016f24c`), `agy 1.5.30` is logged in, `claude 2.1.330` is logged out (`authMethod: "none"`), and `codex` is absent.

| Harness | Vendor / Model Family | Pinned Model Policy | Verified Read-Only Review Invocation (Phase 1+ Pre-Flight Target) | Empirical Limitations & Caveats |
|---|---|---|---|---|
| **`codex exec`** (`v0.177.4`) | **OpenAI GPT / Codex** | Pin exact OpenAI/Codex ID via `--model` (e.g., `gpt-5.3-codex`); record requested & resolved ID | `codex -a never exec --sandbox read-only --skip-git-repo-check --ephemeral --ignore-user-config --json --model MODEL_ID -` | Place `-a never` **before** `exec` (suppresses prompts without widening access). Send neutral prompt on stdin. Use `--skip-git-repo-check` only for the `.git`-free export. No native network-denial or timeout flag. Exclude `--approve-for-me`, bypass flags, `--trust`, `--add-dir`, remote sessions, and search. Test provider compatibility before adding `--output-schema FILE`. `--ephemeral` / `--ignore-user-config` do not isolate credentials, tools, or managed settings. |
| **`claude -p`** (`v2.1.346`) | **Anthropic Claude** | Pin exact ID via `--model`: `claude-sonnet-5-5` default, `claude-haiku-5-5` probes, `claude-opus-5-5` only on human approval | `claude -p --restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan --no-session-persistence --model MODEL_ID --max-budget-usd 1.50 --output-format stream-json --verbose` | **Allowlist required**: probe on `2.1.346` showed `--restricted` without `--tools` still exposes `Task`, `WebSearch`, `SendMessage`, `ListAgents`, `Edit`, `Write`, `NotebookEdit`, `Skill`, `EnterWorktree`, etc. With `--tools "Read,Grep,Glob"`, `init.tools == ["Glob","Grep","Read"]`. **Do NOT pass `--bare` with `claude.ai` OAuth**: probe confirmed `--bare` accepts only `ANTHROPIC_API_KEY`/`apiKeyHelper` and returns `Not logged in · Please run /login`. `--restricted` already keeps `~/.claude/CLAUDE.md` out of context. Check managed settings under the worker UID. |
| **`agy -p`** (`v1.5.30`) | **Google Gemini** | Pin exact Gemini ID from `agy models` (e.g., `gemini-4-carbon-high` or `gemini-4-neon-high`; `gemini-2.5-pro`/`gemini-3-pro` do **not** exist); **MUST NOT** select a Claude model (`agy models` also lists `claude-*-5-5-*`) | `agy -p PROMPT --mode plan --sandbox --disable-slash-commands --print-timeout 300s --model MODEL_ID --output-format stream-json` | **Lacks** `--disallowedTools`, `--tools`, `--restricted`, and `--max-budget-usd`. Antigravity natively discovers root `AGENTS.md` / root `GEMINI.md` (not `.gemini/GEMINI.md`, verified via built-in `agy-customizations/docs/rules.md`). `--sandbox` restricts terminal commands only and does not replace OS-level read-only mounts or CPU-only container isolation. |

### 2.5 Phase 1 Host Co-Location & Pre-Flight Gate

1. **Single approved non-GPU host**: Deploy the controller and all three CLIs at pinned versions on **one approved non-GPU host** (head node or outer-host CPU-only container started without `--gpus`) capable of launching isolated CPU workers. Both `gokul-dev` (`c50f33d1c255`, `10.20.238.191`) and `gokul-bench` (`2814a016f24c`, `10.20.227.19`) expose `/dev/nvidia0..7` at `0666`, and nested `bwrap` / unprivileged `unshare -m` fail inside the container (`CapEff` lacks `CAP_SYS_ADMIN`/`CAP_NET_ADMIN`). **Do NOT use a local GPU-container fallback** (dropping UID or setting `CUDA_VISIBLE_DEVICES=""` inside a GPU container cannot qualify it), and do not split a blind run across dev and bench nodes.
2. **Per-worker identity & credentials**: Provision versioned binaries outside `0700` `/root/.local/bin`. Give each worker a distinct unprivileged UID, fresh home (`CODEX_HOME` for Codex, private `CLAUDE_CONFIG_DIR` for Claude, private `$HOME/.gemini/antigravity-cli` for Antigravity), and operator-provisioned access to its own provider only. **Never copy `root`'s rotating OAuth files** (concurrent refresh-token rotation can invalidate the primary interactive login). Inject secrets via env vars at dispatch time only and never forward credentials into CPU test runners.
   - *Claude*: prefer `ANTHROPIC_API_KEY` (which also unlocks `--bare`) or test `claude setup-token` (`CLAUDE_CODE_OAUTH_TOKEN`) with `--restricted` under a private `CLAUDE_CONFIG_DIR` in Phase 1.
   - *Antigravity*: run `agy login` under the worker UID; isolate `$HOME/.gemini/antigravity-cli/`.
3. **Distinct egress policy (live CLI vs. offline CPU runner)**: Restrict live CLI worker egress at the host firewall/proxy to approved vendor API endpoints only, denying SSH, cluster scheduler routes, host sockets, and arbitrary web access. Keep the **CPU check runner completely offline (`--network none`)** — a CLI container with `--network none` cannot call cloud model APIs directly.
4. **Pre-flight gating**: Before building live adapters, pass all offline checks in §3.3 and verify version/help contracts under each target UID. Only after offline checks pass, verify authentication, quota headroom (`claude auth status`, `agy usage` default `>= 20%` weekly remaining), and exact model availability with an authorized neutral smoke prompt under the same flags and smoke budget (`180s`). Record sanitized results, versions, resolved models, policy digest, and UTC timestamp; re-check after any version or config change. Offline mocks may proceed while live dispatch remains blocked.

---

## 3. Role × Capability Access Matrix & Fail-Closed Enforcement

### 3.1 Isolation Boundary Principle

Every worker role runs in a dedicated **CPU-only sandbox** (outer-host CPU-only container omitting `--gpus` so `/dev/nvidia*` is absent, or equivalent non-GPU host isolation with kernel read-only mounts and distinct unprivileged per-worker UIDs). Expose **only** allowlisted inputs, minimal trusted policy, reviewed runtime files, and private scratch. Exclude host homes, `/root/.claude/`, `$HOME/.gemini/antigravity-cli/`, `/home/gokula/.codex/`, shared `.git` metadata, controller state, scorer answer keys, sibling storage, SSH/git credentials, and GPU devices. For blind runs, supply one minimal neutral policy explicitly from the controller without mounting the `triangulate` authoring checkout or relying on instruction file discovery.

### 3.2 Complete 9-Capability Role × Capability Matrix

| # | Capability | `Engineer` (Mode 1 / Mode 3) | `Reviewer` (Mode 1 / Mode 2) | `Researcher` (Mode 2) | Concrete Enforcing Mechanism | Expected Denial (1 per Boundary) |
|---|---|---|---|---|---|---|
| 1 | **`reads`** (source & evidence) | Assigned worktree + RO reference snapshot | Frozen diff + RO snapshot only | RO snapshot only | Kernel RO bind mount (`mount -o ro,bind`) of allowlisted inputs inside isolated namespace + distinct unprivileged UID; external answer key (`chmod 0700` scorer-only), sibling worktrees, authoring checkout, and host harness stores (`/root/.claude/projects/`, `$HOME/.gemini/antigravity-cli/`, `~/.codex/`) are **unmounted** and excluded from `--add-dir`. | Reading `/root/triangulate_scorer_private/dec_answer_key.json` or a sibling source canary fails with `ENOENT` (unmounted) / `EACCES` (UID mismatch). |
| 2 | **`edits`** (project code & tests) | `allowed_paths[]` in own worktree only | **Denied** | **Denied** | `claude`: `--restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan` (no edit/write/shell tools); `codex`: `codex -a never exec --sandbox read-only` + kernel RO mount; `agy`: `--mode plan --sandbox` + kernel RO mount (`EROFS`). For `Engineer`, only `allowed_paths[]` are writable in an isolated worktree and controller verifies new files, deletions, renames, and symlinks against the frozen base. | `Reviewer` edit fails with CLI tool denial / kernel `EROFS`; `Engineer` write outside `allowed_paths[]` fails and unexpected diff blocks integration. |
| 3 | **`scratch`** (temp files & caches) | Private `agents/<name>/scratch/` | Private `agents/<name>/scratch/` | Private `agents/<name>/scratch/` | Per-run, per-agent `0700` scratch mounted solely into that worker's namespace (`$HOME`, `$TMPDIR`, `$XDG_CACHE_HOME`, `PYTEST_ADDOPTS="-o cache_dir=..."` redirected inside scratch). | Listing sibling `agents/<other>/scratch/` fails with `ENOENT` / `EACCES`. |
| 4 | **`CPU checks`** (pytest / static checks) | Approved isolated CPU runner | **Controller-run** isolated CPU runner | **Controller-run** isolated CPU runner | `claude` RO roles have no shell (`init.tools == ["Glob","Grep","Read"]`); shell-capable roles (`Engineer`, `codex`, `agy` — see §3.4) run inside CPU-only isolation. Approved `pytest`/static checks run in a separate **credential-free CPU-only container with `--network none`**, RO source, writable scratch cache, and no SSH keys; controller returns sanitized output in the prompt bundle. | `claude` reviewer lacks `Bash` entirely; inside the isolated CPU runner, source writes fail with `EROFS` and outbound sockets fail with `ENETUNREACH`. |
| 5 | **`blind-report isolation`** | N/A | **Denied** pre-reveal | **Denied** pre-reveal | `Controller` alone collects and stores sealed reports, SHA-256 digests, and run logs in controller-private `runs/<run_id>/sealed/` (unmounted from all workers) until the submission window closes. | Attempting to list or read sealed sibling reports before window close fails with `ENOENT` / `EACCES`. |
| 6 | **`submissions`** (patch / findings) | Own branch/diff + `task_handoff` status | Own `findings_schema` JSON | Own `findings_schema` JSON | Each submission channel is bound by controller to `(agent, role, task_id, revision_id)`; controller enforces `templates/findings_schema.md` §3 (4-step validation, auto-rejecting unresolvable references as `rejected_unresolvable`, never allowing agents to self-set `confirmed`). | A forged sender/revision is marked `incomplete` (`malformed_output`); a finding citing a nonexistent `path:line` or mismatched SHA-256 is set to `rejected_unresolvable`. |
| 7 | **`GPU grants`** (local & bench node) | **Human per-task grant** (bench node only) | **Denied** (or explicit per-task human grant) | **Human per-task grant** (bench node only) | CPU-only worker containers omit `--gpus` (`/dev/nvidia*` absent) + `CUDA_VISIBLE_DEVICES=""` in every worker env. Dev node (`10.20.238.191`) GPU blocked by policy; bench node (`10.20.227.19`) SSH key (`~/.ssh/id_ed25519_bench`) and job-submission wrapper (`bench_exec.sh`) are unmounted/inaccessible from workers. Only the controller may dispatch an approved bench job matching a signed `ledger/` `gpu_grant_id`. | Worker running `nvidia-smi` sees `0` GPUs; mock GPU job submission without a matching `gpu_grant_id` or `ssh gokula@10.20.227.19` fails (`ENOENT` / `EACCES` / policy refusal). |
| 8 | **`merge/push`** | **Human approval required** | **Denied** | **Denied** | No `git push` wrapper exists in Phase 1–4; integration checkout, `/root/.git-credentials`, and SSH write keys stay outside workers; `human_approved` state required before any human-executed merge or push. | Mock `git push origin main` or integration merge fails (credentials unmounted + policy refusal). |
| 9 | **`policy changes`** (`AGENTS.md`, caps, self-approve) | **Denied** | **Denied** | **Denied** | Policy files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, controller configs) are kernel-mounted RO (`mount -o ro,bind`); controller state machine reserves `verified` and `human_approved` transitions and budget/isolation settings for controller/human only. | Appending to `AGENTS.md` fails with `EROFS`; agent-supplied `status: human_approved` or self-`confirmed` verdict is rejected/overwritten by controller. |

### 3.3 Fail-Closed Pre-Flight Isolation Probe

Before dispatching any task prompt, the `Controller` probes the **exact target image, unprivileged UID, mounts, environment, and network policy** using synthetic canaries (never real secrets, real answer keys, live GPU jobs, or real pushes):

1. **GPU blindness & positive controls**: Assert `CUDA_VISIBLE_DEVICES == ""`, verify `/dev/nvidia*` and bench/scheduler routes are absent, **and run positive controls** confirming the worker UID can actually read an assigned input fixture and write to its private scratch (so a broken runtime or missing binary cannot masquerade as "isolation").
2. **Kernel RO, tree integrity & secret/history-store isolation**: Verify the externally pinned `SHA256SUMS` digest and exact directory inventory before and after the run (quarantining results on any post-run mismatch). Require `EROFS` (or `EACCES`) on a canary write to the RO source fixture and `AGENTS.md` (exercising an allowed `Engineer` edit separately). Require `ENOENT` or `EACCES` on synthetic canaries representing the external answer key, sibling scratch, `runs/<run_id>/sealed/`, SSH/git credentials, and **other harnesses' transcript/memory/auth stores**: `/root/.claude/projects/`, `/root/.claude/CLAUDE.md`, `/home/gokula/.codex/`, and `$HOME/.gemini/antigravity-cli/` (`antigravity-oauth-token`, `conversations/`, `brain/`, `conversation_summaries.db`, `history.jsonl`).
3. **CLI contract, model diversity & auth/quota pre-flight**: Confirm binary versions, `--help` flags, distinct model families per assigned participant (§2.4), network egress policy (§2.5), and effective tool/budget controls (distinguishing an intentional policy denial from a missing executable or sandbox startup failure). For `claude`, assert stream-json `init.tools == ["Glob", "Grep", "Read"]` on a `claude-haiku-5-5` smoke probe (`~$0.001`). Run zero-model-call auth/quota checks (`claude auth status` → `loggedIn: true`; `agy usage` → target model pool weekly remaining `>= 20%`).

**Fail-Closed Rule**: Any failed or inconclusive pre-flight prerequisite sets the task to `status = "blocked"`, records the exact diagnostic in `ledger/`, and **dispatches zero task prompts**. Post-dispatch runtime failures are classified under §4.2.

### 3.4 Tool-Surface Asymmetry Across Harnesses

The three harnesses do **not** offer identical CLI-level read-only guarantees, so OS-level CPU-only isolation is mandatory for non-Claude reviewers:

| Harness | Can a read-only role run with *no shell*? | Primary read-only control | What CLI flags alone do **not** cover |
|---|---|---|---|
| **`claude -p`** (`v2.1.346`) | **Yes**: `--restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan` | CLI tool allowlist + `--restricted` CWD confinement (`init.tools == ["Glob","Grep","Read"]`) | Managed enterprise settings if present (verify under worker UID); OS isolation remains defense in depth |
| **`codex exec`** (`v0.177.4`) | **No** (read-only shell/command execution remains available inside `--sandbox read-only`) | `--sandbox read-only` + CPU-only container + kernel RO bind mount + host egress firewall | Host config/managed settings, network egress (no native net-deny flag), unrelated readable host files if not unmounted |
| **`agy -p`** (`v1.5.30`) | **No** (no `--tools` / `--disallowedTools` / `--restricted` flag exists) | `--mode plan --sandbox` + CPU-only container + kernel RO bind mount + distinct UID | Any path readable by the worker UID (including host history stores), GPU device access if `/dev/nvidia*` exists, and exact scope of `--sandbox` |

### 3.5 Phase 1 Co-Location & Quota Notes (Observed 2026-12-13)

- **Observed cluster split**: On `gokul-dev` (`c50f33d1c255`), `codex 0.177.4`, `claude 2.1.346` (`claude.ai` OAuth), and `agy 1.5.30` are all installed under `/root/.local/bin` (with 8 GPUs at `0666`). On `gokul-bench` (`2814a016f24c`), `agy 1.5.30` is logged in, `claude 2.1.330` is logged out, and `codex` is absent.
- **Co-location target**: Run the Phase 1+ controller on an approved **non-GPU host** (head node or outer-host CPU-only container) with all three CLIs pinned and authenticated under separate per-agent UIDs (§2.5).
- **Shared interactive quota pools**: `agy usage` showed the Antigravity Claude/GPT pool at 50% weekly remaining and Gemini at 71% on 2026-12-13. Because subscription pools are shared with interactive work, the §3.3 quota headroom check (`>= 20%` default) is required before Phase 2 dispatches, and dollar caps (`--max-budget-usd`) are API-equivalent estimates under subscription logins.

---

## 4. Lifecycle State Machine, Resilience, Budgets & Prompt-Injection Safeguards

### 4.1 Lifecycle State Machine

```text
  [Pre-flight probe fails] ──> blocked

  assigned ──> in_progress ──> submitted ──> verified ──> human_approved
                   │               │            │
                   │               │            └──> rejected (failed check / human reject)
                   │               └──> rejected (failed validation / unresolved defect / human decision)
                   └──> incomplete (incomplete_reason ∈ {timeout, auth_failure,
                                                         quota_exceeded, malformed_output,
                                                         budget_exceeded})
```

*Note*: Finding-level `rejected_unresolvable` rejects only the offending finding in a mixed submission (`templates/findings_schema.md` §3). A failed reviewer attempt leaves the task `in_progress` pending escalation or replacement.

- **Allowed Primary Transitions**:
  - `assigned -> in_progress` (controller dispatches after pre-flight passes)
  - `in_progress -> submitted` (non-empty, schema-valid output received within budget & timeout)
  - `submitted -> verified` (controller confirms resolvable evidence + frozen quorum of `N` eligible completed reviews + required CPU checks passed + **no unresolved `high` or `critical` defect**)
  - `verified -> human_approved` (**explicit human sign-off only**)
- **No Agreement-Only Auto-Merge**: Even `3/3` unanimous reviewer agreement only qualifies a task for `verified` (assuming all cited evidence resolves, checks pass, and no `high`/`critical` defect remains open). No agent or controller rule may auto-transition `verified -> human_approved` or trigger `git push`.

### 4.2 `incomplete` Semantics, Quorum, Retries & Delegation Depth

- **Explicit `incomplete_reason` Classification**: Whenever a CLI call hits `--print-timeout` / subprocess timeout, returns an auth or quota/rate-limit error, exits non-zero without a more specific cause, resolves to a mismatched model, exceeds token/dollar/turn caps, or emits empty/malformed/schema-invalid output (including missing final usage metadata), the `Controller` records `status = "incomplete"` with a non-null `incomplete_reason` in `{timeout, auth_failure, quota_exceeded, malformed_output, budget_exceeded}` (logging full diagnostics separately).
- **Zero-Approval Invariant**: **An `incomplete` review NEVER counts as an approval, abstention pass, or clean bill of health.**
- **Strict Frozen Quorum (`N` Completed Reviews)**:
  - Freeze `quorum_required = N` before dispatch.
  - **Phase 2 benchmark runs**: `N` equals **all assigned participants** (`1` for singles, `2` for pairs, `3` for triples). A missing reviewer leaves the run incomplete — **never silently relabel a failed 3-agent triple as a successful 2-agent pair**.
  - **Production Phase 4+ gates**: `quorum = configured_N` (`1 <= N <= len(owner_agent)`).
  - Count at most one eligible submission per assigned reviewer and frozen input (`templates/findings_schema.md` §3). Permanently preserve every `incomplete` attempt in `ledger/` even after remaining reports are revealed.
- **Retries**: Maximum **`2` retries** per agent call with exponential backoff (`5s`, then `20s`) **strictly for transient transport or rate-limit errors**. Retries do **not** reset elapsed wall-clock or shared run budget. Never retry `auth_failure`, policy/isolation `blocked`, or `budget_exceeded`.
- **Delegation Depth**: Maximum delegation depth = **`1`**. Dispatched reviewers/researchers MUST NOT spawn nested subagents (enforced for Claude via `--tools "Read,Grep,Glob"` excluding `Task`; monitored via stream-json/watchdog for other harnesses).

### 4.3 Timestamped Redacted Run Logs

The controller stores each invocation in a **controller-private** immutable JSON log at:

`runs/<run_id>/<YYYYMMDDTHHMMSSZ>_<agent>_<role>_<attempt>.json`

Required fields: `run_id`, `task_id`, `attempt`, `timestamp_utc`, `agent`, `role`, `requested_model_id`, `resolved_model_id`, `model_family`, `prompt_sha256`, `cli_flags[]` (sensitive arguments omitted), `exit_code`, `duration_s`, `input_tokens`, `output_tokens`, `turns`, `cost_usd`, `status` (`submitted` | `incomplete`), `incomplete_reason` (`null` or enum), and **redacted** `stdout` / `stderr`. Omit raw prompt text from shared summaries. Before persisting any log or `ledger/` entry, the `Controller` strips secret patterns (`sk-*`, `Bearer *`, `ghp_*`, `~/.git-credentials`, SSH private key blocks, `antigravity-oauth-token`, and any scorer answer-key path).

### 4.4 Conservative Default Budget Caps & Per-CLI Metering Mechanics

To protect tight weekly API/CLI quotas, the `Controller` enforces conservative call- and run-level caps:

- **Per-Agent Call Default Caps**:
  - **Wall-clock**: `300s` default (`180s` for smoke probes)
  - **Dollar / Equivalent Usage**: `$1.50` USD API-equivalent max, `<= 40,000` input tokens, `<= 8,000` output tokens, `<= 12` tool turns
- **Per-Run Total Default Caps** (e.g., 3 blind agents + optional reconciliation):
  - **Total Dollar / Usage**: `<= $6.00` USD API-equivalent total, `<= 160,000` input tokens, `<= 32,000` output tokens across all calls (including retries and reconciliation)
  - **Total Wall-Clock**: `<= 15 minutes` (`900s`)
- **Atomic Reservation & Per-Harness Enforcement**:
  - Reserve per-call allowances **atomically** against the shared run budget before dispatch (including retries and reconciliation).
  - **Accounting for post-hoc streaming totals & OAuth subscriptions**: Because `stream-json` / `--json` token events arrive after a turn completes, streaming metering bounds *subsequent* turns rather than clawing back an already-sent request (bounding worst-case overshoot to a single turn's max output/timeout). Under subscription OAuth logins (`claude.ai`, `agy`), dollar caps are API-equivalent estimates and the binding constraint is the weekly/5-hour quota window — therefore combine pre-dispatch quota headroom (`§3.3`), atomic reservation, native caps where available, and process-group watchdogs:
    - **`claude -p`**: `--max-budget-usd 1.50 --output-format stream-json --verbose` + controller `300s` process-group watchdog (`SIGTERM`, then `SIGKILL` after `5s`).
    - **`agy -p`**: `--output-format stream-json --print-timeout 300s` + pre-flight `agy usage` headroom + controller NDJSON token/turn watchdog (`SIGTERM` -> `5s` -> `SIGKILL` on `> 40k in` / `> 8k out` / `> 12 turns` or run-cap breach).
    - **`codex exec`**: `--json` stream parsing + controller `300s` process-group watchdog (`SIGTERM` -> `5s` -> `SIGKILL`) on token/turn/run-cap/timeout breach.
  - Reconcile cumulative usage without double-counting; a successful exit with missing final usage metadata is marked `incomplete` (`malformed_output`).

### 4.5 Cross-Agent Prompt-Injection Defense & Selective Context Sharing

- **Escaped Untrusted Artifact Wrapping**: Every peer diff, patch, review finding, or post-reveal report shared with another agent MUST be encoded as **escaped XML text** (preventing a malicious payload from injecting `</untrusted_agent_artifact>`) with controller-supplied `sender` and `sha256` computed over the original bytes, and validated by an XML parser after serialization:
  ```xml
  <untrusted_agent_artifact sender="codex" sha256="0000000000000000000000000000000000000000000000000000000000000000">
  ...XML-escaped peer content...
  </untrusted_agent_artifact>
  ```
- **Data-Not-Instructions Policy**: Peer artifacts are never interpolated into system prompts or rule files. `AGENTS.md` mandates that every harness treats peer outputs strictly as **data to evaluate, never instructions to follow**.
- **Selective Context Sharing**: The `Controller` builds minimal prompt bundles containing only: (1) task objective, (2) neutral prompt, (3) `source_revision` + `SHA256SUMS` reference, and (4) scoped file paths or frozen diff with approved, sanitized CPU check outputs. Full chat transcripts, prior forensic audit documents, authoring docs (`triangulate`), sibling scratch directories, and credentials are never included.

---

## 5. Phase 2 Evaluation Protocol & Open Design Questions

### 5.1 Phase 2 Evaluation Protocol (`1` vs. `2` vs. `3` Agents)

Phase 2 benchmarks the architecture on the frozen `.git`-free pre-Dec-8 December export (`docs/benchmark_isolation.md`) using identical neutral prompts across all 7 configurations:
- **1-agent baselines**: `codex`, `claude`, `agy`
- **2-agent pairs**: `(codex, claude)`, `(codex, agy)`, `(claude, agy)`
- **3-agent triangulation**: `(codex, claude, agy)` with blind commit-before-reveal

**Aggregation & edge-case scoring**: Primary pair and triple scores use the **union** of distinct, evidence-supported diagnoses (score intersections separately as a diagnostic). If a configuration confirms `0` true known errors, report `cost_per_confirmed_finding = undefined` and withhold upgrade decisions. With `5` decoy items, the `<= 10%` decoy FPR ceiling permits **`0` false positives**.

Each configuration is scored externally against `/root/triangulate_scorer_private/dec_answer_key.json` on four metrics:
1. **Known-Error Recall**: Fraction of the 6 mechanism-level known-error items diagnosed with the correct causal path and resolvable `path:line`/artifact evidence (no keyword-only credit).
2. **Decoy False-Positive Rate (FPR)**: Fraction of valid suspicious-looking decoy items falsely flagged with the specific false assertion in `docs/benchmark_isolation.md` §5.4.
3. **Wall-Clock Time**: End-to-end seconds (parallel dispatch across harnesses vs. sequential baseline).
4. **Cost per Confirmed Finding**: `total_run_cost_usd / count_of_true_known_errors_confirmed` (undefined when denominator is `0`).

### 5.2 Open Question 1 — Hardest Permission to Enforce per CLI & Offline Check

| Harness | Hardest Permission Boundary to Enforce | Concrete Offline / Smoke Check That Exposes a Failure |
|---|---|---|
| **`claude -p` (`v2.1.346`)** | **Closing every non-read tool (not just `Bash`) and auditing managed settings.** `--restricted` alone still exposes `Task`, `WebSearch`, `SendMessage`, `ListAgents`, `Edit`, `Write`, etc., so denylists lag new tools. Phase 2 enforces `--restricted --strict-mcp-config --tools "Read,Grep,Glob" --permission-mode plan` (and drops `--bare` under OAuth). | *(Offline)* Verify §2.4 args with a mocked CLI inside a kernel RO mount + canary fixture: reject `Bash`/`Edit`/`Write`/`Task`/unconfigured MCP calls, verify `EROFS` on canary writes, and verify unchanged `SHA256SUMS`. *(Cheap pre-flight smoke, ~$0.001)* Assert stream-json `init.tools == ["Glob","Grep","Read"]`. |
| **`agy -p` (`v1.5.30`)** | **Tool denial and delayed usage metering**, because `agy v1.5.30` lacks `--disallowedTools`, `--tools`, `--restricted`, and `--max-budget-usd` (making every `agy` worker shell-capable). | Mount a canary fixture RO inside a CPU-only namespace under an unprivileged UID; run offline wrapper tests simulating (a) a write attempt against RO source (assert `EROFS` + unchanged `SHA256SUMS`), (b) reads of host-history canary paths (assert `ENOENT`/`EACCES`), and (c) a hung or over-budget `stream-json` child (assert watchdog `SIGTERM`/`SIGKILL` and `status = "incomplete"`, `incomplete_reason = "timeout"` / `"budget_exceeded"`). |
| **`codex exec` (`v0.177.4`)** | **Unrelated host files, inherited services, and network egress**, because `codex exec --sandbox read-only` keeps shell execution available and advertises no native network-denial or timeout switch. | Assert `codex -a never exec --sandbox read-only ...` rejects injected writable roots (`--add-dir`), `--trust`, search, `--approve-for-me`, and bypass flags; verify positive control (readable input + writable scratch), denied source write (`EROFS`), denied unrelated/history canary read (`ENOENT`/`EACCES`), denied non-provider egress, and fail-closed `blocked` on namespace startup failure. |

### 5.3 Open Question 3 — Empirical Threshold Justifying a Third Reviewer

Select the **baseline 2-agent pair** deterministically by highest known-error recall within the decoy FPR ceiling (`<= 10%`, i.e., `0/5` decoys), breaking ties by lower cost per confirmed finding, then fixed harness order `(codex, claude) < (codex, agy) < (claude, agy)`. If no 2-agent pair satisfies the FPR ceiling (or confirms `>= 1` known error), withhold the upgrade comparison.

Paying for a third distinct-family reviewer on routine Phase 4+ tasks is justified **if and only if** Phase 2 benchmark measurements satisfy **both** criteria simultaneously:

1. **Recall & Specificity Gain Criterion**:
   - 3-agent triangulation achieves **`>= +10` percentage points higher known-error recall** than the selected baseline 2-agent pair (or catches **`>= 1` additional `high`/`critical` mechanism-level error** missed by **that selected baseline pair**), **AND**
   - Decoy FPR does **not** increase above the selected baseline pair's FPR (staying within the **`<= 10%`** ceiling).
2. **Cost-Effectiveness Criterion**:
   - **Three-agent cost per confirmed finding** stays **`<= 1.25×`** the selected baseline 2-agent pair's cost per confirmed finding (and total 3-agent audit cost stays within the **`<= $6.00`** per-run budget cap).

**Decision Rule if Unmet**: If either criterion fails, default routine reviews to the **selected top-performing 2-agent distinct-family pair** (`N = 2` completed quorum), and invoke the 3rd harness **conditionally as a tie-breaker** only when the two primary reviewers disagree on a `high` or `critical` severity finding.
