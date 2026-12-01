---
title: "Practice #13 — Team workflow: Git, issue tracking and code review"
subtitle: "AI-Driven Software Engineering · Group work: Bakhytzhan Merey (24B030999) and Bisakal Tomiris (24B031713) · Tuesday 13:00–16:00 · 1 December 2026"
---

# Summary

The Smart Campus Room Availability Checker from Practice #12 was moved into a new repository and
one small change went through the whole team cycle: issue → branch → commits → pull request →
review → tests. The change improves the message for a request longer than 120 minutes and adds
regression tests for 0, 120 and 121 minutes. Booking decisions and booking data are unchanged.

**Status when this report was built (1 December 2026, 17:15): MERGED.** Bisakal Tomiris reviewed
pull request #4 with four comments (15:55), I answered them (16:28), and she approved it (17:05).
The `test` check was green, the review conversations were resolved, and the pull request was merged
into the protected `main` at 17:08 as merge commit `23ad74e`. Issues #1 and #2 closed
automatically. Nothing below is invented.

| | |
|---|---|
| Public repository | <https://github.com/merelymerey/smart-campus-p13> |
| Baseline commit | `a75c465` (tag `baseline-p13`), branch `main` |
| Feature branch | `fix/duration-feedback`, commits `5da0644`, `f09ed2a`, `01e1840` |
| Issues | #1 feedback for duration > 120, #2 regression test for 121 minutes, #3 npm audit advisory (backlog) |
| Pull request | #4, <https://github.com/merelymerey/smart-campus-p13/pull/4> |
| Final (merge) commit | `23ad74e` on `main` (merge of pull request #4, 1 December 2026, 17:08) |
| Team (pair) | Bakhytzhan Merey, GitHub `merelymerey`: author of the change. Bisakal Tomiris, 24B031713, GitHub `Bisakal-Tomiris`: reviewer of pull request #4 and co-owner of Issue #2. |
| AI tool | Claude Code CLI 2.1.333 (Anthropic). Working session: model `claude-fable-5-2`. Three headless read-only reviewer sessions (`claude -p`): model `claude-opus-5-5`. |
| Other tools | Git, GitHub (issues, pull request, Actions, branch protection), GitHub CLI, Node 25.6.1 (CI: Node 22), Vitest 5.1.1, ESLint 9, Playwright |

**How the work was done.** The AI agent operated the tools under my supervision: it prepared the
repository, wrote the change and the tests, ran them and wrote the texts. I created the GitHub
repository myself. The human review is Bisakal Tomiris's own work from her own account; the AI
did not sign in as her and did not write the review.

# Team and roles

The practice was done as a pair, with one author and one independent reviewer, as the slides ask.

| Member | GitHub | Role | Recorded on GitHub |
|---|---|---|---|
| Bakhytzhan Merey, 24B030999 | `merelymerey` | author: repository, issues, branch, commits, pull request, answers to the review | owner of the repository, author of Issues #1–#3 and pull request #4 |
| Bisakal Tomiris, 24B031713 | `Bisakal-Tomiris` | reviewer: reads the diff against the acceptance criteria, leaves comments and records the decision; co-owner of Issue #2 | collaborator with write access (invitation accepted on 1 December 2026), requested reviewer of pull request #4, assignee of Issue #2 |

The reviewer's comments are her own work from her own account and are quoted in section 6.

**Second repository.** The same change was also prepared for my teammate's repository
<https://github.com/Bisakal-Tomiris/smart-campus-v2>, where I am a collaborator. There I created
Issues #1 and #2 (owner: Bisakal Tomiris) and opened pull request #3 from `fix/duration-feedback`,
with review requested from her as the repository owner. I left review notes with three inline
points on that pull request, but as its author I can only comment, not approve. So the roles were
not rotated: I am the author in both repositories and Bisakal Tomiris is the reviewer in both.
Pull request #3 was open and not reviewed by her when this report was built. Its two commits are
named `p1` and `p2`, which the pull request description records as a weakness.

# 1. Task 1 — Repository and baseline

| Item | Recorded value |
|---|---|
| Source | Practice #12 final project (`merelymerey/smart-campus-p12`, tag `final-p12`): `code-based/` moved to the repository root, `contract/` next to it |
| Only edit to the copied code | the path `../contract/` → `./contract/` |
| Frozen files | `validation.js`, `booking.test.js`, `data.js`: SHA-256 identical to Practice #12 (`evidence/01-baseline-record.txt`) |
| README | setup (`npm ci`), test (`npm test`, `npm run lint`), run (`npm run serve`), team workflow |
| `.gitignore` | `node_modules/`, tool caches, logs, `.env*`, `*.pem`, `*.key`, editor and OS files |
| Secrets and generated files | `git check-ignore` confirms `node_modules`, `.env`, `.DS_Store` are ignored; no tracked file matches them; a pattern scan for keys, tokens and passwords finds only documentation lines |
| Baseline tests | `npm test`: 94 / 94 passed; ESLint clean; CI run on `main` green |
| Baseline commit ID | `a75c465633a2e3b5c1c1559e763ab89264d15fff`, tag `baseline-p13` |

`npm audit` on the baseline reports one advisory in a development dependency (`cross-spawn`, through
ESLint). It is not part of this change and is tracked as Issue #3.

# 2. Task 2 — Issues

| Issue | Title | Owner | Labels | Status |
|---|---|---|---|---|
| #1 | Improve feedback for an invalid duration above 120 minutes | `merelymerey` | enhancement, validation-message, status: in progress | open, linked to PR #4 |
| #2 | Add a regression test for a 121-minute request | `merelymerey` and `Bisakal-Tomiris` | tests, status: in progress | open, linked to PR #4 |
| #3 | npm audit: cross-spawn advisory in a development dependency | `merelymerey` | dependencies, status: backlog | open, triaged out of scope |

**Issue #1.** Current behaviour: start 720, duration 121 → `Invalid input`, `TOO_LONG`, "Choose a
duration of 120 minutes or less." Expected: same decision and reason code, message "Duration is 121
minutes, but the maximum is 120. Enter a duration from 1 to 120 minutes." Acceptance criteria: the
message names the requested duration, the maximum and the range; `available`, reason code and
decision do not change; other messages and the rule order do not change; `validation.js`,
`booking.test.js`, `data.js` and the bookings are untouched; text is shown with `textContent`;
contract files updated; tests and lint pass.

**Issue #2.** Current behaviour: the 121-minute test reads its expected message from the same
contract file as the code. Expected: a regression block with the results written out. Acceptance
criteria: 121 → `TOO_LONG` with the exact message; 120 → `AVAILABLE`; 0 → `INVALID_DURATION`;
overlap, blocked room and adjacent intervals as before; bookings unchanged; the tests fail when the
old message is restored; only test files change. It depends on #1 and both are in one pull request.

![Issue list with owners, labels and the linked pull request.](shots/gh-issues-list.png){width=78%}

![Issue #1 with current behaviour, expected behaviour and acceptance criteria.](shots/gh-issue-1.png){width=62%}

![Issue #2: both team members are assigned.](shots/gh-issue-2.png){width=62%}

# 3. Task 3 — Branch and implementation

Branch `fix/duration-feedback` was made from `baseline-p13`. Nothing was pushed to `main`.

| Commit | Message (first line) | Issue |
|---|---|---|
| `5da0644` | Say what was requested and what is allowed when a duration is over 120 minutes | Refs #1 |
| `f09ed2a` | Add regression tests for durations of 0, 120 and 121 minutes | Refs #2 |
| `01e1840` | Address the AI review: fill {duration} for TOO_LONG only, strengthen four tests | Refs #1, #2 |

The code change is in `contract.js` only: the `TOO_LONG` text gets a `{duration}` placeholder and
`result()` fills in the requested duration for that reason code. `validation.js` (the rule engine),
`data.js` (the fictional booking), `app.js` and `index.html` are not in the diff.

Order of work, stated plainly: the change was prepared locally while the GitHub repository did not
exist yet. The issue texts were written first, the issues were created on GitHub at 15:15, and the
commits were made after that, so every commit refers to an existing issue.

| Before | After |
|---|---|
| ![](shots/before-121-message.png){width=95%} | ![](shots/after-121-message.png){width=95%} |

![After: the whole page for start 720, duration 121.](shots/after-121-minutes.png){width=66%}

# 4. Task 4 — Tests

Commands: `npm test` (Vitest) and `npm run lint`. Logs: `evidence/01-*`, `evidence/04-*`,
`evidence/09-*` in the repository.

| Run | Expected | Observed |
|---|---|---|
| Baseline (`baseline-p13`) | all pass | 94 / 94 passed, lint clean |
| After the text change, before the tests were updated | the tests that pin the old text fail | 4 failed, 90 passed (saved as a failure log) |
| After commit `f09ed2a` | all pass | 104 / 104 passed, lint clean |
| After the review fixes, commit `01e1840` | all pass | 109 / 109 passed, lint clean |
| GitHub Actions, job `test`, on the pull request | green | passed |

Unit tests, supplied current time 540 (09:00):

| Case | Input | Expected | Observed |
|---|---|---|---|
| Duration 0 | start 720, duration 0 | `INVALID_DURATION`, "Duration must be greater than zero." | as expected |
| Duration 120 | start 720, duration 120 | `AVAILABLE` | as expected |
| Duration 121 | start 720, duration 121 | `TOO_LONG`, Invalid input, new message with 121 | as expected |
| Durations 122, 180, 719 | start 720 | `TOO_LONG`, message shows the same number | as expected |
| Typed text " 121 ", "121.0", "1.21e2" | start 720 | shown as 121 | as expected |
| Text that is not a number | "121abc", "<b>121</b>" | `INVALID_INPUT`, text never shown | as expected |
| Overlap | start 630, duration 60 | `OVERLAP` | as expected |
| Blocked room | start 720, duration 60, blocked | `ROOM_BLOCKED` | as expected |
| Adjacent intervals | 660 + 60 and 570 + 30 | `AVAILABLE` | as expected |
| Bookings after the checks | — | still `[[600, 660]]` | as expected |

The same cases were run on the real page in a browser, before and after
(`evidence/04-ui-checks.md`): only the 121-minute message differs, and the booking list shows
"10:00–11:00" after every check.

Mutation check of the new tests (`evidence/04-mutation-check.txt`): four temporary wrong versions
of `contract.js` (old text restored, placeholder not filled, limit shown as 121, duration minus
one). Each made 8 or 9 tests fail; the restored file passed.

# 5. Task 5 — Pull request

Pull request #4, `fix/duration-feedback` → `main`. The description has the problem, the changed
files, before/after screenshots, the test table, risks and rollback, and "Closes #1. Closes #2."
Bakhytzhan Merey is the author and does not approve it; the review is requested from Bisakal Tomiris (`Bisakal-Tomiris`).

![Pull request #4: description, linked issues, commits, checks and the requested reviewer.](shots/gh-pr-conversation-top.png){width=70%}

# 6. Task 6 — Human code review

Bisakal Tomiris (`Bisakal-Tomiris`) reviewed pull request #4 from her own account on
1 December 2026 at 15:55. She left four inline comments on the diff; two contain a question.
I answered all four at 16:28. Her comments are quoted as written.

| # | File and line | Reviewer comment | Author answer | Branch change |
|-|-----|-----------|-----------|---|
| 1 | `contract.js:17` (the new `TOO_LONG` text) | "Clear and actionable validation message! Including the entered {duration} alongside the 1 to 120 minutes limit directly satisfies AC2 and AC6" | Agreed; that was the goal of Issue #1: the old text did not show what was entered. | none |
| 2 | `contract.js:66` (`result()`) | "Good defensive check: String(duration) runs only after input validation confirms a whole number, preventing any unvalidated input interpolation. Quick check: have we verified that duration = 120 still takes the normal MESSAGES[reasonCode] branch without triggering TOO_LONG?" | Yes, in two tests: "121 is rejected, 120 is allowed" (rule 5) and "120 minutes is still allowed" (regression block), which expects the whole `AVAILABLE` result with its unchanged text. | none needed |
| 3 | `contract.test.js:28` (`messageFor`) | "Good catch noting in the comment that messageFor mirrors contract.js while the hardcoded assertions below provide an independent check. This ensures a typo in the shared message template won't mask a broken UI message" | The comment came from AI finding T1; the written-out texts in the regression block are the real check. | none |
| 4 | `contract.test.js:185` (regression block) | "Great regression block covering the exact boundary cases (0, 120, and 121 minutes) and asserting the literal string […]. Can you confirm this block also asserts that freshBookings() / existing bookings remain unmodified after the rejected 121-minute call (AC5)?" | Yes: the test "bookings are unchanged after 0, 120 and 121 minute checks" (`contract.test.js:252`) checks a mutable array and the frozen `BOOKINGS` after the three calls. | none needed |

Both questions were answered with a test that already exists, so no new commit was pushed; the
head of the branch is still `01e1840` and the `test` check on it is green (109 / 109).

**Decision recorded by the reviewer:** first a "Comment" review (15:55) with the four comments
above; after the answers, **Approve** at 17:05. The approval was submitted without a text, so the
justification is the comment thread: both questions were answered with existing tests and no
change was requested.

![Pull request #4: resolved review conversations, the approval by Bisakal Tomiris and the merge.](shots/gh-pr-approved-merged.png){width=70%}

![Pull request #4: the reviewer's inline comments and the author's answers.](shots/gh-pr-review.png){width=52%}

# 7. Task 7 — Simulated AI-agent review

Three reviewer roles, each a separate read-only session (tools: Read, Grep, Glob; no editing, no
commands). Prompts and unedited answers: `evidence/07-ai-review/`. All three recommended "approve".
Every finding was checked against the code or with a reproducible run before it was accepted.

| ID | Role | Severity | File / line | Finding | Verification | Class | Action |
|---|---|---|---|---|---|---|---|
| S1 | security | info | `contract.js:83-84`, `app.js:47` | Only a validated whole number reaches the message; shown with `textContent` | script over 313,255 `TOO_LONG` results: range 121…1439, no bad text | confirmed | none |
| S2 / P1 | security, performance | low | `contract.js:62-66` | `{duration}` was replaced for every reason code | temporary mutant showed "Duration undefined must be…" | confirmed | fixed in `01e1840` |
| S3 | security | info | diff | no secrets, dependencies or network access | `git diff --stat`, `grep` | confirmed | none |
| S4 | security | info | `contract.js:87` | bookings stay read-only | tests and browser list | confirmed | none |
| S5 | security | info | raw reviewer files | "might contain" paths or tokens | `grep`: none in the named files | unsupported | my own check found a local path in three test logs; replaced |
| P2, P3 | performance | info | `contract.js:65, 87-93` | no regular expression; engine called once | read the code; spy test | confirmed | none |
| P4 | performance | info | `contract.js` | file grows "about 60 bytes" | measured 4163 → 4478 bytes (+315) | figure unsupported | none |
| P5 | performance | info | `contract.test.js` | boundary tests present "at :227-233" | they are at 232-238 | line reference unsupported | none |
| T1 | tests | low | `contract.test.js:26-30` | helper reads the same template as the code | read the helper | confirmed | comment added |
| T2 | tests | low | `contract.test.js:214-225` | test passed with `TOO_LONG` deleted | temporary mutant: test still passed | confirmed | fixed; the mutant now fails |
| T3, T6 | tests | low, info | `contract.test.js:201-205, 226-231` | only reason code asserted | read the tests | confirmed | full result asserted |
| T4 | tests | low | no test | typed text → message untested | script | confirmed | two tests added |
| T5 | tests | info | `CONTRACT.md:66`, `test-cases.json:9` | two contract texts kept by hand | compared by eye | confirmed | none now |

The AI reviewers were wrong in three details (S5, the size in P4, a line number in P5). That is why
no AI claim was accepted without a check, and why the AI review does not count as an approval.

# 8. Task 8 — Background-agent task and safeguards (design)

Hypothetical; no background agent was run. Full text: `docs/08-background-agent-task.md`.

| Topic | Rule |
|---|---|
| Task | close Issue #2: add the 121-minute regression block to `contract.test.js` with literal expected texts |
| Allowed files | edit `contract.test.js` only; read the whole repository |
| Forbidden files | `validation.js`, `booking.test.js`, `data.js`, `contract.js`, `contract/`, `package*.json`, `.github/`, `AGENTS.md` |
| Commands | `npm ci`, `npm test`, `npm run lint`, read-only Git, commit and push to its own branch, open a draft pull request |
| Runtime and sandbox | Node 22 in a throw-away container with a fresh clone; network only to the npm registry and this repository; at most 15 minutes and 30 tool calls |
| Forbidden | secrets and personal tokens, production or campus systems, deployment, installing packages, force push, push or merge to `main`, approving its own pull request |
| Must return | branch `test/duration-121-regression`, the diff, lint and test logs, the failing "old text restored" run, a pull request with "Closes #2" |
| Human approval | a teammate reads the diff, reruns the tests and the mutation check, then approves; branch protection requires one approval and a green `test` check, also for administrators |
| Rollback | before merge: close the pull request, delete the branch; after merge: revert the merge commit through a new pull request; misbehaving agent: stop the run, delete the sandbox, revoke the token |

# 9. Task 9 — Merge gate

| Gate | State |
|---|---|
| Issue is clear and linked to the pull request | yes (#1, #2 → #4) |
| Diff is focused; no secrets or unrelated changes | yes (one code file, tests, contract text, evidence) |
| Required tests pass and evidence is visible | yes (109 / 109, CI `test` green on `01e1840`) |
| Reviewer questions are answered | yes: four comments, four answers, conversations resolved |
| Human reviewer approves before merge | yes: `Bisakal-Tomiris` approved at 17:05 |
| Decision | **MERGE** |

`main` is protected: pull request required, one approving review, `test` check required,
conversations resolved, rules also apply to administrators. Until the approval GitHub showed the
pull request as "blocked, review required"; after the approval and the resolved conversations it
became mergeable and was merged with a merge commit.

| After the merge | Result |
|---|---|
| Merge commit | `23ad74e` "Merge pull request #4: improve the feedback for a duration above 120 minutes and add regression tests" |
| History of `main` | `a75c465` (baseline) → `5da0644` → `f09ed2a` → `01e1840` → `23ad74e` |
| Issues | #1 and #2 closed automatically by the merge; #3 (npm audit) stays open in the backlog |
| Tests on `main` after the merge | `npm test` 109 / 109, lint clean; CI run on `23ad74e`: success |

![Issue list after the merge: #1 and #2 closed.](shots/gh-issues-closed.png){width=70%}

![Commit history of `main` after the merge.](shots/gh-main-history.png){width=70%}

Still open: pull request #3 in `Bisakal-Tomiris/smart-campus-v2` waits for her review.

# 10. Evidence matrix

| Issue | Branch | Commits | Pull request | Reviewer | Test result |
|---|---|---|---|---|---|
| #1 feedback for duration > 120 | `fix/duration-feedback` | `5da0644`, `01e1840` | #4 | `Bisakal-Tomiris` (4 comments, answered; approved) | before 94 / 94, after 109 / 109, CI green |
| #2 regression test for 121 minutes | `fix/duration-feedback` | `f09ed2a`, `01e1840` | #4 | `Bisakal-Tomiris` (4 comments, answered; approved) | 15 new tests pass; 4 of 4 mutants detected |
| #3 npm audit advisory | none yet | none | none | none | not started (backlog) |

Merge status: merged into `main` as `23ad74e`; CI on `main` green.

# 11. Reflection — what collaboration prevented or improved

- **The issue kept the change small.** Writing "decision and reason code must not change" before
  coding gave the review something exact to check, and the tests pin it.
- **The branch and the protected `main` removed a shortcut.** I cannot merge my own work, even as
  the repository owner. A wrong message would stay on a branch.
- **A second reader finds what the author does not.** The test reviewer showed that one of my new
  tests would still pass if the message were deleted. I had written that test and believed it.
- **AI review is useful and not sufficient.** It was right about four real weaknesses and wrong
  in three details. Checking each claim took minutes and is what made the findings usable.
- **The human review asked what the AI review did not.** Bisakal Tomiris asked whether 120 minutes
  still takes the normal branch and whether the bookings are checked after a rejected 121-minute
  call. Both were already tested, but I had to find the exact tests and point to them, which is
  the evidence a reader of the pull request needs.
- **The gate held until the decision was recorded.** With comments and answers but no approval,
  GitHub kept the pull request blocked, even for me as the owner. It became mergeable only after
  her approval and after the conversations were resolved.
