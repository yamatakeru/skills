# Fusion Runbook

Operational procedures for maintainers. This document is deliberately
non-normative and machine-specific: it names concrete harnesses, model
ids, and paid invocations, which the portable spec (`docs/fusion/spec.md`)
must not. The spec's acceptance criteria define WHAT is verified; this
runbook records HOW to re-execute the verification.

## Library validation (free)

```bash
env -u FUSION_LIVE_TESTS bun test
bun run typecheck:fusion
# Only after portable contract types change:
bun run schema:fusion
```

## OpenCode v2 reference environment

Target: `opencode v2.6.1`. The supported boundary is defined only by
`SUPPORTED_OPENCODE_VERSIONS` and its constants in
`skills/fusion/lib/opencode-sdk-adapter.ts` (ADR 0055); `SKILL.md`'s
`compatibility` field is tested against it. See [OpenCode upgrades](#opencode-upgrades)
before changing the supported range.
The v1 adapter and OpenCode CLI transport are removed (ADR 0046). The pinned
`@opencode/client` dependency is type-only; the installed skill needs no npm
runtime packages. Use SDK transport for OpenCode workers and judge.

Free contract check (real owned server, `resume:false`, **no model calls**):

```bash
opencode --version
bun test skills/fusion/test/opencode-containment.integration.test.ts
```

It checks authentication, actual server identity, native effective permissions,
parked prompt admission, interrupt, and owned process shutdown. Missing or
unsupported OpenCode skips this real-binary test; adapter fixtures still test
explicit version rejection. The v2 model catalog may differ from v1: inspect
`opencode models` rather than assuming a formerly listed id remains present.
For example, the 2.0.12 catalog listed `opencode-go/deepseek-v4.1-flash`, not the
previous candidate alias `opencode-go/deepseek-flash`. This migration does not
change the model candidate policy.

OpenCode web search uses owner-approved run-scoped Exa selection. No user-global
provider choice is written, and a failed provider is not silently replaced.
Without explicit selection, v2.0.12's first-use form can wait one minute then
return `Web search cancelled` even though permissions allow the tool.

## OpenCode upgrades

Follow [ADR 0057](adr/0057-opencode-upgrade-policy.md). After **every upgrade**,
including patches, run the free contract check above and compare upstream
`packages/core/src/permission.ts` and `packages/core/src/permission/policy.ts`
with the last checked release. If either changed, re-read both. Verify that
`matchLast` still selects the last matching rule, `evaluateInput` honors base
denies before saved approvals and hooks, and path matching (`ignoresCase`)
does not widen access. The contract test alone cannot establish rule order.

For a **new stable v2 minor**:

1. Check the next minor in sequence. Raising the upper bound admits every
   intermediate line. Review the client type diff for API and event changes
   affecting Fusion and pin `@opencode/client` to the tested patch in
   `package.json` and `bun.lock`.
2. In the candidate change, raise `LATEST_SUPPORTED_OPENCODE_MINOR`, sync
   `SKILL.md`'s `compatibility` field and update the reference target above.
   Cover the new line, the next unsupported minor and prereleases in the
   adapter and server startup fixtures.
3. Run the free contract check **with the candidate gate** on the target
   binary. Require a pass, not a skip. Dry-run never starts the server.
   Run [library validation](#library-validation-free) and review any failures
   before admitting the line. Run the paid default-panel smoke below only
   with authorization.
4. In the PR, name the versions and upstream sources compared, summarize
   permission and client changes, and report contract, test, type-check and
   smoke results. Distinguish real-binary checks from fixtures and state
   what was not run and why. Include decisive evidence, not just local
   artifact paths. If compatibility is uncertain, keep the gate closed.
   A routine admission needs no ADR; a design change or newly accepted risk
   does.

## Live smoke: default panel (paid)

```bash
# Default panel from a Claude Code parent, with recording.
# By default the parent agent passes its own model; explicit substitutes are allowed.
bun skills/fusion/bin/fusion-run.ts --parent-model fable --record \
  --worker-timeout-ms 240000 \
  "Return exactly the string: fusion-smoke-ok. Do not add any other text."
```

Expect: Run status ok; workers claude-code x1 + opencode x2 all ok;
Judge ok with a validated "## Judge Analysis" section and zero warnings;
`result.json` carries `strategy` plus the structured analysis, no
`fallbackReason`; 9 artifacts under `.fusion-runs/<panelRunId>/`
(request, manifest, events, worker-requests, worker-results, synthesis,
compliance, result, and `run-status` resolved to `complete`).

## Live smoke: OpenCode parent (paid)

```bash
opencode run --model openai/gpt-5.5 'Use your bash tool to run this exact \
shell command from the current directory, wait for it to finish, then reply \
with only its "- Run status:" line and every "- Status:" line from stdout: \
bun skills/fusion/bin/fusion-run.ts --models sonnet,opencode-go/deepseek-v4.1-flash \
--worker-timeout-ms 240000 "Return exactly the string: fusion-smoke-ok. Do not add any other text."'
```

Expect: Run status ok; both workers ok.

## Trigger check: skill description (paid)

Run after changing the `description` in `skills/fusion/SKILL.md`. Each case
runs one isolated Claude Code turn (`--setting-sources project`, so user-level
skills are excluded and built-in skills such as `code-review` stay as
competitors) and records whether the first action invokes `fusion`.

```bash
BASE_REV=main  # revision holding the previous description
git show "${BASE_REV}:skills/fusion/SKILL.md" > /tmp/fusion-skill-old.md
bun scripts/fusion-trigger-eval.ts --skill old=/tmp/fusion-skill-old.md \
  --skill new=skills/fusion/SKILL.md --model sonnet --repeat 2
```

Cases live in `scripts/fusion-trigger-cases.json`. Compare variants on the same
model; the score is only the first action, so a model that gathers context
with Bash before invoking the skill counts as not fired. It measures Claude
Code only, not other harnesses' skill listings.

## Live smoke: gated test suite (paid)

Fragile-surface monitors (ADR 0034/0045 fragility registers) run as
env-gated bun tests and never touch real user configs:

```bash
cd skills/fusion
FUSION_LIVE_TESTS=1 bun test test/live-instruction-environment-smoke.test.ts
FUSION_LIVE_TESTS=1 bun test test/live-watchdog-smoke.test.ts
```

Expect: all legs pass (instruction-environment: claude scratch-cwd
marker pair blocked/detected, opencode populated/blocked redirect pair).
To restrict paid calls to OpenCode's two instruction-environment legs:

```bash
FUSION_LIVE_TESTS=1 FUSION_LIVE_MODEL=opencode-go/deepseek-v4.1-flash \
  bun test skills/fusion/test/live-instruction-environment-smoke.test.ts \
  --test-name-pattern OpenCode
```

Run this last command from the repository root. `FUSION_LIVE_MODEL` overrides
the OpenCode model only. These tests use synthetic markers and scratch config
directories, not real instruction contents. Budget model calls explicitly;
normal validation must leave `FUSION_LIVE_TESTS` unset.

## Preflight without spending

```bash
bun skills/fusion/bin/fusion-run.ts --parent-model fable --dry-run \
  --models <entries> "<task>"
```

Exit 0 iff the composition resolves cleanly (ADR 0036). This does not check
runtime server identity or effective permissions. On v2 `opencode models` may
start a shared background service during dry-run; empty successful catalogs are
retried within a bounded window. Fusion's execution server is separate, and
Fusion does not terminate the shared catalog service.

## Useful commands

```bash
bun skills/fusion/bin/fusion-run.ts --help
opencode models
cursor-agent models
```

## Provisional candidate refresh (2026-09-05)

This is an ordered-candidate update under ADR 0015/0041, not a new selection
policy. The runtime table remains authoritative; inspect `--help` and
`--dry-run` rather than maintaining another copy of the fallback chains.

- Astra becomes the primary strong and OpenAI-flagship candidate. Sol remains
  a fallback, behind GLM-5.2 and DeepSeek V4 Pro in the strong pool so an Astra
  parent does not immediately select Sol when those alternatives are listed.
- Qwen3.8 Flash provisionally leads the efficient pool; previous candidates
  remain as fallbacks. This is a trial based on published pricing and privacy
  terms, not a measured quality or latency win over DeepSeek V4 Flash.
- GLM-5.2 stays: the [Go usage table](https://opencode.ai/docs/go/#usage-limits)
  currently lists identical token prices for GLM-5.2/5.3 but monthly usage
  equivalents of $60/$15 respectively. A newer name alone does not justify
  the quota trade-off.
- The [Go privacy table](https://opencode.ai/docs/go/#privacy), checked on this
  date, lists Qwen3.8 Flash as not used for training with zero-day retention.
  Go now has model-specific exceptions; ADR 0041's historical blanket-ZDR
  premise must not be used to admit additional models by provider prefix.
- Parent and judge defaults, explicit selection, and exact-ID deduplication
  are unchanged. Astra-fast can still coexist with Astra. No family-aware
  selection or runtime privacy gate is introduced by this refresh.

The design deliberation successfully invoked Astra, Fable 5.1, and DeepSeek
V4 Flash; it was not a candidate benchmark and did not invoke Qwen3.8 Flash.
Before treating the new order as validated, compare representative Fusion
outputs, success rates, elapsed time, and actual cost/quota against retained
candidates. Catalog presence and dry-run success alone do not establish these.

## DeepSeek candidate consolidation (2026-09-10)

Under ADR 0015/0041, consolidate the pools' V4 Pro/Flash candidates into
`opencode-go/deepseek-flash` (V4.1 Flash), keeping Astra/GLM/Qwen priorities.
[DeepSeek](https://api-docs.deepseek.com/news/news260910) redirects old Flash
IDs to V4.1 Flash and announces the same for Pro on September 14 at 04:00 UTC;
Go-side routing is unverified. This avoids retaining potentially equivalent
automatic candidates, without changing exact-ID deduplication or explicit IDs.
The [Go catalog/privacy table](https://opencode.ai/docs/go/) and local listing
confirm the new ID; Go lists no training use and ZDR through September 30, 2026
(monthly renewal). No live Fusion quality comparison was performed, so this
refresh does not establish superiority over Qwen or change selection policy.

## GPT-6 Sol/Luna candidate refresh (2026-09-23)

Under ADR 0015/0041, refresh the runtime alias table using the
[OpenAI announcement](https://openai.com/index/introducing-gpt-6-sol-and-luna/)
and model specifications for
[Sol](https://developers.openai.com/api/docs/models/gpt-6-sol) and
[Luna](https://developers.openai.com/api/docs/models/gpt-6-luna). Standard input /
output prices per million tokens are $2 / $10 for Sol and $0.10 / $0.50 for Luna.
These are provider-published capabilities and prices, not a Fusion benchmark.

- Replace GPT-5.6 Sol/Luna with GPT-6 Sol/Luna. Remove older OpenAI candidates
  from automatic pools and the compatibility flagship alias: the owner uses
  the current catalog and does not need previous-generation fallbacks.
- Retain the existing Astra/GLM/DeepSeek and Qwen priorities. The announcement
  does not establish a Fusion quality or latency win over the other families.
- Correct both pools' DeepSeek entry to `opencode-go/deepseek-v4.1-flash`:
  `opencode models` lists this ID, not the former `deepseek-flash` alias.
- The local catalog and explicit Sol/Luna dry-run resolve both new models.
  No live quality comparison was performed. Explicit older model IDs remain
  usable when the harness lists them.

## GPT-6.1 Sol candidate refresh (2026-09-30)

Under ADR 0015/0041, provisionally promote GPT-6.1 Sol to the primary strong
candidate. Retain GLM-5.2 and DeepSeek V4.1 Flash ahead of Astra as fallbacks;
keep Astra as the primary compatibility flagship candidate. Replace GPT-6 Sol
with GPT-6.1 Sol in that alias too, and leave the efficient/budget-smart pool
unchanged. Concrete older IDs remain available through explicit selection when
listed by the harness. No provider route or free model is added.

The [OpenAI announcement](https://openai.com/index/introducing-gpt-6-1-sol) reports
near-Astra coding and professional capabilities. The model specifications for
[GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol),
[GPT-6 Sol](https://developers.openai.com/api/docs/models/gpt-6-sol), and
[Astra](https://developers.openai.com/api/docs/models/gpt-6-astra) list Standard
input/output prices per million tokens of $2/$10 for both Sol versions versus
$10/$50 for Astra. GPT-6.1 Sol's cached input is $0.10 versus GPT-6 Sol's $0.20.
These are API token prices, not measured per-task costs or subscription quota
equivalents. The [system card](https://deploymentsafety.openai.com/gpt-6-1-sol)
reports research-debugging scores of 75.52% for GPT-6.1 Sol, 64.20% for GPT-6 Sol,
and 78.05% for Astra, while showing remaining capability and reliability gaps.

The catalog and default-pool dry-run resolve `openai/gpt-6.1-sol`, GLM-5.2,
and Qwen3.8 Flash with GPT-6.1 Sol as judge. An explicit Haiku panel with
`--parent-model openai/gpt-6-astra --judge-model openai/gpt-6.1-sol` resolves only
the explicit worker and the explicitly selected judge. Neither dry-run invokes
models. A Fable-parent dry-run also selects `openai/gpt-6.1-sol` for the strong
seat with no warnings, verifying the ID against the live catalog after a local
review questioned its availability. This refresh is based on provider-published
evidence, not a live Fusion quality/latency comparison.
With a GPT-6.1 Sol parent, exact-ID deduplication normally advances strong to
GLM; with an Astra parent it may select GPT-6.1 Sol, yielding two OpenAI-family
seats. Use explicit models when cross-family coverage matters. Candidate order
also changes refill and fallback preference order, not just the strong seat.
Parent-entry override semantics are separately recorded in ADR 0047. Reasoning
effort mapping, family-aware selection, and resolver/adapter changes are out of
scope.

## GPT-6.2 Astra/Sol candidate refresh (2026-11-18)

Under ADR 0015/0041, replace GPT-6.1 Sol with GPT-6.2 Sol as the primary
strong candidate and GPT-6 Astra with GPT-6.2 Astra everywhere it appears
(strong tail fallback, primary compatibility flagship). Candidate order,
the efficient/budget-smart pool, and parent/judge defaults are unchanged.
Older IDs remain usable through explicit selection while the harness lists
them. No provider route or free model is added.

The [OpenAI announcement](https://openai.com/index/introducing-gpt-6-2-astra-sol/)
reports both models completing demanding tasks with fewer output tokens. The
model specifications for
[GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol) and
[GPT-6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra)
list Standard input/output prices per million tokens of $2/$10 (unchanged from
GPT-6.1 Sol) and $8/$40 (down from GPT-6 Astra's $10/$50). These are API token
prices, not measured per-task costs or subscription quota equivalents.

Astra is replaced outright: it is cheaper than its predecessor and sits in
fallback and compatibility positions. The Sol promotion is provisional and
carries a specific risk for panel seats. Early third-party evidence reports
reduced exploration: [Plotly's data analytics exam](https://plotly.com/blog/gpt-6-2-sol-plotly-data-analytics-bench/)
scored GPT-6.2 Sol 40/43 against GPT-6.1 Sol's 43/43, with all misses on
hidden-pattern questions. On those questions it ran about 9 database queries
per question, against about 16 for GPT-6.1 Sol and a board median of 25. Launch-day
practitioner reports also describe stopping early and weaker instruction
following. Both models also ship with tighter cybersecurity safeguards, so
security-review panels may see more refusals. Revert the strong primary to
GPT-6.1 Sol if a live comparison shows shallower investigation in Fusion
worker outputs.

The local catalog lists `openai/gpt-6.2-sol` and `openai/gpt-6.2-astra`, and a
Claude-parent dry-run resolves GPT-6.2 Sol for the strong seat with no
warnings. A small live comparison was authorized: two tasks, each run as an
explicit `openai/gpt-6.1-sol,openai/gpt-6.2-sol` panel with deterministic
synthesis. One task was an investigation with a known answer key and the
other was an open-ended critique. The first attempt
failed for both models before any model output with OpenCode's
`Integration.Authorization: Request failed: 400` on the OpenAI provider, a
credential problem that also appeared outside Fusion. After the owner
re-authenticated, the rerun completed `ok` for all four sessions:

| Task | Model | Input / output tokens | Duration | Result |
|---|---|---|---|---|
| Duplicate-seat investigation (answer key) | GPT-6.1 Sol | 33.6K / 3.6K | 124 s | All key paths found |
| | GPT-6.2 Sol | 64.5K / 4.5K | 211 s | All key paths found |
| Default-policy critique | GPT-6.1 Sol | 44.6K / 2.5K | 105 s | Five ranked weaknesses |
| | GPT-6.2 Sol | 45.9K / 2.5K | 135 s | Five ranked weaknesses |

The answer key covered parent-repeat, explicit duplicates, suffix and
cross-namespace variants, and Claude fallback convergence. Both models found
every item. Sampled `file:line` citations from both models were correct.
GPT-6.2 Sol read about twice as much input on the investigation task. On the
critique it added one correct finding the other model lacked: a failed
catalog probe throws before the degraded path. Neither model showed the
shallow exploration reported elsewhere. Workers ran on a subscription
credential, so the run reported no per-token cost. This is one run per task,
with workers able to read this runbook section, so treat it as a smoke check
that found no regression, not a benchmark. The provisional GPT-6.2 Sol
promotion stands. Both critiques independently flagged that an Astra parent
still gets a same-family Sol strong seat while GLM is available; this
existing exact-ID limitation is out of scope for this refresh.

## GPT-6.3 Astra promotion (2026-12-12)

Under ADR 0041, replace GPT-6.2 Astra with GPT-6.3 Astra as the primary
`openai-flagship` candidate and promote it to the head of `strong-generalist`.
The strong and refill order starts with Astra, GLM-5.2, GPT-6.2 Sol, then
DeepSeek V4.1 Flash. GLM precedes Sol to favor a different model family when
the parent is Astra and GLM is available. Deduplication still uses exact IDs.

The [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
reports unchanged Standard API prices ($8/$40 per million input/output tokens)
and triple the included usage of GPT-6.2 Astra on Plus, Pro and Business.
[Codex included usage](https://developers.openai.com/codex/pricing#included-usage)
estimates for Plus now overlap with Sol's. At medium effort, Artificial
Analysis Intelligence Index v5.0.2 reported [Astra](https://artificialanalysis.ai/models/gpt-6-3-astra)
at 57.2 points and $1.01 per task versus [Sol](https://artificialanalysis.ai/models/gpt-6-2-sol)
at 52.4 and $0.41. The promotion favors capability on subscription-backed
panels; the benchmark does not measure Fusion costs or quota consumption.

OpenCode v2.5.1 catalog dry-runs selected Astra for `openai-flagship` and
for strong with Fable and Sol parents. With an Astra parent, strong fell
through to Sol with a fallback warning: the local catalog lacked
`opencode-go/glm-5.2`. Tests cover both catalog cases.

One live `--models strong-generalist,openai/gpt-6.2-sol` panel with deterministic
synthesis asked both workers to predict the Astra-parent panel and warning
with and without GLM-5.2 from the resolver source. Both answered correctly
(Astra 8.5 s, Sol 8.2 s; run `ok`, no denied requests). This was a routing
smoke check, not a performance comparison. The recording redacted token
counts and reported zero cost, so actual task costs could not be established.

## OpenCode Go candidate refresh (2026-12-12)

Update GLM-5.2 to GLM-5.4 in the strong pool, and MiMo V2.5 to V2.6 Flash
and MiniMax M3 to M4 in the efficient pool. Keep candidate order and the
existing Qwen Flash, Qwen Plus and DeepSeek Flash tiers. The local catalog
and [Go model list](https://opencode.ai/inference/go/v1/models) list all
three replacements; Go reports no training and zero data retention for each.
This is a catalog refresh without live model calls.

## OpenCode v2 migration validation (2026-09-21–22)

The owner authorized at most ten live sessions. Exactly ten were used, all on
`opencode-go/deepseek-v4.1-flash`; no further paid run is implied by this record.
The decision and decisive observations are preserved in ADR 0046, independently
of temporary files and local `.fusion-runs/` artifacts.

| Sessions | Scratch-only test | Result |
|---|---|---|
| 1 | Workspace and declared-root read, undeclared-root rejection, allowed `ls`, synthetic project AGENTS marker | All observed; configured denial did not drop the worker |
| 2–3 | Populated config redirect positive control / empty adapter redirect negative control | Both passed |
| 4–5 | Recorded worker with glob/grep/read/webfetch/websearch, then no-tools judge | Worker and judge JSON succeeded; unselected websearch failed at consent timeout, correctly recorded as tool failure |
| 6 | Inject `read: ask` into the fresh scratch session immediately before prompt to exercise an unexpected ask | Reject with feedback, one attributed denial, model continued with `DENIAL_OBSERVED` |
| 7 | Same adapter after owner-approved run-scoped Exa selection | Websearch succeeded and cited IANA example-domains |
| 8–9 | Two independent workers, identical prompt/model, deterministic synthesis, `--record` | Both `ok`, distinct sessions, `full`, clean watchdog, successful interrupts, nine base artifacts and `run-status: complete` |
| 10 | Long-output prompt with 5-second worker budget | Expected `timeout`; active session before interrupt, `interrupted:true`, empty active set afterward, owned server unreachable after disposal |

Reproduce the parallel-recording leg from a **scratch Git repository** with
`.fusion-runs/` ignored and a `fact.txt` containing `The fixture number is 42.`.
Use an absolute skill path because the working directory is the fixture:

```bash
bun <skill-dir>/bin/fusion-run.ts \
  --models opencode-go/deepseek-v4.1-flash,opencode-go/deepseek-v4.1-flash \
  --synthesizer deterministic --record --json --worker-timeout-ms 30000 \
  'Read fact.txt with the read tool. Report the fixture number in the required sections, in fewer than 100 words. Do not use any other tools.'
```

For timeout instrumentation, wrap the adapter's authenticated fetch: immediately
before forwarding `/interrupt`, query `/api/session/active`; clone the interrupt
response and query active sessions again afterward. Use one fresh scratch worker,
a long-output/no-tools prompt, and `budget.timeoutMs: 5000`. Assert prompt
admission, actual activity before interrupt, inactivity after it, result
`timeout`, successful `abortOutcome`, then server unreachability after dispose.
This distinguishes remote stopping from merely disconnecting the client. For
the unexpected-ask leg, PATCH only the scratch session's `permissions` to
`[{action:"read",resource:"*",effect:"ask"}]` immediately before prompt; this
narrows access and deliberately exercises the normally unused approval path.
Never change a real user session or bypass the startup verifier in production.

Edit/write/subagent/unknown-action denials were checked through the actual native
permission evaluator without a model and through fixtures, not by attempting
destructive operations or spawning live subagents. Stream corruption and other
failure combinations have fixture coverage. This is a transport/safety smoke,
not a quality benchmark or a rerun of the full cross-harness milestone matrix.

## Notes

- `.fusion-runs/` must stay git-ignored; the file recorder refuses to
  write otherwise without an explicit override.
- Recorded run artifacts and probe job directories are machine-local
  evidence. The durable record of any decision they support is the ADR
  that cites them (the ADR 0042 principle).
