## Problem

Closes #1. Closes #2.

A request longer than 120 minutes only showed "Choose a duration of 120 minutes or less." The student could not see which value was rejected or what range is allowed (AC6). There was also no test that states the 121-minute feedback literally.

## What changed

| File | Change |
|---|---|
| `contract.js` | New `TOO_LONG` text with a `{duration}` placeholder; `result()` fills in the requested duration. |
| `contract/CONTRACT.md`, `contract/test-cases.json` | Rule 5 message updated to the new text. |
| `contract.test.js` | Existing tests fill in the duration; new block "regression: duration 0, 120 and 121 minutes". |
| `evidence/04-*`, `screenshots/` | Test logs, mutation check, browser checks, screenshots. |

Not changed: `validation.js`, `booking.test.js`, `data.js`, `app.js`, `index.html`, dependencies. Decision, reason code and rule order are the same; bookings stay `[[600, 660]]`.

## Before / after (start 720, duration 121, current time 540)

| Before (`baseline-p13`) | After (this branch) |
|---|---|
| ![before](https://raw.githubusercontent.com/merelymerey/smart-campus-p13/f09ed2a663fc209fd86f22a66cd39be9cd4fda0e/screenshots/before-121-message.png) | ![after](https://raw.githubusercontent.com/merelymerey/smart-campus-p13/f09ed2a663fc209fd86f22a66cd39be9cd4fda0e/screenshots/after-121-message.png) |

Full page: [before](https://raw.githubusercontent.com/merelymerey/smart-campus-p13/f09ed2a663fc209fd86f22a66cd39be9cd4fda0e/screenshots/before-121-minutes.png), [after](https://raw.githubusercontent.com/merelymerey/smart-campus-p13/f09ed2a663fc209fd86f22a66cd39be9cd4fda0e/screenshots/after-121-minutes.png), [after at 390 px](https://raw.githubusercontent.com/merelymerey/smart-campus-p13/f09ed2a663fc209fd86f22a66cd39be9cd4fda0e/screenshots/after-121-message-390px.png).

## Test evidence

| Check | Command | Before (`baseline-p13`) | After (this branch) |
|---|---|---|---|
| Unit tests | `npm test` | 94 / 94 passed | 104 / 104 passed |
| Lint | `npm run lint` | clean | clean |
| After the text change, before the tests were updated | `npm test` | — | 4 failed (the tests that pin the old text), see `evidence/04-after-change-before-test-update.txt` |
| Mutation check of the new tests | 4 temporary mutants of `contract.js` | — | all 4 detected (8–9 failing tests each), `evidence/04-mutation-check.txt` |

Browser checks on the real page (`evidence/04-ui-checks.md`):

| Input | Expected | Observed before | Observed after |
|---|---|---|---|
| duration 0 | Invalid input / `INVALID_DURATION` | as expected | as expected, same text |
| duration 120 | Available | as expected | as expected |
| duration 121 | Invalid input / `TOO_LONG`, new text | old text | **new text** |
| overlap 10:30 + 60 | Unavailable / `OVERLAP` | as expected | as expected |
| blocked room | Unavailable / `ROOM_BLOCKED` | as expected | as expected |
| adjacent 11:00 + 60 and 09:30 + 30 | Available | as expected | as expected |
| bookings list after every check | 10:00–11:00 only | unchanged | unchanged |

## Risks

- **Contract text changed.** The Practice #12 low-code app still shows the old sentence. It is outside this repository.
- **A number from the form is now part of the message.** It is only a whole number that passed validation (121…1439) and it is written with `textContent`.
- **Longer text on a phone.** Checked at 390 px: it wraps, no horizontal scrolling.
- **Rollback:** revert the merge commit; nothing but one message and tests changes.

## Review

Please check: does the message meet the acceptance criteria of #1, are the tests of #2 strong enough, and is anything outside the scope touched? I do not approve my own pull request.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
