# Software factory spec

Status: locked at design-lock (2026-12-04), then amended on 2026-12-14. Each amendment is folded into the text below and listed in Amendment record at the end. The decisions and their reasons are in `docs/adr/`, and the terms are in `GLOSSARY.md`. The implementation is built in `davidvibecodes/software-factory-v2` and must be brought into line with this spec (see Amendment record).

## Problem Statement

Three founders each build software with Claude, and each has their own Claude Pro account on their own laptop. Work for a project sits in its GitHub issues, but nothing takes an issue from "ready" to a merged pull request without a founder doing every step by hand. When three founders work on one project, they also need to avoid taking the same issue, merging stale work, or stepping on each other's merges. The founders want a factory that drains a project's queue of ready issues continuously, from their own laptops, without the factory needing a server of its own.

## Solution

Each founder runs a local monitor on their own laptop, inside WSL, started from Windows. The monitor keeps the laptop's copies of the factory's repositories up to date, watches the target's queue, and publishes a presence marker for the founder. When there is an issue to take, the monitor starts a worker. The worker claims the oldest eligible issue, has Claude implement it with tests at the seams the issue names, and runs a review when the change is large enough to need one. The worker then opens a draft pull request. A second founder approves it, and the factory merges it automatically once the checks pass. The session then moves on to the next issue until the queue is drained, the founder stops it, or the founder's usage threshold is reached. Failed work goes back to a founder with a short reason. Interrupted work is saved, and it is resumed on the same laptop, or handed over to another founder when it has made significant progress. Founders write the issues by hand, and nothing outside the factory's loop is automated.

## User Stories

1. As a founder, I want to point the factory at any GitHub repository I have access to, so that one factory serves every project without changes to the factory.
2. As a founder, I want the factory to find its targets' paths and remotes at run time, so that no project path is hardcoded anywhere in the factory.
3. As a founder, I want to write an issue by hand and label it `ready-for-agent`, so that the factory starts on it without me doing anything else.
4. As a founder, I want the factory to take the oldest unclaimed ready issue first, unless another founder is active and idle and is the one the priority rule favours, so that the queue is worked in a predictable order without two founders taking the same work.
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
19. As a founder, I want only one monitor per founder on one laptop for a target, so that a session does not compete with itself.
20. As a founder, I want the factory to implement an issue with the `implement` skill, which calls `tdd` and `code-review`, so that the work follows Matt Pocock's process.
21. As a founder, I want a review run to look at the branch after implementation when the change is large enough to need a second pass, so that a large change gets a second look without every small change paying for one.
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
32. As a founder, I want every merge to need an approval from another founder, so that a second person checks each change before it lands. The factory waits for that approval without holding a claim or the merge lock.
33. As a founder, I want a timed-out agent run to count as failed work with its commits kept as a draft pull request, so that I can see what was tried.
34. As a founder, I want failed work to go to `ready-for-human` with a short reason and how to retry, so that I know what to do next.
35. As a founder, I want an issue the agent finds unclear to go to `needs-info` with its questions, so that I can clarify before the factory tries again.
36. As a founder, I want nothing pushed when an issue goes to `needs-info`, so that unclear work does not clutter the repository.
37. As a founder, I want to retry a failed issue by closing its draft pull request and relabelling it `ready-for-agent`, so that retrying is a normal action.
38. As a founder, I want a usage limit to release my claim and keep my work, so that I lose nothing when my quota runs out.
39. As a founder, I want a usage limit not to count as a failure of the issue, so that the issue is not sent to a human because of my quota.
40. As a founder, I want the same laptop to resume an interrupted issue in the same working copy and Claude session when it can, so that finished steps are not repeated.
41. As a founder, I want an interrupted issue to be taken first by the same laptop when nothing about it has changed, so that resuming is quick.
42. As a founder, I want the third interruption on one issue, counted across all founders' laptops, to send it to a human, so that a repeatedly failing issue cannot loop through the team.
43. As a founder, I want a session that died to be cleaned up by my next session on that laptop, so that stale claims do not block the queue.
44. As a founder, I want a manual release command that shows what holds a claim before it acts, so that I can free an issue held by a dead session without guessing.
45. As a founder, I want the factory never to expire a claim by time, so that a slow but live session is not taken over.
46. As a founder, I want a leftover agent process to be stopped after every run, so that nothing keeps working after its session has ended.
47. As a founder, I want to set my own weekly usage threshold on my laptop, so that I can keep more of my quota for my own work. The factory stops claiming new issues once the weekly window reaches that threshold, and it defaults to 85%.
48. As a founder, I want to see my usage windows at the start and end of a session, so that I know how much the session used.
49. As a founder, I want the factory to stop claiming when a target's default branch turns red mid-session, and to resume the saved work later, so that a broken default branch is not blamed on an issue.
50. As a founder, I want to start a session with a command, so that the factory runs from my terminal or from Claude Desktop.
51. As a founder, I want a stop command that finishes the current issue before the session ends, so that I can stop cleanly.
52. As a founder, I want Ctrl+C or closing the terminal to release the current issue and keep its work, so that stopping is never destructive.
53. As a founder, I want the monitor to check the queue every ten minutes and keep running, so that new issues are picked up without anyone restarting anything.
54. As a founder, I want a status command that shows the queue, the claims, the merge lock, the presence of each founder and saved work, so that I can see the factory's state without starting it.
55. As a founder, I want each session to end with a report saying why it stopped and what happened to each issue, so that I know the outcome.
56. As a founder, I want the session report posted to a single standing issue in the target, so that the team can see what the factory did.
57. As a founder, I want the posted report to have secrets removed and to carry outcomes only, with no usage figures, so that no credential or personal usage reaches GitHub.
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
74. As a founder, I want preflight to stop the session when a target has no approval rule, because every merge now needs an approval.
75. As a founder, I want the target's setup and check commands to run on the untouched default branch during preflight, so that a broken target is found before any issue is claimed.
76. As a founder, I want a target to name its setup and check commands in its own agent docs, so that the factory runs the commands the project uses.
77. As a founder, I want untracked files a target needs, such as a local test configuration, to be kept in my project folder and copied into each working copy, so that they never reach the target's git.
78. As a founder, I want the factory to refuse a target whose untracked files are not ignored by its git, so that secrets cannot be committed by accident.
79. As a founder, I want the factory's skills to come from their own repository and be kept current on my laptop by the monitor, so that a skill behaves the same way in interactive and unattended runs.
80. As a founder, I want the factory to refuse to start when another skill plugin or a personal skill is on, so that a different skill cannot change a run.
81. As a founder, I want the monitor to keep the factory's own code current on my laptop, and never to swap code during a run, so that every founder runs the same latest version without a manual pull.
82. As a founder, I want the factory never to change my checkout of a target, so that my own uncommitted work there is safe.
83. As a founder, I want the factory to hold the agent's own rules: the agent cannot change agent docs, the Claude folders or the factory's folder in a target, so that the agent cannot rewrite the setup the factory depends on.
84. As a founder, I want the factory to restore locked setup content after an agent run and name what it dropped, so that I can see when that happened.
85. As a founder, I want the factory to refuse to start when the founder's own Claude key is set, so that runs use my subscription and are not billed to an API key by mistake.
86. As a founder, I want the factory to use my signed-in `claude` login on my laptop, so that I do not need a separate token.
87. As a founder, I want my active status shown to the other founders, so that work is suggested to whoever is free to take it.
88. As a founder, I want to hand saved work over to another founder when it has made significant progress and my usage is out, so that a nearly finished issue is not stuck on one laptop.
89. As a founder, I want the monitor to start from Windows at log-on, so that I do not have to remember to start the factory.
90. As a founder, I want expected-output checks to test what a target produces, not only whether it runs, so that wrong output is caught before merge.
91. As a founder, I want the factory's claim, lock and merge rules tested automatically against a GitHub stand-in, so that changes to them are caught without a manual run against GitHub.

## Implementation Decisions

- **Repositories.** The factory uses three GitHub repositories plus the design repository, and each is set up as described in Repositories and Access. The progress repository holds the factory's own code and is `davidvibecodes/software-factory-v2`. The skills repository, `theultimatebaka/software-factory-skills`, holds the vendored Matt Pocock skills and is separate from the progress repository. The state repository, `theultimatebaka/software-factory-state`, is private and holds the presence markers and the interruption counts. The design repository (this one) holds the locked decisions and no code.
- **Platform.** The factory runs in WSL2 on each founder's everyday setup, and nowhere else. Tools are installed by hand in WSL. Minimum tool versions start from the tested laptop: Node 22.22.1, Claude Code 2.1.336, `gh` 2.46.0 and git 2.53.0. Sandcastle is pinned exactly at 0.18.0.
- **Monitor start.** A Windows Task Scheduler task starts the monitor at log-on, using `wsl.exe` to run the factory's command inside WSL in the background. A founder can also start it by hand from a shortcut. Running inside WSL, not from Claude Desktop, avoids Desktop killing background runs.
- **Monitor and worker.** The monitor is a plain script with no model calls. It runs for the whole log-on period. It polls the queue, keeps the local copies current, publishes the presence marker, checks approvals for issues awaiting review, and starts workers. A worker is a child process that claims one issue and runs Claude for it. A laptop runs at most one monitor, and at most one worker at a time for a target.
- **Monitor cycle.** The monitor runs every ten minutes, a value which may be changed. Each cycle it reads open issues with conditional requests, runs `git ls-remote` on the target's default branch, and refreshes the factory's clone when the default branch has moved. It also refreshes the local copies of the progress and skills repositories (see Local copies), writes the presence marker and checks approvals. It makes no model calls and uses no model tokens.
- **Local copies.** The monitor keeps the factory's own clone of the progress repository and the local copy of the skills repository up to date. The progress repository is followed on a `stable` tag, which is moved only after the factory's own test suite passes. The skills repository is synced to the version named by the progress repository, so skill updates remain deliberate, as ADR 0009 requires. A copy is never changed while a worker is running on it. Updates are applied between runs, or when the monitor is idle. If a sync fails, the laptop keeps its last good copy and preflight warns once that copy is older than three cycles. Preflight does not check GitHub on each run; it checks the local copies and their sync time.
- **Presence marker.** Each monitor writes a presence marker to a ref in the state repository, one ref per founder and target. The ref points at a commit holding a small JSON record: founder, target, state (idle, claimed or merging), last heartbeat, session start, weekly usage percentage, the founder's threshold and the factory version. Each heartbeat updates the ref only if it still holds the expected value, using the same rule as the merge lock. A marker is stale after two monitor cycles without a heartbeat. The monitor deletes its ref on clean exit. Other sessions ignore stale markers and never delete them. Markers are used only for suggestions (see Queue) and for display in the status command. They never decide a claim.
- **State repository.** The state repository is private, so usage figures and activity stay within the three founders even when a target is public. Nothing factory-specific is written to a target for presence. Payloads hold no secrets.
- **Agent and sandbox.** The agent runs through Sandcastle's no-sandbox provider with permission checks skipped, the founder's own signed-in `claude`, the network open and the founder's connectors on. No container or OS sandbox is used. (See ADR 0001.) The unattended run's default profile is lean: the factory measures a run with connectors and MCP servers off before the default is decided, and the result is recorded in ADR 0001 when it is.
- **GitHub writes.** Only the runner writes to GitHub, with the founder's own `gh` login. The agent has no GitHub token in its environment, and it is given issue text the runner has filtered into a file. This is an instruction in the prompt and is not enforced by isolation.
- **Trust.** The runner admits an issue only if its author has write or admin access on the target, and admits only comments from such users. The check is the repository's collaborator permission, and "has any permission" is not enough.
- **Handoff contract.** A claimable issue has a body with `What to build`, `Acceptance criteria` and `Seams` headings, where `Seams` names the seams or says `none` with a reason, and an agent brief comment in the triage format. Where the body and the brief differ, the brief is the contract. The check runs before claiming, and a failing issue gets a comment naming what is missing and moves to `needs-info`.
- **Queue.** A session takes the lowest-numbered open issue that is labelled `ready-for-agent`, has no assignee, passes the handoff contract and is not blocked. It skips an issue that an open pull request by a writer already closes, and names that in the session report.
- **Queue priority.** When a founder's marker shows an active, idle monitor under that founder's own threshold, the monitor favours that founder for the next eligible issue. The favoured founder is chosen deterministically from the marker snapshot, for example by issue number modulo the number of available founders, so every laptop computes the same choice. A worker that is not the favoured founder waits one monitor cycle before claiming that issue, then claims it freely if it is still unclaimed. No labels are written for this, and the claim ref still decides. Oldest-first remains the rule when no founder is available.
- **Blocking.** Native dependencies and a `Blocked by` section both count. An open blocker keeps the issue waiting. A blocker that cannot be resolved sends the issue to `needs-info` with a comment. A blocker closed as not planned keeps the dependent issue blocked, and the session reports it for a founder to release by editing the blocker.
- **Claim.** The session creates a claim lock as a git ref on the target's remote, only if it does not exist. The ref is `refs/factory/claims/<issue-number>` and points at a commit unique to that session. The winner assigns the founder, moves the label from `ready-for-agent` to `agent:implement`, and re-reads the issue, backing off and deleting the lock if a person has changed it meanwhile. The ref behaviour was verified on GitHub on 2026-12-04 with a temporary ref on a private repository: create-if-absent works, a second create is rejected, and five rounds of five simultaneous claims gave exactly one winner each. The ref was then deleted.
- **Agent labels.** Sandcastle's own labels are used. `agent:implement` is set while an issue is claimed, `agent:review` during the review run when one runs, `agent:blocked` on an issue that goes to `ready-for-human`, and `awaiting-review` while a pull request waits for approval. `needs-info` and the claim lock are unchanged. `ready-for-agent` returns when an issue is released, and all agent labels are removed when an issue is merged or relabelled.
- **Branch.** `factory/<github-user>/issue-<number>`. It is not used as a lock. Its name is stable across resumes. The base SHA the work started from is recorded in the draft pull request body and in the presence marker, and the new base is recorded whenever the default branch is merged in.
- **One monitor per founder per target per laptop.** The laptop's session guard records a process ID and the Linux boot ID, and is reclaimed when either shows the session dead. Because one monitor per founder runs at a time, a founder who runs two sessions must use two laptops.
- **Working copies.** Each issue starts from a fresh working copy of the default branch in the factory's own clone of the target, and runs the setup command there. Dependencies are not copied from the founder's checkout. Package manager caches are used as they come.
- **Implement run.** The vendored `implement` skill runs, and calls `tdd` and `code-review` itself.
- **Review run.** A separate fresh review run follows the implement run only when the change is large enough to need one. A change needs a review when its diff is larger than the review threshold, set in the project settings file, with a default of 400 changed lines. The review run is built from Sandcastle's review prompt adapted to any project, and it fixes what it finds. No finding blocks a merge.
- **Check.** After the agent's work, the runner restores locked setup content from the default branch and runs the target's check from the default branch's agent docs. A red check gets one fix attempt by the `diagnosing-bugs` skill, then the restore and check run again.
- **Expected-output checks.** A target's check may compare the output of its program against expected-output fixtures. Fixtures live in an unlocked folder of the target, for example `tests/fixtures/`, which the agent may change in an issue. A change to a fixture is a change to the target's code, so it goes through the approval gate like any other merge. The `## Check` block in `commands.md` names the fixtures. The runner saves the check output and posts a redacted summary of it on the pull request.
- **Before counting a failure.** Setup and check are first run on the current default branch alone. If that is red, the session is stopped rather than blaming the issue (see the stories on a red default branch).
- **Pull request.** Opened as a draft that closes the issue. The pull request text is a fixed short body written by the runner, with the review run's summary and inline comments posted by the runner as a comment review when a review ran. The `pr` skill is not used.
- **Approval gate.** Every merge requires one approval from a collaborator who is not the pull request's author. The target's branch protection enforces this. GitHub does not allow a pull request's author to approve their own pull request, and the runner opens pull requests under the session owner's login, so the fixer cannot approve. Preflight stops the session if the target has no such rule. Approval is checked by the monitor on each cycle.
- **Awaiting review.** When the check and the merge flow's pre-approval steps have passed, the pull request waits for approval in state `awaiting-review`. The worker releases the claim and the merge lock, keeps the branch and the draft pull request, and ends. The monitor checks for approval each cycle. Once approved, a merge-only pass runs the merge flow again: it merges the default branch in, runs the check, and squash merges. Waiting for approval does not count as a pass.
- **Merge flow.** Take the merge lock. Merge the default branch into the issue branch. On conflicts, one conflict attempt using Sandcastle's conflict prompt. Restore locked content and run the check on the combined result. Push with a lease. Release the merge lock. Wait for all checks on the pull request, up to thirty minutes, without holding the lock. Take the merge lock again. Confirm the default branch has not moved, mark the pull request ready and squash merge the verified head. Delete the branch and working copy, release the claim and the merge lock. If the default branch has moved, make another pass.
- **Merge lock.** A lease of about fifteen minutes, renewed only while the lock is held for the steps listed above. The CI wait holds no lock. Renewals, takeovers and deletes apply only if the ref still holds the expected value. The holder rechecks ownership before merging.
- **Fix in the merge flow.** A red check or CI after merging the default branch gets one fix attempt by `diagnosing-bugs`. For that fix the session releases the merge lock, fixes, retakes the lock, merges the default branch again and re-verifies.
- **Passes.** At most three passes through the merge flow per issue, and one conflict attempt per pass. Waiting for approval is not a pass.
- **Where an issue goes.** `needs-info` only when the agent reports the issue unclear or contradictory and lists questions; nothing is pushed. `ready-for-human` for everything else that does not merge, including a timeout, a red check or CI after its fix attempt, an unresolved conflict, no commits, nothing left after restoring locked content, a fourth pass, or an approval that is refused. Failed work with commits is pushed as a draft pull request first. On `ready-for-human` the founder is unassigned, so the issue is free for a retry once a person relabels it.
- **Pushing failed work.** Failed work with commits is pushed as a draft pull request so that its failure is visible. Failed work is pushed only after the local check has run on it. The factory records the local check result in the pull request summary.
- **Limits.** Sixty minutes per agent run, which the target's project settings may change. The CI wait is thirty minutes, which the project settings may change. Thirty days before logs are deleted, which the project settings may change. Ten-minute monitor cycle, which may be changed.
- **Interruptions.** A usage limit (read from Claude's rate-limit event in the raw output), an error exit from Claude, a runner or network error, or a founder's own stop. An interruption releases the claim and any merge lock, keeps the saved work and ends the worker. A release that cannot reach GitHub is recovered at the next start. Only the third interruption on one issue sends it to `ready-for-human`.
- **Interruption count.** The count is per issue across all founders' laptops, and it is kept in the state repository. Usage limits and founder stops do not count. A founder's stop releases the issue without counting.
- **Resume.** The same laptop resumes the same Claude session in the same working copy when it can. The session takes a released issue first if it is still free and its text and comments are unchanged, ignoring the factory's own comments. If resuming fails, it restarts clean, closing any factory draft pull request for the issue first.
- **Handover.** Saved work is handed over to another founder only when it has significant progress. Significant progress means the implement run finished and the check passed on the saved branch. Saved work below that line is released for a clean restart. A handover is made with `factory release <issue> --handover`. It releases the claim, keeps the branch and its draft pull request, and posts a comment that names the branch. Another founder's session may then take the issue and resume it from the branch with a fresh Claude session. Same-laptop resume remains the default, since it reuses the Claude session.
- **Recovery.** A dead session's claim is recovered only by the owner's next session on the same laptop, or by the manual release command. Recovery stops leftover Claude processes, removes stale git lock files in the factory's clone, and applies the unchanged-check rule. No claim expires by time. A stale presence marker is shown by the status command, so a founder can judge whether a claim is still live before releasing it.
- **Manual release.** Shows who holds the claim, from which laptop, since when, the labels and any pull request, then asks for a yes. It refuses when a live session on the same laptop holds the claim. It closes the factory's draft pull request and keeps its branch, deletes the claim, unassigns and restores `ready-for-agent`.
- **Process control.** Each run's processes are tagged. The runner stops all tagged processes after every run and confirms none is left. The runner sets `GIT_CONFIG_GLOBAL` to a factory-owned file that includes the founder's git config, so Sandcastle's writes do not touch the founder's global config. It registers its signal handlers before creating any sandbox, releases synchronously on SIGINT and SIGTERM and handles SIGHUP itself.
- **Run success.** A run finished only if Claude's final result event is in the raw output. Sandcastle's own success result is not trusted.
- **Models and effort.** Implement, review and fix runs use `claude-sonnet-5-5` at medium effort. Conflict runs use `claude-haiku-5-5` at high effort. These are fixed in the factory repo, and sub-agents are forced onto the run's model. The factory's values also go through Claude's settings option so the founder's settings cannot change them, except that an effort cap in the founder's user settings can lower them, with a warning. A resumed run uses the factory's current values.
- **Settings and skill switch-off.** Synced plugins and claude.ai skills are switched off per run through one combined settings value, and onboarding shows the change that switches them off in the founder's setup, writing it only after a typed yes.
- **Commands.** `factory onboard [repo-path]` and `factory preflight [repo-path]`, which checks only and writes nothing to GitHub. `factory run <repo-path>` with `--max-issues`, `--weekly-limit` and `--watch`. `factory stop`. `factory release <issue>` with `--handover` and `--yes`. `factory status`. The monitor is started by the Windows launcher and is shown by `factory status`.
- **Settings priority.** A command-line flag, then the project's settings file, then the founder's machine-level environment file, except for model and effort, which are fixed. The machine file holds optional defaults only, including the default max-issues and iteration caps and the default weekly threshold, and no project paths.
- **Weekly threshold.** Each founder sets their own weekly usage threshold. It is held in the Windows launcher configuration and passed to the monitor as `--weekly-limit`. The machine file holds the default, which is 85%, for manual runs. The threshold appears in the founder's presence marker. No new claim starts once the weekly window is at or above the threshold, including while extra usage is on. An issue already started carries on. Preflight warns when the value is outside 50% to 95%. The figure appears only after a Claude call, so preflight makes one small call, and if the figure is missing the session claims anyway and says so.
- **Target contract.** A target has `CLAUDE.md` or `AGENTS.md` with the `## Agent skills` section, `docs/agents/issue-tracker.md`, `docs/agents/triage.md`, `docs/agents/domain.md` and `docs/agents/commands.md` with Setup and Check blocks and an optional list of required untracked files. The target must also have a branch rule requiring one approval from a collaborator. `GLOSSARY.md`, ADRs and CI are optional. Commands and label names are read from the default branch only.
- **commands.md template.** Two bash blocks under the headings `## Setup` and `## Check`, holding the target's setup and check commands, and an optional `## Untracked files` list of files that must be git-ignored and supplied from the founder's project folder. The `## Check` block may name expected-output fixtures in an unlocked folder. The factory reads these from the default branch only. Founders write this file by hand. The factory does not generate it.
- **Locked setup content.** `docs/agents/`, `.claude/`, `.agents/` and `.sandcastle/` in a target, plus the `## Agent skills` section of its `CLAUDE.md` or `AGENTS.md`. Other parts of those files are memory and may be changed by agents.
- **Skills.** All 27 skills of the upstream plugin manifest at `58af1d7`, vendored unedited into the skills repository, with the upstream licence and the source commit recorded. The skills repository is pinned to `58af1d7` and is synced to each laptop by the monitor. The skills are linked into each founder's `~/.claude/skills`, where a same-named skill in a target is overridden by the linked copy.
- **Setup of the repositories.** The progress repository has its own agent docs, created from the upstream setup templates, and its labels. The glossary and ADRs in the design repository are authoritative, and their copies in the progress repository must match. A test in the progress repository fails when they differ.
- **Run logs.** Per issue, a readable Sandcastle log per run, the raw agent output in a separate file, and setup and check output. Logs are not redacted and are readable only by the founder's user. Logs are kept for thirty days and deleted at session start. Saved reports and saved work are not deleted.
- **What GitHub receives.** Nothing new on a claim or a clean merge, except the presence of the approval wait label. A `ready-for-human` comment gives only the reason and how to retry. Each successful conflict run posts a summary of the conflicts on the pull request, with secrets removed. Check output is posted as a redacted summary on the pull request. Fix runs post nothing. Every factory comment starts with a visible line naming the factory and carries a hidden marker. Presence markers, interruption counts and the session state live in the state repository, not in GitHub comments on the target.
- **Session report.** Printed in the terminal, saved in the project folder, and posted to one standing "factory sessions" issue in the target, created if it is missing and never labelled for the factory. Only a session that claimed or resumed an issue posts it. It includes why the session stopped, what happened to each issue, and saved work. The posted report carries outcomes only. Usage figures are kept in the saved report and the state repository, and are not posted. Secrets are removed. Failing to post it does not fail the session.
- **Terminal and watch.** The monitor checks GitHub every ten minutes and keeps running. It keeps waiting while any issue is claimed or awaiting review. A worker exits when its issue ends. When nothing is claimable or claimed, the monitor stays idle and lists any ready issues that a person must move, with the reason. It stops when the weekly window reaches the founder's threshold, or when `--max-issues` is reached.
- **Footprint.** Everything for a target lives under `~/.software-factory/` in WSL, one folder per owner and repository, holding the factory's own clone of the target, untracked files, the settings file and logs. The founder's checkout is used only to identify the remote. The local copies of the progress and skills repositories live under `~/.software-factory/` too.
- **Untracked files and sign-in.** The machine `.env` is created from `.env.example` by onboarding when absent. The GitHub handle is read from `gh`, not stored.
- **Clashes.** Clashes with the founder's other work on the same laptop, such as ports or local databases, get no special handling.
- **Merge window.** A small race remains between the last default-branch check and the squash merge. A person can push at that moment. The merge lock orders factory sessions only.
- **Desktop.** Claude Desktop may start `factory run` as an ordinary background command, but the recommended launch is the monitor from Windows. Desktop may kill a background run, and the death is recovered by the dead-session rules.
- **Handoff consequence.** `to-tickets` output has no agent brief or `Seams` and bounces to `needs-info` unless both are added. Onboarding docs and templates must say so.
- **Build method.** The factory is built one ticket per session with Matt Pocock's `implement` skill. Each ticket is its own pull request into a shared integration branch. The founder checks the usage window before each session. This replaces the single long `implement-spec` run recorded in ADR 0013. A session that is cut off by a usage limit loses at most one ticket's progress, and is resumed in the way the factory resumes any issue.
- **Handover of the spec.** The spec stays in the design repository. At `design-lock`, its text is published as the parent spec issue in the progress repository, labelled `ready-for-agent`, and that issue is a snapshot.

## Repositories and Access

The factory depends on four repositories. Each has one owner account and three founders with write access, so that any founder can run the monitor, push a change or update the stable tag.

- **Owner.** For testing, the repositories are owned by personal accounts. The progress repository and the design repository belong to `davidvibecodes`. The skills repository and the state repository belong to `theultimatebaka`. Each repository has the other founders added as collaborators with write access, so that every founder can run the monitor and each one's access is checked by onboarding. Before the factory is used on real work, all four repositories move to a shared GitHub organisation that all three founders own.
- **Design repository.** Private or public, with all three founders as collaborators. It holds the locked decisions and no code.
- **Progress repository** (`davidvibecodes/software-factory-v2`). Private, with all three founders as collaborators with write access. The `stable` tag is moved by a founder only after the factory's test suite passes. Its branch protection requires one approval, if the plan allows it on a private repository.
- **Skills repository.** Private, with all three founders as collaborators with write access. It holds the 27 upstream skills at `58af1d7`, the upstream licence and a note of the source commit. It has a tag for each version (for example `v58af1d7`). The progress repository names the tag it uses. Only a deliberate update changes that tag.
- **State repository.** Private, with all three founders as collaborators with write access. It starts empty. Each monitor writes its own marker ref and interruption counts, and deletes only its own marker on clean exit.

Setup, in order:

1. Create the organisation (or choose the personal owner) and invite all three founders as owners or admins.
2. Create the skills repository, add the vendored skills and tag the version.
3. Create the state repository.
4. Confirm the progress repository's collaborators include all three founders with write access.
5. Each founder runs onboarding, which checks read and write access to all four repositories with that founder's own `gh` login, and stops with the fix if any check fails.

Access is checked by onboarding and by preflight. Preflight checks access only from the local copies and the last sync, as the Implementation Decisions say, and it stops the session if a repository is missing or the founder lacks write access.

Costs and plan limits: branch protection on a private repository may need a paid GitHub plan. The approval gate applies to targets, and whether it applies to the progress repository too is an open question.

## Testing Decisions

Status: confirmed by the founder. Two seams: the agent boundary, and the GitHub boundary.

- **Agent seam.** Sandcastle exposes a public agent provider interface, and its own tests use fakes behind it. The runner's rules (claim, blocking, passes, locks, interruptions, locked-content restore, merge flow, approval wait) are tested with a fake agent provider on every change.
- **GitHub seam.** A GitHub stand-in runs inside the tests. It keeps issues, labels, assignees, refs, pull requests, reviews and checks in memory and answers in the same way GitHub does for the calls the factory makes. The claim, lock, merge and approval rules are tested against it on every change, so two sessions claiming one issue, a lock takeover, and an approval releasing a merge-only pass can be checked in seconds with no model use. The stand-in can drift from GitHub, so the real-GitHub scenarios below are kept.
- **Monitor seam.** The monitor's cycle is tested with the GitHub stand-in and a fake clock: conditional requests, default-branch detection, local-copy sync, marker heartbeat and stale-marker reading, and the priority rule.
- **What a good test is here.** It tests what the runner does from the outside: which labels change, which comments are posted, which locks exist, which sessions end and why. It does not test the internal order of calls.
- **Real-agent scenarios.** Run by hand, on two throwaway targets: a private Node repository with CI, and a public Python repository with CI and a branch rule. A script builds the setup, runs the scenario and checks for leftovers (processes, claim refs, labels, working copies). Each claim is recorded as VERIFIED, FAILED or UNVERIFIABLE on an issue in the progress repository.
- **Scenarios that must pass before a change is merged.** Scenarios 1, 3 and 4 in [Proving the factory works](https://github.com/davidvibecodes/software-factory-design-v2/issues/23) pass on one founder's laptop after any change to the monitor, the merge flow or the approval gate. Scenario 2, three founders draining one queue, comes when the others join. Scenarios 1 and 4 are rerun before any change to a pin.
- **Regression set for the amendment.** Before the amended design is merged to main, and before the amended progress repository is merged to its main branch, the following must pass: a target with the approval rule requires an approval and merges after it; the fixer cannot approve its own pull request; the approval wait holds no claim and no merge lock; a second founder's monitor picks up an issue released by handover; the interruption count is shared across laptops; the review run happens only above the threshold; the lean run profile applies; the skills copy and the progress copy sync without a change during a run; and scenarios 1, 3 and 4 still pass.
- **Prior art.** Sandcastle's `verify` skill runs a real agent in a throwaway project and ends with a leftover ledger. It excludes the no-sandbox provider, so the factory needs its own script.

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
- ADR changes are amended in place, with the current decision stated and amendments folded in, as the ADR change rule says.
- The design is locked when the artifacts are checked, the gap tickets are closed, the founder merges with the `design-lock` tag and the wayfinder map closes. The 2026-12-14 amendment follows the same rule and is merged with its own tag once its regression set passes.

## Amendment record

Amendment of 2026-12-14. Changes to the locked design:

1. Presence: an active marker in a private state repository, with a heartbeat per monitor cycle (ADR 0014).
2. Monitor and worker: a plain script in WSL, started from Windows at log-on, with a ten-minute cycle and no model calls (ADR 0015).
3. Repositories: the skills and the progress code are separate repositories. The monitor keeps the local copies current, the progress repository follows a `stable` tag, and the skills repository is synced to the pin (ADR 0015, amends ADR 0009).
4. Queue priority: a deterministic favour from the presence markers, with a one-cycle grace and no new labels (ADR 0014).
5. Approval gate: every merge needs one approval from another collaborator, with an `awaiting-review` state (amends ADR 0007).
6. Merge lock: held only for the merge steps, not during the CI wait (amends ADR 0007).
7. Review run: only above a diff-size threshold, default 400 changed lines. It still never blocks a merge (amends ADR 0008).
8. Expected-output checks: fixtures in an unlocked folder, changes approved through the gate, outputs posted as redacted summaries (amends ADR 0006).
9. Weekly threshold: per founder, set in the Windows launcher, default 85%, carried in the marker (amends ADR 0011 and the Weekly window rule).
10. Interruption count: per issue across laptops, kept in the state repository (amends ADR 0011).
11. Handover: saved work with significant progress may be handed to another founder with `factory release --handover` (amends ADR 0011).
12. Usage in reports: the posted report carries outcomes only (amends the session report rule).
13. Build method: one ticket per session with `implement`, not one `implement-spec` run (amends ADR 0013).
14. Testing: a GitHub stand-in is added as a second seam, with real-GitHub scenarios kept (see Testing Decisions).
15. Lean run profile: decided after a measured run, default recorded in ADR 0001 once measured.
16. Repositories and Access: a section added for the owner, access and setup of the four repositories.
17. Consistency: the claim label is `agent:implement` throughout, the lock lease and CI wait are stated separately, and the monitor cycle is ten minutes throughout.
