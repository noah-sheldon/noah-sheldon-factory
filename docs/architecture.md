# Architecture

## Layers

```text
Human intent: goals, instructions, problems, tasks
                    |
Factory router: select and compose declared workflows
       |                         |
Knowledge Factory          Software Factory       (future factories)
       \                         /
        Shared factory kernel and typed artifacts
                    |
Execution adapters: Codex, Claude Code, OpenHands, OpenCode, future runtimes
```

Factories own domain methods, specialist skills, standards, and quality criteria. The kernel owns discovery, workflow contracts, context selection, state/checkpoints, gates, permissions, artifacts, and learning. Adapters translate these contracts to runtime-specific capabilities; they do not redefine the methodology.

## Extension contract

Each factory registers at `factories/<factory-name>/factory.yaml`. The manifest declares metadata, capabilities, workflows, skills, playbooks, constitution, quality gates, output types, permissions, and dependencies. Paths are relative to the factory directory. The registry validates the manifest and resolves paths without checking a hardcoded list of factory names.

A workflow declares its input type, ordered stages, factory/workflow references, artifact inputs and outputs, completion conditions, permissions, and human involvement. Stages pass artifacts through declared interfaces; downstream factories need not know upstream internals.

## Context assembly

For each stage, load global constitution, the active factory constitution, applicable project context, the workflow and playbook, only the selected skills, and task-specific intent. Record the context references in the checkpoint so work can be recovered without replaying unrelated repository material.

## Artifact lifecycle

Artifacts use stable type identifiers and include content location, provenance, status, and relevant evidence. A receiving stage checks required types and quality-gate status before proceeding. Human acceptance and merge remain explicit human decisions in the example end-to-end composition.

## Phase boundary

Phase 1 relies on portable instructions and runtime judgment; declarations are not enforcement. Phase 2 may add a lightweight runner that validates transitions, permissions, checkpoints, and gates. Phase 3 adds measured learning and continuous improvement. Avoid building execution infrastructure until the contracts have been exercised.
