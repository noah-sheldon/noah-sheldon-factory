# State and checkpoints

A checkpoint records workflow and stage identifiers, status, start/update timestamps, input and output artifact references, loaded instruction references, gate results, decisions, permission/budget usage, and any resume notes. A resumed stage must verify its inputs and permission scope before continuing. Phase 1 stores checkpoints as reviewable files alongside task artifacts.
