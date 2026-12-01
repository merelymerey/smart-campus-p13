# Security review: PR fix/duration-feedback → main (Issues #1 and #2)

I found nothing of high or medium severity. The new interpolated value can only be a whole number that has already been validated, and it reaches the page through `textContent`.

### S1 — info: user input reaches the message only after validation and is not rendered as markup
- **Files:** `contract.js:83-84, 87-93, 64-66`, `app.js:47`
- **Evidence:**
  - `if (![now, start, duration].every(Number.isInteger) || !inDay(now) || !inDay(start)) return result('INVALID_INPUT');`
  - `if (duration <= 0) return result('INVALID_DURATION');`
  - `const message = MESSAGES[reasonCode].replace('{duration}', String(duration));`
  - `$('feedback').textContent = message;`
- **Why it is safe:**
  - `TOO_LONG` is reached only after the duration has passed `Number.isInteger` and the `> 0` check.
  - The engine checks `OUT_OF_DAY` first (`validation.js:6`) and `start > now >= 0`, so the duration shown is always an integer from 121 to 1439. `String(duration)` is therefore digits only.
  - Because the replacement string is digits only, the special `$` patterns of `String.prototype.replace` (`$&`, `$1`) cannot be triggered.
  - Unusual text such as `"1e2"` or `" 121 "` is turned into a number before it is shown. The raw text never appears.
  - Output goes through `textContent`, and the only `<script>` in `index.html:15` is `app.js`. There is no `innerHTML`, `insertAdjacentHTML`, `eval` or `document.write` anywhere in `*.js` or `*.html`.
- **Suggestion:** none needed.

### S2 — low: the substitution in `result()` depends on the caller staying careful
- **Files:** `contract.js:62-66`, `contract.js:83-84`
- **Evidence:** `function result(reasonCode, duration) { const message = MESSAGES[reasonCode].replace('{duration}', String(duration));` is called for every reason code, including `result('INVALID_INPUT')` and `result('INVALID_DURATION')`, where `duration` is not passed or not validated.
- **Why it matters:** this is harmless today, because only `TOO_LONG` contains `{duration}`. But the comment says the placeholder "is only reached after layer 1 has accepted the duration", and the function does not enforce that. Suppose a future issue adds `{duration}` to `INVALID_INPUT` or `INVALID_DURATION`. The message would then show values like `undefined`, `NaN`, `1.5` or `1e+21`. That is still not XSS, because of `textContent`, but it is unvalidated input in visible text.
- **Suggestion:** make the function enforce the invariant. Either substitute only when `reasonCode === 'TOO_LONG'`, or add a guard: `if (MESSAGES[reasonCode].includes('{duration}') && !Number.isInteger(duration)) throw new Error(...)`. The new test at `contract.test.js` ("no result ever shows the raw {duration} placeholder") already partly protects against this.

### S3 — info: no secrets, credentials, new dependencies or network access
- **Evidence:** the diff touches only `contract.js`, `contract.test.js`, `contract/CONTRACT.md` and `contract/test-cases.json`. `package.json`, `package-lock.json`, `.github/workflows/ci.yml`, `validation.js`, `data.js` and `booking.test.js` are not in the diff.
- I found no `fetch`, `XMLHttpRequest` or storage use in the source. A search of `evidence/` for token, password, secret, API-key or email patterns found only documentation lines.
- The page stays static, as required by `AGENTS.md` rule 5.

### S4 — info: bookings stay read-only
- **Evidence:** `contract.js:87` passes `bookings` straight to the frozen `validateAvailability`, which only calls `.some(...)` (`validation.js:14`).
- The new test (`contract.test.js`, "bookings are unchanged after 0, 120 and 121 minute checks") checks both a local copy and `BOOKINGS`. The change does not touch `data.js`.

### S5 — info: the untracked files must not be committed blindly
- **Evidence:** `git status` shows untracked `screenshots/*.png` and `evidence/07-ai-review/*`, including `raw-*.json` and `err-*.txt`.
- **Why it matters:** the AI-review raw output and error logs might contain local paths, usernames or tool or session metadata. I could not view the PNGs or fully read the raw and error logs as a read-only check.
- **Suggestion:** before adding them to the PR, a human should check that they contain no personal data, local home paths or tokens.

### What I could not check (read-only)
- I did not run `npm test`, `npm run lint` or `npm audit`, so I cannot confirm that CI is green.
- I did not open the page in a browser, so I did not test the rendering live. I did not look at the screenshots.
- I can't confirm that the PR links Issue #1 and Issue #2 or how branch protection is set up on the remote.

Recommendation: approve. This is security-only. S2 is an optional hardening, and S5 is a check to do before committing the evidence files. Under AGENTS.md rule 11, these findings count only after a human verifies them.
