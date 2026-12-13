# Findings Schema (`templates/findings_schema.md`)

> **Phase 0 Specification** — Defines the canonical JSON format and validation invariants for every finding produced by `Reviewer` and `Researcher` agents in `triangulate`.

## 1. Required Fields Overview

Every submission artifact is a JSON object containing run metadata (`task_id`, `agent`, `role`, `source_revision`, `findings[]`). Each entry in `findings[]` MUST include:

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Unique finding identifier within submission (pattern: `^F-[0-9]{3,}$`, e.g. `F-001`). |
| `claim` | string | Yes | Concise, falsifiable technical statement describing the defect or mechanism. |
| `source_revision` | string | Yes | Snapshot ID, export ID, or pinned commit hash against which all evidence paths resolve. |
| `evidence` | array | Yes | **Non-empty** array (`minItems: 1`) of typed evidence objects (see §2). |
| `repro` | string | Yes | Deterministic offline/CPU command or step-by-step verification procedure. |
| `uncertainty` | object | Yes | Explicit epistemic confidence & caveats (`level`, `score`, `caveats`). *(Alias note: validators MAY mirror `confidence` if consumed downstream, but `uncertainty` is canonical.)* |
| `severity` | enum | Yes | `critical \| high \| medium \| low \| info` |
| `verdict` | enum | Yes | `open \| confirmed \| refuted \| incomplete \| rejected_unresolvable` |
| `status` | enum | Yes | Lifecycle status of the finding: `open \| confirmed \| refuted \| incomplete \| rejected_unresolvable`. Must match `verdict` or reflect controller auto-rejection (`rejected_unresolvable`). |

## 2. Typed `evidence[]` Entries

Every item in `evidence[]` MUST specify `"kind"` and conform to one of three mutually exclusive variants:

1. **`path_line`** (source/diff location):
   ```json
   {
     "kind": "path_line",
     "path": "relative/path/from/snapshot_root.py",
     "line_start": 42,
     "line_end": 58
   }
   ```
   - `line_start >= 1` and `line_end >= line_start`.
   - `path` MUST exist in `source_revision` and contain at least `line_end` lines.

2. **`command_output`** (controller-executed deterministic CPU check):
   ```json
   {
     "kind": "command_output",
     "command": "pytest -q tests/test_gate.py",
     "raw_output_path": "runs/run_001/checks/pytest_gate.log",
     "sha256": "<64-hex-lowercase-sha256>"
   }
   ```
   - `raw_output_path` MUST exist inside the run log directory and its actual SHA-256 digest MUST equal `sha256`.

3. **`artifact`** (immutable file, diff, CSV, or config snapshot):
   ```json
   {
     "kind": "artifact",
     "path": "examples/worked_example/fictional_patch.diff",
     "sha256": "<64-hex-lowercase-sha256>"
   }
   ```
   - `path` MUST exist and its actual SHA-256 digest MUST equal `sha256`.

## 3. Validation Order, Evidence Resolution & Authority

**Mandatory Controller Pipeline (Fail-Closed Evidence Gate)**:

1. **Validate the envelope**: Parse one final JSON object against §4. Malformed JSON, empty `evidence[]` (`minItems: 1`), duplicate finding IDs, conflicting `status`/`verdict`, or a `task_id`, `agent`, `role`, or top-level `source_revision` inconsistent with the controller assignment marks the entire attempt `incomplete` (`malformed_output`) **before any file access**. A valid `findings: []` is an explicit no-findings response; missing output is never equivalent.
2. **Resolve evidence independently**: Match each finding's `source_revision` to the frozen handoff. Look up each reference solely in the trusted snapshot inventory or, for `command_output`, the controller's approved check records for this task, run, and revision. Reject absolute paths, path traversal (`..`), symlinks, other runs, and unlisted files before opening anything. Require valid inclusive line bounds (`1 <= line_start <= line_end <= file_lines`) or matching SHA-256 as applicable, and match `command` text to an existing controller check record. **Never execute a submitted `command` or `repro`.**
3. **Record decisions (separate evaluated copy)**: Preserve the sealed raw submission untouched. In a separate evaluated copy, set both `verdict` and `status` to `"rejected_unresolvable"` with a concrete `rejection_reason` if any reference or finding-level revision check fails.
4. **Count reviews once**: A complete, schema-valid response with `findings: []` or at least one resolved, non-`incomplete` finding counts once for its assigned reviewer slot. Discard `rejected_unresolvable` findings individually. An all-rejected or all-`incomplete` non-empty submission contributes `0` toward quorum. A mixed report satisfies at most one reviewer slot. An unresolved `high` or `critical` defect still blocks `submitted -> verified`. Permanently preserve unsuccessful attempts in `ledger/`.

### 3.1 Who May Set `verdict` / `status`

Because the Phase 0 schema is shared across raw submissions and controller-evaluated records (to be split into submission vs. evaluated schemas in Phase 1):

- **Agents** MUST submit `verdict = status = "open"` (a `Researcher` may also submit `"refuted"` for a hypothesis it falsified itself). Agents MUST NOT self-approve by submitting `"confirmed"`.
- **The Controller** alone sets `"rejected_unresolvable"` (evidence gate) and `"incomplete"`.
- **Only the Controller or Human** may set `"confirmed"` (the controller after every `evidence[]` entry resolves and any required CPU check passes; this is a finding-level evidence check and does not advance the task to `verified` without quorum).
- On receipt, the controller overwrites any unauthorized agent-supplied `verdict`/`status` (such as `"confirmed"`) with `"open"` and logs the rewrite in the run log.

`examples/worked_example/findings_sample.json` shows the **controller-evaluated** record after processing, not a raw agent submission. Always validate against the full §4 schema in the controller even if a provider uses a narrower structured-output subset.

## 4. JSON Schema (Draft 2020-12)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://triangulate.local/schemas/findings_submission.v1.json",
  "title": "TriangulateFindingsSubmission",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "task_id",
    "agent",
    "role",
    "source_revision",
    "findings"
  ],
  "properties": {
    "task_id": {
      "type": "string",
      "minLength": 1
    },
    "agent": {
      "type": "string",
      "enum": ["codex", "claude", "agy"]
    },
    "role": {
      "type": "string",
      "enum": ["Reviewer", "Researcher"]
    },
    "source_revision": {
      "type": "string",
      "minLength": 1
    },
    "findings": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/Finding"
      }
    }
  },
  "$defs": {
    "PathLineEvidence": {
      "type": "object",
      "additionalProperties": false,
      "required": ["kind", "path", "line_start", "line_end"],
      "properties": {
        "kind": { "const": "path_line" },
        "path": { "type": "string", "minLength": 1 },
        "line_start": { "type": "integer", "minimum": 1 },
        "line_end": { "type": "integer", "minimum": 1 }
      }
    },
    "CommandOutputEvidence": {
      "type": "object",
      "additionalProperties": false,
      "required": ["kind", "command", "raw_output_path", "sha256"],
      "properties": {
        "kind": { "const": "command_output" },
        "command": { "type": "string", "minLength": 1 },
        "raw_output_path": { "type": "string", "minLength": 1 },
        "sha256": {
          "type": "string",
          "pattern": "^[a-f0-9]{64}$"
        }
      }
    },
    "ArtifactEvidence": {
      "type": "object",
      "additionalProperties": false,
      "required": ["kind", "path", "sha256"],
      "properties": {
        "kind": { "const": "artifact" },
        "path": { "type": "string", "minLength": 1 },
        "sha256": {
          "type": "string",
          "pattern": "^[a-f0-9]{64}$"
        }
      }
    },
    "Uncertainty": {
      "type": "object",
      "additionalProperties": false,
      "required": ["level", "score", "caveats"],
      "properties": {
        "level": {
          "type": "string",
          "enum": ["low", "medium", "high"]
        },
        "score": {
          "type": "number",
          "minimum": 0.0,
          "maximum": 1.0
        },
        "caveats": {
          "type": "string",
          "minLength": 1
        }
      }
    },
    "Finding": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "id",
        "claim",
        "source_revision",
        "evidence",
        "repro",
        "uncertainty",
        "severity",
        "verdict",
        "status"
      ],
      "properties": {
        "id": {
          "type": "string",
          "pattern": "^F-[0-9]{3,}$"
        },
        "claim": {
          "type": "string",
          "minLength": 10
        },
        "source_revision": {
          "type": "string",
          "minLength": 1
        },
        "evidence": {
          "type": "array",
          "minItems": 1,
          "items": {
            "oneOf": [
              { "$ref": "#/$defs/PathLineEvidence" },
              { "$ref": "#/$defs/CommandOutputEvidence" },
              { "$ref": "#/$defs/ArtifactEvidence" }
            ]
          }
        },
        "repro": {
          "type": "string",
          "minLength": 1
        },
        "uncertainty": {
          "$ref": "#/$defs/Uncertainty"
        },
        "confidence": {
          "$ref": "#/$defs/Uncertainty"
        },
        "severity": {
          "type": "string",
          "enum": ["critical", "high", "medium", "low", "info"]
        },
        "verdict": {
          "type": "string",
          "enum": [
            "open",
            "confirmed",
            "refuted",
            "incomplete",
            "rejected_unresolvable"
          ]
        },
        "status": {
          "type": "string",
          "enum": [
            "open",
            "confirmed",
            "refuted",
            "incomplete",
            "rejected_unresolvable"
          ]
        },
        "rejection_reason": {
          "type": ["string", "null"]
        }
      }
    }
  }
}
```
