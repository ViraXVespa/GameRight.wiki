# Credits

GameRight does not stand alone, and this page says so where
readers can find it. The repo's consolidated credits live in
[docs/credits.md](https://github.com/ViraXVespa/GameRight/blob/main/docs/credits.md)
— the benchmark subjects and the deep debts (Microverse, Atlas
ADE) stand there. What stands here is the prior art GameRight
was *measured against*: on 2026-12-17 the house ran two novelty
audits over GameRight's mechanisms, checking each one against
the closest existing work it could find, and then mined those
same projects for gaps in GameRight the comparison exposed.
Every project below was pulled from — studied, compared, or
deduced from — and gets its credit. Links are the sources the
audits themselves cited.

## The coordination art

- **Ruler** — [github.com/intellectronica/ruler](https://github.com/intellectronica/ruler)
  — one source of agent instructions, distributed to every
  agent's native files. GameRight's setup-as-rendering was
  measured against it.
- **rulesync** — [dyvertex.com/blog/one-source-of-truth-for-claude-codex-and-copilot](https://dyvertex.com/blog/one-source-of-truth-for-claude-codex-and-copilot)
  — write once, generate every per-tool file, with a drift gate.
- **creed** — [github.com/TechGodHQ/creed](https://github.com/TechGodHQ/creed)
  — a canonical instruction source emitting Claude, Codex,
  Cursor, Copilot, Gemini, and OpenCode layouts, with sync and
  check.
- **Cursor rules** — [cursor.com/docs/rules](https://cursor.com/docs/rules#project-rules)
  — read-when routing by description, file pattern, and manual
  mention; the standard GameRight's design-doc routing was
  checked against.
- **Agent Skills** — [agentskills.io](https://agentskills.io)
  — the open skill format and its progressive disclosure, which
  GameRight's bundled skills follow and its benchmarking
  measures.
- **SkillsBench** — [arxiv.org/abs/2602.12670](https://arxiv.org/abs/2602.12670)
  — the first published benchmark treating Skills as first-class
  artifacts. "Benchmark the skill file" is theirs; GameRight
  ceded it in the audit, and the gap analysis asked why no
  external corpus runs through GameRight's machinery (issue
  #1001).
- **Beads** — [github.com/gastownhall/beads](https://github.com/gastownhall/beads)
  — the agent issue tracker whose dependency graph is the
  closest neighbour to GameRight's checkable records on GitHub
  issues — and the opposite storage choice, taken knowingly.
- **Symphony** — [github.com/openai/symphony](https://github.com/openai/symphony)
  — an issue tracker as the control plane that dispatches
  agents; the acting counterpart to GameRight's notify-only
  signaling posture.
- **projen** — [github.com/projen/projen](https://github.com/projen/projen)
  — project synthesis with an anti-tamper check; GameRight's
  adoption and CI-generation machinery was measured against it.
- **Copier** — template projects whose recorded answers and
  three-way-merge updates keep generated projects current;
  GameRight answers the same need by re-rendering with declared
  deviations, and the comparison is what proved the two are
  different answers rather than a gap.

## The substrate art

- **mcp-plugin-gateway** — [glama.ai/mcp/servers/DominikOcsofszki/mcp-plugin-gateway](https://glama.ai/mcp/servers/DominikOcsofszki/mcp-plugin-gateway)
  — entry-point federation generating an aggregate MCP server
  and a CLI from the same schemas: the closest prior art to
  GameRight's define-once registry, and the project the gap
  analysis deduced GameRight's missing external-MCP aggregation
  from (issue #998).
- **FastMCP and fastmcp-extensions** — [pypi.org/project/fastmcp-extensions](https://pypi.org/project/fastmcp-extensions/0.19.0/)
  — one codebase, two front-ends (CLI and MCP) generated from
  it; the other half of the substrate's ≈known verdict.
- **RTK and context-mode** — [blog.whoait.com](https://blog.whoait.com/en/blog/claude-code-token-saving-tools/)
  — output filtering and spill-to-store for agent CLIs; the
  neighbours GameRight's verdict-preserving spill was
  distinguished from.

## The lookup art

- **Aider's repo map** — [agentpatterns.ai](https://www.agentpatterns.ai/context-engineering/repository-map-pattern/)
  — a tree-sitter symbol graph, ranked under a token budget,
  needing no declarations: the derived-from-code counterpart to
  GameRight's declared routes, and half the deduction behind
  the semantic-lookup gap (issue #1000).
- **Serena** — [unfamiliarcode.com/guides/serena-mcp](https://unfamiliarcode.com/guides/serena-mcp)
  — LSP-backed symbol operations over MCP; the other half of
  the same deduction.
- **Repomix, Gitingest, code2prompt** — [codetycoon.dev](https://codetycoon.dev/blog/repomix-vs-gitingest-vs-code2prompt)
  — whole-repo packing with token counts, the generic form of
  the context packet.

## The proof art

- **PHPStan and Psalm baselines** — [zeroexp.dev/library/phpstan-vs-psalm](https://zeroexp.dev/library/phpstan-vs-psalm)
  — the baseline-and-ratchet pattern GameRight's prove
  machinery descends from and re-derives at landing.
- **Test Impact Analysis** (Nx affected, Turborepo, Bazel,
  Jest `--changedSince`, Meta's Predictive Test Selection) —
  [playerzero.ai](https://playerzero.ai/resources/test-impact-analysis-run-only-what-changed)
  — affected-test selection, the known form of prove's reached
  set.

## The sweep art

- **trufflehog and gitleaks** — credential-pattern scanning,
  trufflehog's including GitHub issue and PR comments: the
  same surfaces GameRight's sweep covers with literal patterns,
  and the deduction behind the credential-shaped class
  question (issue #999).
- **BFG and git filter-repo** — [butlermindhub.com](https://butlermindhub.com/blogs/remove-secret-from-git-history)
  — text replacement across git history, the known form of the
  sweep's history mode.
- **woke, alex, and Vale** — [Microsoft's inclusive-linting recipes](https://microsoft.github.io/code-with-engineering-playbook/CI-CD/recipes/inclusive-linting/)
  — banned-term linting for files, with shipped rule sets; the
  sweep's prose half, in its older form.

## The game-production art

- **Godot-MCP** — [github.com/yanhuifair/Godot-MCP](https://github.com/yanhuifair/Godot-MCP)
  — hundreds of tools against a live Godot editor and running
  game; the scale GameRight's shot toolbelt was measured
  against.
- **gdtoolkit** — [github.com/Scony/godot-gdscript-toolkit](https://github.com/Scony/godot-gdscript-toolkit)
  — gdlint, gdformat, gdparse, gdradon. Its formatter and style
  linter are the half of the GDScript hygiene kit GameRight's
  godot_qa doesn't carry (issue #1005).
- **GUT and gdUnit4** — the established Godot test frameworks,
  with headless CI runners; the deduction behind the
  test-suite-runner gap (issue #1002).
- **Playwright screenshots and BackstopJS** — [argos-ci.com](https://argos-ci.com/blog/self-hosted-visual-regression-testing)
  — visual regression testing, the known form of the shot
  diffing checks.
- **ffmpeg's chromakey filters** — the image keying underneath
  the img toolset's own keyer.
- **sfxr, jsfxr, ZzFX** — [doctorallen.github.io](https://doctorallen.github.io/tycho/docs/study/sound.html)
  — placeholder sound-effect generation from parameters, a
  form older than most of the tools on this page.
- **itch's butler** — [hexagonnico.codeberg.page](https://hexagonnico.codeberg.page/blog/export-and-publish/)
  — the export-and-push route the ship toolset rides on.
- **Easy Ship** — [glama.ai/mcp/servers/Saladin2020/easyship](https://glama.ai/mcp/servers/Saladin2020/easyship)
  — doctor/plan/build/upload for Godot; its doctor is the
  counterpart GameRight's `ship check` was verified against.
- **Claude Code plugins** — skills, commands, agents, hooks,
  and MCP config bundled as one installable unit; the form the
  pack-members gap was deduced from (issue #1003).

*Studied 2026-12-17, in the open, the way GameRight asks to be
studied back.*
