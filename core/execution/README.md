# Execution adapters

An adapter maps the shared workflow lifecycle onto a runtime. It must preserve instruction precedence, report supported permissions and capabilities, pass typed artifact references, expose checkpoints and failures, and never claim enforcement for a capability the runtime does not provide. Runtime-specific prompt syntax belongs inside the adapter.
