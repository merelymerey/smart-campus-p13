**Test review: PR `fix/duration-feedback` → `main` (Issues #1 and #2)**

The tests for this change are solid. Durations 0, 120 and 121 are each checked against the full result: `available`, `reasonCode` and the exact message (`contract.test.js:186-200`). The 121 test also checks the "Invalid input" label. The 1 and -1 boundaries were already covered at `contract.test.js:142-143`. The expected 121-minute message is written out in the test file at `contract.test.js:184` instead of being read from `test-cases.json`. So reverting the text, leaving `{duration}` unreplaced, or putting the wrong number in the message would make a test fail. `evidence/04-mutation-check.txt` agrees: every mutant (M1–M4) failed 8 or 9 tests. I found no high or medium problems. All six findings are low or info.

**T1 · low · `contract.test.js:26-30` (also used at 61, 173, 177, 283; and 45-47)**
- **Evidence:** `const messageFor = (reasonCode, duration) => spec.messages[reasonCode].replace('{duration}', String(duration));` copies the code at `contract.js:65`: `MESSAGES[reasonCode].replace('{duration}', String(duration))`.
- **Why it matters:**
  - Both sides use the same template, changed in this same PR, and the same replace logic. So these assertions can only catch drift between code and contract, not a wrong message.
  - The same holds for `expect(MESSAGES).toEqual(spec.messages)` at line 46.
  - Only the regression block at lines 184-205 checks the message independently.
- **Suggestion:** Keep the written-out regression tests as the real guard. Add a comment at `messageFor` saying it checks consistency, not correctness, so nobody later deletes the regression block as "duplicate".

**T2 · low · `contract.test.js:214-225`**
- **Evidence:** `expect({ ...MESSAGES, TOO_LONG: undefined }).toEqual({ ..., TOO_LONG: undefined, ... })`
- **Why it matters:** `toEqual` treats a property set to `undefined` the same as a missing one. This test would still pass if `TOO_LONG` were deleted from `MESSAGES` or set to `undefined`. Other tests would still catch that, so the risk is small, but the test claims more than it checks.
- **Suggestion:** Use `const { TOO_LONG, ...others } = MESSAGES; expect(others).toEqual({ /* the 7 texts */ });` and add `expect(Object.keys(MESSAGES)).toHaveLength(8)`. `toStrictEqual` would also work.

**T3 · low · `contract.test.js:201-205`**
- **Evidence:** For `test.each([122, 180, 719])`, only `expect(result.reasonCode).toBe('TOO_LONG')` and the message are checked.
- **Why it matters:** Issue #1 says `available` and the decision must not change. These cases don't check either one, so 121 is the only duration above the limit where they are checked.
- **Suggestion:** Use `expect(result).toEqual({ available: false, reasonCode: 'TOO_LONG', message: ... })` plus `expect(decisionLabel(result.reasonCode)).toBe('Invalid input')`.

**T4 · low · no test (missing case); related code at `contract.js:65` and `app.js:9`**
- **Evidence:** The message is built from `String(duration)`, and on the page the duration comes from `parseMinutes`, which is `Number(trimmed)`. Typed input such as `' 121 '`, `'121.0'` or `'1.21e2'` all become 121 and are shown as "121".
- **Why it matters:**
  - Issue #1 says the message must name the requested duration. Nothing tests the path from what the student types to the message.
  - The current behaviour is safe and reasonable: it shows a normalised number and no free text. But nothing fixes it in place.
- **Suggestion:** Add one test, for example `expect(check({ duration: parseMinutes(' 121 ') }).message).toBe(TOO_LONG_121)`.

**T5 · info · `CONTRACT.md:66` vs `contract/test-cases.json:9`**
- **Evidence:** The rules table in the Markdown file and the JSON `TOO_LONG` string are maintained separately. Tests read only the JSON (`contract.test.js:18`).
- **Why it matters:** I compared them by hand and they match today, apart from the backticks in the Markdown. But nothing would catch the human-readable contract drifting from the machine-readable one in a later change.
- **Suggestion:** No change needed for this PR. Optionally, add a small test that parses the rule-5 row of `CONTRACT.md`.

**T6 · info · `contract.test.js:226-231`**
- **Evidence:** `expect(check({ start: 630, duration: 60 }).reasonCode).toBe('OVERLAP');` and similar lines check only `reasonCode`.
- **Why it matters:** This is weaker than the rule 6 and 7 tests (lines 241-269), which already check the full result with `expectReason`. It adds little but does no harm.
- **Suggestion:** Remove it or switch it to full-shape assertions. Optional.

**Other areas checked, no finding:**
- **Missing boundaries:** none. 0, 1, 120 and 121 are all covered, as are 121 combined with blocked/overlap, rule order, and 121 cut off by OUT_OF_DAY (line 157).
- **Raw placeholder:** the test at lines 206-213 checks that no message contains `{` or `}` across all rule paths.
- **Bookings unchanged:** covered at lines 232-238 and by the T8 tests at 71-88.
- **`booking.test.js`:** the diff doesn't touch it. It still asserts the frozen engine text `'Choose an interval of 120 minutes or less.'` (line 92), which `validation.js` still returns, so it is unaffected.

**What I could not check (read-only):**
- I did not run `npm test` or `npm run lint`. The mutation results come only from `evidence/04-mutation-check.txt`, which I have not reproduced.
- I could not confirm the CI `test` check is green.
- I could not run `git diff`, so I relied on `pr.diff` to confirm that `validation.js`, `booking.test.js` and `data.js` are unchanged.
- I did not test the page in a browser.

Per AGENTS.md rule 11, these findings count only after a human verifies them.

Recommendation: approve
