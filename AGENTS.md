# AGENTS.md — Smart Campus Room Availability Checker

Rules for any AI agent (coding or review) working in this repository.

## Product rules

1. `validation.js` (`validateAvailability`) is the single source of truth for availability.
   Do not change it or `booking.test.js`. `contract.js` must delegate the decision to it.
2. The contract (`contract/CONTRACT.md`, `contract/test-cases.json`) fixes the rules, their order,
   the reason codes and the decisions. Do not weaken its six acceptance criteria to make an
   implementation pass. A visible message text may change only when an issue asks for it, and the
   contract files are updated in the same pull request.
3. Keep the layers separate: input validation + availability in `contract.js` (no DOM),
   fixed fictional data in `data.js`, display only in `app.js`.
4. One room (A204), fictional bookings, no login, no database, no real personal data.
   Bookings are read-only: no code may add, change or remove a booking.
5. The page must stay purely static: no server-side logic, no API calls, no secrets.
6. User input is untrusted: render all text with `textContent` (never `innerHTML`).
7. Every change must keep `npm test` and `npm run lint` green. Add tests for new behaviour.

## Team workflow rules

8. Every change starts from an issue with acceptance criteria and is made on its own branch.
9. Never commit or push to `main`. Open a pull request that links the issue.
10. An agent never approves or merges a pull request. A human teammate who did not write the
    change reviews it, and the `test` check must be green before the merge.
11. Reviewers (human or AI) are read-only: report findings with file/line evidence.
    An AI finding counts only after a human has verified it against the code or a test.
12. No deployment, no production access, no credentials in the repository or in a prompt.
