# Factory OS contributor instructions

## Instruction hierarchy

Apply instructions in this order: global constitution, factory constitution, project context, workflow/playbook, selected skills, then task intent. A lower layer may add detail within its scope but may not override higher-level safety or permission policies. Resolve conflicts by following the higher layer and recording material ambiguity.

## Working in this repository

- Preserve the boundary between universal execution discipline and domain expertise.
- Treat YAML manifests and schemas as public contracts. Keep paths relative to the manifest's directory unless the schema says otherwise.
- Prefer small, composable workflows with explicit typed inputs, outputs, gates, and human decision points.
- Do not claim an evaluation passed unless its evidence is recorded. Do not turn target metrics into asserted performance.
- Keep project-specific names and constraints out of reusable factory guidance.
- Record durable human corrections and the source execution in `learning/observations/` or `learning/corrections/`; proposals go in `learning/improvement-proposals/` until accepted.
- Never commit credentials, private data, or unredacted sensitive artifacts.

## Validation

When asked to validate, check changed YAML/JSON against their schemas and verify all manifest/workflow path references resolve. Record the exact commands and results. Instruction-only changes should include or update an evaluation scenario that exercises the intended behavior.
