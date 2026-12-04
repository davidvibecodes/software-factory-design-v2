# Software factory spec

Status: draft for the design lock. This spec is kept up to date: every later change of decision also edits it. The decisions with their reasons are in `docs/adr/`, and the terms are in `GLOSSARY.md`.

## Problem Statement

Three founders each build software with Claude, and each has their own Claude Pro account on their own laptop. Work for a project sits in its GitHub issues, but nothing takes an issue from "ready" to a merged pull request without a founder doing every step by hand. When three founders work on one project, they also need to avoid taking the same issue, merging stale work, or stepping on each other's merges. The founders want a factory that drains a project's queue of ready issues continuously, from their own laptops, without the factory needing a server of its own.

## Solution

Each founder starts a session on their laptop against any target repository. The session takes the oldest ready issue that nobody else holds, has the agent implement it with tests at the seams the issue names, has a separate review run check the result, merges the work automatically when the checks pass, and then moves on to the next issue until the queue is drained, the founder stops it, or the usage window is used up. Failed work goes back to a founder with a short reason. Interrupted work is kept and resumed on the same laptop. Founders write the issues by hand, and nothing outside the factory's loop is automated.

## User Stories

1. As a founder, I want to point the factory at any GitHub repository I have access to, so that one factory serves every project without changes to the factory.
2. As a founder, I want the factory to find its targets' paths and remotes at run time, so that no project path is hardcoded anywhere in the factory.
3. As a founder, I want to write an issue by hand and label it `ready-for-agent`, so that the factory starts on it without me doing anything else.
4. As a founder, I want the factory to take the oldest unclaimed ready issue first, so that the queue is worked in a predictable order.
5. As a founder, I want an issue that is blocked by an open issue to wait, so that work is done in the right order.
6. As a founder, I want an issue blocked by a native GitHub dependency or by a `Blocked by` line to be treated the same way, so that I can use either.
7. As a founder, I want an issue whose blocker was closed without being built to stay blocked, so that a dependent issue never runs on work that was not done.
8. As a founder, I want the factory to tell me when a blocker cannot be read, so that I can fix the reference.
9. As a founder, I want an issue with open sub-issues to be left alone, so that the factory works on leaf issues and does not run a whole parent at once.
10. As a founder, I want an issue without a seams section or an agent brief to go back to me with a comment saying what is missing, so that the agent never writes tests where I did not agree.
11. As a founder, I want my issue to name its test seams, so that writing the seams is the confirmation that testing there is wanted.
12. As a founder, I want the factory to accept issues and comments only from people with write or admin access to the target, so that outsiders' text never reaches an agent.
13. As a founder, I want a request from an outsider to need a new issue written by a founder, so that I decide what enters the queue.
14. As a founder, I want two founders' sessions never to claim the same issue, so that work is not duplicated.
15. As a founder, I want a claim to be decided by a lock rather than by assignee changes, so that simultaneous claims have exactly one winner.
16. As a founder, I want a claim that loses the race to skip to the next issue, so that my session keeps working.
17. As a founder, I want to see the founder who holds a claim, so that I know who is working on what.
18. As a founder, I want an issue that already has an open pull request from a collaborator closing it to be skipped, so that the factory does not duplicate someone's work.
19. As a founder, I want only one session per founder on one laptop for a target, so that a session does not compete with itself.
20. As a founder, I want the factory to implement an issue with the `implement` skill, which calls `tdd` and `code-review`, so that the work follows Matt Pocock's process.
21. As a founder, I want a separate review run to look at the branch after implementation, so that a second pass improves the work.
22. As a founder, I want review findings never to block a merge, so that the queue keeps moving when a reviewer is unsure.
23. As a founder, I want a failing check to get one fix attempt before the work goes to a human, so that small problems are fixed without me.
24. As a founder, I want the merge flow to bring in the default branch before merging, so that the merged result is tested against the latest code.
25. As a founder, I want the merge flow to resolve a conflict with one attempt, so that small conflicts do not stop the queue.
26. As a founder, I want the final check and all CI checks to pass before a merge, so that nothing red reaches the default branch.
27. As a founder, I want the merge to be a squash merge of the verified head, so that the default branch's history stays one commit per issue.
28. As a founder, I want at most one merge at a time for a target, so that merges do not race each other.
29. As a founder, I want a merge lock that another session can take over if its holder stops, so that a crashed session does not stop every merge.
30. As a founder, I want the default branch to be rechecked before the squash merge, and another pass to run if it moved, so that a merge never lands on stale work.
31. As a founder, I want at most three passes through the merge flow per issue, so that the factory stops rather than looping.
32. As a founder, I want the factory to skip a merge that a human approval rule blocks and leave the pull request open for me, so that required reviews are respected.
33. As a founder, I want a timed-out agent run to count as failed work with its commits kept as a draft pull request, so that I can see what was tried.
34. As a founder, I want failed work to go to `ready-for-human` with a short reason and how to retry, so that I know what to do next.
35. As a founder, I want an issue the agent finds unclear to go to `needs-info` with its questions, so that I can clarify before the factory tries again.
36. As a founder, I want nothing pushed when an issue goes to `needs-info`, so that unclear work does not clutter the repository.
37. As a founder, I want to retry a failed issue by closing its draft pull request and relabelling it `ready-for-agent`, so that retrying is a normal action.
38. As a founder, I want a usage limit to release my claim and keep my work, so that I lose nothing when my quota runs out.
39. As a founder, I want a usage limit not to count as a failure of the issue, so that the issue is not sent to a human because of my quota.
40. As a founder, I want the same laptop to resume an interrupted issue in the same working copy and Claude session, so that finished steps are not repeated.
41. As a founder, I want an interrupted issue to be taken first by the same laptop when nothing about it has changed, so that resuming is quick.
42. As a founder, I want the third interruption on one issue to send it to a human, so that a repeatedly failing issue does not loop forever.
43. As a founder, I want a session that died to be cleaned up by my next session on that laptop, so that stale claims do not block the queue.
44. As a founder, I want a manual release command that shows what holds a claim before it acts, so that I can free an issue held by a dead session without guessing.
45. As a founder, I want the factory never to expire a claim by time, so that a slow but live session is not taken over.
46. As a founder, I want a leftover agent process to be stopped after every run, so that nothing keeps working after its session has ended.
47. As a founder, I want the factory to stop when Claude's weekly usage window is at or above 85%, so that I keep a reserve for my own work.
48. As a founder, I want to see my usage windows at the start and end of a session, so that I know how much the session used.
49. As a founder, I want the factory to stop claiming when a target's default branch turns red mid-session, and to resume the saved work later, so that a broken default branch is not blamed on an issue.
50. As a founder, I want to start a session with a command, so that the factory runs from my terminal or from Claude Desktop.
51. As a founder, I want a stop command that finishes the current issue before the session ends, so that I can stop cleanly.
52. As a founder, I want Ctrl+C or closing the terminal to release the current issue and keep its work, so that stopping is never destructive.
53. As a founder, I want a watch mode that checks the queue every five minutes and exits when nothing can be claimed or is being worked on, so that the session does not sit idle forever.
54. As a founder, I want a status command that shows the queue, the claims, the merge lock and saved work, so that I can see the factory's state without starting it.
55. As a founder, I want each session to end with a report saying why it stopped and what happened to each issue, so that I know the outcome.
56. As a founder, I want the session report posted to a single standing issue in the target, so that the team can see what the factory did.
57. As a founder, I want the posted report to have secrets removed, so that no credential reaches GitHub.
58. As a founder, I want full run logs to stay on my laptop, so that the detailed output is private.
59. As a founder, I want logs and saved work to be readable only by my user account on the laptop, so that another user on the machine cannot read them.
60. As a founder, I want logs older than thirty days to be deleted at session start, so that the laptop does not fill up.
61. As a founder, I want to see one line per step while a session runs, so that I can follow its progress.
62. As a founder, I want factory comments on GitHub to name the factory and carry a marker, so that they are recognisable as the factory's and not mine.
63. As a founder, I want the agent's model and effort to be fixed by the factory, so that every founder's runs behave the same way.
64. As a founder, I want my own model and effort settings to be ignored by the factory, with a warning, so that a setting on my laptop cannot change the factory's runs.
65. As a founder, I want my effort cap in my own settings to lower the factory's runs, with a warning, so that I can still limit my own usage.
66. As a founder, I want the agent's sub-agents to use the same model as the run, so that one run does not mix models.
67. As a founder, I want onboarding of my laptop to be safe to run again, so that I can repeat it without damage.
68. As a founder, I want onboarding never to overwrite my own files, so that my existing setup is kept.
69. As a founder, I want onboarding to create missing labels in a target, so that the triage labels exist before the first session.
70. As a founder, I want onboarding to report missing agent docs with the steps to add them, so that the factory never commits to a target.
71. As a founder, I want preflight to check my laptop and a target before a session claims anything, so that a session never starts half-ready.
72. As a founder, I want preflight to stop the session when any check fails and print the fix for each check, so that I know what to repair.
73. As a founder, I want preflight to make no changes on GitHub, so that checking is always safe.
74. As a founder, I want preflight to warn, not stop, when a target requires human approval, so that I know my pull requests will wait for a person.
75. As a founder, I want the target's setup and check commands to run on the untouched default branch during preflight, so that a broken target is found before any issue is claimed.
76. As a founder, I want a target to name its setup and check commands in its own agent docs, so that the factory runs the commands the project uses.
77. As a founder, I want untracked files a target needs, such as a local test configuration, to be kept in my project folder and copied into each working copy, so that they never reach the target's git.
78. As a founder, I want the factory to refuse a target whose untracked files are not ignored by its git, so that secrets cannot be committed by accident.
79. As a founder, I want the factory's skills to be linked into my Claude setup for interactive use and unattended runs alike, so that a skill behaves the same way in both.
80. As a founder, I want the factory to refuse to start when another skill plugin or a personal skill is on, so that a different skill cannot change a run.
81. As a founder, I want the factory's own repository to be refused when it is behind GitHub or has local changes, so that a session runs the latest factory code.
82. As a founder, I want the factory never to change my checkout of a target, so that my own uncommitted work there is safe.
83. As a founder, I want the factory to hold the agent's own rules: the agent cannot change agent docs, the Claude folders or the factory's folder in a target, so that the agent cannot rewrite the setup the factory depends on.
84. As a founder, I want the factory to restore locked setup content after an agent run and name what it dropped, so that I can see when that happened.
85. As a founder, I want the factory to refuse to start when the founder's own Claude key is set, so that runs use my subscription and are not billed to an API key by mistake.
86. As a founder, I want the factory to use my signed-in `claude` login on my laptop, so that I do not need a separate token.

## Implementation Decisions

- **Platform.** The factory runs in WSL2 on each founder's everyday setup, and nowhere else. Tools are installed by hand in WSL. Minimum tool versions start from the tested laptop: Node 22.22.1, Claude Code 2.1.336, `gh` 2.46.0 and git 2.53.0. Sandcastle is pinned exactly at 0.18.0.
- **GitHub CLI versions.** Blocking and sub-issues use the REST path where `gh` is older than 2.94, so the minimum stays at 2.46.0.
- **Agent and sandbox.** The agent runs through Sandcastle's no-sandbox provider with permission checks skipped, the founder's own signed-in `claude`, the network open and the founder's connectors on. No container or OS sandbox is used. (See the ADR on the unsandboxed agent.)
- **GitHub writes.** Only the runner writes to GitHub, with the founder's own `gh` login. The agent has no GitHub token in its environment, and it is given issue text the runner has filtered into a file. This is an instruction in the prompt and is not enforced by isolation.
- **Trust.** The runner admits an issue only if its author has write or admin access on the target, and admits only comments from such users. The check is the repository's collaborator permission, and "has any permission" is not enough.
- **Handoff contract.** A claimable issue has a body with `What to build`, `Acceptance criteria` and `Seams` headings, where `Seams` names the seams or says `none` with a reason, and an agent brief comment in the triage format. Where the body and the brief differ, the brief is the contract. The check runs before claiming, and a failing issue gets a comment naming what is missing and moves to `needs-info`.
- **Queue.** A session takes the lowest-numbered open issue that is labelled `ready-for-agent`, has no assignee, passes the handoff contract and is not blocked. It skips an issue that an open pull request by a writer already closes, and names that in the session report.
- **Blocking.** Native dependencies and a `Blocked by` section both count. An open blocker keeps the issue waiting. A blocker that cannot be resolved sends the issue to `needs-info` with a comment. A blocker closed as not planned keeps the dependent issue blocked, and the session reports it for a founder to release by editing the blocker.
- **Claim.** The session creates a claim lock as a git ref on the target's remote, only if it does not exist. The ref points at a commit unique to that session. The winner assigns the founder, moves the label to `agent:implement`, and re-reads the issue, backing off and deleting the lock if a person has changed it meanwhile. The ref behaviour was verified on GitHub on 2026-12-04 with a temporary ref on a private repository: create-if-absent works, a second create is rejected, and five rounds of five simultaneous claims gave exactly one winner each. The ref was then deleted.
- **Agent labels.** Sandcastle's own labels are used: `agent:implement` while an issue is claimed, `agent:review` during the review run, and `agent:blocked` on an issue that goes to `ready-for-human`. The claim swaps `ready-for-agent` for `agent:implement`, so the label shows the state. `needs-info` and the claim lock are unchanged. `ready-for-agent` returns when an issue is released, and all agent labels are removed when an issue is merged or relabelled.
- **Branch.** `factory/<github-user>/issue-<number>`. It is not used as a lock.
- **One session per founder per target per laptop.** The laptop's session guard records a process ID and the Linux boot ID, and is reclaimed when either shows the session dead.
- **Working copies.** Each issue starts from a fresh working copy of the default branch in the factory's own clone of the target, and runs the setup command there. Dependencies are not copied from the founder's checkout. Package manager caches are used as they come.
- **Implement run.** The vendored `implement` skill runs, and calls `tdd` and `code-review` itself.
- **Review run.** Only when the branch has commits, built from Sandcastle's review prompt adapted to any project. It fixes what it finds. No finding blocks a merge.
- **Check.** After the agent's work, the runner restores locked setup content from the default branch and runs the target's check from the default branch's agent docs. A red check gets one fix attempt by the `diagnosing-bugs` skill, then the restore and check run again.
- **Before counting a failure.** Setup and check are first run on the current default branch alone. If that is red, the session is stopped rather than blaming the issue (see the stories on a red default branch).
- **Pull request.** Opened as a draft that closes the issue. The pull request text is a fixed short body written by the runner, with the review run's summary and inline comments posted by the runner as a comment review. The `pr` skill is not used.
- **Merge flow.** Take the merge lock; merge the default branch into the issue branch; on conflicts, one conflict attempt using Sandcastle's conflict prompt; restore locked content and run the check on the combined result; push with a lease; wait for all checks, up to thirty minutes; confirm the default branch has not moved; mark the pull request ready and squash merge; delete the branch and working copy, and release the claim and merge locks.
- **Merge lock.** A lease of about fifteen minutes. Renewals, takeovers and deletes apply only if the ref still holds the expected value. The holder rechecks ownership before merging.
- **Fix in the merge flow.** A red check or CI after merging the default branch gets one fix attempt by `diagnosing-bugs`. For that fix the session releases the merge lock, fixes, retakes the lock, merges the default branch again and re-verifies.
- **Passes.** At most three passes through the merge flow per issue, and one conflict attempt per pass.
- **Where an issue goes.** `needs-info` only when the agent reports the issue unclear or contradictory and lists questions; nothing is pushed. `ready-for-human` for everything else that does not merge, including a timeout, a red check or CI after its fix attempt, an unresolved conflict, no commits, nothing left after restoring locked content, a required human approval, or a fourth pass. Failed work with commits is pushed as a draft pull request first. On `ready-for-human` the founder is unassigned, so the issue is free for a retry once a person relabels it.
- **Limits.** Sixty minutes per agent run, which the target's project settings may change. The CI wait is thirty minutes, which the project settings may change. Thirty days before logs are deleted, which the project settings may change. Five-minute watch interval, which may be changed.
- **Interruptions.** A usage limit (read from Claude's rate-limit event in the raw output), an error exit from Claude, a runner or network error, or a founder's own stop. An interruption releases the claim and any merge lock, keeps the saved work and ends the session. A release that cannot reach GitHub is recovered at the next start. Only the third interruption on one issue, counted per laptop and not counting usage limits or founder stops, sends it to `ready-for-human`.
- **Resume.** The same laptop resumes the same Claude session in the same working copy. The session takes a released issue first if it is still free and its text and comments are unchanged, ignoring the factory's own comments. If resuming fails, it restarts clean, closing any factory draft pull request for the issue first.
- **Recovery.** A dead session's claim is recovered only by the owner's next session on the same laptop, or by the manual release command. Recovery stops leftover Claude processes, removes stale git lock files in the factory's clone, and applies the unchanged-check rule. No claim expires by time. The merge lock is the only lease, and it is taken over as described under Merge lock.
- **Manual release.** Shows who holds the claim, from which laptop, since when, the labels and any pull request, then asks for a yes. It refuses when a live session on the same laptop holds the claim. It closes the factory's draft pull request and keeps its branch, deletes the claim, unassigns and restores `ready-for-agent`.
- **Process control.** Each run's processes are tagged. The runner stops all tagged processes after every run and confirms none is left. The runner sets `GIT_CONFIG_GLOBAL` to a factory-owned file that includes the founder's git config, so Sandcastle's writes do not touch the founder's global config. It registers its signal handlers before creating any sandbox, releases synchronously on SIGINT and SIGTERM and handles SIGHUP itself.
- **Run success.** A run finished only if Claude's final result event is in the raw output. Sandcastle's own success result is not trusted.
- **Models and effort.** Implement, review and fix runs use `claude-sonnet-5-5` at medium effort. Conflict runs use `claude-haiku-5-5` at high effort. These are fixed in the factory repo, and sub-agents are forced onto the run's model. The factory's values also go through Claude's settings option so the founder's settings cannot change them, except that an effort cap in the founder's user settings can lower them, with a warning. A resumed run uses the factory's current values.
- **Settings and skill switch-off.** Synced plugins and claude.ai skills are switched off per run through one combined settings value, and onboarding shows the change that switches them off in the founder's setup, writing it only after a typed yes.
- **Commands.** `factory onboard [repo-path]` and `factory preflight [repo-path]`, which checks only and writes nothing to GitHub. `factory run <repo-path>` with `--max-issues` and `--watch`. `factory stop`. `factory release <issue>`. `factory status`. The brief's `scripts/onboard-project.sh` and `scripts/preflight.sh` are not built.
- **Settings priority.** A command-line flag, then the project's settings file, then the founder's machine-level environment file, except for model and effort, which are fixed. The machine file holds optional defaults only, including default max-issues and iteration caps, and no project paths.
- **Onboarding.** A short setup checklist in the README and a bash wizard built with Matt Pocock's `wizard` skill. Onboarding links the skills into `~/.claude/skills`, creates the project folder and its clone, creates missing labels once the agent docs exist, and reports missing agent docs with steps for the founder to commit. It never renames or deletes a label, and never commits to a target or touches its checkout.
- **Preflight stops a session** when: the shell is not inside WSL or runs as root; a tool is missing or older than the minimum; the git name or email is unset; `gh` or `claude` is not signed in; the Claude API key is set; the factory repo is behind GitHub or has local changes; a skill link is missing or points elsewhere; another skill plugin or personal skill is on; or, on the target, the founder has less than write access, issues are off, squash merging is not allowed, a required label or agent doc or untracked file is missing or not git-ignored, or setup or check fails on the default branch. Preflight warns about approval rules, the founder's own model or effort variables, an effort cap, and other differences from the setup guide.
- **commands.md template.** Two bash blocks under the headings `## Setup` and `## Check`, holding the target's setup and check commands, and an optional `## Untracked files` list of files that must be git-ignored and supplied from the founder's project folder. The factory reads these from the default branch only.
- **Target contract.** A target has `CLAUDE.md` or `AGENTS.md` with the `## Agent skills` section, `docs/agents/issue-tracker.md`, `docs/agents/triage.md`, `docs/agents/domain.md` and `docs/agents/commands.md` with Setup and Check blocks and an optional list of required untracked files. `GLOSSARY.md`, ADRs and CI are optional. Commands and label names are read from the default branch only.
- **Locked setup content.** `docs/agents/`, `.claude/`, `.agents/` and `.sandcastle/` in a target, plus the `## Agent skills` section of its `CLAUDE.md` or `AGENTS.md`. Other parts of those files are memory and may be changed by agents.
- **Skills.** All 27 skills of the upstream plugin manifest at `58af1d7`, vendored unedited, with the upstream licence and the source commit recorded. They are linked into each founder's `~/.claude/skills`, where a same-named skill in a target is overridden by the linked copy.
- **Setup of the factory repo.** Its own agent docs are created from the upstream setup templates, and its labels are created there as well. The glossary and ADRs in this repo are authoritative, and their copies in the factory's implementation repo must match.
- **Run logs.** Per issue, a readable Sandcastle log per run, the raw agent output in a separate file, and setup and check output. Logs are not redacted and are readable only by the founder's user. Logs are kept for thirty days and deleted at session start. Saved reports and saved work are not deleted.
- **What GitHub receives.** Nothing new on a claim or a clean merge. A `ready-for-human` comment gives only the reason and how to retry. Each successful conflict run posts a summary of the conflicts on the pull request, with secrets removed. Fix runs post nothing. Every factory comment starts with a visible line naming the factory and carries a hidden marker.
- **Session report.** Printed in the terminal, saved in the project folder, and posted to one standing "factory sessions" issue in the target, created if it is missing and never labelled for the factory. Only a session that claimed or resumed an issue posts it. It includes why the session stopped, what happened to each issue, saved work, tokens per run and the usage windows at start and end. Secrets are removed. Failing to post it does not fail the session.
- **Terminal and watch.** `--watch` checks GitHub every five minutes and keeps waiting while any issue is claimed. It exits when nothing is claimable or claimed, listing any ready issues that a person must move, with the reason. It also ends when the weekly window reaches the threshold or `--max-issues` is reached.
- **Weekly window.** No new claim starts once the weekly window is at 85% or more used, including while extra usage is on. An issue already started carries on. The figure appears only after a Claude call, so preflight makes one small call, and if the figure is missing the session claims anyway and says so.
- **Extra usage.** The factory lets extra usage be spent. The founder's account settings and spend cap are the only brake.

- **Footprint.** Everything for a target lives under `~/.software-factory/` in WSL, one folder per owner and repository, holding the factory's own clone, untracked files, the settings file and logs. The founder's checkout is used only to identify the remote.
- **Untracked files and sign-in.** The machine `.env` is created from `.env.example` by onboarding when absent. The GitHub handle is read from `gh`, not stored.
- **Clashes.** Clashes with the founder's other work on the same laptop, such as ports or local databases, get no special handling.
- **Merge window.** A small race remains between the last default-branch check and the squash merge. A person can push at that moment. The merge lock orders factory sessions only.
- **Desktop.** Claude Desktop runs `factory run` as an ordinary background command. Desktop may kill it, and the death is recovered by the dead-session rules. Desktop's own sign-in is not inherited, and it adds its own built-in tools and skills, which the factory accepts.
- **Handoff consequence.** `to-tickets` output has no agent brief or `Seams` and bounces to `needs-info` unless both are added. Onboarding docs and templates must say so.
- **Handover.** The spec stays in the design repo. At `design-lock`, its text is published as the parent spec issue in the implementation repo, labelled `ready-for-agent`, and that issue is a snapshot.

## Testing Decisions

Status: **confirmed by the founder** (one seam: the agent boundary, with a fake agent).

- **Seam.** One seam: the agent boundary. Sandcastle exposes a public agent provider interface, and its own tests use fakes behind it. The runner's rules (claim, blocking, passes, locks, interruptions, locked-content restore, merge flow) are tested with a fake agent provider on every change.
- **What a good test is here.** It tests what the runner does from the outside: which labels change, which comments are posted, which locks exist, which sessions end and why. It does not test the internal order of calls.
- **Real-agent scenarios.** Run by hand, on two throwaway targets: a private Node repository with CI, and a public Python repository with CI and a branch rule. A script builds the setup, runs the scenario and checks for leftovers (processes, claim refs, labels, working copies). Each claim is recorded as VERIFIED, FAILED or UNVERIFIABLE on an issue in the factory repo.
- **Scenarios that must pass before the first factory release.** Scenarios 1, 3 and 4 in [Proving the factory works](https://github.com/davidvibecodes/software-factory-design-v2/issues/23) pass on one founder's laptop after the factory is built, before any founder runs it on a real queue. They are not a gate for the design lock. Scenario 2, three founders draining one queue, comes when the others join. Scenarios 1 and 4 are rerun before any change to a pin.
- **Prior art.** Sandcastle's `verify` skill runs a real agent in a throwaway project and ends with a leftover ledger. It excludes the no-sandbox provider, so the factory needs its own script.
- **Not chosen.** A second seam for the GitHub boundary, with a fake client behind the `gh` commands.

## Out of Scope

- Native Windows.
- Container or operating-system sandboxing, base images and per-target Dockerfiles.
- Product features in any target repository.
- Brainstorming, PRD or architecture writing, and creating issues: founders do these by hand.
- `triage` inside the automated loop: it stays available for manual use before the loop.
- `retro` and `improve-codebase-architecture`: run by hand, outside the loop.
- Hosted orchestrators and cloud runners: every session runs on a founder's machine.

## Further Notes

- Testing items not yet run are listed and sorted in [Proving the factory works](https://github.com/davidvibecodes/software-factory-design-v2/issues/23). New items are added to that ticket's description.
- ADR changes are amended in place, with the current decision stated and amendments folded in, as the lock-in ticket says. Upstream's domain-modeling format prefers a new ADR and deleting the old one; that disagreement is a gap ticket.
- The design is locked when the artifacts are checked, the gap tickets are closed, the founder merges with the `design-lock` tag and the wayfinder map closes.
- The build will use Matt Pocock's `implement-spec` skill on one integration branch, ending in one pull request for the founder to review and merge. A run cut off by a usage limit has no recovery step in that skill; this is an accepted risk, and a usage window check comes before the build starts.
