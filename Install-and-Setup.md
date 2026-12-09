# Install and Setup

GameRight is nine distributions on one unified version line,
all live on [PyPI](https://pypi.org/project/gameright/). Take
all of it, or only the toolsets you need — every toolset stands
on `gameright-core`, and the CLI surface you get is exactly the
toolsets you installed.

## Everything

```bash
pip install gameright
```

The metapackage pins the other eight at the exact version, so
the umbrella install is one tested combination.

## Pick and choose

```bash
pip install gameright-core      # the CLI and core's own commands
pip install gameright-look      # …plus whichever toolsets you need
```

Installing only `gameright-core` gives a working `gameright`
CLI (alias `gr`) carrying core's own commands; each installed
toolset adds its groups.

## Generic only — the portable path

The six generic toolsets are the engine-free harness, for a
project on any engine (or none):

```bash
pip install gameright-look gameright-prove gameright-doc \
            gameright-media gameright-img
```

`gameright-core` comes with any of them. Machine expectations
on this path: **Python 3.11+** (CI-tested on 3.12) and **git**;
**ffmpeg/ffprobe** if you install `gameright-media`. Nothing
on this path needs a Godot binary or an engine install.

## Setup: the deps gate

The tools shell out to external programs (ffmpeg, Godot,
Tesseract, and friends). Each toolset declares its own deps in
a manifest bundled in its package, and the gate aggregates
only the toolsets you actually installed. Setup is finished
when the gate says so:

```bash
gameright prove deps
```

It prints one line per declared dep — found, or MISSING with
how to get it. On a generic-only install the gate's universe is
just the generic toolsets' deps (verified: `checked=7`, with no
Godot anywhere in it); a full install checks all of them
(`checked=12`).

## Full detail in the repo

- Install shapes, pick-and-choose, from-a-checkout:
  https://github.com/ViraXVespa/GameRight/blob/main/docs/install.md
- The non-Godot path and its known seams:
  https://github.com/ViraXVespa/GameRight/blob/main/docs/non-godot.md
- Setup in full:
  https://github.com/ViraXVespa/GameRight/blob/main/docs/setup.md
- Adopting GameRight in an existing project:
  https://github.com/ViraXVespa/GameRight/blob/main/docs/adopting.md
