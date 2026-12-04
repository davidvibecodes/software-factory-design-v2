# Software factory: design

The locked design for a project-agnostic, continuous software factory for three founders. Each founder's laptop drains a GitHub issue queue through Claude Code and Matt Pocock's skills, one issue at a time.

**Status:** design, not yet locked. The design is locked when the artifacts below are checked and merged with the `design-lock` tag, and the [wayfinder map](https://github.com/davidvibecodes/software-factory-design-v2/issues/1) closes.

## What is here

- `GLOSSARY.md`: the factory's terms.
- `docs/adr/`: short records of decisions that are hard to reverse, surprising and a real trade-off.
- `docs/factory-spec.md`: the one spec, kept up to date with the decisions. It arrives with the design-lock pull request.
- `docs/agents/`: how the skills find this repo's issues, labels and domain docs.
- `CLAUDE.md`: the agent setup for this repo, and which copy of the glossary and ADRs is authoritative.

## Where the decisions were made

Each decision was made on a ticket on the wayfinder map, and the closed tickets keep the reasoning. The glossary, ADRs and spec state the current decision, so start there.

## What this repo is not

It is not the factory. The implementation goes in `davidvibecodes/software-factory-v2`, which stays empty until this design is locked. Founders write issues by hand, and an open issue labelled `ready-for-agent` enters the factory.
