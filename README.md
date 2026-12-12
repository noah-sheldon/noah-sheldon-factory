# Factory OS

Factory OS is a portable system for defining, governing, and improving expert work performed by people and replaceable AI runtimes. Domain expertise belongs to factories; shared execution discipline belongs to the kernel.

This repository starts with two independently useful factories:

- **Knowledge Factory** turns questions and raw information into evidence-backed, actionable knowledge.
- **Software Factory** turns requirements and knowledge into working, reviewed software.

The initial release is instruction-driven: Markdown, YAML, JSON Schema, Git, and existing agent runtimes. It intentionally does not include a bespoke agent framework or workflow runner. Phase 2 can add mechanical enforcement after these contracts have been exercised.

## Repository map

| Path | Purpose |
| --- | --- |
| `constitution/` | Universal operating principles and safety boundaries |
| `core/` | Runtime-independent contracts for registry, workflows, context, state, gates, artifacts, learning, and permissions |
| `factories/knowledge/` | Research workflows, skills, playbooks, gates, templates, and evaluations |
| `factories/software/` | Engineering workflows, skills, standards, gates, templates, and evaluations |
| `shared/` | Reusable capabilities, policies, schemas, and templates |
| `compositions/` | Cross-factory workflows that pass typed artifacts between factories |
| `adapters/` | Runtime and integration adapter contracts and initial adapter notes |
| `projects/` | Project-specific context that refines, but cannot override, higher-level rules |
| `learning/` | Human corrections, observations, and proposed improvements with provenance |
| `evals/` | Cross-factory and regression evaluation scenarios |
| `scripts/` | Lightweight repository checks and authoring helpers |

## Start here

1. Read [`constitution/README.md`](constitution/README.md) for instruction precedence.
2. Select a factory from its manifest and choose a workflow or playbook.
3. Load only the relevant project context, workflow, and skills for the current stage.
4. Save outputs as artifacts with provenance and pass them through the declared quality gates.
5. Record corrections and improvement proposals under `learning/`; update reusable guidance only after review and regression evaluation.

See [`docs/architecture.md`](docs/architecture.md) for the architecture and [`docs/roadmap.md`](docs/roadmap.md) for the three implementation phases and operating measures.

## Factory contract

Every factory registers through `factories/<name>/factory.yaml`, validated against [`core/registry/factory.schema.json`](core/registry/factory.schema.json). The kernel discovers capabilities and paths from manifests; it must not branch on factory names. Workflow and artifact formats are documented under `core/` and validated with the schemas in `shared/schemas/`.

To add a factory, create its manifest, constitution, workflows, skills, playbooks, gates, templates, and evaluations, then add a registration fixture and cross-factory evaluation where applicable. No kernel code change should be needed.

## Current maturity

Phase 1 defines portable instructions and contracts. These files guide execution but cannot guarantee runtime compliance. Enforced permissions, retries, checkpoints, and gate execution are Phase 2 work. Autonomous completion targets are hypotheses to measure, not reliability claims.

## Contributing

Keep universal policy in `constitution/`, shared execution contracts in `core/`, reusable cross-domain capabilities in `shared/`, and domain expertise inside a factory. Changes to reusable instructions should include an evaluation scenario and a record of the evidence or correction that motivated the change.
