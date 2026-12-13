# `triangulate`

Cross-vendor multi-agent verification, blind review, and isolated implementation architecture spanning **Codex** (`codex exec`), **Claude Code** (`claude -p`), and **Antigravity** (`agy -p` / optional SDK), pinning **three distinct model families** (OpenAI GPT/Codex, Anthropic Claude, Google Gemini).

> **Current Stage — Phase 0 Only**: This repository currently contains Phase 0 documentation, shared agent instructions, templates, directory layout, an offline worked example, provenance logs, and a verification rubric. **No Phase 1–5 orchestrator code is implemented yet.** Sibling repository `/workspace/vis-enc/vision_encoder_enhancement` is strictly read-only reference material.

---

## R1 — Project Naming & Selection Rationale

Candidate names were evaluated along the *"Council of Masters" / "Tri Wizards"* theme for clarity, cross-vendor verification semantics, extensibility beyond three participants, and CLI/directory ergonomics:

| Candidate | Theme Fit ("Council / Tri Wizards") | Verification Clarity | Extensibility (>3 roles/agents) | CLI & Dir Ergonomics | Verdict |
|---|---|---|---|---|---|
| `triangulate` | High (3 independent sightlines fixing one ground truth) | **Highest** (directly conveys independent cross-check verification) | Moderate–High (geometric triangulation generalizes to $N$ witnesses) | Short (`11` chars), lowercase, unambiguous | **Selected** |
| `arcane_council` | Highest (literal wizard/council motif) | Low–Moderate (metaphorical) | High | Long (`14` chars) | Runner-up |
| `three_witnesses` | High (independent testimony) | High (blind independence) | Tied to 3 | Long (`15` chars) | Strong alternative |
| `tri_council` | High | Moderate | Tied to 3 | Short (`11` chars) | Good alternative |
| `council_of_minds` | High | Moderate | High | Long (`16` chars) | Verbose |
| `project_trident` | High (3 prongs) | Moderate | Tied to 3 | Long (`15` chars, `project_` prefix) | Verbose |
| `concord` | Moderate | **Misleading** (implies agreement/harmony; architecture distrusts unverified consensus) | High | Very short (`7` chars) | Rejected (semantic mismatch) |
| `triad_witness` | High | High | Tied to 3 | Medium (`13` chars) | Rejected vs. `triangulate` |

**Selection rationale**: `triangulate` captures the core engineering principle of this system—using three independent, isolated vantage points (across distinct model families and harnesses) to pinpoint defects with resolvable evidence rather than trusting mere consensus (`concord`). It is concise, clean as a Python package and directory name (`/workspace/vis-enc/triangulate`), and maps directly to GitHub remote `https://github.com/ramanan849/triangulate.git`.

---

## Phases 0–5 Roadmap Overview

| Phase | Scope | Agent Write Access | Orchestrator Code Built? |
|---|---|---|---|
| **Phase 0 (Current)** | Workspace layout, single-source `AGENTS.md` + `CLAUDE.md` + root `GEMINI.md` symlink, architecture & benchmark isolation specs, templates, offline worked example, `SOURCES.md`, `rubric.md` | Docs & templates only | **No** |
| **Phase 1** | Thin Python CLI adapters (`codex exec`, `claude -p`, `agy -p`), pre-flight capability/isolation probes, `incomplete` failure handling, redacted JSON run logs, mocked offline unit tests | Wrapper tests only | Phase 1 |
| **Phase 2 (Prioritized)** | Read-only blind review & mechanism-level benchmark on frozen `.git`-free pre-Dec-8 snapshot (1 vs. 2 vs. 3 agents) | **Read-only** (+ private scratch/submission) | Phase 2 |
| **Phase 3** | Blind parallel `Researcher` investigation in private scratch with SHA-256 commit-before-reveal reconciliation | Private scratch only | Phase 3 |
| **Phase 4** | `Engineer` implementation in isolated git worktrees with disjoint `allowed_paths` + mandatory `Reviewer` gate before `human_approved` merge | Own git worktree | Phase 4 |
| **Phase 5** | Mode routing, cross-role orchestration, and cost/quality dashboards | Per role matrix | Phase 5 |

---

## Phase 0 Directory & File Guide

- [`AGENTS.md`](AGENTS.md) — **Single source of truth** for all house rules, git policies, `uv` usage, tmux `console`, prompt-injection defense, `CUDA_VISIBLE_DEVICES=""` / bench-vs-dev GPU rules, and harness notes.
- [`CLAUDE.md`](CLAUDE.md) — Imports `@AGENTS.md` plus Claude Code (`claude -p`) operational flags (zero duplicated rules).
- [`GEMINI.md`](GEMINI.md) — Root POSIX symlink to `AGENTS.md` for Antigravity (`agy -p`) inside its documented root discovery path (`AGENTS.md` / `GEMINI.md`, deduplicated by resolved path; zero duplicated rules).
- [`docs/architecture.md`](docs/architecture.md) — Full R2 system design: operating modes, interchangeable roles, pinned model families, 9-capability Role × Capability access matrix with concrete enforcing mechanisms and expected denials, tool-surface asymmetry, Phase 1 co-location gate, lifecycle state machine, `incomplete` quorum semantics, budget caps, prompt-injection defense, Phase 2 evaluation design, and answers to Open Questions 1 & 3.
- [`docs/benchmark_isolation.md`](docs/benchmark_isolation.md) — Full R4 specification for the `.git`-free pre-Dec-8 standalone benchmark export, SHA-pinned cutoff exceptions, mandatory exclusions list, externally pinned `SHA256SUMS` manifest, external scorer-only answer key, mechanism-level known-error items, valid decoys, and minimal historical evidence sets (Open Question 2).
- [`templates/`](templates/) — Schemas for [`templates/task_handoff.md`](templates/task_handoff.md) and [`templates/findings_schema.md`](templates/findings_schema.md) (including 4-step validation order, controller-owned `confirmed`, and automatic rejection of unresolvable evidence).
- [`agents/`](agents/) — Isolated per-agent scratch directories (`agents/codex/scratch/`, `agents/claude/scratch/`, `agents/agy/scratch/`); contents git-ignored except `.gitkeep`.
- [`ledger/`](ledger/) — Append-only event ledger directory with [`ledger/README.md`](ledger/README.md) documenting `<YYYYMMDDTHHMMSSZ>_<agent>_<kind>.md` naming, immutability, and no-secrets logging.
- [`examples/worked_example/`](examples/worked_example/) — Offline end-to-end walkthrough (zero live CLI calls) demonstrating a fictional patch, separately hashed `SHA256SUMS`, a rejected unauthorized write, a timed-out `incomplete` reviewer, an auto-rejected unresolvable finding, and why the task remains unapproved.
- [`SOURCES.md`](SOURCES.md) — Provenance and attribution log (`Integrity mode: demo`; external third-party open-source code copied: `none`).
- [`rubric.md`](rubric.md) — Line-by-line verification checklist across R1–R5 recording Antigravity's baseline audit, Codex's independent cross-harness audit, Claude Code's cross-harness audit, and the three-way reconciliation.
