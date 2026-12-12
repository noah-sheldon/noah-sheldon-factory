# Factory registry

The registry discovers each `factories/*/factory.yaml`, validates the factory contract, then resolves declared capability and resource paths relative to the manifest. Factory names and domain logic must not be hardcoded into the kernel. Reject paths that escape the factory root and report missing references as manifest errors.

The schema is intentionally a contract, not a runtime implementation. Phase 1 consumers may inspect it manually; Phase 2 should enforce it mechanically.
