# Concepts

Short summaries, with the full treatment in the repo docs —
this page orients, it doesn't replace them.

## Define once, generate the surfaces

Every GameRight command is defined once, in its owning
toolset. The CLI parser, the MCP tool list, and the command
catalog are all *generated* from those definitions, and CI
fails if a generated surface goes stale. Toolsets plug into
gameright-core's federated registry through the
`gameright.commands` entry point — a third-party toolset plugs
in the same way the built-in ones do; core never imports a
toolset.

The MCP surface is served, not just generated:
`gameright doc mcp` runs an MCP server over stdio — every
command as a tool, dispatched through the same handlers as the
CLI — read-only by default, with `--write` allowing the write
commands.

Detail: https://github.com/ViraXVespa/GameRight/blob/main/docs/core.md

## The design-doc system

The headline: a project's own knowledge, kept in the project.
The `doc` toolset maintains the surfaces a project is organized
around — routes (which documents and jobs exist and where),
the code map (design areas mapped to live code), tunables (the
project's numbers layer), task files with a full lifecycle, and
the roadmap (`design/roadmap.yaml` as the single source of
truth, rendered out to the README progress block and
ROADMAP.md). An agent arriving fresh can boot, find, and prove
from these documents instead of assembling context from
hundreds of KB of routing docs.

Detail: https://github.com/ViraXVespa/GameRight/blob/main/docs/doc.md

## Proof and evidence, not output floods

Commands are built for agent callers as much as for people:
stdout stays short by default, every command ends with a single
machine-readable `RESULT` line that maps to its exit code, and
detail goes to run logs under `_logs/` that a summary command
reads back in brief. A missing or unknown target degrades to a
plain-words result — never a stack trace — and a missing
external program fails in plain words naming what to install.
The `prove` toolset is the checking half: static checks, gates,
and a diff-driven umbrella that picks the checks a change set
needs and returns one verdict.

Detail: https://github.com/ViraXVespa/GameRight/blob/main/docs/prove.md
