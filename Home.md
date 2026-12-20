# GameRight

**A lightweight structure/harness for agentic project organization.**

GameRight is a portable agent coding harness for game
development, built to be token-efficient — a claim this
project tests in the open, negative results included.

GameRight's centre is one discipline, and its tools are that
discipline's printings. A session works from a maintained
index of what the project knows: the index is seeded from the
project's map — its routes and code map — before any work
begins, an address the map does not carry refusing the seed
with each miss named; it changes only through the tool, and
every change is kept in a delta log, so a refresh re-seeds the
index and replays the log to rebuild the maintained state;
and the context packet a session is handed is built from the
index alone — bodies are bought per entry, at the moment they
are needed, and the packet is small because the index is
stingy, not because a budget trims it. The design-doc system
— routes, code map, roadmap, tunables, kept in the project
itself — is that discipline's largest surface, and the
toolsets below are its printings.

Around that centre the tools share the discipline's visible
half: bounded commands returning summaries instead of dumps,
each run ending in one RESULT line; refusals that name their
reason rather than improvise a fallback; and bypasses
recorded as labelled confessions — a baseline raise carrying
its reason and issue, a failed check its failure classes —
never a quiet pass. Their jobs are the ones an agent doing
much of a game's work needs: lookup, proof and evidence,
and design documentation.

Every command is defined once, in its toolset; the CLI parser,
the MCP tool list, and the command catalog are all generated
from those definitions. Toolsets install one at a time or all
together, from PyPI.

## The signaling module

**Textbook parts, an assembly we couldn't find.** Every piece of
GameRight's signaling module is a known pattern — an append-only
journal, event sourcing, webhooks with a polling reconciler,
actuators that notify instead of acting. The claim is only the
assembly: a journal of movement alone, with no state store of its
own — every display live-resolves from the source, and the source
wins — a standing census of waits that got lost, and actuators
promoted one by one, each on its own evidence, all of it in a
module you can leave out entirely. It has since kept every event
through six machine replacements (restoring itself inside two
minutes each time), a GitHub rate limit, and a tunnel that died
every five minutes — and it caught two of its own defects through
its own signals, both fixed the same night.

## Who it's for

- People developing video games with AI agents, who want the
  project's knowledge, checks, and evidence in the project —
  not in old chat sessions.
- Any project, on any engine: six of the toolsets are generic
  and engine-free. The Godot toolsets are first-class but
  optional. (Portability is proved, not just structural: a
  worked non-WDB project — attrs, adopted end-to-end from the
  published packages and docs alone — is on record in the
  repo's docs/non-godot.md.)

## Install

```bash
pip install gameright          # everything, incl. the Godot toolsets
pip install gameright-look gameright-prove gameright-doc \
            gameright-media gameright-img
                               # generic toolsets only — the portable path
```

Requires Python 3.11+ (CI-tested on 3.12). The Godot toolsets
target Godot 4. Full details: [[Install and Setup]].

## Where to start

- [[Install and Setup]] — install shapes, the deps gate, the
  non-Godot path.
- [[Concepts]] — the registry and define-once generation, the
  design-doc system, and the proof/evidence model.
- [[Toolsets]] — the nine distributions and what each is for.
- The repo's docs: https://github.com/ViraXVespa/GameRight/tree/main/docs
  and the generated command catalog:
  https://github.com/ViraXVespa/GameRight/blob/main/generated/catalog.md

## The family

GameRight is one of three projects developed in tandem, all of
them being built with AI agents, in the open:
[WhatDwellsBelow](https://github.com/ViraXVespa/WhatDwellsBelow),
the game GameRight grew out of and its worked example, and
[DepthDriver](https://github.com/ViraXVespa/DepthDriver), the
local content pipeline the game's art and data are made with.
