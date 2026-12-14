# Software factory: design

The locked design for a project-agnostic, continuous software factory for three founders. Each founder's laptop runs a local monitor that drains a GitHub issue queue through Claude Code and Matt Pocock's skills, one issue at a time.

**Status:** locked at design-lock on 2026-12-04, then amended on 2026-12-14. The amendment is folded into the spec and the ADRs, and it is listed in the spec's amendment record. The amendment is merged with its own tag once its regression set passes.

## What is here

- `GLOSSARY.md`: the factory's terms.
- `docs/adr/`: short records of decisions that are hard to reverse, surprising and a real trade-off. Each ADR states the current decision, with amendments folded in.
- `docs/factory-spec.md`: the one spec, kept up to date with the decisions.
- `docs/agents/`: how the skills find this repo's issues, labels and domain docs.
- `CLAUDE.md`: the agent setup for this repo, and which copy of the glossary and ADRs is authoritative.

## Where the decisions were made

Each decision was made on a ticket on the wayfinder map, and the closed tickets keep the reasoning. The glossary, ADRs and spec state the current decision, so start there. The 2026-12-14 amendment was made from a review of the design and is recorded in the spec's amendment record.

## Repositories

The factory uses four repositories. This repo holds the design and no code. The progress repo, `davidvibecodes/software-factory-v2`, holds the factory's code and is built. The skills repo holds the vendored Matt Pocock skills, pinned to one upstream commit. The state repo is private and holds the presence markers and interruption counts. Founders are collaborators on each.

## What this repo is not

It is not the factory. The factory's code is in the progress repo. Founders write issues by hand, and an open issue labelled `ready-for-agent` enters the factory.
