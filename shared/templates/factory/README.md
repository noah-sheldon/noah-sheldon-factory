# New factory template

Copy this directory to `factories/<name>/`, replace the manifest values, and add:

- A domain constitution and capability-specific skills.
- Declarative workflows with typed inputs, outputs, gates, and permission boundaries.
- Playbooks for user-facing outcomes, plus templates for recurring artifacts.
- Quality gates and evaluation scenarios appropriate to the domain.
- A registration fixture showing that the generic registry can discover it without kernel changes.

The sibling directories provide a starter layout for the factory constitution, workflows, skills, playbooks, gates, artifact templates, and evaluations. Remove or rename files that do not apply, but keep the manifest paths and capabilities consistent.

Keep shared execution rules in `core/` and domain methods here. Do not add a factory-name conditional to the kernel.
