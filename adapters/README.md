# Adapters

Adapters connect the portable Factory OS contracts to execution runtimes and external systems. Phase 1 documents expected behavior without implementing a runtime bridge.

- `runtimes/` maps workflow stages, context, checkpoints, and permissions to agent runtimes.
- `integrations/` defines contracts for external systems such as GitHub, Jira, and browsers.

An adapter must declare capability gaps. A manifest permission is policy intent; it becomes mechanically enforced only when the adapter and runtime can enforce it.
