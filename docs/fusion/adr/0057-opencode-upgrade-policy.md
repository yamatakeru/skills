# ADR 0057: Track Stable OpenCode v2 Minors After Compatibility Review

## Status

Accepted. Supersedes the per-admission ADR requirement in
[ADR 0055](0055-skill-docs-carry-only-caller-visible-content.md) and the
fixed upper bound, client pin and requirement for a new decision per minor
in [ADR 0056](0056-opencode-2-5-release-line.md). Earlier admissions remain
historical records.

## Decision

Track new stable OpenCode v2 minor lines by default, one at a time. Admit a
whole minor line only after the [upgrade checks](../runbook.md#opencode-upgrades)
pass on a representative stable patch and review confirms that Fusion's
permission and transport assumptions still hold. Until then, keep the upper
bound unchanged. Prereleases and other majors remain unsupported.

The adapter defines the supported range. Pin the type-only client to the
tested release when admitting a minor. Record the evidence in the upgrade PR,
not a new ADR. Write an ADR only when changing a design decision or accepting
a new risk, as with the case-sensitive volume risk in
[ADR 0054](0054-opencode-2-4-release-line.md).

## Rationale

Repeated admissions usually apply the same decision. A separate ADR for each
one obscures the exceptions that matter. Keeping the review is essential:
Fusion checks effective rules before prompting, but that check cannot tell
whether OpenCode still evaluates the last matching rule
([ADR 0048](0048-opencode-appended-deny-tolerance.md)). Automatically admitting
future minors would bypass that review. Gating every patch would interrupt
users on routine updates without replacing the runtime check (ADR 0050).
