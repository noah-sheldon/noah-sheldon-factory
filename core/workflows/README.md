# Workflow contract

Workflows are declarative stage graphs expressed as ordered stages for Phase 1. Each stage names a factory and a workflow it owns, explicitly maps artifact inputs and outputs, and names gates that must pass before transition. A composition orchestrates factory workflows but does not implement their domain methods.

See `shared/schemas/workflow.schema.json` and the examples in `factories/*/workflows/` and `compositions/`.
