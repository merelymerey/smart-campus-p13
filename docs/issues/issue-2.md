## Problem

The suite checks that 121 minutes gives `TOO_LONG`, but the expected message is read from the same contract file as the code. If the text or the limit shown in it were changed by mistake, no test would notice. The duration boundary needs a regression test with the expected results written out.

## Current behaviour

`contract.test.js` → "rule 5: TOO_LONG (AC2)" compares the result with `spec.messages.TOO_LONG` from `contract/test-cases.json`. No test states the 121-minute message literally.

## Expected behaviour

A regression block in `contract.test.js` that fails if the 121-minute feedback, the 120-minute limit or the 0-minute feedback changes.

## Acceptance criteria

- [ ] 121 minutes (start 720, now 540): `available: false`, `TOO_LONG`, decision `Invalid input`, and the exact message from #1 written out in the test.
- [ ] 120 minutes: `AVAILABLE`.
- [ ] 0 minutes: `INVALID_DURATION` with its unchanged message.
- [ ] Overlap, blocked room and adjacent intervals still decide as before.
- [ ] Existing bookings are unchanged after the checks.
- [ ] The tests fail when the old message is restored (shown by a mutation check).
- [ ] Only test files change. `npm test` and `npm run lint` pass.

## Dependency

Depends on #1 (the message under test is introduced there). Both are delivered in one pull request so the test and the text cannot drift apart.
