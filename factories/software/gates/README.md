# Software quality gates

Gate outcomes are pass, fail, or inconclusive and require recorded evidence. A workflow may declare a gate optional only with a reason and a human-visible risk note.

| Gate | Pass condition |
| --- | --- |
| `requirements-complete` | Scope, acceptance criteria, dependencies, and unresolved decisions are explicit. |
| `implementation-correctness` | The diff addresses the requirement and preserves relevant existing behavior. |
| `test-evidence` | Appropriate checks cover changed behavior; commands and results are recorded. |
| `security-review` | Relevant trust boundaries, input handling, secrets, and permissions were reviewed. |
| `delivery-review` | Diff, acceptance mapping, documentation, and delivery summary are reviewable; remaining risks are stated. |
