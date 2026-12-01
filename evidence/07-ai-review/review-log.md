# Task 7 — simulated AI-agent review: findings and verification

Three read-only reviewer sessions (security, performance, tests) reviewed `pr.diff` (the pull
request before the review fixes). Sessions, prompts and unedited answers: `sessions.md`.
All three recommended "approve". No claim was accepted before it was checked against the code or
by a reproducible run. Classes: **confirmed** (reproduced), **unverified** (could not be checked),
**unsupported** (checked and not true).

| ID | Severity | File / line | Finding | How it was verified | Class | Action |
|---|---|---|---|---|---|---|
| S1 | info | `contract.js:83-84, 64-66`, `app.js:47` | The value put into the message is always a validated whole number (121…1439) and is shown with `textContent`. | Script over 313,255 `TOO_LONG` results: smallest duration 121, largest 1439, 0 messages containing `{`, `}`, `undefined` or `NaN`. Typed `121abc` and `<b>121</b>` give `INVALID_INPUT`. Browser check: no markup in the feedback element. | confirmed | none |
| S2 | low | `contract.js:62-66, 83-84` | `result()` replaced `{duration}` for every reason code, also where the duration is missing or not validated. Harmless now, wrong if a later message gets the placeholder. | Temporary mutant: placeholder added to `INVALID_DURATION` → page text "Duration undefined must be greater than zero." | confirmed | fixed: replacement only for `TOO_LONG`; test "`{duration}` is filled in for TOO_LONG only" |
| S3 | info | diff | No secrets, new dependencies or network access. | `git diff --stat`: 4 files, no `package*.json`. `grep` for `fetch(`, `XMLHttpRequest`, `innerHTML`, `localStorage`, `eval(` in the page code: no matches. | confirmed | none |
| S4 | info | `contract.js:87`, `validation.js:14` | Bookings stay read-only. | Tests "T8" and "bookings are unchanged after 0, 120 and 121 minute checks" pass; browser list identical after every check. | confirmed | none |
| S5 | info | `evidence/07-ai-review/raw-*.json`, `err-*.txt`, screenshots | The raw reviewer files "might contain" local paths, usernames or tokens. | `grep` for `/Users/`, `gho_`, `sk-ant` in those files: no match. Screenshots viewed: only the page. | unsupported | The same check found the local folder path in three test logs, which the reviewer did not mention; it was replaced by `<repository>`. Raw JSON files are not committed; `sessions.md` keeps model and session ID. |
| P1 | low | `contract.js:64-67` | Same as S2, plus one extra `String()` and `replace` per check. | Same mutant as S2. Cost: one substring search in a text under 100 characters per click. | confirmed | fixed with S2 |
| P2 | info | `contract.js:65` | String pattern, no regular expression; `$` patterns cannot occur. | Read the line; the replacement is `String(<integer>)`. | confirmed | none |
| P3 | info | `contract.js:87-93` | Rule engine still called once; decision unchanged. | Spy test "calls validateAvailability … toHaveBeenCalledTimes(1)" passes; browser cases U1–U7 identical before and after except the U3 text. | confirmed | none |
| P4 | info | `contract.js`, `app.js` | `app.js` not changed; `contract.js` grows "about 60 bytes". | `git diff --stat`: `app.js` absent. `wc -c`: 4163 → 4478 bytes, so +315, not about 60. | confirmed, size figure unsupported | none (still negligible) |
| P5 | info | `contract.test.js` | Test-only work is cheap; boundary tests present "at :227-233". | Tests present, but the bookings test is at lines 232-238. | confirmed, line reference unsupported | none |
| T1 | low | `contract.test.js:26-30` | `messageFor` reads the same template as the code, so it checks agreement, not correctness. | Read the helper and `contract.js`. True by design. | confirmed | comment added at `messageFor` |
| T2 | low | `contract.test.js:214-225` | `toEqual` with `TOO_LONG: undefined` would pass if `TOO_LONG` were deleted. | Temporary mutant deleting `TOO_LONG` from `MESSAGES`: that test still passed (others failed). | confirmed | fixed: rest destructuring, `toStrictEqual`, key count; the same mutant now fails this test |
| T3 | low | `contract.test.js:201-205` | 122/180/719 checked only `reasonCode` and message. | Read the test. | confirmed | fixed: full result and decision label asserted |
| T4 | low | no test | Path from typed text to the message untested. | Script: `" 121 "`, `"121.0"`, `"1.21e2"` all show 121; non-numbers give `INVALID_INPUT`. | confirmed | two tests added |
| T5 | info | `CONTRACT.md:66`, `test-cases.json:9` | Markdown and JSON contract texts are kept by hand. | Compared by eye: equal. Nothing automated compares them. | confirmed | none in this pull request |
| T6 | info | `contract.test.js:226-231` | Overlap/blocked/adjacent retest asserts only `reasonCode`. | Read the test. | confirmed | changed to full-result assertions |

Not checkable by the reviewers (they said so): running tests, the browser, CI status, issue links.
These were checked separately: `evidence/09-after-review-npm-test.txt`, `evidence/04-ui-checks.md`.

Result after the fixes: 109/109 tests pass, lint clean.
