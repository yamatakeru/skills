# ADR 0001: Keep each skill independent of the repository

## Status

Accepted.

## Context

Fusion ships a Bun CLI, supporting files and an agent guide.
[Designing agent context](../../skills/designing-agent-context/SKILL.md)
is an instruction-only skill. Treating Fusion's layout and development
requirements as repository defaults would make a text-only skill appear to
require Bun and a panel of models.

## Decision

Each directory under `skills/` is a separate installation unit. An agent
using a skill must not need the rest of this checkout. Keep the instructions
and resources it needs inside that directory.

The [root README](../../README.md) helps people choose, install and update
skills. Put longer user guides and skill-specific design decisions under
`docs/<skill-name>/`. Reserve `docs/adr/` for decisions that span skills.
Keep shared contributor instructions in [AGENTS.md](../../AGENTS.md) and
identify which requirements apply to just one skill.

## Consequences

The [Fusion guide](../fusion/README.md) moves out of the installed skill.
This preserves the distinction between human and agent documentation in
[Fusion ADR 0055](../fusion/adr/0055-skill-docs-carry-only-caller-visible-content.md).
Its links to design documents now resolve in the same checkout. An installed
copy no longer includes the human guide.

The two skills have separate design histories:
[Fusion](../fusion/adr/) and [designing-agent-context](../designing-agent-context/adr/).
Their ADR numbers are local to each directory.
