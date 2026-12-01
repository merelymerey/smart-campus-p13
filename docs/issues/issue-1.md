## Problem

When a student asks for more than 120 minutes, the page only says "Choose a duration of 120 minutes or less." It does not say which value was rejected or what range is allowed, so the feedback is weaker than AC6 ("invalid inputs show understandable feedback") intends.

## Steps to reproduce

1. `npm run serve` and open http://127.0.0.1:8770/
2. Supplied current time `540`, start `720`, duration `121`, room status Open.
3. Press **Check availability**.

## Current behaviour

- Decision: `Invalid input`, reason code: `TOO_LONG`
- Message: `Choose a duration of 120 minutes or less.`

## Expected behaviour

- Decision and reason code stay the same.
- Message: `Duration is 121 minutes, but the maximum is 120. Enter a duration from 1 to 120 minutes.`

## Acceptance criteria

- [ ] For a duration above 120 that reaches rule 5, the message names the requested duration, the 120-minute maximum and the allowed range 1 to 120.
- [ ] `available`, `reasonCode` (`TOO_LONG`) and the decision (`Invalid input`) do not change.
- [ ] The messages of the other seven reason codes and the rule order do not change.
- [ ] `validation.js`, `booking.test.js` and `data.js` are not modified. Existing bookings stay `[[600, 660]]`.
- [ ] The message is still shown with `textContent`. Only a validated whole number is put into the text.
- [ ] `contract/CONTRACT.md` and `contract/test-cases.json` show the new text.
- [ ] `npm test` and `npm run lint` pass.

## Out of scope

Booking decisions, the 120-minute limit itself, layout, other messages.

Related: the regression test is tracked separately in #2.
