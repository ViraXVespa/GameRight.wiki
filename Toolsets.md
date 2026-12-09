# Toolsets

Nine distributions on one unified version line. Six are
generic (any project, any engine); two are Godot-specific; the
metapackage installs everything. The full generated reference
is the repo's command catalog:
https://github.com/ViraXVespa/GameRight/blob/main/generated/catalog.md

| Distribution | Kind | What it's for |
|---|---|---|
| `gameright-core` | generic | The foundation: the CLI itself, the federated registry, the contract kit, generation, the deps and changelog machinery |
| `gameright-look` | generic | Context packets and the find batch: look things up without dumping files |
| `gameright-prove` | generic | The static checks and the diff-driven prove umbrella (the Godot runtime gates live in `gameright-godot`) |
| `gameright-doc` | generic | The design-doc system: patch, task, tunable, code-map, roadmap, prune |
| `gameright-media` | generic | ffmpeg clip edits (with the compose layer) and placeholder SFX |
| `gameright-img` | generic | The image commands over the imglib library |
| `gameright-godot` | Godot | The Godot halves of look and prove, the runtime gates, the lint writers, and the godot-qa kit |
| `gameright-godot-shot` | Godot | Screenshots and image evidence through the shot protocol (a game must implement the protocol to use it) |
| `gameright` (metapackage) | — | Installs every toolset at the unified version; also carries the ship group |

Per-toolset docs live in the repo:
https://github.com/ViraXVespa/GameRight/tree/main/docs
