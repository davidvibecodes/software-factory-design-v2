# Models and effort are fixed in the factory repo and no founder setting overrides them

Implement, review and fix runs use `claude-sonnet-5-5` at medium effort, and conflict runs use `claude-haiku-5-5` at high effort. These exact model names are set in the factory repo, with no override by command-line flag, project settings or the founder's machine settings, and sub-agents are forced onto the run's model. The one exception is the founder's effort cap, which can only lower what a run uses, and preflight warns when one applies. Preflight warns, but does not stop, when a founder sets their own model or effort variables, which the factory ignores.

## Considered Options

- Opus 5.5 for review, fix and conflict, and high effort for implement, which the planning session recommended. The founders chose the settings above.
