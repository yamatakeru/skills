# Fusion

Fusion is an agent skill that runs a blind panel: several models answer the
same task independently, a separate judge compares their answers
(consensus, contradictions, partial coverage, unique insights, blind spots),
and the calling agent writes the final answer. It is inspired by OpenRouter's
[Fusion](https://openrouter.ai/docs/guides/features/plugins/fusion) but does
not call the OpenRouter API.

This guide is for people installing or maintaining Fusion. The calling agent
uses [SKILL.md](../../skills/fusion/SKILL.md).

## When to use

Use it when independent second opinions are likely to change or sharpen a
conclusion: open research questions, architecture or design choices, critique
of a plan or spec, or a multi-model second-opinion review. Do not use it for
narrow lookups or routine single-pass code review; a run takes minutes and
calls several models.

Ask the agent explicitly, for example:

```text
fusionを使って、この設計変更のリスクと実装方針を独立に評価して。
```

## Requirements

- [Bun](https://bun.sh/docs/installation) on the machine where the calling
  agent runs. The CLI has no npm runtime dependencies.
- At least one worker harness: Claude Code, OpenCode, or Cursor
  (`cursor-agent`). Supported OpenCode versions are listed in the
  `compatibility` field of [SKILL.md](../../skills/fusion/SKILL.md).

The default panel uses OpenCode for its model aliases. If you only have
Claude Code or Cursor, specify the worker models with `--models` and the
judge with `--judge-model`. Cursor entries need the `cursor:` prefix. See
[model routing](../../skills/fusion/details/runtime.md#model-entries-and-routing).

## Install and update

Follow the [installation and update instructions](../../README.md#install-and-update)
for `fusion`. Update your installed copy after changes that affect the runtime,
such as support for a newer OpenCode release.

### Optional OpenCode configuration

OpenCode can use the skill without extra configuration if the skill is
discoverable and permissions allow it. To allow it without a prompt:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "skill": {
      "*": "ask",
      "fusion": "allow"
    }
  }
}
```

Restart OpenCode after changing its configuration.

## Models

`bun <skill-dir>/bin/fusion-run.ts --help`, where `<skill-dir>` is the
installed skill directory, prints every option, the alias table, and the
ordered fallback chain behind each alias. See
[runtime details](../../skills/fusion/details/runtime.md) for default panel
composition. To list available model IDs, run `opencode models` or
`cursor-agent models`.

## Layout

The [Fusion skill directory](../../skills/fusion/) contains:

```text
SKILL.md      Guide for the calling agent
details/      References SKILL.md links for specific situations
bin/          fusion-run.ts (panel CLI) and fusion-judge-replay.ts
lib/          TypeScript implementation; lib/protocol.ts is the public entry
schema/       JSON Schemas generated from lib/types.ts
test/         Bun tests
```

## Library use

[lib/protocol.ts](../../skills/fusion/lib/protocol.ts) exports the
harness-neutral implementation: request and
result types, panel composition, worker request construction, compliance
evaluation, recording, and `runPanel`, which orchestrates injected worker and
synthesis adapters. In `PanelSpec.workers`, each slot may carry a
`{ model, harness }` preference.

## Design documents

See the [portable spec](spec.md), [glossary](glossary.md),
[domain model](domain-model.md), [ADRs](adr/) and [runbook](runbook.md).

## Limits

Fusion coordinates independent blind-panel deliberation. It is not a
role-divided review workflow and not a multi-worker coding system. Its worker
containment is a harness allowlist, not a sandbox.
