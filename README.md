# Agent skills

Choose a skill based on the question you want to answer.

| Skill | When to use it |
| --- | --- |
| [designing-agent-context](skills/designing-agent-context/SKILL.md) | Decide which instructions an agent needs, where to put them, and whether they still match current guidance. |
| [fusion](docs/fusion/README.md) | Get independent opinions from several models on a design, a plan, or an open research question. |

## Install and update

Use the [skills CLI](https://github.com/vercel-labs/skills) to install either skill
in your project. Add `-g` to install it for your user account instead.

```bash
npx skills add yamatakeru/skills --skill designing-agent-context
npx skills add yamatakeru/skills --skill fusion
```

Installed copies do not follow the repository automatically. To update a
skill, run `npx skills update` with its name, for example:

```bash
npx skills update designing-agent-context
npx skills update fusion
```

## Designing agent context

Use `designing-agent-context` when writing or reviewing `AGENTS.md`, a
`SKILL.md`, or instructions for a specific task. For example:

> We require a review before merging. Is it enough to put that rule in
> the review skill, or does the agent responsible for merging need it earlier?

For design decisions, the skill asks the agent to compare current official
guides, distinguish shared recommendations from product-specific behavior,
and explain how the evidence affects the proposal. It skips that research for
wording-only edits.

The [skill](skills/designing-agent-context/SKILL.md) is written in Japanese
and needs no local runtime. The agent needs web access to verify current
guidance. If it cannot retrieve a source, it should identify what remains
unverified. See [why the skill checks current guidance](docs/designing-agent-context/adr/0001-check-current-guidance.md).

## Fusion

Use `fusion` when a second opinion could change your decision. For example:

> Use Fusion to assess the risks of this migration and compare the alternatives.

Several models answer independently. A judge compares their answers, and
your agent writes the final response. A run can take several minutes and
consume model quota.

Fusion requires [Bun](https://bun.sh/docs/installation) and a supported
worker harness. See the [Fusion guide](docs/fusion/README.md) for
requirements, optional configuration, model selection, and limitations.

## Repository layout

- [skills/](skills/) contains the independently installable skills. Each
  `SKILL.md` is written for the agent using that skill.
- [docs/](docs/) contains guides and design decisions for readers of this
  repository. [Repository ADRs](docs/adr/) cover decisions shared by the skills.
- [AGENTS.md](AGENTS.md) explains how to work on this repository.

[MIT license](LICENSE)
