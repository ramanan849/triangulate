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

## 3. Auto-Reject Invariant (`rejected_unresolvable`)

**Mandatory Controller Rule (Fail-Closed Evidence Gate)**:

Any finding MUST be **automatically rejected** with `verdict = "rejected_unresolvable"` and `status = "rejected_unresolvable"` if **any** of the following holds:

1. `evidence[]` is empty (`len(evidence) == 0`).
2. A `path_line` entry references a file path that does not exist at `source_revision`, uses path traversal (`..`), or specifies `line_end` beyond the file's actual line count (or `line_start > line_end` / `line_start < 1`).
3. A `command_output` entry references a missing `raw_output_path` or a `sha256` that does not match the persisted run log file.
4. An `artifact` entry references a missing `path` or a `sha256` mismatch.
5. `source_revision` does not match the task's pinned `input_revision.revision_id`.

**Consequences of auto-rejection**:
- An auto-rejected finding (`status = "rejected_unresolvable"`) NEVER counts as a confirmed defect and is recorded in the gate report with the exact resolution failure reason.
- If a submission contains *only* malformed JSON or fails top-level schema validation, the entire agent run is marked `incomplete` (`incomplete_reason = "malformed_output"`) and excluded from quorum.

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
