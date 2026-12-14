# Change plan, 2026-12-14

Status: the design repo is amended (spec, glossary, README and ADRs). This plan lists the work for the progress repo (`davidvibecodes/software-factory-v2`) that brings it in line with the amended design. The skills repo and the state repo are created. Their setup is in the spec's "Repositories and Access" section.

## 1. Repositories

| Repo | Owner | Status | Notes |
|---|---|---|---|
| Design (`software-factory-design-v2`) | davidvibecodes | Amended locally | Commit and push when satisfied |
| Progress (`software-factory-v2`) | davidvibecodes | Code change needed | All three founders as collaborators with write access |
| Skills (`software-factory-skills`) | theultimatebaka | Created, pinned at `v58af1d7` | Contains the 27 skills, LICENSE and SOURCE.md |
| State (`software-factory-state`) | theultimatebaka | Created, empty | Private. Holds markers and interruption counts |

Still to do: collaborator access for the other two founders on the repos under `theultimatebaka`, and for `theultimatebaka` on the progress repo.

## 2. Progress repo: changes by area

The file names below come from the current repo layout. Each one still needs reading before it's edited.

### 2.1 Monitor and worker (spec: Solution, Monitor and worker, Terminal and watch)

- `src/session.ts` (13.6 KB): split into a monitor loop and a worker. The monitor keeps running and does no model calls. The worker handles one issue.
- `src/cli.ts`, `src/main.ts`, `bin/factory`: add the monitor command and the Windows launcher entry. Keep `factory run` as an alias for the worker path.
- `src/guard.ts`: single-instance guard for the monitor, using process ID and boot ID (already decided).
- `src/signals.ts`: the monitor and worker register their handlers in the order the spec gives.
- New `src/monitor.ts`: the ten-minute cycle, conditional issue requests, `git ls-remote` on the default branch, local sync, heartbeat, approval checks.
- Remove the old watch-exit rule from `src/session.ts`. The monitor stays idle instead.

### 2.2 Repositories and local copies (spec: Local copies, Repositories and Access)

- `src/drift.ts` and `src/drift-tree.ts`: currently check the factory repo against GitHub. Change them to check the local copies and when they last synced.
- `src/preflight.ts` (6.5 KB): remove the per-run GitHub check. Add: local copy current within three cycles; no local changes; skills tag matches the version the progress repo names; access checks for all four repos (read and write, using the founder's `gh` login).
- New `src/sync.ts`: sync the progress repo (`stable` tag) and the skills repo (tag from the progress repo's config). Never run during a worker. On failure keep the last good copy.
- `skills/` (27 vendored skills inside this repo): remove after the skills repo is confirmed. `test/vendored-skills.test.ts` should check the synced copy instead.
- `src/onboard.ts` (3.8 KB) and `scripts/setup-wizard.sh`: link skills from the synced copy into `~/.claude/skills`. Check access to all four repos.

### 2.3 Presence and the state repo (spec: Presence marker, State repository, Queue priority)

- New `src/state-repo.ts`: client for the state repo. Writes and reads presence refs and interruption counts. Uses the same expected-value rule as the merge lock.
- New `src/marker.ts`: builds the marker record, heartbeat, stale-marker reading (two cycles), clean-exit delete.
- New `src/favour.ts`: deterministic favour rule from the marker snapshot, with a one-cycle grace. No labels written.
- `src/github.ts` and `src/label-names.ts`: queue priority reads the favour result. Labels stay as they are.
- `src/status` (inside `src/cli.ts`): show presence and stale markers.

### 2.4 Claims, merges and approval (spec: Claim, Merge flow, Approval gate, Awaiting review)

- `src/claim.ts` (4.5 KB): claim ref name `refs/factory/claims/<n>` (confirm). Labels: `agent:implement` on claim.
- `src/merge-lock.ts` (2.5 KB) and `src/merge-flow.ts` (6.6 KB): hold the merge lock only for the merge steps. Release it during the CI wait, retake it for the recheck and squash. Add the approval check.
- New `awaiting-review` path in `src/merge-flow.ts` and `src/release.ts`: release the claim and merge lock, keep the branch and draft pull request, end the worker. The monitor resumes it when approved, as a merge-only pass.
- `src/release.ts` (2.4 KB): add `--handover`. Only allowed when the implement run finished and the check passed on the saved branch. Also add `--yes`.
- `src/preflight.ts`: stop the session on a target with no approval rule.
- `src/github.ts` (3.3 KB): add the approval read and the pull request review read.

### 2.5 Interruptions and quota (spec: Interruptions, Interruption count, Weekly threshold)

- `src/interrupt.ts` (2.4 KB): count per issue across laptops, in the state repo. Third interruption sends the issue to `ready-for-human`. A usage limit and a founder's stop are not counted.
- `src/session.ts`: weekly threshold per founder, read from `--weekly-limit` or the machine default (85%). Preflight warns outside 50% to 95%.
- `.env.example`: add the default threshold and remove nothing else.
- Windows launcher config: a small file that holds the threshold and is passed as `--weekly-limit`. Its location is still open.

### 2.6 Runs, review and cost (spec: Review run, Models and effort, Lean run profile)

- `src/run-issue.ts` (6.4 KB): run the review only when the diff exceeds the threshold (default 400 changed lines, in the project settings file). The implement run always runs.
- `src/claude-settings.ts` (1 KB): add the lean run profile (connectors and MCP off) behind a setting. Default is decided after a measured run.
- `src/agent-run.ts`, `src/agent.ts`, `src/run-output.ts`, `src/outcomes.ts`: no change expected beyond the interruption and review changes above.

### 2.7 Checks and fixtures (spec: Check, Expected-output checks)

- `src/target-contract.ts` (2.5 KB): the `## Check` block may name expected-output fixtures in an unlocked folder. Fixture changes go through the approval gate.
- `src/locked-content.ts` (0.8 KB): confirm the fixtures folder is not locked.
- `src/merge-flow.ts`: post the redacted check summary on the pull request.

### 2.8 Reporting (spec: Session report, What GitHub receives)

- `src/report.ts` (1.6 KB): the posted report carries outcomes only. Usage stays in the saved report and the state repo.
- `src/redact.ts` (1.9 KB): confirm it covers check output.

### 2.9 Design copies (drift test)

- `docs/adr/*`: replace with the amended ADRs, 0001 to 0015. Use the design repo's files, not the copies here.
- `docs/adr/0013-*`: the file name is kept, as the ADR change rule requires.
- `GLOSSARY.md`: replace with the amended glossary.
- `test/fixtures/design/`: replace with the amended ADRs and glossary, or the drift test fails.
- `docs/agents/*`: no change expected.

### 2.10 Tests and CI

- `src/fake-github.ts` (7.3 KB) and `src/fake-clock.ts` (1.1 KB): extend to cover refs, approvals, reviews, check results and the state repo.
- `test/claim.test.ts`, `test/merge-flow.test.ts`, `test/merge-lock.test.ts`, `test/session.test.ts`, `test/preflight.test.ts`, `test/vendored-skills.test.ts`: update for the amended rules.
- New tests: monitor cycle, favour rule, marker staleness, approval wait, handover, interruption count across laptops, lean profile, review threshold, expected-output check.
- `scripts/scenario.ts` and `scripts/scenario-checks.ts`: the regression set from the spec's Testing Decisions.
- `.github/workflows/ci.yml`: run the unit tests, the drift test and the regression set.
- `docs/three-founder-test.md`: update for the new scenario 2 steps.

## 3. Order of work

1. Update the design copies in the progress repo (2.9). This keeps the drift test honest from the start.
2. Add the state repo client and the marker (2.3), with fake tests.
3. Split the monitor from the worker (2.1), with fake clock tests.
4. Add the sync and preflight changes (2.2). Move the skills out of `skills/` once the sync is tested.
5. Add the approval gate, the awaiting-review state and the merge lock change (2.4).
6. Add the interruption count, the handover and the threshold (2.5).
7. Add the review threshold, the lean profile and expected-output checks (2.6 and 2.7).
8. Change the reporting (2.8).
9. Run the unit tests, the drift test and the regression set. Then run the real-agent scenarios 1, 3 and 4 on one laptop.

## 4. Limits of this session

- The progress repo is on the connected laptop. Changes can be written there, but files cannot be deleted from here. Deletions (for example `skills/`) are done by hand.
- Running the tests needs the laptop's shell, which is unavailable from this session. Tests run on the laptop after the changes are written.

## 5. Open questions

- Name of the Windows launcher config file and its location.
- Whether `skills/` is deleted from the progress repo before or after the sync is tested.
- Branch protection on private repos may need a paid plan, which decides whether the approval gate can run on private targets.
- Default for the lean run profile, to be set after measurement.
- Confirm the review threshold of 400 changed lines.
