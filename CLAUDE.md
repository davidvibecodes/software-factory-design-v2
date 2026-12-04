# Software factory design

This repo holds the locked design for a project-agnostic, continuous software factory for three founders. It has no code. The design is recorded in `GLOSSARY.md`, `docs/adr/` and `docs/factory-spec.md`, and was written from the tickets on the [wayfinder map](https://github.com/davidvibecodes/software-factory-design-v2/issues/1).

## Agent skills

### Issue tracker

Issues live as GitHub issues in `davidvibecodes/software-factory-design-v2`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default canonical labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Where the design is authoritative

- This repo is the authority for `GLOSSARY.md` and `docs/adr/`. Make a change here first.
- The implementation repo, `davidvibecodes/software-factory-v2`, holds copies of both. Copy a change across in the same session. A test there will fail while its copies differ from this repo's `main` (that test is built later, not in this repo).
- Refer to tickets by their name with a link, not by bare number.
