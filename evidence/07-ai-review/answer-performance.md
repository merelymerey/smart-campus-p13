## Performance review: PR `fix/duration-feedback` → `main` (Issues #1 and #2)

I read the whole diff (`evidence/07-ai-review/pr.diff`) and these files in full: `contract.js`, `contract/test-cases.json` and `validation.js`. I read `app.js` and `AGENTS.md`, and the part of `contract.test.js` that matters here: the helpers at lines 1–60 and every `TOO_LONG` / `{duration}` site. I found no high or medium performance problem. The added cost per check is one short string replacement, and no other reason code behaves differently.

### P1 — low — `contract.js:64-67`, called at `contract.js:83`, `:84` and `:93`
**Evidence:**
```js
function result(reasonCode, duration) {
  const message = MESSAGES[reasonCode].replace('{duration}', String(duration));
```
and the layer-1 calls `return result('INVALID_INPUT');` / `return result('INVALID_DURATION');`, which pass no `duration`.

**Why it matters:**
- Every result now gets a `String()` conversion and a `.replace` scan, including the 7 reason codes that have no placeholder. That is a substring search over a text of under 100 characters, once per click on Check. The cost is negligible.
- It does not change the output today. I checked that only `TOO_LONG` (`contract.js:17`) contains `{duration}`, so the 7 other messages pass through unchanged. The test at `contract.test.js:214-226` also pins those 7 messages.
- There is a latent risk. On the layer-1 calls, `duration` is `undefined`, so `String(duration)` gives `"undefined"`. On the layer-2 path, `duration` is already a checked whole number. If a future issue adds `{duration}` to `INVALID_INPUT` or `INVALID_DURATION`, the page would show "undefined" or "NaN".

**Suggestion (optional):** Only fill the placeholder when it applies, for example `reasonCode === 'TOO_LONG' ? MESSAGES.TOO_LONG.replace(...) : MESSAGES[reasonCode]`. Or say in the code comment that `{duration}` is allowed only in messages for layer-2 reason codes.

### P2 — info — `contract.js:65` (string replace, no regular expression)
**Evidence:** `.replace('{duration}', String(duration))`

A string pattern means no regular expression is built on each check, and only the first `{duration}` is replaced, which is enough because there is one. JavaScript treats `$` in a replacement string as a special pattern, but `String(<integer>)` can never contain `$`. Nothing to change.

### P3 — info — `contract.js:87-93` (engine work unchanged)
**Evidence:**
```js
const engine = validateAvailability(start, start + duration, now, blocked, bookings);
const reasonCode = ENGINE_REASONS[engine.message];
```
These lines are unchanged. `validateAvailability` still runs exactly once per check, and the engine-message → reason-code lookup is the same. The decision, `reasonCode` and `available` are all computed as before. `validation.js` and `data.js` are not in the diff. `bookings` is only passed through, never copied or changed.

### P4 — info — page weight and `app.js`
- `app.js` is not in the diff. It still renders `message` through `textContent` (`app.js:47`) and adds no listeners, DOM nodes or imports.
- `contract.js` grows by about 60 bytes of message text plus a 2-line comment, which is irrelevant for a static page.
- The hint `'Enter whole minutes (1–120).'` (`app.js:21`) is consistent with the new "from 1 to 120" range.

### P5 — info — tests, `contract.test.js:206-212` and `:281-285`
- The "no `{}`" check runs a tiny regular expression over about 16 inputs. It is test-only and costs nothing at runtime.
- `expectReason(..., overrides.duration)` passes `undefined` for reason codes other than `TOO_LONG`. That is harmless because those messages have no placeholder (the same reasoning as P1).
- The 0, 120 and 121 cases asked for in Issue #2 are there (`:186-200`), plus a check that bookings are unchanged (`:227-233`).

**No findings of these kinds:** extra engine calls, regular expressions in the runtime path, behaviour changes for other reason codes, new network or API work, or new assets.

**What I could not check (read-only):**
- I did not run `npm test` or `npm run lint`, so I cannot confirm the `test` check is green.
- I did not measure timing.
- I did not render the page, so I have not checked whether the longer message wraps or overflows in the feedback area. `evidence/04-ui-checks.md` U3 shows the new text, but that is the author's evidence, not mine.

Under AGENTS.md rule 11, a human must verify these findings against the code before they count.

Recommendation: approve
