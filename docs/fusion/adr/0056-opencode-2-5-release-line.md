# ADR 0056: Admit the OpenCode 2.5 Release Line

## Status

Accepted. Partially supersedes ADR 0054's supported boundary ("stable 2.0.x
from 2.0.22, or any stable 2.1.x, 2.2.x, 2.3.x or 2.4.x") and its 2.4.0
type-only pin. ADR 0050's reasoning for admitting a whole minor line, ADR
0054's accepted macOS case-insensitive read-root residual, and every ADR
0046/0048 decision remain unchanged.
[ADR 0057](0057-opencode-upgrade-policy.md) supersedes the fixed upper bound,
type-only pin and requirement for a new decision per minor.

## Context

The installed OpenCode was upgraded to v2.5.1. Fusion's gate admitted minor
lines only up to `LATEST_SUPPORTED_OPENCODE_MINOR = 4`, so every OpenCode
worker failed with `Unsupported OpenCode version 2.5.1` before session
creation, and the free contract check skipped itself as unsupported. As with
ADR 0053 and 0054, dry-run did not reveal this.

## Evidence (2026-12-10)

- The no-model contract check
  (`skills/fusion/test/opencode-containment.integration.test.ts`), run against
  the real `opencode v2.5.1` binary with only the gate relaxed, passed:
  authentication, `/api/info` identity, native effective rules, parked prompt
  admission, interrupt and owned process shutdown.
- Upstream moved rule evaluation out of `packages/core/src/permission.ts` into
  `packages/core/src/permission/policy.ts` in v2.4.2, after ADR 0054's
  measured v2.4.0. Both files are byte-identical between tags `v2.4.6` and
  `v2.5.1`, so the 2.5 line adds no permission change over the last 2.4
  patch. Re-reading the v2.5.1 sources against ADR 0048's assumptions:
  - A plain ruleset still evaluates last-match
    (`rules.findLast(...)` in `matchLast`). `evaluateInput` builds the base
    policy from the agent's rules followed by the session's rules, and
    returns `deny` immediately when that base denies.
  - New `fallback` layers (saved "Allow always" approvals) and the unattended
    override only settle an `ask`. Fusion's rules begin with a
    `* * deny` catch-all, so the base never evaluates to `ask` and these
    layers are not reached.
  - `matchesAction` stops a blanket allow from granting `explicitActions`
    (currently `artifact_publish`). It can only narrow Fusion's allows,
    which name exact actions.
  - Local path case folding is still decided by platform
    (`darwin` or `win32`), not by detecting the volume, so ADR 0054's
    case-sensitive-volume residual is unchanged. Other actions fold case only
    on Windows.
- `bun run typecheck:fusion` passes with `@opencode/client` pinned at 2.5.1.
  The client type diff from 2.4.0 adds events (`env_secret.updated`,
  `experimental.push.updated`, `experimental.space.*`,
  `session.tool.durable`) that the collector ignores, and no change breaks
  the endpoints or types Fusion reads.
- The runbook's default-panel live smoke on 2.5.1
  (`--parent-model claude-opus-5-5`) returned run status ok, compliance tier
  full and no warnings. Both OpenCode workers (`openai/gpt-6.2-sol`,
  `opencode-go/qwen3.8-flash`) succeeded on harness version 2.5.1 with
  `verified-effective` enforcement and successful aborts. Only the
  already-tolerated appended denies (`browser:*`, `skill:browser`, ADR 0048)
  followed Fusion's rules. The Claude Code worker and judge
  (`claude-opus-5-5`) succeeded, and the recorded run held the 9 expected
  artifacts with `run-status` complete.

## Decision

The supported OpenCode boundary is stable **2.0.x from 2.0.22, or any stable
2.1.x, 2.2.x, 2.3.x, 2.4.x or 2.5.x**. The measured target is **2.5.1**. The
type-only `@opencode/client` pin moves to 2.5.1. Prereleases, 2.6+ and other
release lines still fail explicitly before session creation. A further minor
line needs the same check and a new decision; it is not admitted
automatically.

## Considered Options

- **Keep 2.0 to 2.4 only**: stops every OpenCode worker on the installed
  binary; downgrading OpenCode is outside Fusion's scope.
- **Admit 2.5.x alongside the existing lines** (chosen), for the reasons ADR
  0050 gives for admitting whole minor lines.
- **Admit only up to the measured 2.5.1 patch**: rejected for the reason ADR
  0050 gives. It needs a code change after every patch, and adds no check
  beyond the runtime verification of effective rules before each prompt
  (ADR 0048).

## Consequences

The ADR 0053 procedure is unchanged, with one correction: rule evaluation now
lives in upstream `permission/policy.ts`, so after an OpenCode upgrade re-read
both `permission.ts` (`evaluateInput`) and `permission/policy.ts`
(`evaluate`, `matchLast`, `ignoresCase`) when either changes. The boundary
remains defined once, in the constants behind `SUPPORTED_OPENCODE_VERSIONS`.
