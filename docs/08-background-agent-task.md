# Task 8 — background-agent task for Issue #2 (hypothetical)

This is a design. No background agent was run for this practice; the regression test was written
in the normal branch and reviewed by a person.

## Task given to the agent

> **Goal.** Close Issue #2: add a regression test for a 121-minute request to `contract.test.js`.
>
> **Context to read first.** `AGENTS.md`, `contract/CONTRACT.md`, `contract/test-cases.json`,
> `contract.js`, `contract.test.js`, Issue #1 and Issue #2.
>
> **What to add.** One `describe` block with the expected results written out as literals:
> 121 minutes → `available: false`, `TOO_LONG`, decision `Invalid input`, message
> "Duration is 121 minutes, but the maximum is 120. Enter a duration from 1 to 120 minutes.";
> 120 minutes → `AVAILABLE`; 0 minutes → `INVALID_DURATION`; bookings still `[[600, 660]]` afterwards.
> Use `now = 540`, `start = 720` and the fictional booking only.
>
> **Done when.** `npm run lint` and `npm test` pass, and the new tests fail when the old text
> "Choose a duration of 120 minutes or less." is put back into `contract.js` (show this, then restore the file).
>
> **Stop and report instead of guessing** if a test cannot pass without changing a file outside the
> allowed list, or if the contract and the code disagree.

## Boundaries

| Area | Allowed | Forbidden |
|---|---|---|
| Files to edit | `contract.test.js` | `validation.js`, `booking.test.js`, `data.js`, `contract.js`, `contract/`, `app.js`, `index.html`, `package.json`, `package-lock.json`, `.github/`, `AGENTS.md` |
| Files to read | everything in the repository | anything outside the repository checkout |
| Commands | `npm ci`, `npm test`, `npm run lint`, `git status`, `git diff`, `git switch -c`, `git add`, `git commit`, `git push origin test/duration-121-regression`, `gh pr create` | `npm install <package>`, `npm publish`, `git push` to `main`, `git push --force`, `git merge`, `gh pr merge`, `gh pr review --approve`, `curl`/`wget`, any deploy command |
| Runtime | Node.js 22, npm, Git; at most 15 minutes and 30 tool calls, then stop | long-running servers, other runtimes |
| Sandbox | a fresh throw-away container with a clone of this repository; network only to the npm registry (for `npm ci`) and to GitHub for this repository | the developer's machine, other repositories, any production or campus system |
| Credentials | one short-lived token limited to this repository: contents write on non-protected branches, pull requests write | personal tokens, secrets in prompts or files, `.env` files, workflow or admin scope |
| Data | the fictional room A204 and booking `[600, 660]` | real names, real bookings, personal data |

## What the agent must hand back

1. A branch `test/duration-121-regression` made from the current `main`. One commit whose message contains `Refs #2`.
2. The diff (test file only).
3. The full output of `npm run lint` and `npm test`, and the output of the "old text restored" run that fails.
4. A pull request into `main` whose description lists the problem, the changed file, the test evidence, risks and "Closes #2". The pull request is opened as a draft and assigned to a human reviewer.
5. A short report: what was done, what was not done, any doubt.

## Human approval

- The agent never approves and never merges. Branch protection on `main` enforces this: a pull request, one approving review from someone other than the author, and a green `test` check are required, and the rule also applies to administrators.
- The reviewer reads the whole diff, checks that only `contract.test.js` changed, reruns `npm test` locally, and repeats the "old text restored" check instead of trusting the agent's log.
- If any gate fails: NO MERGE. The pull request stays open with a comment that names the blocker.

## Rollback

- Before merge: close the pull request and delete the branch. `main` was never touched.
- After merge: `git revert <merge commit>` in a new branch and a new pull request through the same gates. The change is test-only, so reverting it cannot change what students see.
- Agent misbehaves (edits a forbidden file, asks for more access, runs past its limit): stop the run, delete the sandbox, revoke the token, keep the logs with the issue.
