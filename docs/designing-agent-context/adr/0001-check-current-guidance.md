# ADR 0001: Check current guidance when designing agent instructions

## Status

Accepted.

## Context

Products differ in what a model sees before it selects a skill. Even a
product's defaults can change. A fixed rule such as “put every selection
criterion in the description” can become unreliable while the skill itself
remains unchanged.

## Decision

[Designing agent context](../../../skills/designing-agent-context/SKILL.md)
teaches the agent how to check a design assumption instead of embedding a
snapshot of vendor recommendations. For substantive changes and design
reviews, it follows official indexes to the relevant source text and compares
providers. Shared recommendations inform general guidance. Differences in
product behavior constrain which designs work across the target environments.

## Trade-offs

Checking sources costs time and requires web access. Wording-only edits do
not justify that cost. When a source is unavailable, the agent can continue
but must distinguish assumptions from verified facts. Search summaries alone
do not establish what the current documentation says.
